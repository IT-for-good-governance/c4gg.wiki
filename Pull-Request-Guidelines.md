This document is designed to help contributors submit clear, effective, and high-quality pull requests. Following these guidelines ensures consistency, makes the review process smoother, and helps maintain the integrity and readability of our codebase. Whether you are fixing a bug, improving documentation, or introducing a new feature, these best practices will guide you through preparing, describing, and submitting your pull request. Thank you for helping us build a more collaborative and maintainable project!

# Before opening a PR

- Make sure tests pass locally.
- Keep commits focused and use meaningful commit messages.
- Run linters and formatters if project has them.

# Creating the PR
- **Target branch:** `dev` (unless a production hotfix).
- **PR title:** nearly identical to the Issue summary / GitHub task if present.
- **Description must include:**
  - Short summary of the change
  - Related issue number (#123)
  - Steps to test (manual steps + automated tests run, if needed)
  - Migration or environment steps needed (if any)
  - Screenshots for UI changes
- **Link the Issue** in the PR body (e.g., “Fixes #123” is okay but we recommend not auto-closing — mention the link instead).
- **Assign reviewer(s)** appropriate to the domain (frontend/backend).
- **Add labels** if applicable (WIP, needs QA, docs).

# After the PR is open
- Address review comments promptly (24–48 hours preferred).
- Push small, descriptive follow-up commits instead of force-pushing large rewrites.
- Keep discussion focused on the change; move off-topic threads to Issues or Discord.

# Stale PRs and Branch Housekeeping
- PRs with no activity for 14 days will be automatically closed (stale auto-reject).
- Branches not updated for long periods should be cleaned up by maintainers.
- If work resumes, reopen the PR or open a fresh PR from an updated branch.