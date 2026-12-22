# Course Foundry hardening report

**Audience:** external engineering review  
**Date:** 22 December 2026  
**Repository:** `daniele-cleri/course-foundry`  
**Branch:** `cursor/course-foundry-sync-hardening-7c4d`  
**Pull request:** #1  
**Platform name:** Course Foundry  
**Default course / front-end:** Imparare a Tavola (`it-a1`)

This report is self-contained. It follows Section 8 of the 22 December 2026 architecture handoff. Tests use synthetic fixtures only. No live learner files, passwords, or tokens are included.

## 1. Assessment

### Commit and environment

| Item | Value |
| --- | --- |
| Baseline commit | `4617f41` on `cursor/bouwblok-study-e23c` |
| Current delivery commit | tip of `cursor/course-foundry-sync-hardening-7c4d` |
| Hardening commit before recovery / Phase 3 | `fdcaf95` |
| Node | `v22.24.0` |
| npm | `10.9.9` |
| Vitest | `3.2.7` |
| Playwright | `1.66.1` |
| Preview | `http://127.0.0.1:4173/imparare-a-tavola/` |
| Service worker | `imparare-a-tavola-v11` in source, build, and live Pages |

### Commands

```bash
npx tsc --noEmit
npx vitest run
npm run build
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4173/imparare-a-tavola/ npx playwright test
```

### Baseline versus final

| Check | Baseline (`4617f41`) | After this delivery |
| --- | --- | --- |
| Typecheck | Passed | Passed |
| Unit tests | 17 files, 55 passed | 20 files, 77 passed |
| Production build | Flat `dist/`, cache v11 | Flat `dist/`, cache v11 |
| Playwright desktop + mobile | 2 passed | 2 passed |

ARCHITECTURE.md at baseline reported 14 files / 45 tests. The actual baseline on this branch was 17 / 55.

### Observed versus assumed

Observed in code and synthetic reproductions:

- `resolveCourse` and `normalizeState` rewrote unknown course ids to `it-a1`.
- `openEnvelope` normalized before any UI warning.
- `saveEncryptedProgress` fetched a fresh SHA, then PUT. A 409 asked the learner to retry, which would attach a new SHA to the same stale body.
- Sign-in kept the copy with more attempts and did not merge divergent histories.
- `resolveSyncToken` fell back to global `tavola-gh-token`.
- New attempts used `${item.key}-${results.length}`.
- The architecture diagram labeled the service worker v9; the real cache is v11.

Assumed, and not live-tested: production GitHub token scopes, live Pages publish, and the unpublished contents of Laleh’s encrypted profile. The published envelope format was treated as `imparare-a-tavola-enc-v1` from earlier documentation. This pass did not decrypt live data.

## 2. Verified findings

| Finding | Status | File and function | Impact | Next step taken |
| --- | --- | --- | --- | --- |
| Unknown / malformed `courseId` rewritten to Italian | Confirmed | `src/courses/registry.ts` `resolveCourse`; `src/services/storage.ts` `normalizeState`; `src/services/crypto.ts` `openEnvelope` | Silent course conversion and later overwrite | `inspectProfile` fails closed; recovery copy kept |
| Future schema and unknown fields dropped | Confirmed | `normalizeState` | Newer clients could lose fields | Schema gate plus extras / `courses` preservation |
| PUT used a freshly fetched SHA | Confirmed | `src/services/github.ts` `saveEncryptedProgress` | Stale snapshot could overwrite remote | Caller base SHA; 409 reconcile |
| Sign-in chose the larger attempt count | Confirmed | `src/services/auth.ts` `compareLearningProgress` | Divergent answers or settings could disappear | Per-course merge or conflict |
| Global token fallback | Confirmed | `src/services/sync.ts` `resolveSyncToken`; `src/ui/login.tsx` | Shared browser could reuse another learner’s token | Lookup-scoped tokens |
| Session-key attempt ids | Confirmed | `src/ui/App.tsx` `submit` | Two devices could mint the same id | `crypto.randomUUID()` for new attempts |
| Backup omitted `syncToken` | Already handled | `serializeBackup` | Credentials stayed out of routine exports | Kept; backups now also carry lesson position |
| Wrong password vs network failure | Partly handled | `signIn` | Missing profile used the invalid-login message | Distinct absent / network / damaged / unsupported codes |
| Service worker v9 vs v11 | Confirmed mismatch | `ARCHITECTURE.md` diagram vs `public/sw.js` | Docs drift | Docs corrected to v11 |
| Single-course profile | Confirmed | `AppState` | Switching courses would overwrite the only history | Schema 4 `courses` map |
| Password / token / backup recovery | Product requirement | Profile, login, `scripts/recover-user.mjs` | A reset or forgotten password could strand a learner | In-app recovery plus CLI |

