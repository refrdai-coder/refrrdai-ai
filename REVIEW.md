# Code Review Configuration

## Review Focus Areas

### Security (Critical)
- No secrets exposed in client-side code (STRIPE_SECRET_KEY, SUPABASE_SERVICE_ROLE)
- Stripe webhook signatures verified before processing
- Supabase auth middleware protects all private routes
- No raw SQL - use Drizzle ORM only

### TypeScript
- Strict types, no `any`
- Drizzle ORM type safety maintained
- Proper use of Server vs Client component types

### Next.js Patterns
- Server Components by default
- 'use client' only when needed (interactivity, hooks, browser APIs)
- Server actions for form submissions
- Proper use of redirect() vs router.push()

### Supabase
- Server components use createClient() from utils/supabase/server.ts
- Client components use createBrowserClient() from utils/supabase/client.ts
- OAuth callback handles both new and existing users

### Stripe
- Webhook events: subscription.created, updated, deleted all handled
- Billing portal generated server-side only
- Pricing table uses Stripe embedded component
