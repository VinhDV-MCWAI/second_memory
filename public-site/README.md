# public-site

The public website at `/`, readable like a documentation site. It's built with Astro 7 (server rendering) and Tailwind 4.

Pages are HTML from the server. A small amount of client script handles end-user accounts and the reader page. Every page still works without JavaScript.

## Pages

| URL                                          | Shows                                                           |
| -------------------------------------------- | --------------------------------------------------------------- |
| `/`                                          | Home: search box, categories by group, article tabs             |
| `/categories/{slug}`                         | A group or category: its articles, sort tabs, filters           |
| `/articles/{slug}`                           | An article: category tree, book menu, contents, previous / next |
| `/search`                                    | Search over categories, articles, sections and content          |
| `/account/login`, `/account/register`, `/me` | End-user sign-in, sign-up, favorites and read later             |
| `/files/{key}`                               | Opens an attached file through a fresh short-lived link         |

Old `/docs`, `/skills` and `/guides` links redirect to the new pages.

## Commands

```bash
make up            # starts ml-public-site with the stack: http://localhost:81/
make fe-typecheck  # includes astro check
make openapi       # after an API change: regenerate src/types/openapi.d.ts
make e2e           # browser journeys cover these pages
```

## More

- Behavior and rules: [docs/features/trang-public.md](../docs/features/trang-public.md)
- Code layout and gotchas: [CLAUDE.md](CLAUDE.md)
