# Features

One file per feature: what it does, its screens, API, tables and who may use it. Update the file in the same commit as the code that changes the feature.

| Feature | File | In short |
|---|---|---|
| Sign-in | [dang-nhap.md](dang-nhap.md) | User name + password, cookie session, signed-in devices, "remember me" |
| Admins | [quan-tri-vien.md](quan-tri-vien.md) | Create, edit and delete admin accounts; assign roles |
| Dynamic permissions | [phan-quyen-dong.md](phan-quyen-dong.md) | Every admin API is a permission; permissions form roles; roles go to admins |
| Departments | [phong-ban.md](phong-ban.md) | Group admins by department; lock Files folders to departments |
| End users | [nguoi-dung-cuoi.md](nguoi-dung-cuoi.md) | Public visitors sign up to keep favorites and a read-later list |
| Categories and articles | [bai-viet.md](bai-viet.md) | Groups, categories and Markdown articles edited in the admin app |
| Public site | [trang-public.md](trang-public.md) | The site at `/`: home, category pages, article reader, search |
| Search | [tim-kiem.md](tim-kiem.md) | Admin and public search; works without Vietnamese accents and tolerates typos |
| Files | [quan-ly-file.md](quan-ly-file.md) | Folders, uploads up to 10 GB, previews, trash; stored in MinIO |
| Obsidian import | [nhap-tu-obsidian.md](nhap-tu-obsidian.md) | Notes with `publish: true` become articles |
| Background jobs and live notifications | [viec-nen-va-thong-bao.md](viec-nen-va-thong-bao.md) | Long tasks run in a worker and notify the screen when done |
| Audit log | [nhat-ky-thay-doi.md](nhat-ky-thay-doi.md) | Who changed what and when, plus every sign-in attempt |
| Skill Ledger (removed 2026-10-20) | [skill-ledger.md](skill-ledger.md) | History only; replaced by categories and articles ([ADR-0022](../adr/0022-trang-tai-lieu-kinh-nghiem.md)) |

## Rules every admin feature shares

**Permissions.** Each admin API is a permission granted through roles. Two roles come built in:

- `owner`: can do everything.
- `viewer`: can read everything, but write calls get 403 and the admin app hides the add / edit / delete buttons.

Custom roles see only the menus and buttons for the permissions they hold.

**Errors.**

- `401`: not signed in, or the session expired.
- `403`: signed in but not allowed.
- `422`: invalid input, with errors per field in `error.messages`.

**Forms** (admin app and public site) use the same rules as the server. A field is checked when you leave it, then on every keystroke. Save stays disabled until every field is valid. Errors only the server can detect (name taken, wrong password) appear under their field after submit.

Every API response has the same shape: `{ "data": …, "error": { "status", "code", "messages" } }`. The full list of endpoints is in `laravel-api/openapi.json`.