## 3. A1–A7 decisions

| ID | Decision | Remaining product choice |
| --- | --- | --- |
| A1 Audience | Private single-owner / small trusted deployment. Keep GitHub Pages + Contents API. No new backend. | If independent learners must not share write access, add per-user storage or a small ownership service later. |
| A2 Sign-in | Clean device fetches the published encrypted file or Contents API, then decrypts with the password. Write token may live in encrypted `syncToken`. | Password loss without a backup or old password still cannot open ciphertext. |
| A3 Conflicts | Automatic merge of distinct attempt ids, per course. Unsafe divergence keeps both encrypted copies. | Whether a coach UI for manual conflict resolution is needed. |
| A4 Compatibility | Envelope v1 unchanged. Schema 3 and `provision-user.mjs` still open. Schema 4 adds `courses`. Recovery copy before migration. | How long old cached apps that reject schema 4 should remain in the wild. |
| A5 Course model | Active `courseId` plus per-course progress. Switching retains attempts, placement, lesson position, weights, and derived achievements. | When to ship a real second production pack. Fixture packs are test-only. |
| A6 Learning | Out of scope. Scheduler and `it-a1` content unchanged. | Phase 4 delayed-review pilot. |
| A7 Operations | Static relative Pages build. Encrypted `localStorage`. | IndexedDB or another store only if measured profile size requires it. |

## 4. Changes by phase

### Phase 1A — Safe profile loading

- **Files:** `src/services/profile.ts`, `crypto.ts`, `auth.ts`, `registry.ts`, `login.tsx`
- **Behavior:** Italian default only for recognized legacy payloads with no course id. Unknown packs, malformed ids, and future schemas keep original bytes and suppress PUT.
- **Tests:** T01, T02
- **Rollback:** revert those files; old `normalizeState` default returns.

### Phase 1B — Conflict-safe sync

- **Files:** `github.ts`, `sync.ts`, `merge.ts`, `pending.ts`, `App.tsx`
- **Behavior:** per-profile queue, last common SHA, 409 reconcile, visible sync states.
- **Tests:** T03, T04, T05
- **Rollback:** revert sync/github/merge; saves return to fresh-SHA PUT.

### Phase 1C — Credential isolation

- **Files:** `credentials.ts`, `github.ts`, `login.tsx`, `App.tsx`
- **Behavior:** tokens scoped by lookup id. Legacy global token reused only for the bound owner.
- **Tests:** T07
- **Rollback:** restore global `tavola-gh-token` reads.

### Phase 2A — Reversible data contract

- **Files:** `profile.ts`, `crypto.ts`, `auth.ts`, `provision-user.mjs`
- **Behavior:** envelope unchanged. Schema 3 still readable. Recovery copy before rewrite. Migration is idempotent.
- **Tests:** T01, T08
- **Rollback:** keep recovery copies; previous app can still read schema 3 files that were never rewritten.

### Phase 2B — Reliable sync

- **Files:** `App.tsx`, `merge.ts`, `pending.ts`, `sync.ts`
- **Behavior:** UUID attempt ids, union merge, durable encrypted pending uploads, bounded retries, generation checks.
- **Tests:** T03, T05, T06
- **Rollback:** revert pending/sync; local cache remains encrypted.

### Phase 3 — Multi-course profile

- **Files:** `types.ts`, `storage.ts`, `courseProgress.ts`, `profile.ts`, `crypto.ts`, `merge.ts`, `App.tsx`
- **Behavior:** schema 4 writes active `courseId` plus `courses[courseId]`. Top-level fields remain a mirror of the active course so older readers of the active slice still see progress. Switching snapshots the current course and restores the target. `it-a1` content and scheduler rules are unchanged. Production still registers only `it-a1`; T09 registers synthetic `it-a2` and `es-a1` packs.
- **Tests:** T09
- **Rollback:** schema 4 files need this app or a recovery copy. Unmigrated schema 3 / provisioned files still open. Restore `imparare-enc-recovery-<lookupId>` if a migration must be undone.

### Account recovery

- **Files:** `recovery.ts`, `storage.ts`, `App.tsx`, `login.tsx`, `scripts/recover-user.mjs`, `tests/recovery.test.ts`
- **Behavior:** signed-in password change and token rotation; login restore from backup with a new password; CLI password reset and backup re-key. Secrets are not logged.
- **Tests:** `tests/recovery.test.ts`
- **Sign-in rule after a local password change:** if a local encrypted cache exists and does not open with the entered password, sign-in fails even if an older published remote copy still opens with the previous password.
- **Rollback:** revert recovery UI/CLI. Existing envelopes remain valid.

