# infra

Terraform (Docker provider) for production-like environments ([ADR-0011](../docs/adr/0011-infrastructure-as-code.md)). Dev still uses Compose.

Today there is one environment, `prod-like`: a local demo that runs the **production images** on this machine's Docker. Its containers are named `sm-prod-like-*`. It is **paused** along with the rest of CI/CD ([ADR-0012](../docs/adr/0012-restore-features-dev-first.md)).

Terraform runs inside a tools image (`infra/Dockerfile`), so you don't need to install it.

## Run

```bash
make cd                   # check → build images → deploy → browser tests
make cd SKIP_CHECK=1      # skip the check when `make ci` already passed
make tf-plan              # what Terraform would change (tag=<image tag> for another build)
make tf-apply             # deploy; asks first
make tf-destroy           # remove containers, network and volumes (demo data is lost)
make e2e env=prod-like    # rerun browser tests on the demo
```

Open <http://localhost:9443> and sign in as `root` / `12345678`.

## Layout

| Path | Content |
|---|---|
| `tf.sh` | Runs Terraform for one environment in the tools image |
| `modules/stack/` | Everything in one environment: network, volumes, containers |
| `live/prod-like/stack/` | The environment's root: `terraform.tfvars` (no secrets), lock file |

The demo reuses the dev config in `docker/nginx`, `docker/postgres`, `docker/redis` and `docker/minio`. The `random` provider generates the secrets, and they live in the Terraform state. **The state is a secret:** never commit it or copy it anywhere.

## Production images

`ci/build.sh` builds them from committed code, tagged with the short commit hash. The API image runs `php artisan optimize` when the container starts, so its caches always match that container's environment. Both frontends bake in `NEXT_PUBLIC_API_URL=/api`, so one tag works in every environment.

| Image | Size (2026-10-14) |
|---|---|
| `sm-api` | 332 MB |
| `sm-nextjs-fe` | 307 MB |
| `sm-public-site` | 248 MB |

## Limits

- HTTP on `localhost:9443` only. No HTTPS, no domain.
- Uses the dev `root` password. A real deployment must turn off `seed_root`.
- Starts empty (no sample data) and has no backups.
- Needs about 2 GB of RAM. Stop the dev stack (`make down`) if the machine is slow.
