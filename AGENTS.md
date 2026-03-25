# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is an educational repository ("Learn Claude Code") with two components:

1. **Python agents** (`agents/s01_agent_loop.py` through `agents/s12_worktree_task_isolation.py`, plus `agents/s_full.py`) — 13 standalone scripts that demonstrate progressive harness engineering patterns. Each requires an `ANTHROPIC_API_KEY` to run interactively.
2. **Next.js web platform** (`web/`) — An interactive learning site with code viewer, diff comparisons, timeline, and layer visualizations. Static export (`output: "export"` in `next.config.ts`).

### Running services

- **Web platform (dev):** `cd web && npm run dev` → http://localhost:3000. A `predev` hook runs `npm run extract` automatically to generate `web/src/data/generated/versions.json` and `docs.json` from `agents/` and `docs/` sources.
- **Python agents:** `python agents/s01_agent_loop.py` (requires `.env` with `ANTHROPIC_API_KEY` and `MODEL_ID`). These are interactive CLI programs, not background services.

### Lint / Type check / Build

- **TypeScript type check:** `npx tsc --noEmit` (from `web/`)
- **Build:** `npm run build` (from `web/`) — runs extract + static export
- No Python linter is configured in the repo. All 13 agent scripts are valid Python 3.11+ and parse cleanly.
- CI (`.github/workflows/ci.yml`) runs type check + build for the web platform only.

### Non-obvious notes

- The web platform's `predev` and `prebuild` scripts run `tsx scripts/extract-content.ts`, which reads agent Python source files and docs markdown from the repo root. If agent files change, the web platform picks up changes on next dev/build cycle automatically.
- `package-lock.json` is the lockfile → use `npm` (not pnpm/yarn) for the web platform.
- Python dependencies install to user site-packages by default in this environment; `pip install -r requirements.txt` works without `--user` flag.
- No databases, Docker, or external infrastructure needed. The only external dependency is an Anthropic-compatible API key for running agent scripts.
