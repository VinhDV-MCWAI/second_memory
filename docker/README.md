# docker

The dev environment: one Docker Compose project ([docker-compose.yml](docker-compose.yml)). The host needs only Docker and `make`. Run every command from the repository root.

## Services

| Container | Role | Host port |
|---|---|---|
| `ml-nginx` | Entry point. `/api` → PHP, `/admin` → admin app, `/app` → Reverb, `/media-official` → MinIO, everything else → public site | **81** |
| `ml-php` | Laravel API; migrates and seeds an empty database on start | – |
| `ml-queue`, `ml-scheduler`, `ml-reverb` | Background jobs, scheduled tasks, WebSocket (same image as `ml-php`) | – |
| `ml-nextjs` | Admin app (Next.js dev server) | 3456 |
| `ml-public-site` | Public site (Astro dev server) | 3002 |
| `ml-postgres` | PostgreSQL 16: dev database and `testing` database | 5502 |
| `ml-redis` | Redis 7.4: sessions, cache, queue | 6601 |
| `ml-minio` (+ `ml-minio-init`) | MinIO object storage; `init` creates buckets once | 9100, console 9102 |

Images are pinned to exact versions and nothing runs as root. You can change the ports in `docker/.env`.

## Files

| Path | Content |
|---|---|
| `docker-compose.yml` | Services, health checks, volumes, network |
| `.env.example` | Template for `docker/.env`, which `make setup` generates with fresh secrets. Never commit `.env` |
| `laravel/`, `nextjs/`, `public-site/` | App images (dev and production targets) |
| `nginx/` | Routing config; the Terraform demo reuses it |
| `postgres/`, `redis/`, `minio/` | Service images and config |

## Commands

```bash
make up              # first run or after a Dockerfile / lockfile change: build and start
make start / stop    # daily start / stop without rebuilding
make ps              # status and health
make logs s=ml-php   # follow one container's logs
make sh s=ml-php     # shell into a container
make restart         # recreate containers and rebuild (after env changes)
make down            # remove containers, keep data volumes
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| Containers exit with code 127 after a Docker / WSL restart | `make up` |
| nginx ignores a config edit | Recreate it: `(cd docker && docker compose up -d --no-deps --force-recreate ml-nginx)` |
| nginx answers 502 | The upstream is down: `make ps`, then `make logs s=<container>` |
| A host port is in use | Change the `*_PORT_OUTSIDE_ENV` value in `docker/.env`, then `make restart` |
| Hot reload misses edits | Keep the checkout on the WSL filesystem (`~/…`), not under `/mnt/c/…` |

More fixes: [docs/dev-guide.md](../docs/dev-guide.md) section 6. Image and permission details: [CLAUDE.md](CLAUDE.md).
