# Results

Measured numbers for PatientPing. Targets are set before measuring, and a result that misses its target stays in the table with the reason. Earlier measurements are in this file's Git history.

## Build and CI

| Metric | Target | Result | Measured on | How it's measured |
|---|---|---|---|---|
| API image size | under 25 MB | 10.2 MB packed, 38.8 MB on disk: met. A static Go binary on `distroless/static-debian13`, running as a non-root user, with no shell. The first single-stage build was 346 MB | 2026-11-12 | `docker images` |
| Web image size and scan | no CRITICAL finding | 8.24 MB packed, no CRITICAL: met (7 HIGH, all in Alpine packages). `nginx-unprivileged:1.30.8-alpine-slim`, running as a non-root user. The first choice, `nginx:1.30.6-alpine`, failed the gate with a CRITICAL in a library nginx didn't need | 2026-12-03 | `docker images`, `trivy image` |
| Go test coverage | over 50% | handlers 100%, all packages 50.0%: on the line. `main.go` has no unit tests and is checked by running it | 2026-10-21 | `go test ./... -cover` |
| CI run time per pull request | under 5 min | 1 min 8 s: met. `lint` 22 s and `test` 13 s in parallel, then `build` 39 s for two images and the scan. On `main`, with the push to ECR through OIDC: 2 min 21 s | 2026-11-01, 2026-11-08 | `ELAPSED` in `gh run list` |
| Fresh clone to a running stack | | `/api/patients` answered about 25 s after `make up`, and all four services were healthy within a minute (images already pulled) | 2026-10-27 | a new `git clone`, using only the README's commands |

## Infrastructure and deploys

| Metric | Target | Result | Measured on | How it's measured |
|---|---|---|---|---|
| Dev environment with Terraform | | 12 resources (the network, the role and the server): `apply` 32 s, `destroy` 32 s, the page answering 67 s after `apply` | 2026-11-06 | `time terraform apply` with a saved plan, then `curl` until it answers |
| The stack on the dev server | | on a `c7i-flex.large` (4 GiB): the six services up in about a minute, 1.1 of 3.7 GiB used, 752 MiB of it SQL Server | 2026-11-08 | `docker compose up -d`, `free -m`, `docker stats` |
| One deploy through SSM Run Command | | 40 s on a new server, including the pull of four images and SQL Server's start. The same release again: 4.2 s, with the data kept | 2026-11-09 | `ExecutionElapsedTime` from `aws ssm get-command-invocation` |
| Deploy time, approval to healthy | under 10 min | 53 s: met. The Run Command took 44 s and the smoke test under a second. From the merge to the approval prompt: 2 min 7 s | 2026-11-09 | the deploy job's step times and the deployment statuses from `gh` |
| Automatic rollback time | under 5 min | 30 s from the failed health check to the previous release answering: met. Tested with a release that had a wrong port. Seen from outside, requests failed for about 89 s, including the health checks before the rollback | 2026-11-10 | `deploy.sh`'s `Rolled back ... in N s`, and a `curl` every 2 s from outside |
| Rebuild from zero | under 60 min | 20 min: met. The steps take about 15 min: `apply` under 2 min, the pipeline about 2 min, the deploy 54 s after the approval. The rest went to credentials for Terraform, commands run on the wrong machine, and a real fault in the pipeline (below). The [runbook](runbooks/rebuild-environment.md) now covers all three. `destroy` takes about 1 min | 2026-12-11 | a stopwatch from the first command, and the run's times from `gh` |
| AWS cost per month | under $15 | $0.00 in every month from September to December 2026: met. The server runs only while it's being worked on and is destroyed after, and the usage stayed within AWS's free tier | 2026-12-11 | Cost Explorer, by month |

## Alerts and incidents

| Metric | Target | Result | Measured on | How it's measured |
|---|---|---|---|---|
| Time from a failure to the alert in Discord | | `APIDown`: firing 1 min 32 s after the API stopped, in Discord at 2 min 2 s, and resolved 38 s after it was back. `HighErrorRate` (SQL Server stopped): in Discord about 6.5 min later, because of its 5-minute window and `for: 5m` | 2026-11-13, 2026-12-10 | the rules' states from Prometheus's API, Alertmanager's notification counter, and the messages' times in Discord |
| Drill: the disk behind `/tmp` full | | detected in about 8 min, fixed in about 2 | 2026-10-16 | break-fix drill |
| Drill: the API taken off its network (nginx 502, every service healthy) | | cause found in about 9 min (empty `PORTS`, `Networks: {}`), fixed in about 2 | 2026-10-26 | break-fix drill |
| Drill: a second container answering to the name `api` (about half the requests 404, every service healthy) | | cause found in about 8 min (two addresses for `api` in Docker's DNS), fixed in about 1.5 | 2026-11-24 | break-fix drill |
| Real fault: a rerun's image push refused by ECR (`tag is immutable`) | | detected in 44 s by the red run, cause confirmed in about 11 min with IAM's policy simulator, fixed in about 16½ min by one missing action in the CI role. [Postmortem](postmortems/2026-12-11-rerun-push-check.md) | 2026-12-11 | the run's times from `gh` |
