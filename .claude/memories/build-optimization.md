---
name: Dynamic import for Stripe pricing table
description: Using next/dynamic for StripePricingTable reduced initial bundle by 40KB
type: feedback
---

The Stripe pricing table component loads the Stripe.js SDK which adds ~40KB to the bundle. Using `next/dynamic` with `ssr: false` for the `StripePricingTable` component reduced the initial page load.

**Why:** Lighthouse performance score dropped to 72 after adding Stripe. Dynamic import brought it back to 89.

**How to apply:** Any component that loads heavy external SDKs (Stripe, analytics, etc.) should use dynamic imports with ssr: false.
