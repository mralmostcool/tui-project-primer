# Git Workflow Rule

- **Always commit to `dev`**: All development commits must go to the `dev` branch and be pushed to `origin/dev`.
- **Never commit directly to `main`**: Changes reach `main` only by merging `dev` into `main` (via PR or merge).
- **Conventional Commits**: Use conventional commit prefixes (`feat:`, `fix:`, `chore:`, `feat!:` / `BREAKING CHANGE`) so automated semantic versioning on `main` bumps `MINOR`, `PATCH`, or `MAJOR` accurately.
