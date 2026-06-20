# Hexed

Hexed is a bio-page SaaS platform — users create custom profile pages with badges, music tracks, links, and Discord integration.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/hexed run dev` — run the frontend Vite dev server (port 22821)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- Required env: `DATABASE_URL` — Postgres connection string
- Optional env: `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET`, `DISCORD_BOT_TOKEN`, `DISCORD_GUILD_ID` — for Discord OAuth and bot

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite 7 + Tailwind CSS v3 + Wouter (routing)
- API: Express 5 + Passport (local + Discord OAuth)
- DB: PostgreSQL + Drizzle ORM + drizzle-zod
- Sessions: express-session + connect-pg-simple
- Build: esbuild (CJS bundle for api-server)

## Where things live

- `artifacts/hexed/src/` — React frontend (pages, components, hooks)
- `artifacts/hexed/src/_shared/schema.ts` — Browser-safe type-only version of schema (no drizzle imports)
- `artifacts/api-server/src/` — Express backend
- `artifacts/api-server/src/shared/schema.ts` — Source-of-truth DB schema (drizzle tables + zod schemas)
- `artifacts/api-server/src/routes/hexed-routes.ts` — All API routes
- `artifacts/api-server/src/auth.ts` — Passport session setup (local + Discord)
- `artifacts/api-server/src/storage.ts` — Data access layer (IStorage interface + PostgresStorage)
- `artifacts/api-server/src/db.ts` — Drizzle + pg Pool setup
- `artifacts/api-server/src/initDb.ts` — Seeds default data on startup

## Architecture decisions

- **Two schema files**: The backend uses `src/shared/schema.ts` (drizzle tables), while the frontend uses `src/_shared/schema.ts` (type-only, no drizzle/pg imports). They must be kept in sync manually.
- **Vite proxy**: The Vite dev server proxies `/api` and `/objects` to `localhost:8080` (the API server). In production, the express server serves the built static frontend.
- **Session-based auth**: Uses passport-local + passport-discord with PostgreSQL session store via connect-pg-simple.
- **Discord bot**: Optional — only starts if `DISCORD_BOT_TOKEN` is set.
- **Local file uploads**: `localUploads.ts` handles file storage under `uploads/` directory; falls back gracefully if Supabase isn't configured.

## Product

- Bio-page creator: custom themes, badges, music tracks, social links
- Discord OAuth login and role-sync
- Leaderboard (by views/likes)
- Shop (premium, badges, donator tiers)
- Admin panel for staff (badge management, user roles, tickets, announcements)
- Public profile pages at `/:username`

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- The frontend `_shared/schema.ts` must NOT import `drizzle-orm` or `drizzle-zod` — they can't run in the browser.
- The api-server's `hexed-routes.ts` is in a `routes/` subdirectory — all sibling imports need `../` prefix.
- When adding new DB tables, update BOTH schema files.
- The `pg` npm package must NOT be in esbuild externals — it gets bundled.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