## 5. Acceptance matrix

| ID | Test location | Result |
| --- | --- | --- |
| T01 | `tests/regression-matrix.test.ts` — legacy Italian payload | Passed |
| T02 | `tests/regression-matrix.test.ts` — unknown pack / future schema | Passed |
| T03 | `tests/regression-matrix.test.ts` — 100+20+15 merge | Passed |
| T04 | `tests/regression-matrix.test.ts` — settings divergence and reset epoch | Passed |
| T05 | `tests/regression-matrix.test.ts` — overlapping save and 409 | Passed |
| T06 | `tests/regression-matrix.test.ts` — pending upload and account isolation | Passed |
| T07 | `tests/regression-matrix.test.ts` — token switch, wrong password, backup | Passed |
| T08 | `tests/regression-matrix.test.ts` — migration recovery and extras | Passed |
| T09 | `tests/t09-multicourse.test.ts` — A1 → A2 → A1 and Spanish overlapping ids | Passed |
| T10 | `e2e/smoke.spec.ts` — desktop 1280×800 and mobile 390×844 | Passed |
| Recovery | `tests/recovery.test.ts` — password, token, backup, CLI | Passed |

T10 covers sign-in, Progress, shuffled choices, Hear it, Finish lesson, automatic save, continue, reload, and logout restore. Weekly report, coach import, and completed-course behavior remain covered by existing unit tests (`weekly`, `lessons`, `progression`) rather than the smoke path.

## 6. Architecture summary

Course Foundry is the platform. Imparare a Tavola is the Italian A1 pack and front-end.

Data flow:

1. Sign-in fetches the encrypted profile, inspects schema and course, and migrates schema 3 / legacy Italian payloads into schema 4 with a recovery copy.
2. The active course’s progress is mirrored at the top level for the engine and UI. Other courses stay in `courses`.
3. Saves encrypt the captured `courses` map, write the local cache, and PUT with the last common SHA.
4. Password change, token rotation, and backup restore re-encrypt after keeping the previous bytes.

Envelope: `imparare-a-tavola-enc-v1`, PBKDF2-SHA256 310000, AES-256-GCM.  
Learner schema: 4 current, 3 accepted.  
Course content version: independent of both.

## 7. Remaining limitations

- Live token rotation and real learner files (`data/users/`) were not modified. The combined hardened + `it-a1` v1.1.0 build was published to GitHub Pages as `v12` after passing the read-only live profile check (see Section 9).
- Production still ships only the `it-a1` pack. Multi-course switching appears when more than one pack is registered.
- An old cached app that only understands schema 3 will refuse a schema 4 file and keep the bytes; it will not silently rewrite them.
- Shared GitHub write tokens still share the data repository.
- Ciphertext alone cannot recover a forgotten password.
- Phase 4 learning experiments were not started.

## 8. Rollback

1. Keep `imparare-enc-recovery-<lookupId>` and any downloaded `.enc.json`.
2. Revert the PR branch if the current app must be withdrawn.
3. Schema 3 and provisioned files remain readable by the previous hardening commit `fdcaf95` only if they were not rewritten as schema 4. After a schema 4 rewrite, use this app or re-key from a backup with `scripts/recover-user.mjs`.
---

## 9. Part 2 delivery: `it-a1` v1.1.0 course pack (PR #2), live profile verification, and `v12` production publish

After PR #1 (Phases 0–3 hardening + account recovery) merged into `cursor/bouwblok-study-e23c`, a second PR integrated the updated `it-a1` v1.1.0 drop-in course pack, bumped the service worker cache to `v12`, and was verified against the live learner profile before publishing to GitHub Pages.

- **PR #2:** `daniele-cleri/course-foundry` PR #2 (`cursor/it-a1-v110-pack-dec6` → `cursor/bouwblok-study-e23c`, tip `9d235173`, +6986/−2640 across 33 files)
- **Course pack (`src/courses/it-a1/course-pack.json`):**
  - `courseId: "it-a1"`, `version: "1.1.0"`, 8 units, 18 skills (including `gr-time-qty` and `gr-prepositions`), 12 placement items, 288 lesson items (300 items total), `defaultDailyGoal: 12`.
  - **Item ID continuity:** 288/288 lesson IDs and 12/12 placement IDs preserved (0 added, 0 renamed, 0 removed). Content refinements: 12 updated prompts, 46 skill reassignments, 2 unit moves (`ph-ordering-59` → unit 1, `ph-ordering-65` → unit 8), and `diag-1` recategorized to grammar.
