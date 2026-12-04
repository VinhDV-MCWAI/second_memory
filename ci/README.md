# ci

Shared check, build and deploy scripts. Your machine (`make ci`, `make cd`), GitHub and GitLab all call the same scripts, so they get the same results ([ADR-0016](../docs/adr/0016-ci-shared-folder.md)).

> **Paused:** automatic runs on GitHub and GitLab are off. Pushing or opening a pull request runs nothing. See [Turning it back on](#turning-it-back-on).

| File | Does |
|---|---|
| `check.sh` | Every quality gate, on **committed** code, in fresh containers |
| `compose.yml` | Isolated environment for `check.sh` (project `sm-ci`, no ports, never touches the dev database) |
| `build.sh` | Builds the production images from committed code |
| `deploy.sh` | Local CD: `check.sh` → `build.sh` → Terraform demo → browser tests |

The platform files only call these scripts: [.github/workflows/ci.yml](../.github/workflows/ci.yml), [.gitlab-ci.yml](../.gitlab-ci.yml).

## Run

```bash
scripts/lane.sh run make ci            # check HEAD (about 4–5 minutes)
scripts/lane.sh run make ci ref=abc123 # check another commit
make cd                                # full local CD to the demo at http://localhost:9443 (10–15 minutes)
```

`make verify` checks your working tree (uncommitted changes included) in the dev containers. `make ci` checks only committed code in throwaway containers. Run `make ci` when you need to know what GitHub would say.

`check.sh` runs backend style, static analysis and tests, then the OpenAPI drift check, frontend lint, types and tests, then the importer checks. `composer audit` and `pnpm audit` only report; they never fail the run. Playwright is not part of CI.

## Turning it back on

| Where | Now | To enable |
|---|---|---|
| GitHub | `ci.yml` has only `on: workflow_dispatch` | Add `pull_request: branches: [developer, main]` under `on:` |
| GitLab | Runs only when `$CI_PIPELINE_SOURCE == "web"` | Add the rule `- if: $CI_PIPELINE_SOURCE == "merge_request_event"` |

Run it once by hand first (GitHub → Actions → CI → Run workflow), then make the check required. GitLab needs a shell-executor runner with Docker; `docker:dind` does not work. Neither has been tried on the platform yet.

These run automatically anyway: `cleanup-branch.yml` (deletes merged branches) and Dependabot.

## Known audit findings

| Package | Level | Decision |
|---|---|---|
| `braces` 3.0.3 ([GHSA-vfj7-8cjw-p6xm](https://github.com/advisories/GHSA-vfj7-8cjw-p6xm)) | High | No fix released. It's a lint-only dependency (`eslint-config-next`) and never reaches production. Accepted 2026-10-14 |

## Troubleshooting

| Error | Fix |
|---|---|
| `openapi.json is stale` | `make openapi`, then commit `openapi.json` and both `openapi.d.ts` files |
| Passes `make verify`, fails `make ci` | Something is uncommitted, or a test relies on dev-only data |
| `EACCES ... corepack` on `pnpm install` | `docker rmi sm-ci-node`; the next run rebuilds it |
| `sm-ci-*` containers left after Ctrl+C | `docker compose -p sm-ci down -v` |
