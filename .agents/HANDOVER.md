# Session Handover

> Rewritten at end of each session. Loaded into memory on first load.

## Current State

- Status: `.agents` and GitHub release workflow configured; Go (`go1.25.3` / `go1.26.0` toolchain) and all `charm.land` v2 libraries installed in `app/`.
- Git repo initialized locally.

## Completed

- Created `.agents/` structure (`skills/`, `agents/`, `rules/`, `workflow/`, `hooks/`).
- Added rules: `workspace-boundary.md` (immutable), `git-workflow.md` (always commit to `dev`), `handover-update.md` (update `HANDOVER.md` after finishing any task), `instructions-file.md` (maintain `INSTUCTIONS.md` in project root).
- Created `INSTUCTIONS.md` in project root (verified included in `.github/workflows/release-main.yml` `.zip` output).
- Added workflow: `merge-to-main.md`.
- Updated `.github/workflows/release-main.yml` to `actions/checkout@v5` and `gh release create` (removing Node.js 20 deprecation warnings).
- Documented 2-part primer architecture (Go TUI + independent backend) in `GUIDELINES.md`.
- Installed `charm.land` v2 libraries (`bubbletea/v2`, `bubbles/v2`, `lipgloss/v2`, `huh/v2`, `wish/v2`, `fang/v2`, `glamour/v2`, `log/v2`, `harmonica`) into `app/go.mod`.

## Pending / Next Steps

- Initialize Git repo (`git init`), add remote, and push initial `dev` branch.
- Scaffold Part 1 (Go TUI local + SSH) and Part 2 (backend).

## Context & Notes

- App developed locally, pushed to `dev`, merged to `main` for `.zip` release, and pulled/run on Linux home server via Tailscale.
