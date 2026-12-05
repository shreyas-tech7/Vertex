# AGENTS.md

Every agent (Claude Code, Cowork, Codex, Hermes) reads this file before it does anything.
Confirm with this first line in your reply: "Read AGENTS.md (version <date>)."

AGENT-RULES START (version 2026-11-30)
These are stand-in rules. The agents-kit installer replaces everything between the
START and END lines with the current shared rules. Do not edit this block by hand.

1. Do not ask questions. If something is not clear, write your assumption and continue.
2. Do not stop until you have a deliverable result.
3. Use free tools and free tiers only. Do not spend money.
4. Skip any step that needs a key, a sign-in or a payment. List it under "Manual steps".
5. Never commit secrets. Keys go in .env (git ignored). List every key in .env.example.
6. Ask before you delete files, rewrite history or change anything you cannot undo.
7. Write the least code that works. Test each step before the next step.
8. Record each real choice (stack, service, data model) in DECISIONS.md.
9. Keep README.md and PROJECT_CONTEXT.md true when setup or commands change.
10. End with a plain recap: what works, what is left, Manual steps.
    AGENT-RULES END

## Project notes

Put rules that are only for this project below this line. The installer keeps them.

- Read PROJECT_CONTEXT.md next, then CLAUDE.md, docs/ARCHITECTURE.md and docs/DECISIONS.md.
- Never download, search for, bundle or commit a calculator ROM or OS image. `npm run scan` must stay clean.
- The calculator is CEmu. Never hand roll calculator math.
- No request to any third party origin. Strict CSP lives in src/site/csp.ts.
- Copy rules in every language: active voice, simple words, no em dashes, no semicolons. copy.test.ts checks it.

### Commands

| Task                  | Command                                                       |
| --------------------- | ------------------------------------------------------------- |
| Install               | `npm ci` (Node 22.18 or newer)                                |
| Dev server            | `npm run dev` (port 5173)                                     |
| Lint                  | `npm run lint` and `npm run format:check`                     |
| Typecheck             | `npm run typecheck`                                           |
| Test                  | `npm test` (vitest, includes the real CEmu WebAssembly build) |
| End to end            | `npm run test:e2e` (Playwright, needs browsers)               |
| Build                 | `npm run build` (output in dist/)                             |
| All checks            | `npm run check` (typecheck, lint, test, build, scan)          |
| ROM and TI asset scan | `npm run scan`                                                |

### Folder map

| Path                                            | What it holds                                                                   |
| ----------------------------------------------- | ------------------------------------------------------------------------------- |
| emulator/                                       | CEmu plus a C adapter (GPLv3). emulator/dist is the committed WebAssembly build |
| src/calculator/                                 | The React calculator page (worker, keypad, ROM source, zoom)                    |
| src/site/                                       | Generator for the nine language static pages, CSP and headers                   |
| src/core/                                       | Brand name and key table only (no DOM)                                          |
| src/test-support/                               | Test harness and the synthetic fake ROM                                         |
| e2e/                                            | Playwright tests                                                                |
| scripts/                                        | Page generator, scans, assets, emulator build helpers                           |
| public/                                         | Static files. public/rom holds only a README, never a ROM                       |
| docs/                                           | Architecture, decisions, status, plan, verification, screenshots                |
| de/ es/ fr/ it/ ja/ pt/ ru/ sv/ privacy/ terms/ | Generated pages (`npm run gen:pages`)                                           |
