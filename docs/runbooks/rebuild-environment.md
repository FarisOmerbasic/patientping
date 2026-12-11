# Runbook: rebuild the dev environment from zero

- **Alert / trigger:** the dev environment is gone: destroyed at the end of a session (the usual case), or lost
- **Severity:** warning (dev only, no users)
- **Owner:** Faris
- **Last tested:** 2026-12-11 (1 h 20 min with the detours below, about 15 minutes of steps)

## Symptom
No server named `patientping-dev` runs, and a run on `main` ends with `no dev server runs, so deploy is skipped` in the `image` job.

## What stays between rebuilds
| Piece | Where | Made by |
|---|---|---|
| The Terraform state | the bucket `pp-tfstate-<account>`, `dev/terraform.tfstate` | `infra/bootstrap` |
| The images, as `sha-<commit>` | ECR, `patientping-api` and `patientping-web` | the pipeline's `image` job |
| The pipeline's role and GitHub's OIDC provider | IAM, `gha-patientping-ci` | `infra/shared` |
| The two database passwords | Parameter Store, `/patientping/dev/` | made once by hand |

Only `infra/envs/dev` is rebuilt: the network, the server and its role, 14 resources.

## Before typing: two checks
1. **The `pp-admin` keys are in the terminal that runs Terraform.** A plain `aws login` only updates the profile `default`, which is the user `faris`, and that user has no rights except assuming the roles. Terraform has no `--profile` option: it takes the keys from the terminal's environment. Without them, the first `apply` ends in `Error acquiring the state lock` with `User: ...:user/faris is not authorized`.
2. **The prompt shows the right machine.** A line meant for the server never runs where the prompt says `DESKTOP`. Every `exit` in an SSM session leaves one level: the first leaves `root`, the second ends the session. The steps below don't need a session on the server at all: the pipeline's deploy does everything there.

## Steps (in order, with the times from 2026-12-11)
1. `aws login --profile pp-login`, in a private browser window, as the IAM user. In WSL no browser opens: use the first link, not the `gio:` line. *About 10 min.*
2. In the terminal that will run Terraform: `eval "$(aws configure export-credentials --profile pp-admin --format env)"`. It prints nothing, and the keys last one hour. Never run the inner command on its own: it prints the keys into the terminal. Check with `aws sts get-caller-identity --query Arn --output text`, which should end in `assumed-role/pp-admin/...`.
3. `cd infra/envs/dev`, then `terraform apply`. Answer `yes` only when the plan says `14 to add`. *Under 2 min, of which the server takes about 20 s.*
4. The deploy, through the pipeline:
   - `gh run list --branch main --limit 1` gives the latest run's ID.
   - `gh run rerun <run-id>` runs **the whole run** again. Rerunning only `deploy` would reuse `image`'s old answer ("no server") and skip again.
   - `image` should print `... is already published, so nothing is pushed` for both images, then `dev server i-... runs, so deploy waits for an approval`. *About 2 min 15 s.*
5. Approve: on the run's page, *Review deployments*, tick `production`, *Approve and deploy*. The deploy and its smoke test from GitHub's runner should end green. *54 s from the approval to the smoke test.*

## Teardown
1. In the same terminal, **in `infra/envs/dev` only**: `terraform destroy`, and `yes` only when the plan says `14 to destroy`. In `infra/shared` the same command stops with `Instance cannot be destroyed`, because its repositories, role and OIDC provider have `prevent_destroy`. *About 1 min.*
2. `cd ../../shared`, then `terraform plan`: it must say `No changes`. `4 to add` means the CI role and the OIDC provider are gone, and the next run on `main` will fail at its AWS login: `terraform apply` there makes them again from the code. *About 20 s.*
3. `/aws-cost-check`, or its read-only commands: no server, no unattached volume, no Elastic IP, no NAT gateway. It doesn't look at IAM, which is free: step 2 covers that.

## Likely causes and fixes
| Cause | How to confirm | Fix |
|---|---|---|
| Terraform runs as the user `faris` | `apply` ends in `Error acquiring the state lock`, with `User: ...:user/faris` and `AccessDenied` | step 2, then `apply` again |
| `--profile` passed to Terraform | `flag provided but not defined: -profile` | step 2: Terraform takes the keys from the environment |
| `terraform plan` in the repo's top folder | `Error: No configuration files` | `cd infra/envs/dev` |
| `deploy` skipped again after a rerun of only that job | `deploy` is `skipped`, `image` wasn't rerun | rerun the whole run (step 4) |
| `image` red at `Push api` with `tag is immutable` | the failed step's log (`gh run view <run-id> --log-failed`) | the check didn't see the published tag: see `docs/postmortems/2026-12-11-rerun-push-check.md` |
| The `pp-admin` keys expired | `ExpiredToken` an hour after step 2 | step 2 again |
| `image` red at the AWS login, with `The web identity token provided could not be validated` | `terraform plan` in `infra/shared` shows `4 to add`: GitHub's OIDC provider and the CI role are gone | `terraform apply` in `infra/shared`, then `gh run rerun <run-id> --failed`. See `docs/postmortems/2026-12-11-destroy-in-shared.md` |

## Escalation / rollback
To start again, run `terraform destroy` in `infra/envs/dev`, then follow the steps from step 3. Everything in *What stays between rebuilds* survives that. What doesn't survive is the database: SQL Server keeps its data on the server's own disk, with no backup, so a destroy or a dead server loses every patient and appointment. In dev that's test data only. The images, the code and the passwords are all kept elsewhere.

## Prevention
The two checks above, the plan in `infra/shared` after each teardown, `prevent_destroy` on the shared resources, and this runbook timed on each rebuild.
