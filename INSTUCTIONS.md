# Instructions

How to set up, run, and use `tui-project-primer`.

## Prerequisites

- **Go**: `1.26.0` or later (installed in `/usr/local/go/bin`).
- **Git**: Configured with `dev` (development) and `main` (release) branches.

## Project Structure

- `app/` — Go TUI application (`bubbletea/v2`, `bubbles/v2`, `lipgloss/v2`, `huh/v2`, `wish/v2`, `fang/v2`, `glamour/v2`, `log/v2`, `harmonica`).
- `.agents/` — Agent rules, guidelines, workflows, and session handover state.
- `.github/workflows/release-main.yml` — Automated SemVer release and `.zip` packaging on `main`.

## Usage

> Application entry points in `app/` are not yet scaffolded. Once added, this section will document local terminal and SSH (`:2222`) usage.
