# ADR 0004: Reach the server through Systems Manager, not SSH

- **Status:** accepted
- **Date:** 2026-12-07

## Context

The dev server needs two ways in from outside:

- a shell, to check the stack, read the logs and fix things by hand;
- a way for the pipeline's `deploy` job to run commands on it.

The usual way is SSH. It needs port 22 open in the security group, and a key pair whose private key someone has to keep safe, share and rotate. A public address with port 22 open gets scanned and tried all the time, and a stolen key works until it's replaced. SSH logins are recorded only in the server's own logs, which are gone once the server is destroyed, and the dev server is destroyed whenever it isn't in use.

For the pipeline, SSH would also mean the private key stored as a GitHub secret, and port 22 open to GitHub's runners, which use thousands of addresses.

## Options considered

1. **SSH with a key pair.** Well known, and it works with every tool (`scp`, port forwarding) with no AWS service in between. But port 22 has to be open, a long-lived private key has to live on the laptop and in GitHub, and who logged in is recorded only on the server.
2. **EC2 Instance Connect.** Still SSH, but with no key to keep: after an IAM check, AWS pushes a one-time public key to the server for 60 seconds, and CloudTrail records the push. It solves the keys, not the open port: port 22 still has to be open, either to the internet or, with its VPC endpoint, inside the VPC.
3. **AWS Systems Manager: Session Manager and Run Command.** The SSM agent on the server connects out to AWS, so nothing on the server waits for logins. IAM decides who may open a session or send a command, and CloudTrail records each one with the caller's identity. Against it: it depends on AWS's service and on the agent, the laptop needs the Session Manager plugin, and the server needs a way out to AWS.

## Decision

Systems Manager, for both uses:

- the shell with `aws ssm start-session`, behind `aws login` with MFA and the `pp-admin` role;
- the deploy with `aws ssm send-command` and the document `AWS-RunShellScript`, which the CI role `gha-patientping-ci` may send only to the server tagged `patientping-dev` (`infra/policies/gha-patientping-ci-deploy.json`).

The security group lets in only TCP 80, and no SSH key exists for the server.

## Consequences

- No port is open for management. From the laptop, port 22 times out, and the only open port is nginx's.
- No private key to keep, share or rotate, on the laptop or as a GitHub secret. The pipeline gets short-lived credentials through OIDC instead.
- Every session and every command is in CloudTrail with the caller's identity (`StartSession`, `SendCommand`), and the record stays after the server is destroyed.
- The server's role `pp-ec2-ssm` must carry `AmazonSSMManagedInstanceCore`. Without it the agent never registers, and `start-session` fails with `TargetNotConnected`.
- The agent needs a way out to AWS, here the server's public IP. On a public subnet, Session Manager and Run Command cost nothing extra. A server in a private subnet would need a NAT gateway or VPC endpoints for Systems Manager, and both are billed by the hour.
- The laptop needs the Session Manager plugin for `start-session`. Files aren't copied with `scp`: they go through S3, or through a port-forwarding session.
- If the Systems Manager service or the agent is down, there's no other way in. For a server that Terraform builds again whenever it's needed, that's acceptable: a broken server is replaced, not repaired.
