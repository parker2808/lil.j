---
name: lilj-content-facts
description: >-
  Edit or review visitor copy and scene data in site/content.json safely.
  Use when changing VI/EN text, eras, quiz, lock fields, or validating content
  without loading the whole file.
---

# lil.j content facts

Authority: [AGENTS.md](../../../AGENTS.md) (Facts and content) and [PROJECT_CONTEXT.md](../../../PROJECT_CONTEXT.md) §3–§4.

## Where copy lives

- All visitor-facing VI/EN strings and scene data: [`site/content.json`](../../../site/content.json), loaded by [`site/src/content.ts`](../../../site/src/content.ts).
- Do not hardcode visitor copy in React components.
- English is the intended default language; code may still default to Vietnamese until the open EN-default task lands.

## Hard bans

- Never invent dates, memories, places, captions, people, or confirmations.
- `firstMeeting` stays unverified: never show a first-meeting date or substitute another date.
- Never write the gate answer, personal email or phone, secrets, or the live Apps Script `/exec` URL. Tests use `https://sheet.invalid/exec` (see [`site/package.json`](../../../site/package.json) scripts).
- Public markdown uses `<private-content-repo>` and `<private-memory-repo>` placeholders only.

## How to look things up

- Never read `site/content.json` whole (token and privacy). Use `rg` with a key or phrase, then open a small line range.
- After edits, from `site/`: `npm run content-check` ([`site/scripts/content-check.mjs`](../../../site/scripts/content-check.mjs) imports content and runs `validateContent` plus repo-specific assertions).
- For broader PR work, also follow **secrets-hygiene** and **docs-sync-for-pr** by name when relevant.

## Build coupling

`npm run build` fails on missing translations, bad `lock.unlockAt`, empty eras, and invalid quiz wiring. See root [README.md](../../../README.md) (Editing the story).

## Out of scope

- Changing flow order or scene count (15 Story V2 scenes only).
- Turning on deferred `friends` content unless Parker asks ([PROJECT_CONTEXT.md](../../../PROJECT_CONTEXT.md) §12a).