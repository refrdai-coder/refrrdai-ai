# REFRDai - Claude Code Project Context

## Project Overview
AI-powered referral analysis SaaS platform. Next.js 14 frontend with Supabase auth/database, Stripe billing (subscriptions + webhooks), and a multi-stage LLM pipeline for processing referral data at scale (1,000+ items per batch).

## Architecture
- **Frontend**: Next.js 14 App Router, React 18, TypeScript, Tailwind CSS, shadcn/ui
- **Auth**: Supabase Auth (email/password + Google/GitHub OAuth) with SSR middleware
- **Database**: PostgreSQL via Supabase + Drizzle ORM for type-safe queries
- **Billing**: Stripe (embedded pricing table, checkout sessions, billing portal, webhooks)
- **AI Pipeline**: Anthropic API for multi-stage referral analysis (separate backend service)
- **Deployment**: Vercel (frontend) with Supabase hosted PostgreSQL

## Project Structure
```
app/
  page.tsx               - Landing page with pricing plans
  layout.tsx             - Root layout with global styles
  globals.css            - Tailwind CSS globals
  login/page.tsx         - Login form (email + OAuth)
  signup/page.tsx        - Signup form (creates Stripe customer)
  dashboard/
    page.tsx             - User dashboard (subscription status, referral analytics)
    actions.ts           - Server actions (logout, billing portal)
    layout.tsx           - Dashboard layout with header
  subscribe/
    page.tsx             - Stripe pricing table for plan selection
    success/             - Post-checkout success page
  forgot-password/
    page.tsx             - Password reset request
    reset/               - Reset with code
    success/             - Reset confirmation
  auth/
    actions.ts           - Server actions (signup, login, OAuth)
    callback/            - OAuth callback handler
  webhook/
    stripe/route.ts      - Stripe webhook handler (subscription events)
components/
  LoginForm.tsx          - Login form with validation
  SignupForm.tsx         - Signup form with Stripe customer creation
  ForgotPasswordForm.tsx - Password reset form
  ResetPasswordForm.tsx  - New password form
  DashboardHeader.tsx    - Dashboard navigation header
  DashboardHeaderProfileDropdown.tsx - User profile dropdown
  StripePricingTable.tsx - Stripe embedded pricing table
  ProviderSigninBlock.tsx - OAuth provider buttons
  ui/                    - shadcn/ui components (button, card, input, badge, etc.)
utils/
  supabase/
    client.ts            - Browser Supabase client
    server.ts            - Server-side Supabase client
    middleware.ts         - Auth session management middleware
  stripe/
    api.ts               - Stripe helpers (customer, checkout, billing portal)
  db/
    schema.ts            - Drizzle ORM schema (users_table)
    db.ts                - Database connection
    migrations/          - Drizzle migration files
lib/
  utils.ts               - Utility functions (cn class merger)
middleware.ts            - Next.js middleware (auth guards)
stripeSetup.ts           - Stripe product/price initialization script
drizzle.config.ts        - Drizzle ORM configuration
```

## Auth Flow
1. User signs up → Supabase creates auth user → Stripe customer created → user record in DB
2. OAuth (Google/GitHub) → callback handler → create Stripe customer if new → DB record
3. Middleware enforces auth on protected routes (`/dashboard`, `/subscribe`)
4. Authenticated users redirected from `/` to `/dashboard`

## Billing Flow
1. After signup → redirect to `/subscribe` (Stripe pricing table)
2. User selects plan → Stripe embedded checkout
3. Webhook receives `customer.subscription.created` → updates user plan in DB
4. Dashboard shows current plan via `getStripePlan()`
5. Users manage billing via Stripe billing portal

## Database Schema (Drizzle ORM)
```sql
users_table:
  id       TEXT PRIMARY KEY  -- Supabase user ID
  name     TEXT NOT NULL
  email    TEXT UNIQUE NOT NULL
  plan     TEXT NOT NULL     -- Stripe subscription ID or "none"
  stripe_id TEXT NOT NULL    -- Stripe customer ID
```

## Key Conventions
- **App Router**: All pages use Server Components by default, client components marked with 'use client'
- **Server Actions**: Form handling via `app/*/actions.ts` files with `useFormState`
- **Styling**: Tailwind CSS + shadcn/ui components, use `cn()` from `lib/utils.ts`
- **Types**: Strict TypeScript, Drizzle ORM for type-safe DB queries
- **Auth**: Always use `createClient()` from `utils/supabase/server.ts` in server components
- **Env vars**: Public vars prefixed `NEXT_PUBLIC_`, server-only without prefix

## Important Rules
- ALWAYS verify Stripe webhook signatures before processing events
- Never expose `STRIPE_SECRET_KEY` in client-side code
- User creation must be atomic: Supabase auth + Stripe customer + DB record
- Middleware must protect all `/dashboard/*` and `/subscribe/*` routes
- OAuth callback must handle first-time users (create Stripe customer + DB record)
- Use `redirect()` from next/navigation for server-side redirects, not router.push
- Drizzle migrations: `npm run db:migrate` - always test locally first

## Build & Run
```bash
# Install
npm install

# Setup environment
cp .env.example .env.local  # Fill in Supabase, Stripe, OAuth keys

# Database
npm run db:migrate

# Stripe products setup (first time only)
npx tsx stripeSetup.ts

# Development
npm run dev

# Build
npm run build

# Lint
npm run lint
```

## Stripe Plans
- **Basic**: Starter plan for individuals
- **Pro**: Advanced features for teams
- **Enterprise**: Full platform access with priority support
