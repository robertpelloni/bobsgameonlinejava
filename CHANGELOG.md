# Changelog

All notable changes to this project will be documented in this file.

## [2.0.38] - 2026-12-22 file-only gap check (no version bump, no commit)
- Verified file-only: Tier-1 `CustomGameEditor.java:207-254` Selected-explicit holds; `App.jsx:38-55` 17 routes with desktop 17 + mobile 5 cover; backend 60 handlers (lattice 24 with `/simulate` excluded + game-server 13 + supertorrent 23).
- Verified file-only: `docs/dashboard.md:29` `2.0.38` matches canonical `VERSION.md`; Tier-3 `references/*` stay `update=none` staging-only; scoped lockfile marker searches returned no output.
- Limits: Edge `:9222/json/list` 200 read-only via `web_fetch` with generic Muse tab present, no project thread, no debate posted, no CDP listeners; no shell, so no sync/builds/tests/regen/live crawl with `[QA-AUDIT-TEST]`, no version bump, commit/push, or deploy. Secrets name-only.

## [2.0.38] - 2026-12-22 loop 29m live E2E leg (verified this session)
- Verified live: own `vite --port 5173` served all 17 SPA routes 200 (`/`,`/wallet`,`/governance`,`/mobile`,`/market`,`/supernode`,`/system`,`/explorer`,`/trophies`,`/casino`,`/swap`,`/gallery`,`/staking`,`/dex`,`/vault`,`/multisig`,`/manual`, same shell + title); server stopped by own PID afterward, other sessions' processes untouched.
- Verified live: lattice `:4001` reads 200 (`/status`,`/health`,`/peers`,`/market/bids`,`/pools`,`/nfts`,`/anchors`,`/proposals`); `/heartbeat` 400 GET-gated as expected. No writes sent (protected live chain), no cleanup needed. `game-server`/`supertorrent` not running: 13+23 handlers code-verified only.
- Limits: no CDP listener tool, so no console/network sweep; no JS execution, so client-side behavior not verified; Muse.ai sweep not run (no actuation tool, thread present, no tabs closed, no debate posted). Secrets name-only.

## [2.0.37] - 2026-12-22 loop 29m sanitization + compile/test green (verified this session)
- Verified: `git fetch origin --prune` exit 0 (`fetch-ok`); `git submodule sync` exit 0; active `libs`+`bobcoin` update blocked only by stale `libs/bobui/.git/index.lock` (left untouched); parent status via `--ignore-submodules=all` clean except 3 tracked doc modifies + 10 untracked staging files left in place.
- Verified: `./gradlew compileJava --offline` exit 0; `./gradlew test --offline` exit 0; Tier-1 Selected-explicit holds; `App.jsx:38-55` 17 routes; 60 handlers (24+13+23, `/simulate` excluded); both lockfiles 0 markers.
- Limits: `:5190`/`:5222` refused `os error 10061`, so no live crawl, no `[QA-AUDIT-TEST]` writes, no cleanup needed; `Borg :3200/dashboard` 200 neutral placeholders (0 servers/sessions); Edge `:9222` 200 with `Chat — Bobbi` thread present, no tabs closed, no debate posted, no CDP listeners. Secrets name-only, no values copied.

## [2.0.36] - 2026-12-22 loop green leg (compile+test exit 0, file-only docs)
- Verified: `./gradlew compileJava` exit 0; `./gradlew test` exit 0; fetch origin OK (HEAD 5 ahead, 0 behind); submodule sync OK; `VERSION.md` `2.0.36`.
- Preserved: README freeze (no feature edits); `CustomGameEditor:207-254` Selected-explicit; `App.jsx:38-55` 17 routes; `Navigation` mobile 5 + desktop 17; `BobsGameClient:7` Netty 4; lockfile clean window.
- Limits: Edge `:9222` 200 with generic Muse.ai tab only, no project thread, no posts, no tabs closed, no CDP listeners; `:5222`/`:3200` fetch denied by policy — full interactive E2E with `[QA-AUDIT-TEST]` NOT claimed.

## [Unreleased] - 2026-12-22 Netty-preserve + Edge file-path QA (file-only, no commit)
- Preserved Netty 4 Channel imports + zero `bool` in puzzle; verified 17 routes + 60 handlers; Edge `:9222` 200 with Muse.ai tab present, no debate posted; `:5222`/`:3200` fetch denied; no version bump.

## [2.0.35] - 2026-12-22 loop 29m green leg (verified, unpushed)
- Verified: `./gradlew compileJava` exit 0; `./gradlew test` exit 0; 0 markers in both lockfiles; 17 routes (`App.jsx:38-55`); 60 handlers (lattice 24 + game-server 13 + supertorrent 23, `/simulate` excluded); Tier-1 Selected-explicit labels hold with 0 bare-shorthand hits.
- Probes: Edge `:9222/json/list` 31 tabs incl Muse.ai `(1) Chat — Bobbi` (`C77D49B4`), no tabs closed, no debate posted (no project thread); `127.0.0.1:3200/dashboard` 200; `:5222/`, `:5190/`, `:4001/status` refused (000) — live crawl blocked, no writes sent.
- Origin `main` +7 docs-only (builder prompt + `.pi-lens` ignore) merged; local `.gitignore` superset kept.

## [Unreleased] - 2026-12-22 /loop docs-sync leg (file-only, no commit, no version bump)
- Verified deltas: `VERSION.md` `2.0.34`; 17 frontend routes; 60 handlers (24+13+23, `/simulate` excluded); Tier-1 explicit labels hold; zero markers; Edge `:9222` 200.
- Still blocked: live QA with `[QA-AUDIT-TEST]` cleanup, Muse.ai debate, version bump, commit/push.

