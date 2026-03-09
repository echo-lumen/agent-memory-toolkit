# Architecture

## Directory Structure
```
src/
  app/                    # Next.js app router
    (auth)/               # Auth-related pages (login, signup)
    (dashboard)/          # Authenticated dashboard pages
    api/                  # API routes
      webhooks/stripe/    # Stripe webhook handler
  components/
    ui/                   # shadcn/ui components (don't modify directly)
    dashboard/            # Dashboard-specific components
    shared/               # Reusable components across pages
  lib/
    services/             # Business logic layer (UserService, BillingService, etc.)
    db.ts                 # Prisma client singleton
    auth.ts               # NextAuth config
    stripe.ts             # Stripe client + helpers
  types/                  # Shared TypeScript types
prisma/
  schema.prisma           # Database schema
  migrations/             # Prisma migrations (auto-generated)
```

## Key Decisions

### Service layer between routes and DB
All database operations go through `src/lib/services/`. Routes call services, services call Prisma. This keeps business logic testable and prevents query duplication. Example: `UserService.getByEmail(email)` not `prisma.user.findUnique({ where: { email } })` in routes.

### App router migration (in progress)
Migrating from pages router. New routes go in `src/app/`. Old routes in `src/pages/` still work but are being moved. The `(dashboard)` route group handles layout + auth check for all dashboard pages.

### Stripe integration
- Checkout: create session via `BillingService.createCheckoutSession()`, redirect to Stripe
- Webhooks: `/api/webhooks/stripe` handles `checkout.session.completed`, `invoice.paid`, `customer.subscription.deleted`
- Webhook secret is in `STRIPE_WEBHOOK_SECRET` env var
- Local testing: `stripe listen --forward-to localhost:3000/api/webhooks/stripe`

## Environment Variables
```
DATABASE_URL          # PostgreSQL connection string (?connection_limit=5 on Vercel)
NEXTAUTH_SECRET       # Random string for session encryption
NEXTAUTH_URL          # http://localhost:3000 locally
GITHUB_ID             # GitHub OAuth app ID
GITHUB_SECRET         # GitHub OAuth app secret
STRIPE_SECRET_KEY     # Stripe secret key (sk_test_... or sk_live_...)
STRIPE_WEBHOOK_SECRET # Stripe webhook signing secret (whsec_...)
```
