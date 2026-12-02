# Merge to Main Workflow

1. Ensure all changes are committed and pushed to `origin/dev`.
2. Merge `dev` into `main` (locally or via GitHub PR) and push `main` to `origin`.
3. GitHub Actions ([release-main.yml](file:///C:/Users/Neeraj%20Gupta/Projects/mralmostcool-primer/.github/workflows/release-main.yml)) automatically:
   - Computes next SemVer tag from commits since last tag.
   - Prepends release notes to root `CHANGELOG.md`.
   - Commits `CHANGELOG.md` with `[skip ci]` and pushes tag to `main`.
   - Packages project into `mralmostcool-primer-<version>.zip` (excluding `.git/` and `CHANGELOG.md`).
   - Publishes GitHub Release with the `.zip` asset.
