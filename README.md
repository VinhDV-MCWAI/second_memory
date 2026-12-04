# Second Memory

A self-hosted personal knowledge base. You write what you learn as Markdown articles, sort them into categories and books, keep your files in your own object storage, and publish the public part as a documentation-style website.

It is also a practice project for professional software work. Every change goes request → proposal → approval → code → tests → docs, and the decisions are recorded in [docs/adr/](docs/adr/).

## What it does

- **Public site** at `/`: home page, category pages, article reader, search. Visitors can sign up to save favorites and a read-later list.
- **Admin app** at `/admin`: categories and articles (Markdown, books, `[[links]]`), files (uploads up to 10 GB, previews, trash), search, admins, roles and permissions, departments, end users, audit log.
- **Obsidian import**: notes marked `publish: true` become articles.

Each feature has a page in [docs/features/](docs/features/README.md).

## Quick start

You need Docker (Docker Desktop on WSL2 works) and `make`. Everything else runs in containers.

```bash
make up      # first run: create env files, build, start; an empty database is migrated and seeded
make ps      # wait until every container is healthy
make seed    # optional sample data
```

- Public site: <http://localhost:81/>
- Admin app: <http://localhost:81/admin>. Sign in as `root` / `12345678` (local dev only).

Daily use: `make start` / `make stop`. `make help` lists every command.

## Common commands

| Command | Does |
|---|---|
| `make test` (`f=Name` to filter) | Backend tests (PHPUnit, separate `testing` database) |
| `make fe-test` | Admin app tests (Vitest) |
| `make lint` / `make format` | Check / fix code style |
| `make verify` | All quality gates in the dev containers |
| `make openapi` | Regenerate the API contract and frontend types after an API change |
| `make e2e` | Browser journeys (Playwright) |
| `make clean` | Remove Docker garbage and test output; keeps dev data |

## Repository

| Folder | What |
|---|---|
| [laravel-api/](laravel-api/) | REST API (Laravel) |
| [nextjs-fe/](nextjs-fe/) | Admin app (Next.js) |
| [public-site/](public-site/) | Public site (Astro) |
| [tools/ledger-importer/](tools/ledger-importer/) | Obsidian importer (Python) |
| [docker/](docker/) | Dev stack (Docker Compose) |
| [e2e/](e2e/) | End-to-end tests |
| [backup/](backup/) | Backup and restore scripts |
| [ci/](ci/), [infra/](infra/), [perf/](perf/) | CI scripts, Terraform demo environment, load tests (paused) |
| [scripts/](scripts/) | Env setup, cleanup, task board (`lane.sh`) |
| [docs/](docs/README.md) | All documentation |

How the pieces fit together: [docs/architecture/current.md](docs/architecture/current.md).

## Status

Work happens on the dev environment only. Staging, production, automatic CI/CD and load tests are paused ([ADR-0012](docs/adr/0012-restore-features-dev-first.md)). Plan and progress: [docs/plan/](docs/plan/).

## License

Personal project, all rights reserved. Not open to outside contributions.