- **Course-agnostic engine & UI support:**
  - `gradingConfig.accentMismatchBehavior: "accept_with_hint"` — typed answers matching after case, whitespace, trailing punctuation, and diacritic normalization are marked correct and display the exact accented spelling hint (e.g., typing `La cucina e grande.` passes with hint **La cucina è grande.**).
  - `audioConfig.clozeBehavior: "play_hearItAfter_only"` — cloze items with `hearIt: null` hide pre-answer TTS (avoiding broken comma pauses on blanks) and expose `hearItAfter` after submission.
- **Documentation & service worker:**
  - `IT-A1-COURSE.md` regenerated from v1.1.0 (all 300 items).
  - `public/sw.js` and `ARCHITECTURE.md` updated to cache name `imparare-a-tavola-v12`.

### Final test & preview verification (PR #2 tip `9d235173`)

| Check | Result |
| --- | --- |
| `npx tsc --noEmit` | Passed |
| `npx vitest run` | **22 files, 82 tests passed** (T01–T09, recovery, v1.1.0 pack, accent hints, cloze audio) |
| `npm run build` | Passed (`dist/sw.js` serves `imparare-a-tavola-v12`) |
| Playwright desktop (1280×800) + mobile (390×844) | **2 passed** |
| Preview UI verification | Cloze hides Hear it pre-answer and shows it post-answer; accent mismatch accepted with exact accented hint; password change, token rotate/clear, old-password rejection on local cache, and backup restore to Lesson 5 verified |

### Read-only verification against live learner profile (pre-publish gate)

Before publishing to GitHub Pages, the live encrypted profile (`data/users/0e45ee3f8fef661a295ebad2.enc.json`) was fetched and checked read-only (no secrets or PII logged, temp copy deleted):

- **File:** 122,086 bytes, SHA-256 `bdd950563d1588282febdea137ecba98a2aad9ad280e8ae5fbe704ce3fbce71a`
- **Decryption:** Passed cleanly (`imparare-a-tavola-enc-v1`, schema v3, `courseId: "it-a1"`, encrypted `syncToken` present inside profile)
- **Progress snapshot:** 488 attempts, 34 lessons completed
- **ID continuity against v1.1.0:** **279 / 279** unique attempted `exerciseId`s exist in v1.1.0 (0 missing / orphaned)

### Live GitHub Pages deployment (`attila16881/imparare-a-tavola`, `main`)

Published via GitHub Contents API without touching `data/users/`:

| File | Result | Commit |
| --- | --- | --- |
| `index.html` | Updated | `71521c8dac29050f9d667941bc3105428deba925` |
| `sw.js` | Updated (`imparare-a-tavola-v12`) | `4db94086d049c13fd37c74895f43439952888c88` |
| `ARCHITECTURE.md` | Updated | `f321eba55943212f4068956b1a9527a2122cbe34` |
| `manifest.webmanifest`, `favicon.svg`, `icon.svg` | Unchanged (skipped) | — |

**Post-deploy live checks:**
- All 6 endpoints return **HTTP 200**: `/`, `sw.js`, `manifest.webmanifest`, `favicon.svg`, `icon.svg`, `data/users/0e45ee3f8fef661a295ebad2.enc.json`.
- `sw.js` serves `imparare-a-tavola-v12`.
- `data/users/0e45ee3f8fef661a295ebad2.enc.json` is byte-for-byte unchanged (122,086 bytes, SHA-256 `bdd95056…e71a`).

## 10. Suggested focus areas for external review

1. **Schema v3 → v4 migration & rollback edge cases:** Verify whether any multi-device scenario with one device on an older cached schema-3 build and another already migrated to schema 4 needs additional user messaging beyond the current refuse-and-keep-bytes guard.
2. **Conflict resolution UX:** Review whether the current automatic union-merge rules (attempts by UUID + `historyEpoch` reset guard) vs explicit conflict retention (divergent settings, placement, or in-progress lessons) cover all realistic two-device workflows.
3. **Recovery flow gaps:** Check the local-cache password-change guard (rejects old password locally, while a clean device can still open an older remote file until the re-encrypted profile syncs) and whether any extra prompt is useful when changing passwords offline.
4. **Next phase (Phase 4 — retention & learning policy):** Ready to scope separately now that platform sync, recovery, multi-course storage, and `it-a1` v1.1.0 are live and verified.
