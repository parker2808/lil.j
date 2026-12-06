# Graph Report - lil.j  (2026-12-06)

## Corpus Check
- 109 files · ~91,451 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: (none) 4, .woff2 1, .css 1)

## Summary
- 1073 nodes · 2288 edges · 55 communities (48 shown, 7 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 41 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `ad4a6d97`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- useI18n
- App.tsx
- story-v2-check.mjs
- sheet-sync.ts
- site/package.json
- steps
- galaxy.ts
- progress-check.mjs
- overlap-check.mjs
- Gallery.tsx
- i18n.ts
- compress.mjs
- fb-photo-downloader.user.js
- selfcheck.mjs
- compilerOptions
- steps
- console-snippet.js
- steps
- sheet-ui-check.mjs
- Vũ trụ của em
- WishSky.tsx
- compilerOptions
- AGENTS.md — lil.j rules
- lil.j context and PR hygiene
- LockScreen.tsx
- lil.j content facts
- stars.ts
- compress.mjs
- make-placeholders.mjs
- ref_node_fs
- Story V2 QA
- Documentation index
- vercel.json
- selftest.mjs
- .oxlintrc.json
- site/vercel.json
- Changelog archive — lil.j
- FB Photo Downloader
- tsconfig.json
- context-check.sh
- types.ts
- Even the Stars Know Your Name
- JourneyMenu.tsx
- Lưu lựa chọn và điều ước lên Google Sheet
- Even the Stars Know Your Name
- story-v2-screenshots.mjs
- docs/README.md
- UI và Sheet — 2026-10-31
- Story V2 acceptance
- lessons.md
- lock-check.mjs
- JourneyMenu.tsx
- audit

## God Nodes (most connected - your core abstractions)
1. `App()` - 55 edges
2. `useI18n()` - 50 edges
3. `useReducedMotion()` - 37 edges
4. `react` - 35 edges
5. `content` - 28 edges
6. `fullPlay()` - 22 edges
7. `Reveal()` - 22 edges
8. `fail()` - 21 edges
9. `fillTemplate()` - 21 edges
10. `skipPlay()` - 18 edges

## Surprising Connections (you probably didn't know these)
- `Commands (what each covers)` --references--> `journey()`  [INFERRED]
  .agents/skills/story-v2-qa/SKILL.md → site/scripts/story-v2-check.mjs
- `5. Tech stack and architecture (verified from code on `main`)` --references--> `journey()`  [INFERRED]
  PROJECT_CONTEXT.md → site/scripts/story-v2-check.mjs
- `6. Story V2 — the 15 scenes (`FLOW_V4` in `src/lib/flow.ts`)` --references--> `LockScreen()`  [INFERRED]
  PROJECT_CONTEXT.md → site/src/components/LockScreen.tsx
- `How to look things up` --references--> `validateContent()`  [INFERRED]
  .agents/skills/lilj-content-facts/SKILL.md → site/src/content.ts
- `CI Story V2 nhanh hơn (2026-10-31, nhánh `chore/faster-story-v2-ci`)` --references--> `push()`  [INFERRED]
  tasks/todo.md → site/scripts/overlap-check.mjs

## Import Cycles
- None detected.

## Communities (55 total, 7 thin omitted)

### Community 0 - "useI18n"
Cohesion: 0.05
Nodes (79): react, Counter(), OdoDigit(), Reel(), Dreams(), Friends(), TONES, Quiz() (+71 more)

### Community 1 - "App.tsx"
Cohesion: 0.06
Nodes (72): framer-motion, App(), BirthSky, Cake, CANDLES, Counter, Dreams, Finale (+64 more)

### Community 2 - "story-v2-check.mjs"
Cohesion: 0.09
Nodes (58): push(), base(), advance(), audio(), chapterList(), chromePath(), content, currentStep() (+50 more)

### Community 3 - "sheet-sync.ts"
Cohesion: 0.10
Nodes (41): devModeAllowed, devQuery(), BROWSERS, detectSheetDevice(), PLATFORMS, readSheetDevice(), SheetDevice, Delivery (+33 more)

### Community 4 - "site/package.json"
Cohesion: 0.06
Nodes (42): @fontsource/inter, oxlint, react-dom, @types/node, @types/react, @types/react-dom, typescript, vite (+34 more)

### Community 5 - "steps"
Cohesion: 0.06
Nodes (40): runs-on, steps, timeout-minutes, concurrency, cancel-in-progress, group, defaults, run (+32 more)

### Community 6 - "galaxy.ts"
Cohesion: 0.13
Nodes (32): ease(), glide(), SpiralGalaxy(), SpiralGalaxyHandle, BLUSH, buildCluster(), buildStars(), CORE (+24 more)

### Community 7 - "progress-check.mjs"
Cohesion: 0.06
Nodes (26): afterLetters, afterMemory, afterScratch, cake, cursor, explicit, explicitLoaded, filtered (+18 more)

### Community 8 - "overlap-check.mjs"
Cohesion: 0.15
Nodes (20): allViewports, chromePath(), content, deviceKind(), devModes, extras(), locales, main() (+12 more)

### Community 9 - "Gallery.tsx"
Cohesion: 0.08
Nodes (40): decoded, delivered(), Fullscreen(), Gallery(), guideDone(), idleControl, markGuide(), Mode (+32 more)

### Community 10 - "i18n.ts"
Cohesion: 0.16
Nodes (14): Boundary, BoundaryProps, BoundaryState, collectCopyProblems(), isCopy(), LOCALE_KEY, PLAIN, readLocale() (+6 more)

### Community 11 - "compress.mjs"
Cohesion: 0.23
Nodes (11): compressOne(), __dirname, ensureDir(), formatBytes(), IMAGE_EXT, INPUT, listImages(), main() (+3 more)

### Community 12 - "fb-photo-downloader.user.js"
Cohesion: 0.21
Nodes (21): assertFacebook(), buildFilename(), collectFromDom(), ensurePanel(), extFromUrlOrType(), extractDate(), extractFbid(), gmFetchBinary() (+13 more)

### Community 13 - "selfcheck.mjs"
Cohesion: 0.06
Nodes (61): birthSky, birthUp, blank, born, content, eraPhotos, finaleLater, future (+53 more)

### Community 14 - "compilerOptions"
Cohesion: 0.10
Nodes (19): compilerOptions, allowArbitraryExtensions, allowImportingTsExtensions, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+11 more)

