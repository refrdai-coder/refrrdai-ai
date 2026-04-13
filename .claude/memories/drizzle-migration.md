---
name: Drizzle migration workflow
description: Always push locally with drizzle-kit push before generating migration files to catch schema issues early
type: feedback
---

Always run `npx drizzle-kit push` on local DB first to test schema changes, then generate migration with `npx drizzle-kit generate`. Don't generate migrations directly from schema changes.

**Why:** Generated migrations once included a DROP COLUMN that wasn't intended - local push caught it because the column had data.

**How to apply:** Workflow is: edit schema.ts → push to local → verify → generate migration → commit.