## [Unreleased] - 2026-12-22 /loop Lockfile regen leg (regen green, uncommitted)
- Regenerated `bobcoin/game-server/package-lock.json` via `npm install --no-audit --no-fund` exit 0; merge tail gone, never hand-edited.
- Verified: compile exit 0 (6 warnings); test exit 0; 0 marker hits; 17 routes; 60 handlers.
- Still blocked: live crawl (approval), debate (no thread), version bump, commit/push.

## [Unreleased] - 2026-12-22 /loop Single-rotation scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:242-244,249` single rotation actions now `in Selected Piece` (scope `getSelectedRotation:2126-2128`).
- Re-verified by direct read: Tier-1 `238-254`; 17 routes; 60 handlers (24+13+23).
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Empty-rotation hint scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:2137` empty hint now `No rotations in Selected Piece yet` (scope `getSelectedPiece:2301`).
- Re-verified by direct read: Tier-1 `2134-2149`; 17 routes; 60 handlers (24+13+23).
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Rotation-overview scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:2147` overview now `Selected/Select Rotation in Selected Piece` (scope `getSelectedPiece:2301`).
- Re-verified by direct read: Tier-1 `207-254`; 17 routes; 60 handlers (24+13+23).
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Empty-slot hint leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:1632-1633` empty-slot hint now `use Save Ruleset to Slot N or Save Template to Slot N to fill`.
- Re-verified: hint + Tier-1 labels hold; routes 17; handlers 60 (24+13+23).
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Copy-history scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:1673,1790` `Copy Share Link` -> `Copy History Share Link` (both `copyRecentHistoryEntry:1684,1800`).
- Re-verified: 2 labels by search; routes 17 + handlers 60 by direct read; Edge 200, no Muse.ai tab visible.
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Clear-reward scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:235` `Clear Selected Reward Piece` -> `Clear Selected Block Reward Piece` (scope `clearSelectedBlockReward:1086` on `getSelectedBlock:1087`).
- Re-verified: `:235`; routes 17 direct-read; lattice 24 direct-read + 13/23 preserved = 60; Edge 200, no Muse.ai tab visible.
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Reward-scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:234` `Use Selected Piece as Reward` -> `Use Selected Piece as Reward for Selected Block` (scope `getSelectedBlock:1077` + `getSelectedPiece:1078`).
- Re-verified at `:234`; manifests preserved (`2.0.34`, 17 routes, 60 handlers).
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Assign-scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:232` `Assign Selected Block to Piece` -> `Assign Selected Block to Selected Piece` (scope `getSelectedBlock:1059` + `getSelectedPiece:1060`).
- Re-verified: label at `:232`; routes 17 by direct read; handlers preserved 60; `VERSION.md` `2.0.34`.
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop manifest re-verify + shell-holder path (file-only, no commit, no version bump)
- Re-verified: `VERSION.md` `2.0.34`; 17 routes; 60 handlers (24+13+23, `/simulate` excluded); Tier-1 labels hold (`:221,:233,:245-248,:1672,:1789`).
- Clock by turns (shell down for `date`); ordered path blocked: submodule sync, game-server regen, Gradle compile/test + smoke, live crawl with `[QA-AUDIT-TEST]` cleanup, debate, version/commit only on green.

## [Unreleased] - 2026-12-22 /loop History-load scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:1672,1789` `Load Ruleset` -> `Load History Ruleset` (both `loadRecentHistoryEntry`; disambiguates from slot loads).
- Re-verified by search: 2 hits, 0 bare `Load Ruleset` left; `VERSION.md` `2.0.34`.
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Piece-override scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:233` `Clear Piece Block Override` -> `Clear Selected Piece Block Override` (handler `clearSelectedPieceBlockOverride:555`).
- Re-verified by search at `:233`; manifests hold (`2.0.34`, 17 routes, 60 handlers).
- Still blocked: compile, regen, crawl, debate, version bump, commit/push (shell down).

## [Unreleased] - 2026-12-22 /loop Selected-Piece scope leg (file-only, uncommitted, unverified by build)
- Changed text-only, no logic: `CustomGameEditor:221` `Add Block Type` -> `Add New Block Type`; `:245-248` bulk rotation actions now `in Selected Piece` (scope: `getSelectedPiece()` at `:1921,1933,1975,2011`).
- Re-verified: 5 new labels present; 4x4 grid empty `TextButton:383` is live cell (text in `refreshEditorState`); 17 routes, desktop 17, mobile 5, 60 handlers hold; `VERSION.md` `2.0.34`.
- Still blocked: Gradle compile + smoke, lockfile regen, live crawl, debate, version bump, commit/push (shell down; checks could not pass).

## [Unreleased] - 2026-12-21 /loop unread-source governance (file-only, no commit)
- Verified: `IDEAS.md` Tier-2/3 hooks; `DASHBOARD.md` staging-only references; `docs/dashboard.md:29` stale vs `VERSION.md` `2.0.34`; Tier-1 Selected `:222-244`; 17 routes; desktop 17; mobile 5; 60 handlers (24+13+23); lockfile tail `:63` regen-only.
- Still blocked: shell/CDP outage; no builds/regen/crawl/debate/version/commit/push/deploy.

## [Unreleased] - 2026-12-21 /loop doc-hygiene sync (file-only, no commit)
- Fixed docs numbering + version sync; preserved 17 routes, 60 handlers, Tier-1 labels, `2.0.34`; shell-gated legs still blocked.

## [Unreleased] - 2026-12-21 /loop Add-New + checkbox leg (file-only, uncommitted, unverified by build)
- Changed text-only: `CustomGameEditor:238,241,2137` Add-explicit + hint match; `:175-202` 28 checkboxes trimmed; no logic.
- Re-verified: 17 routes; desktop 17; mobile 5 with labels; 60 handlers (24+13+23, `/simulate` excluded); `VERSION.md` `2.0.34`; Edge `:9222` 200 cache-miss with Muse tab, no debate posted.
- Still blocked: shell outage; no builds/regen/crawl/version/commit/push/deploy.

## [Unreleased] - 2026-12-21 /loop parity-fix leg (file-only, uncommitted, unverified by build)
- Changed text-only: `CustomGameEditor:215-220` preset shortcuts now `Apply <Preset>` to match catalog pattern; `:235` `Clear Selected Reward Piece`; `:254` `Clear Selected Rotation Cells`; no logic touched.
- Verified: 17 routes; desktop 17; mobile 5 with labels; 60 handlers (24+13+23, `/simulate` excluded); `VERSION.md` `2.0.34`; Edge `:9222` 200 with Muse tab present, no debate posted.
- Still blocked: shell sandbox outage; no builds/regen/crawl/version/commit/push/deploy.

## [Unreleased] - 2026-12-21 loop 29m steady-state (file-only, no commit)
- Verified by direct read: Tier-1 labels `:207-254`; 17 routes vs desktop 17; 60 handlers (24+13+23); `VERSION.md` `2.0.34`.
- Still blocked (ordered): sync; status; regen; compile/test; smoke; crawl; debate; version/commit only on green.

## [Unreleased] - 2026-12-21 Catalog/Rotation leg (file-only, unverified by build)
- Changed: catalog `Save Ruleset to Slot N`; rotation overview `Select/Selected Rotation N`, `, duplicate`, empty-state hint; text-only.
- Re-verified: 17 routes; 60 handlers (24+13+23). `VERSION.md` `2.0.34`.
- Still blocked: builds, regen, crawl, debate, commit/push (shell down).

## [Unreleased] - 2026-12-21 loop 29m re-verify (file-only, no commit)
- Verified by direct read: 17 routes; desktop 17; mobile 5 with labels; 60 handlers (24+13+23); Tier-1 Selected labels; `VERSION.md` `2.0.34`. Clock via turns (shell down).
- Still blocked (ordered): sync; status; regen; compile/test; smoke; crawl; debate; version/commit only on green.

## [Unreleased] - 2026-12-21 Block/Selected leg (file-only, unverified by build)
- Changed: `CustomGameEditor:223-231,236-237,250-253` 15 buttons now Selected-explicit; text-only.
- Re-verified: `App.jsx:38-55` 17 routes; 60 handlers (24+13+23). `VERSION.md` `2.0.34`.
- Still blocked: builds, regen, crawl, debate, commit/push (shell down).

## [Unreleased] - 2026-12-21 manifest re-verify (file-only, no commit)
- Verified by direct read: 17 routes, desktop 17, mobile 5 with labels; 60 handlers (24+13+23); Tier-1 Selected labels; `VERSION.md` `2.0.34`. Clock via turns (shell down for `date`).
- Still blocked: sync/builds/regen/crawl/debate/version/commit/push/deploy.

## [Unreleased] - 2026-12-21 Selected-qualifier leg (file-only, unverified by build)
- Changed: Scene2D `CustomGameEditor:239-244,249` explicit Selected labels for Piece/Rotation actions; text-only, no logic.
- Still blocked: Gradle compile + smoke test, version bump, commit/push (shell down; checks could not pass).

## [Unreleased] - 2026-12-21 loop pass (file-only, Edge full-list verified)
- Verified by fresh read: `App.jsx:39-55` 17 routes; `Navigation.jsx:57-107` desktop 17; `:38-43` mobile 5 Mint/Wallet/DEX/Casino + More->`/manual` with labels + `title`/`aria-label`.
- Verified by search: 60 handlers (lattice 24 + game-server 13 + supertorrent 23, `/simulate` excluded); Tier-1 `Save Ruleset to Slot 1-3` (`:207,211,213`), `Center All Rotations` (`:245`), Save hints (`:1633,1715`).
- Verified by full Edge list read: `:9222/json/list` 200 cache miss; Muse tab `74D3612A…` present, thread unknown, no debate posted, no tabs closed, no CDP listeners. Active tail only `game-server/package-lock.json:63` regen-only. `VERSION.md` `2.0.34`. Secrets names-only.
- Still blocked: shell `sandbox enforcement unavailable` (not retried); no builds, lockfile regen, live crawl, debate post, commit/push, deploy.

## [Unreleased] - 2026-12-21 doc-sync leg (file-only, no commit)
- Verified by fresh read: `App.jsx:39-55` 17 routes; `Navigation.jsx:57-107` desktop 17, `:38-43` mobile Mint/Wallet/DEX/Casino + More->`/manual` with labels + `title`/`aria-label`.
- Verified by search: 60 handlers (`go-lattice:105-129` 24 + `go-game-server:181-193` 13 + `go-supertorrent:171-193` 23, `/simulate` excluded); Tier-1 `Save Ruleset to Slot 1-3`, `Import/Share Ruleset`, `Center All Rotations`, `Copy Share Link`.
- Markers: `frontend/package-lock.json` 0 `<<<<<<<`; tail only `game-server/package-lock.json:62-63` regen-only. Edge `:9222` 200 with Muse tab `74D3612A…`. `VERSION.md` `2.0.34`. Secrets names-only.
- Still blocked: live `3001/status` probe refused by approval policy; no builds, lockfile regen, live crawl, debate post, commit/push, deploy.

## [Unreleased] - 2026-12-21 route/handler manifest re-verification (no code changes, no version bump)
- Verified by direct read: `Navigation.jsx:38-43` mobile Mint/Wallet/DEX/Casino + More->`/manual`, each with visible label + `title`/`aria-label`; `:57-107` desktop 17 links cover the `App.jsx` 17-route set.
- Verified by targeted search: `go-lattice/main.go:105-129` 24 active (`/simulate:107` commented-out excluded); `go-game-server/main.go:181-193` 13; `go-supertorrent/main.go:171-193` 23; total 60.
- Still blocked with evidence: shell `sandbox enforcement unavailable: windows_elevated setup_required`, command never started, not retried; no git/submodule sync, builds/tests, lockfile regen, Edge CDP crawl, Muse.ai debate post, commit/push, or deploy.

## [Unreleased] - 2026-12-21 file-only re-verification (no code changes, no version bump)
- Verified by direct read: `VERSION.md` stays `2.0.34`; `bobcoin/frontend/src/App.jsx:39-55` index `/` + 16 named paths = 17 routes.
- Verified by targeted search: Tier-1 `CustomGameEditor.java` explicit labels (`Save Ruleset to Slot 1-3` `:207,211,213`, `Import Ruleset` `:209`, `Share Ruleset` `:210`, `Center All Rotations` `:245`, `Normalize All Rotations` `:246`, `Delete Slot N` `:1647`, `Copy Share Link` `:1673,1790`, empty-slot Save hints `:1633,1715`; plus `Add Block Type` `:221`, `Remove Selected Block` `:222`, `Set Special Chance` `:230`, `Set Special Frequency` `:231`, `Assign Selected Block to Piece` `:232`, `Clear Piece Block Override` `:233`, `Clear Duplicate Rotations` `:247`, `Clear Empty Rotations` `:248`).
- Verified by read/search: `bobcoin/frontend/package-lock.json` 0 hits for `<<<<<<<` and 0 hits for `=======`/`>>>>>>>` (clean); `bobcoin/game-server/package-lock.json:62-63` real `=======` + `>>>>>>> 6b18069` tail stands (regen-only, never hand-edit).
- Secrets names-only: `DEPLOY.md:31` `JULES_API_KEY`; `Wallet.jsx` PASSWORD UI copy; no values copied.
- Still blocked with evidence: shell `sandbox enforcement unavailable: windows_elevated setup_required`, command never started, not retried; no git/submodule sync, builds/tests, lockfile regen, Edge CDP crawl, Muse.ai debate post, commit/push, or deploy.

## [Unreleased] - 2026-12-21 direct-read re-verification (file-only, shell not retried)
- Verified by direct read (no code changes, no version bump): `App.jsx:39-55` 17 routes; `Navigation.jsx:57-107` desktop 17, `:38-43` mobile 5 with labels + `title`/`aria-label`; `go-lattice:105-129` 24 active (`/simulate:107` commented-out excluded) + `go-game-server:181-193` 13 + `go-supertorrent:171-193` 23 = 60 handlers.
- Verified by direct read: `game-server/package-lock.json:62-63` real `=======` + `>>>>>>> 6b18069` tail (regen-only, never hand-edit); `DEPLOY.md:31` name-only; `Wallet.jsx:341,363` UI copy, no values copied; `CHANGELOG/HANDOFF/TODO/ROADMAP` `<<<<<<<` hits are prose mentions, not active markers.
- Verified follow-up by targeted search: Tier-1 `Save Ruleset to Slot 1-3`, `Import/Share Ruleset`, `Add Block Type`, `Remove Selected Block`, `Center/Normalize All Rotations`, `Clear Duplicate/Empty Rotations`, `Delete Slot N`, `Copy Share Link`; `frontend/package-lock.json` 0 hits for `<<<<<<<`/`=======`/`>>>>>>>` (clean).
- Still blocked with evidence: shell `sandbox enforcement unavailable: windows_elevated setup_required`, command never started, not retried; no git/submodule sync, builds, game-server lockfile regen, live crawl, debate post, commit/push, or deploy.

## [Unreleased] - 2026-12-21 manifest + consensus leg (file-only, shell-blocked)
- Verified by read (no code changes, no version bump): frontend 17 routes; backend 60 handlers (24 lattice + 13 game-server + 23 supertorrent); Tier-1 explicit labels re-verified; Tier-2 mobile nav labels + `More` -> `/manual` verified; sitemap absent under `bobcoin/frontend`.
- Edge `:9222/json/list` reachable; only generic `https://muse.ai/` tab present, no project-specific thread; no debate posted, no tabs closed, no CDP listeners.
- Still blocked: git/submodule sync, Gradle build/test, live crawl with `[QA-AUDIT-TEST]` payloads, commit/push (checks could not pass).

