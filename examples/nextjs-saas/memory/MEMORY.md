# Project Memory — Acme Dashboard

## Architecture
- **Stack**: Next.js 14 (app router), TypeScript, Tailwind CSS, shadcn/ui
- **DB**: PostgreSQL via Prisma ORM — schema at `prisma/schema.prisma`
- **Auth**: NextAuth v5 with GitHub + Google OAuth
- **Payments**: Stripe (checkout sessions, webhooks at `/api/webhooks/stripe`)
- **Deploy**: Vercel, auto-deploy from `main`, preview deploys on PRs
- Details: `memory/architecture.md`

## Patterns & Conventions
- API routes: `{ data }` on success, `{ error }` on failure, zod validation
- Components: named exports, props interface above component, colocated styles
- DB queries: always go through service layer (`src/lib/services/`), never call Prisma directly from routes
- Tests: Vitest + Testing Library — `bun test`
- Details: `memory/patterns.md`

## Debugging Notes
- Prisma connection pool exhaustion on Vercel — solved with `connection_limit=5` in DATABASE_URL
- Stripe webhook signature verification fails locally — use `stripe listen --forward-to` not raw curl
- Next.js `revalidatePath` doesn't work inside try/catch — call it outside
- Details: `memory/debugging.md`

## Active Context
- Currently migrating from pages router to app router (70% done)
- `src/pages/api/` routes being moved to `src/app/api/` — don't create new pages-style routes
- Dashboard charts use recharts — considering switching to @tremor/react

## User Preferences
- Uses `bun` not `npm` — all scripts and installs via bun
- Prefers concise code, minimal comments — only comment non-obvious logic
- Wants tests for new features and bug fixes, not for refactors
- Commit style: imperative mood, no period, reference issue number when applicable
