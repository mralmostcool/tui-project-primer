# Project Guidelines

## Purpose
- **Primer Template**: Reusable 2-part starter (Go TUI + independent backend), packaged as a downloadable `.zip` on `main` releases.

## Architecture
- **Part 1 — Go TUI**: `bubbletea` + `wish` (`lipgloss`, `bubbles`). Runnable both locally (`tea.NewProgram`) and over SSH (`wish.NewServer`).
- **Part 2 — Independent Backend**: Decoupled service (Python, Node.js/TS, Java Spring, or Go) exposing HTTP/REST, WebSocket, or gRPC on `localhost`.

## Deployment & Workflow
- **Development**: Local Windows machine.
- **Git Branching**: Always commit to `dev`. Merge `dev` -> `main` to trigger SemVer release, `CHANGELOG.md` update, and `.zip` packaging.
- **Server**: Pulled via Git and run on Linux home server (Tailscale). Bind SSH app to non-privileged port (e.g., `:2222`).
- **Portability**: Keep code cross-platform/Linux-compatible (avoid Windows-specific paths or OS calls in app logic).
