# DECISIONS.md

What we chose and why. Newest entry on top, right after the --- line.
Never delete an entry. If a choice changes, add a new entry and mark the old one
`Status: Replaced by D-00X`.

Judgement calls from the build are one line each in docs/DECISIONS.md.

Entry format:

```
## D-00X: Title
- Date: YYYY-MM-DD
- Status: Accepted | Replaced by D-00X
- Decision: what we chose
- Why: the reason
- Options we skipped: what else we looked at, and why not
- Undo cost: low | medium | high, and what undoing would take
```

---

## D-001: December 2026 cleanup: standard files, CI checks, fixes listed in PR

- Date: 2026-12-02
- Status: Accepted
- Decision: December 2026 cleanup: standard files, CI checks, fixes listed in PR. Activate the pull request CI from docs/ci with secret and env checks added. Run Prettier on 7 files. Apply non breaking dev dependency fixes.
- Why: Only the Pages deploy ran in CI, so pull requests had no checks. format:check failed on main.
- Options we skipped: npm audit fix --force (major vite-plugin-pwa change). Making end to end tests blocking before they pass in CI.
- Undo cost: low. Revert the merge commit.
