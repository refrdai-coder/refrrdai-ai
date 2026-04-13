---
paths:
  - "utils/supabase/**"
  - "app/auth/**"
  - "middleware.ts"
---

# Supabase Auth Rules

- Server components: use `createClient()` from `utils/supabase/server.ts`
- Client components: use `createBrowserClient()` from `utils/supabase/client.ts`
- NEVER use service role key in client-side code
- OAuth callback must handle both existing and new users
- New OAuth users: create Stripe customer + insert DB record (atomic)
- Middleware `updateSession()` must run on every request for cookie management
- Protected routes defined in middleware.ts - add new routes there, not in components
- Password reset flow: forgot-password → email link → reset page → success
