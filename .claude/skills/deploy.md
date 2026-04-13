---
name: deploy
description: "Pre-deployment checklist and Vercel deploy workflow"
---

# Deploy Skill

Before deploying to Vercel, run this checklist:

1. Run `npm run build` - verify no TypeScript or build errors
2. Run `npm run lint` - verify no linting issues
3. Check `.env.example` matches all required env vars in Vercel dashboard
4. Verify Stripe webhook URL points to production domain
5. Verify Supabase redirect URLs include production domain
6. Run `git status` - ensure all changes are committed
7. Create PR if on feature branch: `create a pr`

Deployment:
- Push to `main` triggers automatic Vercel deployment
- Preview deployments on every PR branch push
- Check Vercel dashboard for build status after push
