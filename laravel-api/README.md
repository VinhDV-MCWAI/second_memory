# laravel-api

The REST API that the admin app, the public site and the Obsidian importer all use. It's built on Laravel 13 and PHP 8.5, with PostgreSQL 16, Redis 7, Sanctum (cookie sessions), spatie/laravel-permission and Reverb (WebSocket).

It runs only in Docker: container `ml-php`, reached through nginx at `http://localhost:81/api`. The background workers `ml-queue`, `ml-scheduler` and `ml-reverb` use the same image.

## API

| Prefix | For | Auth |
|---|---|---|
| `/api/admin/*` | Admin app: content, files, admins, roles, departments, end users, search, audit log | Session cookie; every route is a permission ([ADR-0013](../docs/adr/0013-dynamic-permissions.md)) |
| `/api/admin/article/import` | Obsidian importer | API token with ability `article:import` |
| `/api/user/*` | End users of the public site: sign-up, sign-in, saved items | End-user session cookie |
| `/api/public/*` | Public site: home, categories, articles, search, file links | None, rate-limited per IP |

Every response has the same shape: `{ "data": …, "error": { "status", "code", "messages" } }`.

The full contract is [openapi.json](openapi.json), generated from the code ([ADR-0008](../docs/adr/0008-code-first-openapi-contract.md)). Tests check every response against it.

## Commands

Run these from the repository root:

```bash
make test f=ArticleApi     # PHPUnit on the separate `testing` database
make lint && make analyse  # Pint + Larastan
make openapi               # after changing a route or response: regenerate the spec and both apps' types
make migrate               # apply new migrations to the dev database
make permissions           # register new admin routes as permissions
make workers-restart       # reload code in the queue, scheduler and Reverb containers
docker exec ml-php php artisan ledger:import-token <user_name>   # create the importer token (printed once)
```

## Code

The request path is `Route → Middleware → Controller → FormRequest → Service → Repository → Model`. Code is grouped by module: `Master`, `Content`, `Media`, `User`, `Public`, `Audit`, `System`.

- Architecture, HTTP contract, gotchas: [CLAUDE.md](CLAUDE.md)
- Coding rules: [.claude/rules/backend-laravel.md](../.claude/rules/backend-laravel.md)
- What each feature does: [docs/features/](../docs/features/README.md)