### Community 15 - "steps"
Cohesion: 0.11
Nodes (18): if, runs-on, steps, BASE, HEAD, jobs, context, name (+10 more)

### Community 16 - "console-snippet.js"
Cohesion: 0.24
Nodes (18): buildFilename(), collectFromDom(), ensurePanel(), extFromUrlOrType(), extractDate(), extractFbid(), fetchBinary(), fetchText() (+10 more)

### Community 17 - "steps"
Cohesion: 0.12
Nodes (16): description, name, runs, steps, using, id, name, run (+8 more)

### Community 18 - "sheet-ui-check.mjs"
Cohesion: 0.14
Nodes (8): playwright-core, playwright-core@^1.58.2, server, shotsArg, content, server, shotsArg, FLOW

### Community 19 - "Vũ trụ của em"
Cohesion: 0.07
Nodes (35): Content facts that are not invented, Frozen history, Migration, Pull request order, Rules, Shape, State, Story V2 contract (+27 more)

### Community 20 - "WishSky.tsx"
Cohesion: 0.17
Nodes (14): BUBBLE_SHAPES, clamp01(), ease(), hashOf(), HUES, Particle, quad(), sampleWords() (+6 more)

### Community 21 - "compilerOptions"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 22 - "AGENTS.md — lil.j rules"
Cohesion: 0.29
Nodes (7): AGENTS.md — lil.j rules, Facts and content, Full decision authority, PRs, Skills, Stack and checks, Start and scope

### Community 23 - "lil.j context and PR hygiene"
Cohesion: 0.29
Nodes (7): Branch and title, context-check, Coordinator handoff, lil.j context and PR hygiene, PROJECT_CONTEXT updates, Related skills (by name), skip-context label

### Community 24 - "LockScreen.tsx"
Cohesion: 0.12
Nodes (16): 10. Git, PR and deploy workflow, 11. Multi-agent coordination rules, 12. Current status and open items (as of 2026-10-31), 12a. Deferred (phát triển sau), 13. Changelog, 1. Project overview, 2. People and confirmed facts, 3. Unverified and forbidden facts (+8 more)

### Community 25 - "lil.j content facts"
Cohesion: 0.33
Nodes (6): Build coupling, Hard bans, How to look things up, lil.j content facts, Out of scope, Where copy lives

### Community 26 - "stars.ts"
Cohesion: 0.19
Nodes (14): altAz(), clip(), Constellation, CONSTELLATION_IDS, gmstDegrees(), Horizontal, mod(), PlottedLine (+6 more)

### Community 27 - "compress.mjs"
Cohesion: 0.15
Nodes (13): sharp, dependencies, sharp@^0.33.5, description, engines, node, name, private (+5 more)

### Community 28 - "make-placeholders.mjs"
Cohesion: 0.14
Nodes (11): fade, header, looped, musicDir, notes, pcm, photos, photosDir (+3 more)

### Community 29 - "ref_node_fs"
Cohesion: 0.19
Nodes (6): chapters, problem, pool, raw, fakeSheet(), loadScript()

### Community 30 - "Story V2 QA"
Cohesion: 0.33
Nodes (5): Chrome / overlap / journey locally, Commands (what each covers), Reporting, Story V2 QA, Viewports and evidence

