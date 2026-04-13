---
name: team-pr
description: "Full team PR workflow: branch, build, push, create PR, notify Slack, update issue"
---

# Team PR Workflow

When shipping a feature to the team:

1. **Verify everything works:**
   ```
   npm run lint && npm run build
   ```

2. **Commit final changes:**
   - Use descriptive commit message
   - Reference issue number if applicable

3. **Push and create PR:**
   ```
   git push -u origin <branch-name>
   gh pr create --title "Feature: ..." --body "## Summary\n...\n## Test Plan\n...\n\nCloses #<issue>"
   ```

4. **Post to Slack (via Slack MCP):**
   - Post PR link to #dev-updates channel
   - Tag reviewer: "PR ready for review: [title] — @reviewer"

5. **Update GitHub issue:**
   - Add comment: "PR created: #<pr-number>"
   - Move issue to "In Review" column if using project board

6. **Monitor CI:**
   - Check: `gh run list --limit 3`
   - Claude auto-review will post inline comments
   - Address any review feedback

7. **After approval:**
   - Squash merge via GitHub UI or `gh pr merge --squash`
   - Verify Vercel preview deployment
   - Post to Slack: "Merged and deployed: [title]"
