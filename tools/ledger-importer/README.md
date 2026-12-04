# ledger-importer

A Python CLI that turns Obsidian notes marked `publish: true` into articles. It sends their content, parent, categories and `[[links]]` to `POST /api/admin/article/import`.

## Run

Everything runs in Docker. First create an API token:

```bash
docker exec ml-php php artisan ledger:import-token <user_name>
```

Then run the import:

```bash
make import vault=/path/to/vault dry=1   # preview what would change
make import vault=/path/to/vault         # import
```

| Variable | Meaning |
|---|---|
| `LEDGER_API_TOKEN` | Required. The token from the command above; never printed |
| `LEDGER_API_URL` | API base URL, default `http://ml-nginx:8080` (inside the Compose network) |

If any published note is invalid, nothing is sent.

Exit codes:

- `0`: OK
- `1`: invalid notes, or limits exceeded
- `2`: usage or configuration error
- `3`: API error

## Checks

```bash
make importer-lint   # ruff + mypy --strict
make importer-test   # pytest (API mocked)
```

Dependencies are locked in `uv.lock`.

## More

- Frontmatter fields and behavior: [docs/features/nhap-tu-obsidian.md](../../docs/features/nhap-tu-obsidian.md)
- Step-by-step runbook: [docs/runbooks/ledger-import.md](../../docs/runbooks/ledger-import.md)
