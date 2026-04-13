---
paths:
  - "components/**"
  - "app/**/page.tsx"
---

# React Component Rules

- Use Server Components by default. Only add 'use client' when needed (interactivity, hooks, browser APIs)
- Import shadcn/ui components from `components/ui/` - do not create custom primitives
- Use `cn()` from `lib/utils.ts` for conditional class merging
- Forms use `useFormState` + server actions pattern (see LoginForm.tsx as reference)
- All form submissions go through server actions in `app/*/actions.ts`
- Error messages displayed inline with form validation
- Loading states must be handled with `useFormStatus` or React Suspense
- Tailwind classes only - no inline styles or CSS modules
