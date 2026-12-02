# Commit to Remote `dev` Workflow

1. Check status:
   ```bash
   git status
   ```
2. Ensure current branch is `dev` (switch or create if needed):
   ```bash
   git checkout -B dev
   ```
3. Stage all changes:
   ```bash
   git add -A
   ```
4. Commit using Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, etc.):
   ```bash
   git commit -m "<type>: <concise description>"
   ```
5. Push to remote `dev`:
   ```bash
   git push -u origin dev
   ```
