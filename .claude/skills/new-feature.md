---
name: new-feature
description: "Scaffold a new feature following project conventions"
---

# New Feature Skill

When creating a new feature, follow this workflow:

1. **Create a worktree**: `claude --worktree feature-name`
2. **Plan first**: Use Plan Mode to analyze what files need to change
3. **Build incrementally**:
   - Database changes first (schema + migration)
   - Server-side logic (server actions, API routes)
   - UI components last (pages, components)
4. **Verify at each step**: `npm run build && npm run lint`
5. **Commit after each stable step**: Build-verify-commit-repeat
6. **Create PR**: `create a pr for this feature`

File creation conventions:
- API routes: `app/api/{resource}/route.ts`
- Pages: `app/{route}/page.tsx`
- Server actions: `app/{route}/actions.ts`
- Components: `components/{ComponentName}.tsx`
- DB changes: `utils/db/schema.ts` then `npm run db:migrate`
