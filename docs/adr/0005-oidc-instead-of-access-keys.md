# ADR 0005: Give the pipeline AWS access through OIDC, not access keys

- **Status:** accepted
- **Date:** 2026-12-09

## Context

Two jobs of the `ci` workflow run on GitHub's runners and need AWS:

- `image` pushes both images to ECR after a merge to `main`;
- `deploy` finds the dev server and sends `deploy.sh` to it through SSM Run Command.

Both need AWS credentials on a machine that isn't ours. A key stored anywhere can leak: through a log, a compromised action, or a secret copied somewhere else. An IAM user's access key works from anywhere until someone notices and replaces it.

## Options considered

1. **An IAM user's access key as a GitHub secret.** Simple, and it works with every tool. But the key lives for months, works from any machine, has to be rotated by hand, and anyone who gets it can use it outside GitHub.
2. **OIDC with a role.** GitHub signs a token for each job. STS checks the token against the account's OIDC provider for GitHub and against the role's trust policy, then returns keys for the role that last one hour.
3. **A self-hosted runner on EC2 with an instance role.** No key either, but it means a server that runs all the time, has to be patched and secured, and costs money while it waits for jobs.

## Decision

OIDC, with the role `gha-patientping-ci` (`infra/shared/github-oidc.tf`).

The trust policy (`infra/policies/gha-patientping-ci-trust.json`) accepts a token only:

- with `aud` = `sts.amazonaws.com`;
- with a `sub` that names this repository by owner and repository number, and either a push to `main` or the environment `production`;
- with `ref` = `refs/heads/main`.

The jobs ask for their token with `id-token: write` and trade it with `aws-actions/configure-aws-credentials`, pinned to a commit SHA. The role may push to the two ECR repositories, and send `AWS-RunShellScript` only to the server tagged `patientping-dev`. The repository holds no AWS secrets, only the role's ARN, the region and the registry as variables.

## Consequences

- No AWS key is stored in GitHub, so there's nothing to rotate, and nothing long-lived to leak.
- The keys last one hour. A stolen token works only for that run, and only for what the role may do.
- Other repositories, forks and pull requests in this one are refused, because their `sub` doesn't match. On a pull request: `Not authorized to perform sts:AssumeRoleWithWebIdentity`.
- Each job's login is in CloudTrail as `AssumeRoleWithWebIdentity`, with the role's session name.
- It costs nothing: the OIDC provider and STS are free.
- The set-up has to be exact. GitHub's `sub` names the owner and the repository by number as well as by name, and a condition that's off by one character gives only the error above, with no hint about which line is wrong.
- Every new trigger means a change to the trust policy. The `deploy` job's environment needed a second `sub` value and the `ref` condition.
- It works only inside GitHub Actions. A person on the laptop uses `aws login` and the roles `pp-readonly` and `pp-admin`.
