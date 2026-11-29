# Graph Report - lil.j  (2026-11-29)

## Corpus Check
- 104 files · ~89,911 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 7 file(s) not represented in the graph (top: (none) 4, .woff2 1, .css 1)

## Summary
- 1043 nodes · 2236 edges · 61 communities (56 shown, 5 thin omitted)
- Extraction: 98% EXTRACTED · 2% INFERRED · 0% AMBIGUOUS · INFERRED: 39 edges (avg confidence: 0.92)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `84964e95`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- useReducedMotion
- music.ts
- story-v2-check.mjs
- sheet-sync.ts
- site/package.json
- steps
- galaxy.ts
- progress-check.mjs
- overlap-check.mjs
- Gallery.tsx
- i18n.ts
- App.tsx
- fb-photo-downloader.user.js
- progress.ts
- compilerOptions
- steps
- console-snippet.js
- steps
- sheet-ui-check.mjs
- Vũ trụ của em
- WishSky.tsx
- compilerOptions
- content
- Memory.tsx
- LockScreen.tsx
- useI18n
- stars.ts
- compress.mjs
- make-placeholders.mjs
- ref_node_fs
- FinalLetter.tsx
- useI18n
- vercel.json
- flow.ts
- selftest.mjs
- .oxlintrc.json
- site/vercel.json
- selfcheck.mjs
- FB Photo Downloader
- tsconfig.json
- context-check.sh
- Cake.tsx
- types.ts
- Even the Stars Know Your Name
- LockScreen.tsx
- JourneyMenu.tsx
- Lưu lựa chọn và điều ước lên Google Sheet
- Even the Stars Know Your Name
- story-v2-screenshots.mjs
- LESSONS.md
- UI và Sheet — 2026-10-31
- Story V2 acceptance
- lessons.md
- lock-check.mjs
- i18n.ts
- Memory.tsx
- Vũ trụ của em
- pure.ts
- audit
- useProgress.ts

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
- `5. Tech stack and architecture (verified from code on `main`)` --references--> `journey()`  [INFERRED]
  PROJECT_CONTEXT.md → site/scripts/story-v2-check.mjs
- `6. Story V2 — the 15 scenes (`FLOW_V4` in `src/lib/flow.ts`)` --references--> `LockScreen()`  [INFERRED]
  PROJECT_CONTEXT.md → site/src/components/LockScreen.tsx
- `CI Story V2 nhanh hơn (2026-10-31, nhánh `chore/faster-story-v2-ci`)` --references--> `push()`  [INFERRED]
  tasks/todo.md → site/scripts/overlap-check.mjs
- `Frozen history` --references--> `dreams()`  [INFERRED]
  docs/story-v2/implementation.md → site/scripts/sheet-sync.test.mjs
- `Migration` --references--> `dreams()`  [INFERRED]
  docs/story-v2/implementation.md → site/scripts/sheet-sync.test.mjs

## Import Cycles
- None detected.

## Communities (61 total, 5 thin omitted)

### Community 0 - "useReducedMotion"
Cohesion: 0.16
Nodes (17): react, Envelope(), EnvelopeProps, Finale(), FinaleProps, GateProps, Hearts(), HeartsProps (+9 more)

### Community 1 - "music.ts"
Cohesion: 0.18
Nodes (31): App(), MusicButton(), onClick(), MusicButtonProps, MusicCredit(), musicWasHeard(), rememberMusic(), activePlayer() (+23 more)

### Community 2 - "story-v2-check.mjs"
Cohesion: 0.09
Nodes (59): Changelog archive — lil.j, push(), base(), advance(), audio(), chapterList(), chromePath(), content (+51 more)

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
Cohesion: 0.14
Nodes (31): ease(), glide(), SpiralGalaxy(), BLUSH, buildCluster(), buildStars(), CORE, DUST (+23 more)

### Community 7 - "progress-check.mjs"
Cohesion: 0.06
Nodes (26): afterLetters, afterMemory, afterScratch, cake, cursor, explicit, explicitLoaded, filtered (+18 more)

### Community 8 - "overlap-check.mjs"
Cohesion: 0.15
Nodes (20): allViewports, chromePath(), content, deviceKind(), devModes, extras(), locales, main() (+12 more)

### Community 9 - "Gallery.tsx"
Cohesion: 0.12
Nodes (21): Gallery, decoded, delivered(), Fullscreen(), Gallery(), guideDone(), idleControl, markGuide() (+13 more)

### Community 10 - "i18n.ts"
Cohesion: 0.22
Nodes (8): Trình duyệt nhớ gì, Boundary, BoundaryProps, BoundaryState, readLocale(), text(), LocaleProvider(), root