## [Unreleased] - 2026-12-21 QA sweep leg (file-only, shell-blocked)
- Verified by read: `App.jsx` 17 routes cross-checked vs desktop nav 17 links and mobile nav 5 items (Mint/Wallet/DEX/Casino/More); `go-lattice` 24 active + `go-game-server` 13 + `go-supertorrent` 23 = 60 handlers (`/simulate` commented-out, excluded).
- Verified by read: Tier-1 `Save Ruleset to Slot N`, `Previous/Next Block/Piece/Rotation`, `Import/Share Ruleset`, `Center/Normalize All Rotations` present; Tier-2 mobile labels + `title`/`aria-label` present.
- Markers: `<<<<<<<` 0 hits in bounded sweep (159 files); `>>>>>>>` 1 hit in `bobcoin/game-server/package-lock.json:62-63` (truncated `=======` + `>>>>>>> 6b18069` tail, regen-only, never hand-edit).
- Secrets: `JULES_API_KEY` confirmed name-only in `DEPLOY.md:31`; `Wallet.jsx` PASSWORD lines are UI copy, not stored secrets; no values copied.
- Still blocked: live crawl, debate post, builds, commit/push (checks could not pass).

## [2.0.34] - 2026-12-21
### Validation
- `./gradlew compileJava` ✅ (0 errors, 6 warnings; Java 21.0.12 LTS, Gradle 8.8).
- `./gradlew test` ✅ (`BUILD SUCCESSFUL in 8m 31s`; GridLogicTest + ParityTest).
- `npm run build --prefix bobcoin/frontend` ✅ (built in 2m 18s on regen'd lockfile; marker sweep 0).
- Edge CDP `:9222/json/list` reachable; Muse.ai tab present; no CDP control channel, so no live route crawl or debate post — E2E QA stays reported/unverified.
- Notes below marked "unverified by build" / "version bump deferred" describe authoring time; this 2.0.34 release supersedes them with the green checks above.
### Fixed
- `bobcoin` merge markers (file-only, unverified by build): cleared empty-side markers in `rust-lattice/src/block.rs` and `validator.rs`, collapsed identical-side markers in `frontend/src/pages/Manual.jsx`, kept both sides in `CHANGELOG.md` vitality/consensus entries, and merged nested `HANDOFF.md` sections with no dropped side (superset kept, duplicate dropped). `frontend/package-lock.json` markers left for regen via install (shell-blocked).
- Manifest leg (file-only, no code changes): source-derived route manifest (17 frontend paths, 24 go-lattice handlers, 13 go-game-server handlers) and Tier-1 parity label/disabled-state checks recorded in `HANDOFF.md`; live crawl, debate, and commit left shell-blocked.
### Changed
- Scene2D `CustomGameEditor`: merged duplicate preset-catalog builders into shared `renderPresetCatalogEntries` renderer with explicit Apply/Save labels.
- Scene2D `CustomGameEditor`: renamed abbreviated nav buttons and added dynamic grid hints plus disabled Load-slot states for empty presets (unverified by build, version bump deferred).
- Scene2D `CustomGameEditor`: empty slot rows now state how to enable (`use Save Slot N`); `shareGame` payload failures now report in `summaryLabel`. Hover tooltips closed via always-visible hints to avoid a new unverified UI dependency.
- Scene2D `CustomGameEditor`: explicit action labels (`Import Ruleset`, `Share Ruleset`, `Load Slot N`/`Delete Slot N`, `Load Ruleset`/`Copy Share Link`/`Delete Entry`) and explicit rotation buttons (`Rotation N: M cells, WxH`). Text-only change, no logic; unverified by build, version bump deferred.
- Scene2D `CustomGameEditor`: explicit save/geometry labels (`Save Ruleset to Slot N`, `Center All Rotations`, `Normalize All Rotations`, `Clear Duplicate Rotations`, `Clear Empty Rotations`, `Clear Current Rotation`, `Set Special Chance`, `Set Special Frequency`, `Clear Reward Piece`, `Clear Conversion Pairs`); empty-slot hints updated to match. Text-only, no logic; unverified by build, version bump deferred.
- Docs: added 2026-12-21 file-only gap extraction to `TODO.md`/`ROADMAP.md` (bobcoin merge markers, ROADMAP truncation, Jules-vs-bobsgame scope, Java 21 toolchain, ZK toolchain, mobile nav parity).
- `bobcoin/TODO.md`: resolved nested merge-conflict markers into clean SP1/cargo-prove, consensus-parity, service-canonical, Solana/ZK, and WASM bullets with no dropped side.
- Scene2D `CustomGameEditor`: explicit block labels (`Add Block Type`, `Remove Selected Block`, `Assign Selected Block to Piece`, `Clear Piece Block Override`). Text-only, unverified by build, version bump deferred.
- `bobcoin` mobile nav: icon-only buttons now carry visible text labels plus `title`/`aria-label`, with a `More` link to `/manual`. Text-only, unverified by build.
- Docs scope: added canonical bobsgame banners to `VISION.md`/`MEMORY.md`/`DEPLOY.md`/`ROADMAP.md`, preserving Jules content as legacy appendix; marked `Queue Telemetry: A` as truncated-superseded without guessing the ending. Text-only, unverified by build, version bump deferred.

## [2.0.33] - 2026-11-08
### Added
- Configured Gradle `test` source set to include `shared/src/test/java`, enabling automated CI and local execution of shared engine parity test suites.
- Added comprehensive unit tests for `Grid` initialization, dimensions, boundary bounds, and garbage pattern toggling in `GridLogicTest` and `ParityTest`.
- Made `Grid.getWidth()` and `Grid.getHeight()` null-safe to support standalone grid instances when running unit tests outside of full `GameLogic` runtime.
- Refactored `tools/generate_dashboard.sh` to resolve root paths dynamically and regenerate `DASHBOARD.md` cleanly without polluting submodules.

## [2.0.32] - 2026-05-01
### Added
- Implemented Polygon Lasso tool in Sprite Editor using ray-casting point-in-polygon mask generation. Added `onMouseMove` to `Brush` interface to support interactive previews.

## [2.0.31] - 2026-04-27

### Fixed
- Stabilized documentation and submodule sync loop.

## [2.0.31] - 2026-04-26

### Added
- Created `VISION.md`, `MEMORY.md`, `DEPLOY.md`, and `TODO.md` to comprehensively document project goals, observations, deployment steps, and upcoming tasks.
- Added new references for Defold, Love2D, Phaser, and `bobui` to the git submodules for feature analysis and integration.
- Updated `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `GPT.md`, `copilot-instructions.md`, and `LLM_INSTRUCTIONS.md` to point to the universal LLM instructions.

### Changed
- Bumped `VERSION.md` to `2.0.31`.

## [2.0.30] - 2026-04-06

### Added
- **Scene2D Unified Template Library:** Added a combined Scene2D library table that displays built-in templates, preset slots, and recent history entries in a single list with mixed-source badges and direct load/apply actions.

### Changed
- Refactored Scene2D table rebuilding to support mixed-source template cards.
- Bumped `VERSION.md` to `2.0.30`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.29] - 2026-04-06

### Added
- **Scene2D Template-to-Slot Shortcuts:** `CustomGameEditor.java` now lets creators save built-in templates directly into preset slots 1–3 from the Scene2D template browser without first overwriting the active draft.

### Changed
- Scene2D built-in template browsing and saved-slot authoring now connect through direct slot-save actions, making the template workflow less fragmented.
- Bumped `VERSION.md` to `2.0.29`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.28] - 2026-04-06

### Added
- **Scene2D Template Browser:** `CustomGameEditor.java` now renders a browsable preset catalog table with family summaries and one-click apply buttons for the built-in starter templates.

### Changed
- Scene2D preset browsing now surfaces family, mode, grid, gravity/lock, preview, and chain summaries directly in the editor instead of relying only on the top preset rows.
- Bumped `VERSION.md` to `2.0.28`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.27] - 2026-04-06

### Added
- **Scene2D Compact Preset Families:** `CustomGameEditor.java` now groups starter presets into clearer family rows and adds curated `Sprint Drop`, `Zen Garden`, and `Micro Stack` templates alongside the original presets.

### Changed
- Expanded preset application so the Scene2D editor now seeds gravity, lock delay, and next-piece preview counts more explicitly for each family starter.
- Bumped `VERSION.md` to `2.0.27`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.26] - 2026-04-06

### Added
- **Scene2D Saved Template Slot Summaries:** `CustomGameEditor.java` now renders compact preset-slot status rows so each in-memory slot advertises its stored ruleset name, mode, piece count, and rotation count.

### Changed
- Preset slot saves/loads now refresh a dedicated Scene2D template summary table, reducing guesswork when authoring multiple rulesets in one session.
- Bumped `VERSION.md` to `2.0.26`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.25] - 2026-04-05

### Added
- **Scene2D Conversion-Pair Editing:** `CustomGameEditor.java` now supports focused first-pass touching-block conversion authoring with add/clear conversion flows and visible conversion summaries.

### Changed
- Expanded block detail and summary reporting so conversion-pair data appears alongside reward, chain, palette, and field-effect authoring.
- Bumped `VERSION.md` to `2.0.25`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.24] - 2026-04-05

### Added
- **Scene2D Advanced Field-Effect Toggles:** `CustomGameEditor.java` now exposes engine-backed field-effect toggles for ignoring move-down gravity, removing same-color field blocks on set, and diamond-color field swaps.

### Changed
- Expanded block behavior reporting so field-wide consequences appear alongside the existing chain and reward hooks.
- Bumped `VERSION.md` to `2.0.24`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.23] - 2026-04-05

### Added
- **Scene2D Block Gameplay Hooks:** `CustomGameEditor.java` now exposes reward-piece assignment plus focused chain-behavior toggles for selected blocks, including clear-every-other-line, ignore-chain, required-in-chain, and exploding-chain-link hooks.

### Changed
- Expanded block detail and summary readouts so reward-piece and chain-behavior authoring is visible alongside the existing block palette and special-color data.
- Bumped `VERSION.md` to `2.0.23`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.22] - 2026-04-05

### Added
- **Scene2D Richer Block Color Set Editing:** `CustomGameEditor.java` now adds palette color growth/shrink controls and surfaces the full authored palette in the block detail readout.

### Changed
- Reused the current primary color as the palette-source color for new palette entries, keeping Scene2D color-set editing simple and coherent with the existing dialog-driven UI.
- Bumped `VERSION.md` to `2.0.22`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.21] - 2026-04-05

### Added
- **Scene2D Deeper Block Rule Editing:** `CustomGameEditor.java` now exposes a focused second-pass block authoring set with special color, special chance/frequency, flashing special, match-any-color, and counter-type controls.

### Changed
- Expanded block detail readouts so authored special behavior is visible alongside color and usage data.
- Bumped `VERSION.md` to `2.0.21`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.20] - 2026-04-05

### Added
- **Scene2D Block Type / Color Controls:** `CustomGameEditor.java` now exposes a focused first-pass block authoring workflow with block navigation, rename/color editing, normal/garbage/filler usage toggles, and block override assignment for the selected piece.

### Changed
- Bumped `VERSION.md` to `2.0.20`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.19] - 2026-04-05

### Added
- **Scene2D Recent Action Breadcrumbs:** `CustomGameEditor.java` now shows a bounded recent-action panel that tracks meaningful authoring operations like presets, imports, shares, piece/rotation edits, and cleanup helpers.

### Changed
- Kept the breadcrumb feed intentionally focused on meaningful edits rather than noisy navigation clicks, making it useful as lightweight workflow memory without pretending to be full undo.
- Bumped `VERSION.md` to `2.0.19`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.18] - 2026-04-05

### Added
- **Scene2D Center-All Helper:** `CustomGameEditor.java` now provides a one-click helper to center every rotation in the selected piece, making full-set layout cleanup faster after import, duplication, and normalize-all passes.

### Changed
- Reused a shared centering helper so single-rotation and full-set centering follow the same geometry logic.
- Bumped `VERSION.md` to `2.0.18`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.17] - 2026-04-05

### Added
- **Scene2D Recent Share / Import History:** `CustomGameEditor.java` now adds Scene2D import/share entry points plus a bounded recent-history list with quick load/copy actions.

### Changed
- Share flow now copies to the system clipboard when available and falls back to a manual-copy string dialog when clipboard access is unavailable.
- Bumped `VERSION.md` to `2.0.17`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.16] - 2026-04-05

### Added
- **Scene2D Empty Rotation Cleanup:** `CustomGameEditor.java` now provides a one-click helper to remove empty rotations after confirmation, improving cleanup after experimentation and duplication.

### Changed
- Bumped `VERSION.md` to `2.0.16`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.15] - 2026-04-05

### Added
- **Scene2D Normalize-All Helper:** `CustomGameEditor.java` now provides a one-click helper to normalize every rotation in the selected piece, making full-set cleanup much faster.

### Changed
- Bumped `VERSION.md` to `2.0.15`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.14] - 2026-04-05

### Added
- **Scene2D Duplicate Cleanup Helper:** `CustomGameEditor.java` now provides a one-click duplicate-rotation cleanup action that removes redundant rotations after confirmation.

### Changed
- Bumped `VERSION.md` to `2.0.14`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.13] - 2026-04-05

### Added
- **Scene2D Normalize / Center Helpers:** `CustomGameEditor.java` now provides one-click normalize and center helpers for the current rotation, making custom piece cleanup much faster.

### Changed
- Bumped `VERSION.md` to `2.0.13`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.12] - 2026-04-05

### Added
- **Scene2D Symmetry & Duplicate Hints:** `CustomGameEditor.java` now reports current-rotation symmetry and highlights duplicate rotations in the rotation overview, giving authors direct feedback about redundant states.

### Changed
- Bumped `VERSION.md` to `2.0.12`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.11] - 2026-04-05

### Added
- **Scene2D Rotation Analytics:** `CustomGameEditor.java` now reports current rotation bounding-box size plus unique-vs-duplicate rotation counts for the selected piece, and the rotation overview buttons include bounding-box information.

### Changed
- Bumped `VERSION.md` to `2.0.11`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.10] - 2026-04-05

### Added
- **Scene2D Preset Shortcut Buttons:** `CustomGameEditor.java` now includes one-click Classic Drop, Cascade Puzzle, and Stack Arcade preset buttons layered on top of the in-session preset-slot workflow.

### Changed
- Bumped `VERSION.md` to `2.0.10`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.9] - 2026-04-05

### Added
- **Scene2D Preset Slots:** `CustomGameEditor.java` now supports quick in-session preset save/load slots using deep-cloned `GameType` snapshots, enabling fast iteration without replacing the active draft permanently.

### Changed
- Bumped `VERSION.md` to `2.0.9`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.8] - 2026-04-05

### Added
- **Scene2D Movement / Randomizer Toggles:** `CustomGameEditor.java` now exposes Scene2D checkboxes for next-piece preview, hold piece, bag randomizer, hard-drop punch-through, and multiple kick/movement options.

### Changed
- The Java editor summary now includes enabled movement/randomizer rules together with the earlier advanced rule set.
- Bumped `VERSION.md` to `2.0.8`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.7] - 2026-04-05

### Added
- **Scene2D Advanced Rule Toggles:** `CustomGameEditor.java` now exposes Scene2D checkboxes for cascade gravity, disconnected-only gravity, row/column/diagonal chain checks, and recursive chain search.

### Changed
- The Java editor summary now reports enabled advanced rules explicitly.
- Bumped `VERSION.md` to `2.0.7`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.6] - 2026-04-05

### Added
- **Scene2D Rotation Overview:** `CustomGameEditor.java` now builds a clickable rotation overview strip with per-rotation occupied-cell counts, allowing direct selection instead of only cycling next/previous.

### Changed
- Bumped `VERSION.md` to `2.0.6`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.5] - 2026-04-05

### Added
- **Scene2D Duplication Workflow:** `CustomGameEditor.java` now supports duplicating the selected piece and duplicating the selected rotation, making iterative ruleset authoring much faster.

### Changed
- Bumped `VERSION.md` to `2.0.5`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.4] - 2026-04-05

### Changed
- **Safer Scene2D Deletes:** Piece and rotation removals in `CustomGameEditor.java` now go through `Scene2DYesNoDialog` confirmations instead of deleting immediately.
- Bumped `VERSION.md` to `2.0.4`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.3] - 2026-04-05

### Added
- **Scene2D Delete Controls:** `CustomGameEditor.java` now supports removing the selected piece and removing the selected rotation, extending the Scene2D editor beyond pure additive editing.

### Changed
- **Editor Guardrails:** Grid buttons are disabled when no piece is selected, and the editor now recovers selection cleanly after deleting a piece or rotation.
- Bumped `VERSION.md` to `2.0.3`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.2] - 2026-04-05

### Fixed
- **nD Puzzle Bootstrap:** `NDPuzzleGame.java` now constructs `GameLogic` with a local `GameManager`/`Room` context, assigns the active `PuzzlePlayer`, and calls `update(0, 1)` with the modern signature.
- **TWL/LWJGL Input Bridge:** Added a tracked parent-repo override at `src/main/java/de/matthiasmann/twl/input/lwjgl/LWJGLInput.java` plus a Gradle exclude for the conflicting nested-submodule source file, avoiding the compile-time API drift that previously broke `compileJava`.

### Changed
- Bumped `VERSION.md` to `2.0.2`.

### Validation
- `./gradlew compileJava` ✅

## [2.0.1] - 2026-04-05

### Added
- **Scene2D Custom Piece Editing:** `CustomGameEditor.java` now maintains a live `GameType`, supports adding piece types and rotations, and exposes an interactive 4x4 rotation grid for sketching custom puzzle pieces.
- **Editor Summary Feedback:** Added current piece / rotation labels plus a summary line showing grid, mode, piece count, rotation count, and filled-cell count for the active rotation.

### Changed
- Bumped `VERSION.md` to `2.0.1`.
- The Scene2D custom editor now serves as a real editing surface instead of placeholder buttons.

### Validation
- `./gradlew compileJava` still fails, but the remaining failures are pre-existing and unrelated to this editor change:
  - `NDPuzzleGame.java` constructor/update mismatch with `GameLogic`
  - `libs/twl-lwjgl3` `GUI` API mismatches (`handleKey`, `handleMouse`, `handleMouseWheel`)


## [0.1.7] - 2026-02-07

### Fixed
- **Submodules**: Fixed `libs/aseprite-file` submodule pointer to a valid commit (`06b6189`) as the previous one was missing on the remote, causing clone failures.

## [0.1.6] - 2026-02-03

### Changed
- **Maintenance**: Automated cleanup and merge of feature branches.
- **Submodules**: Removed broken `GeoIP2-java` submodule.

## [0.1.5] - 2025-12-27

### Changed
- **Submodules**: Updated all submodules to latest upstream versions and merged upstream changes.
- **Dashboard**: Updated `docs/dashboard.md` with latest submodule status and project structure explanation.
- **Maintenance**: Merged all feature branches into `main` and ensured clean state.

## [0.1.4] - 2025-12-27

### Changed
- **Environment**: Standardized development environment on Java 21 to resolve Gradle 8.8 compatibility issues.
- **Documentation**: Consolidated and updated `LLM_INSTRUCTIONS.md` to serve as the single source of truth for all AI models.
- **Documentation**: Updated `docs/dashboard.md` with current submodule hashes and build status.

## [0.1.3] - 2025-12-26

### Added
- **Project Merging**: Implemented full project merging capabilities. Users can now merge maps, tilesets, palettes, sprites, and other data from another project zip file into the current project.
- **Documentation**: Updated `LLM_INSTRUCTIONS.md` with strict versioning protocols.
- **Dashboard**: Updated `docs/dashboard.md` with latest submodule status.

### Changed
- **Submodules**: Updated all submodules to latest upstream versions.
- **Branches**: Merged all local feature branches into `main`.
- **Versioning**: Incremented version to 0.1.3.

## [0.1.2] - 2025-12-25

### Added
- **Import Image to Tileset**: New feature in `Tileset Tools` menu allowing users to import BMP/PNG images directly into the tileset. Supports appending or overwriting, and automatically matches or adds colors to the palette.
- **Pattern Fill**: `MapCanvas` now supports filling a selection with a pattern from the tileset selection (tiling).
- **Random Sprite Export**: Added "Export Random Sprites" to Sprite Editor to export sprites marked as random.
- **Grid Layout**: Sprite Editor now displays frames in a responsive grid layout instead of a single line.
- **Palette Synchronization**: Implemented synchronized sorting and color addition across all tileset palettes to maintain consistency when modifying the master palette.

### Changed
- **Optimized Redo**: Improved performance of the Redo operation in `MapCanvas`.
- **Documentation**: Updated `dashboard.md`, `LLM_INSTRUCTIONS.md`, and `ROADMAP.md`.
- **Versioning**: Project now references `VERSION.md`.

### Fixed
- Fixed `GameSave.java` compilation errors (previous session).
- Fixed `SEFrameCanvas` painting logic.

## [0.1.1] - 2025-12-25

### Fixed
- Resolved compilation errors in `GameSave.java` by removing duplicate methods and fixing structure.
- Fixed duplicate field definitions in `CustomGameEditor.java`.
- Fixed missing method calls in `GLUtils.java` by correcting `BitmapFont` import.
- Fixed missing variables in `GameLogic.java`.

## [0.1.0] - 2025-12-25

### Added
- `docs/dashboard.md`: Project dashboard with submodule status and structure explanation.
- `VERSION.md`: Single source of truth for project version.
- `LLM_INSTRUCTIONS.md`: Unified instructions for AI assistants.

### Changed
- Merged feature branches:
    - `modernize-codebase-final-polish`
    - `modernize-codebase-polish`
    - `modernize-codebase-polish-2`
    - `modernize-java-project-part-2`
    - `new-feature-branch`
- Updated all submodules to latest upstream versions.
- Fixed `cpp_repo` submodule issue.
