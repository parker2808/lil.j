---
name: story-v2-qa
description: >-
  Run or report Story V2 checks from AGENTS.md Stack and checks. Use for UI,
  layout, journey, overlap, or sheet-related verification before review.
---

# Story V2 QA

Authority: [AGENTS.md](../../../AGENTS.md) (Stack and checks). Command details: [`site/package.json`](../../../site/package.json) and [`site/scripts/`](../../../site/scripts/).

Work from `site/` after `npm ci` when running commands (this skill does not require running them during doc-only tasks).

## Commands (what each covers)

| Command | Covers |
| --- | --- |
| `npm run lint` | oxlint on application source |
| `npm run build` | `tsc -b` then Vite production build |
| `node scripts/selfcheck.mjs` | Pure helper assertions ([`site/scripts/selfcheck.mjs`](../../../site/scripts/selfcheck.mjs)) |
| `npm run content-check` | Content schema and key product assertions |
| `npm run progress-check` | Progress migration fixtures |
| `npm run memory-deck-test` | Memory deck unit tests |
| `npm run sheet-sync-test` | Sheet sync unit tests |
| `npm run story-v2-check` | Full browser journey (builds with fake sheet URL) |
| `npm run overlap` | Layout matrix across steps, locales, dev flag, pending/done; shard with `OVERLAP_SHARD=i/6` |
| `npm run wish-flag-check` | Wish private-switch Vercel flag behavior |
| `npm run sheet-ui-check` | Sheet-related UI with fake sheet URL |
| `npm run lock-check` | Server-time lock and dev-mode gating |
| `npm run screenshots` | All 15 screens at iPhone 430×932 |

CI runs the parallel/sharded design in [`.github/workflows/story-v2-verify.yml`](../../../.github/workflows/story-v2-verify.yml): `checks`, `journey`, and six `overlap` matrix jobs. Preserve that structure when touching workflows.

## Viewports and evidence

- Test iPhone 14 Pro Max at **430×932** and **430×739** first for UI changes.
- Put QA notes and artifacts under [`docs/story-v2-qa/`](../../../docs/story-v2-qa/) (for example per-task `REPORT.md` and screenshots).
- State clearly which checks were **not** run.

## Chrome / overlap / journey locally

Browser checks launch Chrome from the npm scripts; they do **not** pass `--use-mock-keychain` or `--password-store=basic`. The workable route is `CHROME_PATH` pointing at a **wrapper binary** that starts the real browser with both flags (and forwards other args). Without that wrapper, mark the browser step **NOT RUN** and say why.

[`story-v2-check.mjs`](../../../site/scripts/story-v2-check.mjs) and [`story-v2-screenshots.mjs`](../../../site/scripts/story-v2-screenshots.mjs) use only `CHROME_PATH` or the default `/usr/bin/google-chrome-stable`. Other browser scripts search a short list of absolute paths when `CHROME_PATH` is unset. **Set `CHROME_PATH` if the default binary is missing** on your machine.

Use a **fresh worktree** from latest `main` before local Chrome steps (see **chrome-worktree-gate** and **git-worktree-from-main** by name).

For before/after UI evidence use **ui-before-after-evidence** by name. For layout/a11y/SEO read-only audits use **web-quality-audit** by name. For React/Next patterns in the Vite app use **react-next-conventions** by name where applicable.

## Reporting

In the PR or handoff: list commands run, shard index for overlap if partial, viewports, and gaps. Vietnamese summaries to Parker stay separate per project rules.