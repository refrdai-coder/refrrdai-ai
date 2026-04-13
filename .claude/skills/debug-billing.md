---
name: debug-billing
description: "Debug Stripe billing issues - webhook failures, subscription sync, payment errors"
---

# Debug Billing Skill

When debugging billing issues:

1. **Check webhook handler**: Read `app/webhook/stripe/route.ts` for event handling
2. **Verify webhook signature**: Ensure `stripe.webhooks.constructEvent()` is called
3. **Check user record**: Query users_table for the affected user's plan and stripe_id
4. **Use Stripe MCP**: Ask Claude to check the customer's subscription status via Stripe MCP
5. **Check event logs**: Look at recent webhook events for the customer
6. **Common fixes**:
   - Plan field shows "none" but Stripe active → webhook missed, manually update DB
   - Webhook returns 500 → check error in handler, fix and redeploy
   - Customer not found → Stripe customer creation failed during signup
7. **Test fix**: Use Stripe test mode to trigger a webhook event and verify handling