### Community 11 - "App.tsx"
Cohesion: 0.21
Nodes (10): framer-motion, CANDLES, Finale, LETTER_IDS, QUIZ_IDS, SCRATCH_IDS, StickyAction, StickyNextContext (+2 more)

### Community 12 - "fb-photo-downloader.user.js"
Cohesion: 0.21
Nodes (21): assertFacebook(), buildFilename(), collectFromDom(), ensurePanel(), extFromUrlOrType(), extractDate(), extractFbid(), gmFetchBinary() (+13 more)

### Community 13 - "progress.ts"
Cohesion: 0.16
Nodes (26): unlock(), clampStep(), mapSceneId(), clampToLength(), clearProgress(), derivedUnlocked(), futureSession(), isStepId() (+18 more)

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
Cohesion: 0.10
Nodes (25): Content facts that are not invented, Frozen history, Migration, Pull request order, Rules, Shape, Story V2 contract, Sửa `content.json` (+17 more)

### Community 20 - "WishSky.tsx"
Cohesion: 0.16
Nodes (15): WishSky, BUBBLE_SHAPES, clamp01(), ease(), hashOf(), HUES, Particle, quad() (+7 more)

### Community 21 - "compilerOptions"
Cohesion: 0.12
Nodes (16): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, noEmit, noFallthroughCasesInSwitch (+8 more)

### Community 22 - "content"
Cohesion: 0.33
Nodes (5): Letters, Letters(), LettersProps, content, todayKey()

### Community 23 - "Memory.tsx"
Cohesion: 0.18
Nodes (14): buildDeck(), deckSeed(), again(), memoryPool(), buildMemoryDeck(), MEMORY_PAIR_COUNT, MemoryCard, MemoryPhotoInput (+6 more)

### Community 24 - "LockScreen.tsx"
Cohesion: 0.12
Nodes (16): 10. Git, PR and deploy workflow, 11. Multi-agent coordination rules, 12. Current status and open items (as of 2026-10-31), 12a. Deferred (phát triển sau), 13. Changelog, 1. Project overview, 2. People and confirmed facts, 3. Unverified and forbidden facts (+8 more)

### Community 25 - "useI18n"
Cohesion: 0.15
Nodes (14): Dreams, Quiz, Dreams(), Quiz(), Bit, COLORS, Fireworks(), GateBurst() (+6 more)

### Community 26 - "stars.ts"
Cohesion: 0.19
Nodes (14): altAz(), clip(), Constellation, CONSTELLATION_IDS, gmstDegrees(), Horizontal, mod(), PlottedLine (+6 more)

### Community 27 - "compress.mjs"
Cohesion: 0.09
Nodes (24): sharp, compressOne(), __dirname, ensureDir(), formatBytes(), IMAGE_EXT, INPUT, listImages() (+16 more)

### Community 28 - "make-placeholders.mjs"
Cohesion: 0.14
Nodes (11): fade, header, looped, musicDir, notes, pcm, photos, photosDir (+3 more)

### Community 29 - "ref_node_fs"
Cohesion: 0.19
Nodes (6): chapters, problem, pool, raw, fakeSheet(), loadScript()

### Community 30 - "FinalLetter.tsx"
Cohesion: 0.13
Nodes (20): BirthSky, FinalLetter, BirthSky(), BirthSkyProps, HERO, layoutGroup(), NOTE_SLOTS, ClosingConstellation() (+12 more)

### Community 31 - "useI18n"
Cohesion: 0.20
Nodes (15): Counter, Friends, Scratch, Counter(), OdoDigit(), Reel(), Friends(), TONES (+7 more)

### Community 32 - "vercel.json"
Cohesion: 0.25
Nodes (7): buildCommand, framework, headers, installCommand, outputDirectory, rewrites, $schema

### Community 33 - "flow.ts"
Cohesion: 0.13
Nodes (18): State, clampHistorical(), FLOW_V1, FLOW_V2, FLOW_V3, FLOW_V4, FLOW_V5, FLOW_WITH_FRIENDS (+10 more)

### Community 34 - "selftest.mjs"
Cohesion: 0.33
Nodes (3): best, pickBestImageUrl(), unescapeJsonUrl()

### Community 35 - ".oxlintrc.json"
Cohesion: 0.33
Nodes (5): plugins, rules, react/only-export-components, react/rules-of-hooks, $schema

### Community 36 - "site/vercel.json"
Cohesion: 0.40
Nodes (4): framework, headers, rewrites, $schema

### Community 37 - "selfcheck.mjs"
Cohesion: 0.12
Nodes (16): birthSky, birthUp, blank, born, content, eraPhotos, finaleLater, future (+8 more)

