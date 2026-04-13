---
name: Supabase auth cookie management
description: updateSession() must run on every request, not just protected routes, to prevent session expiry
type: feedback
---

`updateSession()` in `utils/supabase/middleware.ts` must be called on EVERY request, not just protected routes. Previously it was skipped on public routes which caused session cookies to expire silently.

**Why:** Users were getting logged out after visiting the landing page because the session refresh was only running on /dashboard routes.

**How to apply:** The middleware.ts matcher should cover all routes. The `updateSession()` function handles the public/private distinction internally.
