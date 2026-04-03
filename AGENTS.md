<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

---

# Agent Instructions — Link Shortener Project

This is a **link shortener** web application. Users can create short URLs mapped to long destination URLs, and visiting a short URL redirects the browser to the destination.

> [!IMPORTANT]
> **You MUST read the relevant `/docs` guide(s) before writing a single line of code.** Skipping this step will result in incorrect, non-compliant code. There are no exceptions.

Every guide is mandatory reading for its domain. Each doc covers concrete conventions, patterns, and gotchas that differ from standard assumptions. **Do not rely on prior knowledge or training data — always read the file first.**


## Documentation Index

| Guide | What it covers |
|---|---|
| [docs/tech-stack.md](docs/tech-stack.md) | Package versions, critical breaking changes, path aliases, scripts |
| [docs/project-structure.md](docs/project-structure.md) | Folder layout, file naming, Server vs. Client Components, import conventions |
| [docs/database.md](docs/database.md) | Drizzle ORM, schema conventions, query patterns, migrations, security |
| [docs/auth.md](docs/auth.md) | Clerk v7 API, middleware setup, protecting routes and API handlers |
| [docs/components.md](docs/components.md) | shadcn `base-nova` / `@base-ui/react`, Button variants, icons, patterns |
| [docs/ui-components.md](docs/ui-components.md) | shadcn-only UI rule, adding components, Button variants, icons |
| [docs/styling.md](docs/styling.md) | Tailwind v4 (CSS-only config), design tokens, dark mode, typography |
| [docs/api-conventions.md](docs/api-conventions.md) | Server Actions vs. API Routes, route handlers, validation, error responses |

## Non-Negotiable Rules

These apply everywhere, with no exceptions:

1. **Read the relevant `/docs` guide(s) BEFORE generating any code.** Use `read_file` on the applicable doc(s) from the table above. This is mandatory — not optional, not skippable.
2. **Authenticate before every database operation.** Get `userId` from `auth()` and reject if absent.
3. **Scope all DB queries to the authenticated user.** Never return or mutate another user's rows.
4. **Validate all external input.** Reject invalid URLs, disallow non-HTTP(S) schemes, sanitize slugs.
5. **Never expose internal errors to clients.** Log internally; return generic messages in responses.
6. **Use `@/` imports everywhere.** No relative `../../` imports.
7. **Default to Server Components.** Add `"use client"` only when strictly required.
8. **Never edit files in `drizzle/`.** That directory is managed exclusively by `drizzle-kit`.
9. **Never edit files in `components/ui/`.** That directory is managed exclusively by the shadcn CLI.
10. **Proxy must be in `proxy.ts` at the project root.** In Next.js 16, Middleware was renamed to Proxy — use `proxy.ts`, not `middleware.ts`.
11. **No `@radix-ui` packages.** This project uses `@base-ui/react` via the `base-nova` shadcn style.
12. **Never create custom UI components.** All UI elements must use shadcn/ui. Add missing components via `npx shadcn@latest add <component>` — never hand-roll them.

## Environment Variables Required

```
DATABASE_URL                        # Neon Postgres connection string
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY   # Clerk publishable key
CLERK_SECRET_KEY                    # Clerk secret key (server only)
```

Set these in `.env.local` for development. Never commit `.env.local` to version control.
