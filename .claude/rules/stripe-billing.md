---
paths:
  - "utils/stripe/**"
  - "app/webhook/**"
  - "app/subscribe/**"
  - "stripeSetup.ts"
---

# Stripe Billing Rules

- ALWAYS verify webhook signatures with `stripe.webhooks.constructEvent()`
- Webhook handler must return 200 even on processing errors (prevent Stripe retries)
- Never trust client-side plan data - always verify via Stripe API
- User plan field stores Stripe subscription ID, not plan name
- Use `getStripePlan()` to resolve subscription ID → plan name
- Stripe customer creation MUST happen during signup (before redirect to /subscribe)
- Billing portal link generated server-side only via `generateStripeBillingPortalLink()`
- Plans: Basic, Pro, Enterprise - configured in stripeSetup.ts
- Pricing table uses Stripe's embedded component - do not build custom pricing UI
- Handle these webhook events: customer.subscription.created, updated, deleted