### Community 38 - "FB Photo Downloader"
Cohesion: 0.15
Nodes (12): Bạn cần gì, Checklist nhanh, Chạy, Cài đặt, Cách 1 — Tampermonkey (khuyến nghị), Cách 2 — Console snippet (không cần extension), Cấu trúc thư mục, FB Photo Downloader (+4 more)

### Community 41 - "Cake.tsx"
Cohesion: 0.23
Nodes (9): Cake, Cake(), CakeArt(), CakeProps, COLORS, Confetti(), SPRINKLES, Typewriter() (+1 more)

### Community 42 - "types.ts"
Cohesion: 0.12
Nodes (19): captionBlank(), flattenPhotos(), musicTrackProblem(), raw, RawContent, REQUIRED_CHAPTERS, validateContent(), Chapter (+11 more)

### Community 43 - "Even the Stars Know Your Name"
Cohesion: 0.11
Nodes (15): AGENTS.md — lil.j rules, Facts and content, Full decision authority, PRs, Stack and checks, Start and scope, Agent rules, `?dev=1` (+7 more)

### Community 44 - "LockScreen.tsx"
Cohesion: 0.26
Nodes (13): LockScreen(), LockScreenProps, OdoDigit(), Reel(), Countdown, countdownParts(), isBeforeUnlock(), lockProblem() (+5 more)

### Community 45 - "JourneyMenu.tsx"
Cohesion: 0.20
Nodes (11): JourneyMenu(), JourneyMenuProps, sceneCopy(), LanguageToggle(), StoryChapterLabel(), StepId, Copy, CHAPTER_BY_SCENE (+3 more)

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
Cohesion: 0.40
Nodes (4): Facts still open, Matrix, Results, Story V2 acceptance

### Community 54 - "lock-check.mjs"
Cohesion: 0.18
Nodes (3): content, server, unlockAt

### Community 55 - "i18n.ts"
Cohesion: 0.28
Nodes (9): OPTIONS, collectCopyProblems(), isCopy(), Locale, LOCALE_KEY, PLAIN, walk(), LocaleContext (+1 more)

### Community 56 - "Memory.tsx"
Cohesion: 0.24
Nodes (10): Memory, Stack(), tiltOf(), Words(), Memory(), onFlip(), showMatchToast(), LogoMark() (+2 more)

### Community 57 - "Vũ trụ của em"
Cohesion: 0.22
Nodes (8): Bố cục trang, Chạy trên máy, Góc còn thô, Kiểm tra chồng lấn, Nhạc, Vũ trụ của em, Đưa lên Vercel, Ảnh thật

### Community 58 - "pure.ts"
Cohesion: 0.28
Nodes (7): Gate(), onSubmit(), CHAPTER_IDS, Elapsed, nicknamesMatch(), normalizeNickname(), STAR_LAYOUT

### Community 59 - "audit"
Cohesion: 0.46
Nodes (7): audit(), boxOf(), clips(), intersection(), scrolls(), unscrollableClip(), visibleBox()

### Community 60 - "useProgress.ts"
Cohesion: 0.32
Nodes (7): FLOW_VERSION, emptyProgress(), isPlainObject(), loadProgress(), restartedProgress(), saveProgress(), useProgress()

## Knowledge Gaps
- **5 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `react` connect `useReducedMotion` to `music.ts`, `site/package.json`, `galaxy.ts`, `Gallery.tsx`, `i18n.ts`, `App.tsx`, `Cake.tsx`, `JourneyMenu.tsx`, `LockScreen.tsx`, `WishSky.tsx`, `content`, `i18n.ts`, `Memory.tsx`, `useI18n`, `useProgress.ts`, `FinalLetter.tsx`, `useI18n`?**
  _High betweenness centrality (0.044) - this node is a cross-community bridge._
- **Should `story-v2-check.mjs` be split into smaller, more focused modules?**
  _Cohesion score 0.0893707033315706 - nodes in this community are weakly interconnected._
- **Why does `useI18n()` connect `useI18n` to `useReducedMotion`, `music.ts`, `galaxy.ts`, `Gallery.tsx`, `Cake.tsx`, `App.tsx`, `LockScreen.tsx`, `JourneyMenu.tsx`, `WishSky.tsx`, `content`, `i18n.ts`, `Memory.tsx`, `useI18n`, `pure.ts`, `FinalLetter.tsx`?**
  _High betweenness centrality (0.031) - this node is a cross-community bridge._
- **Should `sheet-sync.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.09595959595959595 - nodes in this community are weakly interconnected._
- **Should `site/package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.05647840531561462 - nodes in this community are weakly interconnected._
- **Should `steps` be split into smaller, more focused modules?**
  _Cohesion score 0.06097560975609756 - nodes in this community are weakly interconnected._
- **Should `galaxy.ts` be split into smaller, more focused modules?**
  _Cohesion score 0.1354723707664884 - nodes in this community are weakly interconnected._