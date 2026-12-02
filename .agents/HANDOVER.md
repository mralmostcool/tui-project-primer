# Session Handover

> Rewritten at end of each session. Loaded into memory on first load.

## Current State

- Status: `.agents` and GitHub release workflow configured.
- Go verified: `go1.25.3 windows/amd64`.
- Git repo not yet initialized locally (`.git` missing).

## Completed

- Created `.agents/` structure (`skills/`, `agents/`, `rules/`, `workflow/`, `hooks/`).
- Added rules: `workspace-boundary.md` (immutable), `git-workflow.md` (always commit to `dev`).
- Added workflow: `merge-to-main.md`.
- Created `.github/workflows/release-main.yml` (SemVer bump, `CHANGELOG.md`, `.zip` excluding `CHANGELOG.md` & `.git/`, GitHub Release).
- Documented 2-part primer architecture (Go TUI + independent backend) in `GUIDELINES.md`.

## Pending / Next Steps

- Initialize Git repo (`git init`), add remote, and push initial `dev` branch.
- Scaffold Part 1 (Go TUI local + SSH) and Part 2 (backend).

## Context & Notes

- App developed locally, pushed to `dev`, merged to `main` for `.zip` release, and pulled/run on Linux home server via Tailscale.
