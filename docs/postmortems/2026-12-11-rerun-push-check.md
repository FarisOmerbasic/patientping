# Postmortem: a pipeline rerun couldn't push, because its check couldn't read the image (2026-12-11)

- **Status:** final
- **Severity:** SEV-3 (the dev environment during a rebuild, no users)
- **Duration:** 00:22, from the refused push to the deploy's smoke test
- **Author:** Faris

Blameless: focus on systems and process, not people.

## Summary
During a timed rebuild of the dev environment, the pipeline's run on `main` was rerun so that it would deploy to the new server. Its `image` job failed: the check before each push couldn't read the image that was already in ECR, so the step pushed the `sha-` tag again, and ECR refused it, because the tag is immutable. Adding `ecr:GetDownloadUrlForLayer` to the CI role's push policy fixed the check, and the next attempt of the same run skipped both pushes and deployed.

## Impact
- The deploy through the pipeline was blocked for about 22 minutes. No users were affected: the server was new and had nothing on it yet.
- Before the `sha-` tag was refused, the failed attempt pushed `latest`. So `latest` in `patientping-api` now points to a rebuild of the same commit, with a different digest from `sha-7b5531a...`. Nothing deploys `latest`, so nothing changed for the server.
- The fault had been there since the images moved to ECR on 2026-11-08 (PR #32). It only shows on a rerun of `image`, and this was the first one on `main`.

## Timeline (UTC)
| Time | Event |
|---|---|
| 2026-11-08 | The pushes move from GitHub's registry to ECR. The CI role can push and read manifests, but not download an image's config, so the check before each push starts failing without a sign |
| 13:18 | The rebuild starts |
| 13:57 | `terraform apply` in `infra/envs/dev`: 14 resources added, the server is up |
| 14:14:41 | The latest run on `main` is rerun, so that `image` looks for the server again |
| 14:16:42 | Fault: `Push api` is refused, `tag ... already exists ... cannot be overwritten because the tag is immutable`. The run goes red, and `deploy` is skipped |
| 14:17:26 | Noticed: the red run |
| 14:20:52 | Investigation: the failed step's log (`gh run view --log-failed`) shows the refusal |
| 14:23 | The step's own check is found to have missed a tag that was already published |
| 14:28 | Root cause confirmed: IAM's policy simulator shows the CI role `implicitDeny` for `ecr:GetDownloadUrlForLayer` and `allowed` for `ecr:BatchGetImage` |
| 14:30 | Mitigated: `ecr:GetDownloadUrlForLayer` added to the push policy, `terraform apply` in `infra/shared` (1 changed) |
| 14:33:53 | Verified: the third attempt prints `... is already published, so nothing is pushed` for both images, and finds the server |
| 14:37:24 | The deploy is approved |
| 14:38:18 | Resolved: the deploy and its smoke test from GitHub's runner pass |

Time to detect: 44 s from the refused push to the red run being seen. Time to fix: about 16½ minutes from then to the verified fix, and about 21½ minutes from the refused push to the deployed site.

## Root cause
The push steps in `.github/workflows/ci.yml` first run `docker manifest inspect` on the image's `sha-` tag, with its output and errors sent to `/dev/null`. If the command succeeds, the tag is already published and nothing is pushed. If it fails, the step pushes. `docker manifest inspect` reads the tag's manifest (`ecr:BatchGetImage`), and then downloads each image's config, which ECR only allows with `ecr:GetDownloadUrlForLayer`. The CI role's push policy didn't have that action, so the check always failed, and every attempt pushed.

1. Why was `deploy` skipped? Because `image` failed at `Push api`: ECR refused to overwrite the immutable tag `sha-7b5531a...`.
2. Why did the step push a tag that was already published? Because its check returned an error, and the step reads any error as "not published yet".
3. Why did the check return an error? Because `docker manifest inspect` also downloads the image's config, and the CI role wasn't allowed `ecr:GetDownloadUrlForLayer`.
4. Why wasn't that noticed when the images moved to ECR? Because the check hides its error with `> /dev/null 2>&1`, and on a first run a failing check looks the same as "not published": the push happens either way. With GitHub's registry the token could read everything, so the check had worked there.
5. Why did it only show now? Because nobody had rerun `image` on `main` since the move. The rebuild was the first rerun.

## What went well, what went poorly, where we got lucky
- **Went well:**
  - the apply itself: 14 resources in under 2 minutes;
  - the run turned red at once, and the failed step's log named the refusal;
  - the simulator confirmed the cause before anything was changed;
  - the fix was proved on the same run.
- **Went poorly:**
  - The rebuild took 1 h 20 min against a 60-minute target.
  - About 29 minutes went to Terraform acting as the user `faris`. A plain `aws login` updates the profile `default`, and Terraform has no `--profile` option: it takes the keys from the terminal's environment.
  - About 17 minutes went to steps meant for the server. They ran on the laptop after the SSM session ended (two `exit`s: the first leaves `root`, the second the session).
  - The deploy runbook had no row for a red `image` job.
- **Got lucky:**
  - The fault showed during a rebuild with no users.
  - The steps on the laptop did no harm: `/opt` wasn't writable, and the lines that write `.env` failed before they printed a password.

## Action items
| Action | Type (prevent / detect / mitigate) | Issue |
|---|---|---|
| Commit the policy change, so that `infra/shared` in Git matches the role in AWS. An apply from the old code would take the permission away again | prevent | this PR |
| Show the check's error in the log: keep `> /dev/null`, drop `2>&1` | detect | this PR |
| Test the rerun path: after any change to the push steps or the CI role, rerun `image` once and look for `already published` | detect | open |
| A row for a red `image` job in `docs/runbooks/deploy-and-rollback.md` | mitigate | this PR |
| `docs/runbooks/rebuild-environment.md`, with two checks before typing: the `pp-admin` keys in the terminal, and the prompt showing the right machine | prevent | this PR |
