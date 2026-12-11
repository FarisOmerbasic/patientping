# Postmortem: a teardown in the wrong folder deleted the pipeline's AWS role (2026-12-11)

- **Status:** final
- **Severity:** SEV-3 (the pipeline's access to AWS, no server running, no users)
- **Duration:** 05:31, from the deletion to the next green run on `main`
- **Author:** Faris

Blameless: focus on systems and process, not people.

## Summary
At the end of a rebuild drill, `terraform destroy` ran in `infra/shared` before it ran in `infra/envs/dev`, and was confirmed at `6 to destroy`. It deleted the CI role `gha-patientping-ci`, its two inline policies and GitHub's OIDC provider, so the pipeline's next run on `main` couldn't log in to AWS. `terraform apply` in `infra/shared` made all four again from the code on `main`, and `prevent_destroy` now stops a destroy there before anything is deleted.

## Impact
- From 14:40 to 20:11 UTC, no run on `main` could log in to AWS: no image could be pushed to ECR, and no deploy could start.
- One merge was affected: PR #62 (`4d0f385`). Its run failed at the OIDC login at 19:26, and its images were pushed 45 minutes later, after the fix.
- No users were affected: no server was running, and nothing needed a deploy in that window.
- Nothing was lost for good. The two ECR repositories and every image in them survived, and the four deleted pieces came back from the code with the same names and the same role ARN, so nothing in GitHub had to change.

## Timeline (UTC)
| Time | Event |
|---|---|
| 14:40:08 | `terraform destroy` in `infra/shared`, confirmed at `6 to destroy`. IAM deletes the role (`DeleteRole`) and, at 14:40:09, the OIDC provider (`DeleteOpenIDConnectProvider`). ECR refuses to delete the two repositories, because they hold images |
| about 14:41 | `terraform destroy` in `infra/envs/dev`: 14 destroyed, as planned |
| 14:42 | A look at the last lines of the terminal recording sees the destroy in `infra/envs/dev`, and not the one before it |
| afterwards | The cost check after the drill is clean: it looks at what costs money, and IAM is free |
| 19:24:27 | PR #62 is merged, and its run on `main` starts |
| 19:26:32 | Fault shows: `image` fails at the AWS login, `Could not assume role with OIDC: The web identity token provided could not be validated` |
| about 19:30 | Noticed: the red run, while the session was being closed |
| 20:08 | Mitigated: `terraform plan` in `infra/shared` shows `4 to add` (the provider, the role, its two policies), then `terraform apply`, 4 added in about 1 s each |
| 20:11:42 | Resolved: the failed job is rerun (`gh run rerun --failed`), `image` logs in, pushes both images for `4d0f385`, and skips `deploy` because no server runs |
| 20:19 | Guarded: `prevent_destroy` on the provider, the role and the two repositories; `terraform plan -destroy` now ends with `Instance cannot be destroyed` |

Time to detect: about 4 h 50 min from the deletion to the red run, because nothing used the role in between. Time to fix: about 40 minutes from noticing it to a green run, most of it the start of the next session; the plan, the apply and the rerun took about 10.

## Root cause
`terraform destroy` deletes everything in the state of the folder it runs in. `infra/shared` holds the pieces that must outlive every rebuild (the repositories, the role and the OIDC provider), and unlike the state bucket in `infra/bootstrap`, nothing in its code refused a destroy. The plan printed the warning sign, `6 to destroy` where the teardown expects `14`, but a count is only a warning if it's read before `yes`.

1. Why did the run on `main` fail at the login? Because GitHub's OIDC provider was gone, so AWS couldn't validate the job's token, and the role it asked for was gone too.
2. Why were they gone? Because `terraform destroy` ran in `infra/shared` at the teardown and was confirmed.
3. Why did the destroy go through? Because no resource in `infra/shared` had `prevent_destroy`, and the plan's count (`6`, not `14`) wasn't compared with the expected number before `yes`.
4. Why was it not noticed for almost five hours? Because the checks after the teardown looked elsewhere: the cost check covers what costs money, and IAM is free; the look at the recording read only its last lines, which showed the second, correct destroy.
5. Why didn't the pipeline show it sooner? Because the role is only used when a run on `main` reaches `image`, and the next merge came almost five hours later.

## What went well, what went poorly, where we got lucky
- **Went well:**
  - the failed step's message named the OIDC login, which points straight at the provider and the role;
  - the code on `main` made all four pieces again in seconds, with the same names, so the repository variable `AWS_ROLE_ARN` stayed right;
  - `gh run rerun --failed` proved the fix on the same run, without a new commit.
- **Went poorly:**
  - the plan's count wasn't read before `yes`;
  - no check after the teardown looked at `infra/shared`;
  - the long-lived pieces had no guard, while the state bucket did.
- **Got lucky:**
  - the two ECR repositories held images, so ECR refused to delete them (`force_delete` isn't set). Empty, they would have gone, with every `sha-` tag the server can roll back to;
  - no server ran and no deploy was needed while the role was gone.

## Action items
| Action | Type (prevent / detect / mitigate) | Issue |
|---|---|---|
| `lifecycle { prevent_destroy = true }` on the OIDC provider, the CI role and the two ECR repositories: `terraform plan -destroy` in `infra/shared` now stops with `Instance cannot be destroyed` and deletes nothing | prevent | this PR |
| After every teardown, `terraform plan` in `infra/shared`, which must say `No changes`. `4 to add` means the role and the provider are gone. Written into `docs/runbooks/rebuild-environment.md` | detect | this PR |
| Read the plan's count before `yes`: `14 to destroy` in `infra/envs/dev`. Already in the runbook's teardown step | prevent | done |
| A row in the rebuild runbook for `image` red at the OIDC login | mitigate | this PR |
