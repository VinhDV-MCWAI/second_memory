# nextjs-fe

The admin app, served under `/admin`. It's built on Next.js 16 (App Router) and React 19, with TanStack Query, react-hook-form + zod, next-intl, shadcn/ui and Tailwind 4.

Every page is a client component. Pages call the Laravel API with the session cookie.

In dev it runs in the `ml-nextjs` container. Open it through nginx at <http://localhost:81/admin> (port 3456 is the container directly, for debugging).

## Screens

Dashboard, categories, articles, files (with trash), search, admins, roles, departments, end users, audit log, and signed-in devices.

Menus and buttons follow the signed-in admin's permissions. The API enforces the same permissions on its side. Without a session, `/admin/*` redirects to `/admin/login`.

## Commands

Run these from the repository root:

```bash
make fe-lint         # ESLint
make fe-typecheck    # tsc (and astro check for the public site)
make fe-test         # Vitest
make fe-format       # Prettier
make openapi         # after an API change: regenerate src/shared/types/openapi.d.ts
```

To run a single script inside the container: `docker exec ml-nextjs pnpm <script>`.

After `pnpm-lock.yaml` changes, rebuild the image with `make up`.

## More

- Layout, API contract, gotchas: [CLAUDE.md](CLAUDE.md)
- Coding rules: [.claude/rules/frontend-nextjs.md](../.claude/rules/frontend-nextjs.md)
- What each screen does: [docs/features/](../docs/features/README.md)
