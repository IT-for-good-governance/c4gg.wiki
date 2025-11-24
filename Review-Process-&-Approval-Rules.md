To maintain code quality, consistency, and security, all pull requests undergo a structured review process. This ensures that every change is properly evaluated, aligns with project standards, and is approved by the appropriate reviewers before merging. The following section outlines how reviews are conducted, who can approve changes, and the rules that determine when a pull request is ready to be merged.


# How Reviews Work
1. When the PR is ready, the developer assigns one reviewer.
2. The reviewer checks:
  - Code consistency with project standards
  - Correct branching model
  - Tests (if relevant)
  - UI/UX alignment (for front-end PRs)
  - Security/performance concerns (if applicable)
3. The reviewer leaves comments for changes or approves the PR.

# Approval Requirement
- **Only ONE (1) approval** is required for a PR to be merged.
- After approval, the PR creator is responsible for merging the PR into the correct branch.

# Review Turnaround Expectation
- We aim to review PRs within 24–48 hours.
- If a PR becomes stale, the developer may re-request review or notify in the Discord server.

# Reviewer Responsibilities
The assigned reviewer must ensure:

- The PR matches the linked Issue description
- Code is readable, maintainable, and follows project conventions
- No unrelated changes are included
- Commit messages are meaningful
- No sensitive data is accidentally exposed
- UI changes include screenshots or videos