### Community 31 - "Documentation index"
Cohesion: 0.50
Nodes (4): Documentation index, General, QA artifacts, Story V2

### Community 32 - "vercel.json"
Cohesion: 0.25
Nodes (7): buildCommand, framework, headers, installCommand, outputDirectory, rewrites, $schema

### Community 34 - "selftest.mjs"
Cohesion: 0.33
Nodes (3): best, pickBestImageUrl(), unescapeJsonUrl()

### Community 35 - ".oxlintrc.json"
Cohesion: 0.33
Nodes (5): plugins, rules, react/only-export-components, react/rules-of-hooks, $schema

### Community 36 - "site/vercel.json"
Cohesion: 0.40
Nodes (4): framework, headers, rewrites, $schema

### Community 38 - "FB Photo Downloader"
Cohesion: 0.15
Nodes (12): Bạn cần gì, Checklist nhanh, Chạy, Cài đặt, Cách 1 — Tampermonkey (khuyến nghị), Cách 2 — Console snippet (không cần extension), Cấu trúc thư mục, FB Photo Downloader (+4 more)

### Community 42 - "types.ts"
Cohesion: 0.12
Nodes (19): captionBlank(), flattenPhotos(), musicTrackProblem(), raw, RawContent, REQUIRED_CHAPTERS, validateContent(), Chapter (+11 more)

### Community 43 - "Even the Stars Know Your Name"
Cohesion: 0.20
Nodes (10): Agent rules, `?dev=1`, Editing the story, Even the Stars Know Your Name, Product decisions, Project structure, Run, build, test, Stack (+2 more)

### Community 45 - "JourneyMenu.tsx"
Cohesion: 0.36
Nodes (6): StoryChapterLabel(), StepId, CHAPTER_BY_SCENE, chapterFor(), STORY_CHAPTERS, StoryChapterId

### Community 46 - "Lưu lựa chọn và điều ước lên Google Sheet"
Cohesion: 0.22
Nodes (8): Bật dev mode (cờ Vercel), Bật/tắt công tắc "Giữ điều ước cho riêng em" (cờ Vercel), Cài đặt (khoảng 5 phút), Ghi chú kỹ thuật, Khi sửa đoạn mã sau này, Lưu lựa chọn và điều ước lên Google Sheet, Nâng cấp Sheet đang có (bản định dạng bảng và thiết bị), Tắt tính năng

### Community 47 - "Even the Stars Know Your Name"
Cohesion: 0.25
Nodes (7): Challenges and solutions, Even the Stars Know Your Name, Not merged yet, Not Parker's, Project overview, Results, What Parker built

### Community 48 - "story-v2-screenshots.mjs"
Cohesion: 0.22
Nodes (7): auditMemoryLayout(), content, memoryCardsFullyVisible(), output, paths, report, STORY_V2_MEMORY_SEED

### Community 51 - "UI và Sheet — 2026-10-31"
Cohesion: 0.33
Nodes (5): Giới hạn, Kiểm tra, Phạm vi, Sửa sau review (2026-10-31), UI và Sheet — 2026-10-31

### Community 52 - "Story V2 acceptance"
Cohesion: 0.50
Nodes (4): Facts still open, Matrix, Results, Story V2 acceptance

### Community 54 - "lock-check.mjs"
Cohesion: 0.18
Nodes (3): content, server, unlockAt

### Community 55 - "JourneyMenu.tsx"
Cohesion: 0.27
Nodes (7): JourneyMenu(), JourneyMenuProps, sceneCopy(), LanguageToggle(), OPTIONS, Copy, Locale

### Community 59 - "audit"
Cohesion: 0.46
Nodes (7): audit(), boxOf(), clips(), intersection(), scrolls(), unscrollableClip(), visibleBox()

## Knowledge Gaps
- **7 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `LockScreen()` connect `App.tsx` to `LockScreen.tsx`, `useI18n`, `story-v2-check.mjs`, `Vũ trụ của em`?**
  _High betweenness centrality (0.046) - this node is a cross-community bridge._
- **Should `useI18n` be split into smaller, more focused modules?**
  _Cohesion score 0.05126945126945127 - nodes in this community are weakly interconnected._
- **Why does `useI18n()` connect `useI18n` to `App.tsx`, `galaxy.ts`, `Gallery.tsx`, `JourneyMenu.tsx`, `WishSky.tsx`, `JourneyMenu.tsx`?**
  _High betweenness centrality (0.045) - this node is a cross-community bridge._
- **Should `App.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.06424050632911392 - nodes in this community are weakly interconnected._
- **Why does `PROJECT_CONTEXT — MJ Universe (lil.j)` connect `LockScreen.tsx` to `docs/README.md`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **Should `story-v2-check.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.09435028248587571 - nodes in this community are weakly interconnected._
- **Should `sheet-sync.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.09595959595959595 - nodes in this community are weakly interconnected._