# token-monitoring — Claude Code conventions

## Project overview
A Tauri 2 desktop app that monitors local Claude Code and OpenAI Codex CLI token usage. Rust backend parses `~/.claude/projects/*.jsonl` and `~/.codex/` data; React/Vite frontend renders a Bloomberg-terminal-style dashboard.

See `plan.md` for the full architecture and milestone breakdown.

## Branch & worktree workflow

`main` is the stable release branch. All work branches off `dev`.

```bash
# Before starting any task, create an issue first:
gh issue create --title "short desc" --body "what & why"

# Then create worktree from dev:
git fetch origin
git worktree add ../worktrees/feature/issue-{N}-short-desc -b feature/issue-{N}-short-desc origin/dev
```

Branch naming:
- `feature/issue-{N}-short-desc` — new functionality
- `fix/issue-{N}-short-desc` — bug fixes

PRs target `dev`, not `main`.

## Commit format

```
type: short description

Co-Authored-By: Claude Opus 4.7 <noreply@anthropic.com>
```

Prefixes: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`. Commit after every coherent unit of work. Do not push — let the user push manually.

## Rust conventions
- Backend crate lives in `src-tauri/`
- Module layout: `parsers/`, `watchers/`, `store/`, `pricing.rs`, `alerts.rs`, `commands.rs`
- All Tauri commands go in `commands.rs`; register via `invoke_handler!` in `lib.rs`
- Use `thiserror` for error types; surface via `tauri::command` returning `Result<T, String>`

## Frontend conventions
- React 18 + Vite + TypeScript, strict mode on
- State: Zustand (one store per domain: sessions, metrics, alerts, settings)
- Charts: uPlot for time-series, visx for treemap/sparklines
- IPC: typed wrappers in `src/lib/ipc.ts` (never call `invoke` raw)
- Design tokens in `src/styles/tokens.css` — never hardcode colours in components

## FS access
The app reads (never writes) two directories:
- `~/.claude/projects/**` — Claude Code session JSONL logs
- `~/.codex/**` — Codex CLI sessions, SQLite state

Tauri capability scope is configured in `src-tauri/capabilities/default.json`.
