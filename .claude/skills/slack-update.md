---
name: slack-update
description: "Post development updates to Slack channels via Slack MCP"
---

# Slack Update Skill

Common Slack notifications during development:

## After creating a PR:
Post to #dev-updates:
```
🔀 PR Ready: [PR Title]
Branch: feature/...
Changes: [1-line summary]
Review: @[reviewer]
Link: [PR URL]
```

## After merging:
Post to #dev-updates:
```
✅ Merged: [PR Title]
Deploy: Vercel preview at [URL]
Issues closed: #42
```

## After finding a critical bug:
Post to #dev-alerts:
```
🐛 Bug Found: [description]
File: [file path]
Severity: [critical/medium/low]
Fix PR: [PR URL or "in progress"]
```

## Daily standup summary:
Post to #standup:
```
📋 Yesterday: [what was done]
📋 Today: [what's planned]
🚫 Blockers: [any blockers]
```
