---
name: lilj-context-pr
description: >-
  Prepare a lil.j PR with correct branch, PROJECT_CONTEXT updates, and
  context-check rules. Use when the diff leaves docs/ or touches agent entry
  files.
---

# lil.j context and PR hygiene

Authority: [AGENTS.md](../../../AGENTS.md) (PRs) and [PROJECT_CONTEXT.md](../../../PROJECT_CONTEXT.md) §10–§13.

## Branch and title

- One task → one branch `<type>/<topic>` and one PR; plain-sentence title; merge commits.
- Never merge or deploy `main`. Production auto-deploys on merge; Parker must say **merge** explicitly.

## PROJECT_CONTEXT updates

When the PR changes files **outside** `docs/`:

1. Update **§12** (current status / open items) with what changed and date.
2. Add a **§13** changelog line (keep recent entries at top; archive older lines per existing pattern).

`docs/`‑only PRs may skip §12/§13 unless facts or decisions changed.

## context-check

Script: [`.github/scripts/context-check.sh`](../../../.github/scripts/context-check.sh).

- Compares `BASE...HEAD` file list.
- If anything outside `docs/` changed, `PROJECT_CONTEXT.md` must appear in the diff (the script does not validate §12/§13 wording).
- Docs-only diff passes without touching context.

When the diff includes paths outside `docs/` (for example repo root agent files or `.claude/`), **PROJECT_CONTEXT.md must be updated**.

## skip-context label

Bypass is only with Parker's OK. Do not assume it.

## Related skills (by name)

- **local-gate-first** — run the right checks before asking for review.
- **docs-sync-for-pr** — README and operator-facing drift when behavior changes.
- **secrets-hygiene** — before commit or PR.

## Coordinator handoff

Report head SHA, `git status`, context-check result against `origin/main`, and anything not verified (browser, full overlap shards, npm install).