---
paths:
  - "**"
---

# Git Branching & Team Workflow Rules

## Branch Naming
- Features: `feature/{ticket}-{short-description}` (e.g. `feature/REFRD-42-dashboard-billing`)
- Bug fixes: `fix/{ticket}-{short-description}` (e.g. `fix/REFRD-51-webhook-fallthrough`)
- Hotfixes: `hotfix/{description}` (e.g. `hotfix/stripe-signature-check`)

## Branch Flow
- `main` — production, deploy on push (protected, no direct push)
- `develop` — integration branch, PRs merge here first
- `feature/*` — one branch per feature, based off `develop`
- `fix/*` — one branch per bug fix
- `hotfix/*` — emergency fixes, branch off `main`, merge back to both `main` and `develop`

## PR Rules
- Every PR needs at least 1 review (Claude auto-review + human review)
- PR title: imperative mood, under 70 characters
- PR body: ## Summary (what changed), ## Test Plan (how to verify)
- Squash merge to keep history clean
- Delete branch after merge

## Commit Rules
- Small, focused commits — one logical change per commit
- Commit after every stable state (build-verify-commit)
- Commit message: imperative mood, describe WHY not WHAT
- Never commit .env, secrets, or node_modules

## Team Coordination
- Post PR links to #dev-updates Slack channel
- Tag relevant team member for review
- Update GitHub issue status when PR is created
- Close issue automatically with "Closes #42" in PR body
