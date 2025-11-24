To keep our workflow clean, consistent, and easy to review, please follow these rules when creating a PR:

# 1. Pick Your Task → Create Your Branch

**Before starting any work:**
1. Pick your task from [Github Issues](https://github.com/orgs/IT-for-good-governance/projects/1)
2. Create a branch using this naming pattern:
```
feature/<definition-from-task>
```
- Use the task definition or summary (shortened if needed)
- Keep it readable and descriptive

**Example:**
```txt
feature/add-resident-verification
feature/update-profile-endpoint
feature/fix-email-validation
```

# 2. PR Title Must Match Task Summary
Your Pull Request title should be almost the same as the task summary.
This helps reviewers easily understand what the PR is about.<html>

Task Summary (GitHuhb Issue) | PR Title
-- | --
"Add Certificate of Residency generation logic" | "Add Certificate of Residency generation logic"
"Fix missing pagination in Residents module" | "Fix missing pagination in Residents module"

> Note: Small adjustments are fine, but keep them aligned.

# 3. Target the Correct Branch
- PRs should always target: `dev`
- Unless it's a production hotfix: `main` -> via hotfix/branch


# 3. Fill Out the PR Template Properly
**Your PR should include:**
- Summary of changes
- Screenshots (if UI-related)
- Any migrations or breaking changes
- **IMPORTANT:** Related Github Issues task ID

This helps other developers review your work efficiently.

# 4. Stale PR Auto-Reject (2 Weeks)
To keep the repository clean:

- Any PR with no activity for 14 days will be automatically rejected/closed.
- This includes PRs waiting for updates, changes, or responses.
- You can always reopen or create a new PR if you continue working on the branch.

This prevents long-forgotten PRs from piling up.

# 5. Request Review Properly
- Assign at least one reviewer (frontend/backend depending on the task)
- Do not merge your own PR
- Wait for approval before merging

# 6. Keep PRs Small
Small PRs = faster review, fewer conflicts.

**A good PR is:**
- Focused on one task only
- Easy to read
- Under 300–400 lines of effective changes if possible