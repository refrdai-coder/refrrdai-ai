---
name: Stripe webhook processing order
description: subscription.created must be processed before subscription.updated to avoid race conditions
type: feedback
---

Process `customer.subscription.created` before `customer.subscription.updated` events. Stripe sometimes fires both nearly simultaneously during checkout, and if `updated` arrives first, the user record doesn't exist yet.

**Why:** During initial launch, 3 users hit a race condition where their plan showed "none" despite active Stripe subscriptions.

**How to apply:** Webhook handler should check if user has a subscription record before processing update events. If not, treat as creation.
