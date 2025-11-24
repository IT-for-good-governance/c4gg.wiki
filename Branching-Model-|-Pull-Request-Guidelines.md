We follow a Git Flow-inspired workflow to keep development organized and stable.


## 1. Main Branches:

Branch | Purpose
-- | --
main | Production-ready code; always stable
develop | Latest development changes; base for new features
release/* | Preparatory branch for upcoming release
hotfix/* | Quick fixes to production issues


## 2. Feature / Task Branches:

### Naming convention:
- feature/[short-description]
- bugfix/[short-description]
- hotfix/[short-description]
- docs/[short-description]
- refactor/[short-description]
- chore/[short-description]


## 3. Tips
- Always branch off from `dev` branch.
- Keep branches small and focused on a single task or feature.