# PROJECT_CONTEXT

## Purpose

Vertex is an ad free TI-84 Plus CE calculator for the browser. It runs the real TI-OS on CEmu compiled to WebAssembly. It boots a ROM that the site owner serves from their own calculator. The repo ships no ROM.

## Stack

- TypeScript, React 19, Vite 8, vite-plugin-pwa
- CEmu (GPLv3) compiled with emsdk to WebAssembly, committed in emulator/dist
- Vitest for unit tests, Playwright for end to end tests
- GitHub Pages hosting through .github/workflows/pages.yml (gh-pages branch)

## Where things live

- emulator/: CEmu adapter and the committed build
- src/calculator: calculator page. src/site: generated landing pages in nine languages. src/core: brand and key table
- docs/ARCHITECTURE.md, docs/DECISIONS.md, docs/STATUS.md, docs/PLAN.md, docs/VERIFICATION.md
- Agent rules: AGENTS.md. Repo notes: CLAUDE.md

## Current state (2026-12-02)

- Maintained. Last feature merge 2026-10-11 (PR #6).
- typecheck, lint, 437 unit tests, build and the ROM scan pass.
- Pages deploy works. The public build has no ROM, so the calculator shows the no ROM message.
- CI for pull requests added in the December 2026 cleanup (it was stored in docs/ci but never active).
- 4 moderate dev dependency advisories remain (need a major vite-plugin-pwa change).

## Next work

1. Decide how a ROM reaches visitors without distributing TI's OS (for example, the visitor's own dump stored locally).
2. Make the end to end tests pass in CI, then drop continue-on-error.
3. Move to the next major vite-plugin-pwa to clear the last advisories.
