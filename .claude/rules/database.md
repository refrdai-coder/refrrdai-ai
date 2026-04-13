---
paths:
  - "utils/db/**"
  - "drizzle.config.ts"
---

# Database & Drizzle ORM Rules

- Schema defined in `utils/db/schema.ts` using Drizzle's pgTable
- All queries must use Drizzle ORM - no raw SQL unless absolutely necessary
- Migrations managed by drizzle-kit: `npm run db:migrate`
- User ID is Supabase auth user ID (text, not UUID type in Drizzle)
- email field has unique constraint - handle conflicts in signup
- plan field: "none" for unsubscribed, Stripe subscription ID for active
- stripe_id field: Stripe customer ID, created at signup
- Database connection via `utils/db/db.ts` - use this singleton, don't create new connections
- Test migrations locally before deploying: `npx drizzle-kit push`
