C4GG is built on openness, collaboration, and continuous inquiry. Our workflow is designed to keep development organized, transparent, and friendly for both new and experienced contributors. This section explains how tasks move from ideas to finished features, and how we work together as one community.

# Task Management (GitHub Issues)

All tasks start and end in [GitHub Issues](https://github.com/orgs/IT-for-good-governance/projects/1).

## How tasks flow (high-level)

1. **Idea / Request** — someone proposes a change (feature, fix, bug, doc)
2. **Issue is created** (see Issue Creation Guidelines)
3. **Anyone may self-assign** the Issue they will work on
4. **Create a feature/fix/bug** branch from develop using the naming pattern (e.g. `feature/...`, `fix/...`, `bugfix/...`)
5. **Develop locally** and push the branch
6. **Open a Pull Request** linking the Issue (see Pull Request Process)
7. **Review & QA testing** happen according to the Review Process
8. **PR** is merged into `dev` branch
9. **Developer closes the Issue manually** after confirming everything is finished


## Task Types (GitHub Labels)

* **Feature** – new functionality (see full description below)
* **Fix** – small corrective changes that are not urgent hotfixes (minor logic or UI corrections)
* **Bug** – incorrect or broken behavior that prevents expected function
* **Chore** – maintenance, dependency upgrades, environment fixes
* **Refactor** – restructure code without changing external behavior
* **Documentation** – docs, wiki, README updates
* **Design** – UI/UX work, Figma updates
* **Discussion** – proposals, RFCs, or design questions


# Workflow
To keep our workflow clean, consistent, and easy to review, please follow these rules when creating a PR:

## 1. Pick Your Task → Create Your Branch

**Before starting any work:**
1. Pick your task from [Github Issues](https://github.com/orgs/IT-for-good-governance/projects/1).
2. Ensure that you have already read the [Pull Request Guidelines](https://github.com/IT-for-good-governance/c4gg/wiki/Pull-Request-Guidelines).
3. Create a branch using this naming pattern:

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

## 2. PR Title Must Match Task Summary
Your Pull Request title should be almost the same as the task summary.
This helps reviewers easily understand what the PR is about.<html>

Task Summary (GitHuhb Issue) | PR Title
-- | --
"Add Certificate of Residency generation logic" | "Add Certificate of Residency generation logic"
"Fix missing pagination in Residents module" | "Fix missing pagination in Residents module"

> Note: Small adjustments are fine, but keep them aligned.

## 3. Target the Correct Branch
- PRs should always target: `dev`
- Unless it's a production hotfix: `main` -> via hotfix/branch


## 3. Fill Out the PR Template Properly
**Your PR should include:**
- Summary of changes
- Screenshots (if UI-related)
- Any migrations or breaking changes
- **IMPORTANT:** Related Github Issues task ID

This helps other developers review your work efficiently.

## 4. Stale PR Auto-Reject (2 Weeks)
To keep the repository clean:

- Any PR with no activity for 14 days will be automatically rejected/closed.
- This includes PRs waiting for updates, changes, or responses.
- You can always reopen or create a new PR if you continue working on the branch.

This prevents long-forgotten PRs from piling up.

## 5. Request Review Properly
- Assign at least one reviewer (frontend/backend depending on the task)
- Do not merge your own PR
- Wait for approval before merging

## 6. Keep PRs Small
Small PRs = faster review, fewer conflicts.

**A good PR is:**
- Focused on one task only
- Easy to read
- Under 300–400 lines of effective changes if possible