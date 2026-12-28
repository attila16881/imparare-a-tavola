# Course Foundry architecture

## 1. Executive summary

**Course Foundry** is the shared learning platform: React UI shell, course-pack registry, learning engine, encrypted learner profiles, and GitHub Contents API sync. **Imparare a Tavola** is the themed Italian A1 front-end and the default course pack `it-a1`. Other languages or CEFR levels can be added as packs without renaming the platform.

This document describes the verified implementation after the Phase 0–2B hardening pass, the v13 through v13.6 reliability releases, the `it-a1` v2.0.0 course extension, the v14.1 reliability fix, and the v14.2 English-comprehension grading update. Safe profile loading, conflict-aware sync, credential isolation, a reversible data contract, durable pending uploads, write blocks on unreadable or disputed remotes, and coherent backup snapshots stay in place. Course content is now the 12-unit / 432-item `it-a1` v2.0.0 pack. Accent-hint grading is unchanged. Target-language typed answers stay strict.

### Platform versus course

| Name | Role |
| --- | --- |
| Course Foundry | Platform, services, engine, hosting model, and architecture |
| Imparare a Tavola | Italian A1 course pack, product title, and GitHub Pages front-end |
| `it-a1` | Default course id for recognized legacy payloads with no `courseId` |

### What stayed backward-compatible

- Encrypted profiles still use envelope `imparare-a-tavola-enc-v1`, PBKDF2-SHA256 with 310,000 iterations, and AES-256-GCM.
- `scripts/provision-user.mjs` still creates and verifies that envelope. External decryptors that understand the current envelope continue to work.
- A payload with no `courseId` opens as `it-a1` only when it is a recognized legacy input: the schema is absent or older than 4. Schema 4 with a missing or null `courseId` fails closed. Attempts, weights, lesson counts, and `syncToken` are preserved on recognized legacy payloads.
- Learner schema version `4` is current. Schema `3` and `scripts/provision-user.mjs` still open. Envelope format, learner schema, and course content versions are independent. Schema 4 stores an active `courseId` plus a `courses` map.
- The deployment model stays static GitHub Pages plus the GitHub Contents API. No new backend server was added.

### Hardening outcomes

- Unknown packs, malformed course ids, and future schemas are not rewritten as Italian. The original encrypted bytes are kept, remote overwrite is suppressed, and the learner sees a recovery path.
- Sign-in distinguishes invalid credentials, a missing profile, a damaged envelope, a network failure, and an unsupported profile.
- Saves are serialized per profile, PUT with the last common SHA, and reconcile on 409 instead of attaching a fresh SHA to a stale snapshot.
- New attempts receive immutable unique ids. Distinct attempts merge; unsafe divergence keeps both encrypted copies.
- Browser tokens are scoped to a lookup id so a second account on the same browser does not inherit the first account’s credential.
- Pending uploads persist as encrypted envelopes, resume after restart, retry a bounded number of times, and cannot mark newer work synchronized when an older upload finishes late.

Published learner envelopes remain `imparare-a-tavola-enc-v1`. This pass did not decrypt live learner data. Assessment used synthetic fixtures only.

## 2. Project architecture diagram

```mermaid
flowchart TB
  subgraph ui [UI]
    Login[Login]
    App[App shell]
    Progress[Progress / Report / Profile]
    Recovery[Recovery and conflict]
  end

  subgraph engine [Learning engine]
    Session[Lesson session]
    Scheduler[Scheduler and mistake cap]
    Shuffle[Option shuffle]
    SpeechResolve[Speech resolver]
    Placement[Placement]
    Weekly[Mastery and weekly report]
    Journey[Rank / milestone / badge wrappers]
  end

  subgraph courses [Course registry and packs]
    Registry[Course registry]
    ItA1[it-a1 pack / Imparare a Tavola]
    Other[Future pack]
  end

  subgraph services [Data, crypto, sync, speech, offline]
    Profile[Inspect and migrate profile]
    Storage[Normalize and local cache]
    Crypto[PBKDF2 + AES-GCM]
    Auth[Sign-in merge]
    Merge[Per-field reconcile]
    GitHub[GitHub Contents API]
    Pending[Pending upload store]
    Speech[Web Speech adapter]
    SW[Service worker v14]
  end

  Login --> Auth
  App --> Session
  App --> Placement
  App --> Weekly
  Progress --> Journey
  Recovery --> Auth
  Session --> Scheduler
  Session --> Registry
  Scheduler --> Shuffle
  App --> SpeechResolve
  SpeechResolve --> Speech
  Placement --> Registry
  Weekly --> Registry
  Journey --> Registry
  Registry --> ItA1
  Registry --> Other
  Auth --> Crypto
  Auth --> GitHub
  Auth --> Profile
  Auth --> Merge
  Profile --> Storage
  App --> Crypto
  App --> Pending
  App --> GitHub
  App --> SW
```

### Data and sync lifecycle

```mermaid
sequenceDiagram
  participant Learner
  participant UI
  participant Auth
  participant Crypto
  participant Local as Encrypted local cache
  participant Remote as GitHub data/users
  participant Engine

  Learner->>UI: Email and password
  UI->>Auth: signIn
  Auth->>Remote: GET lookupId.enc.json and SHA
  Auth->>Local: Read imparare-enc-lookupId
  Auth->>Crypto: Decrypt both copies
  Auth->>Auth: Inspect course and schema
  alt unsupported profile
    Auth->>Local: Keep original encrypted bytes
    Auth-->>UI: Recovery path, no PUT
  else readable copies
    Auth->>Auth: Merge distinct attempts or keep both copies
    Auth->>Crypto: Re-encrypt only a validated result
    Auth->>Local: Write encrypted cache
    Auth->>Engine: withCurrentLesson
    Engine-->>UI: Active course and lesson
  end
  Learner->>UI: Finish lesson
  UI->>Crypto: Encrypt updated state
  UI->>Local: Save encrypted cache
  UI->>Remote: PUT with last common SHA
  alt 409
    UI->>Remote: Fetch and reconcile
  end
```

## 3. New project directory structure

```text
.
├── ARCHITECTURE.md              This document
├── index.html                   First-paint shell for the default course
├── public/
│   ├── sw.js                    Offline cache, imparare-a-tavola-v14-2
│   ├── manifest.webmanifest
│   ├── favicon.svg
│   └── icon.svg
├── scripts/
│   ├── provision-user.mjs       Creates or updates an encrypted profile
│   └── recover-user.mjs         Resets a password or re-keys a backup
├── docs/
│   ├── COURSE-FOUNDRY-HARDENING-REPORT.md
│   └── COURSE-FOUNDRY-V13-RELIABILITY-REPORT.md
├── src/
│   ├── main.tsx                 Boots the UI and registers the service worker
│   ├── types.ts                 Learner state, exercises, placement records
│   ├── courses/
│   │   ├── types.ts             CoursePack contract
│   │   ├── registry.ts          registerCourse, findCourse, resolveCourse
│   │   └── it-a1/               Imparare a Tavola Italian A1 pack
│   ├── engine/                  Language-agnostic learning engine
│   ├── services/
│   │   ├── crypto.ts            Envelope, PBKDF2-SHA256 310k, AES-256-GCM
│   │   ├── codec.ts             Base64 and timing-safe compare
│   │   ├── profile.ts           Safe inspect, legacy default, extras
│   │   ├── storage.ts           Normalize, backups
│   │   ├── merge.ts             Attempt union and per-field rules
│   │   ├── auth.ts              Local/remote inspect and sign-in
│   │   ├── credentials.ts       Per-lookup GitHub tokens
│   │   ├── github.ts            Contents API read and write
│   │   ├── pending.ts           Durable encrypted pending uploads
│   │   ├── sync.ts              Serialized save, SHA, 409 reconcile
│   │   └── speech.ts            Web Speech adapter
│   └── ui/
│       ├── App.tsx
│       ├── login.tsx
│       ├── progress.tsx
│       ├── learners.tsx
│       └── styles.css
├── tests/                       Unit tests and T01–T08 regression matrix
│   └── fixtures/legacy-profile.enc.json
└── e2e/smoke.spec.ts            Desktop and mobile smoke flow
```

## 4. Component reference

### Course pack layer

**`CoursePack`** is the contract a language course must satisfy. A pack is data plus course-specific functions. It does not read learner storage or call GitHub.

**Registry.** `findCourse(courseId)` returns a registered pack or `null`. `resolveCourse(courseId)` still returns `it-a1` when the id is missing, which keeps the login shell and engine helpers working. Profile loading uses `findCourse` and does **not** treat an unknown id as Italian.

**`it-a1`.** Owns the Imparare a Tavola Italian bank, placement sitting, Hear-it rules, culinary ranks, and Italian copy.

### Learning engine

Scheduling, retirement, Hear it, placement, weekly report, and journey evaluation still run from a `CoursePack` plus learner state. Unit selection is content-based: the current unit is the earliest unit that still has unseen items, or else the earliest unit with unresolved mistakes. Lesson-count formulas such as `floor((lessonNumber - 1) / 3) + 1` are not used for the Today unit label or the Progress roadmap.

### Data, crypto, and background services

| Module | Responsibility | Invariant |
| --- | --- | --- |
| `crypto.ts` | Seal and open profiles | Envelope `imparare-a-tavola-enc-v1` is unchanged. Opening inspects the payload before normalizing. |
| `profile.ts` | Interpret decrypted payloads | Missing `courseId` is legacy `it-a1` only when the schema is absent or older than 4. Schema 4 with a missing or null `courseId` fails closed. Malformed ids, unknown packs, and schema `> 4` also fail closed. Unknown top-level fields are preserved in extras. |
| `storage.ts` | Normalize saved state | Known fields are clamped. `historyEpoch` records resets. Export captures the active course once. Restore reconciles top-level and nested copies by reset epoch and attempt ids instead of blindly preferring the nested map. |
| `courseProgress.ts` | Switch the active course | Snapshots the current course, then restores the target course’s attempts, placement, lesson position, and weights. |
| `recovery.ts` | Password, token, and backup recovery | Re-encrypts after keeping the previous encrypted bytes. |
| `merge.ts` | Combine two readable states | Distinct attempt records union by `(id, at)`. The same id at different timestamps is kept. The same id and timestamp with a different answer is a conflict. Settings, placement, sessions, or resets can also surface a conflict. A finished or unstarted older session yields to a later lesson or day. Credentials are never merged as history. |
| `auth.ts` | Sign-in | Distinguishes invalid password, absent profile, network failure, damaged envelope, and unsupported profile. A remote that fails to open is not treated as empty. Observed SHA is stored separately from the last accepted common SHA. A stale `unresolved-conflict` block is cleared on sign-in when the cached copy, queued upload, stored conflict copies, and cloud copy now reconcile. |
| `credentials.ts` | Browser tokens | Tokens are stored per lookup id. An explicit browser override is marked per learner and preferred over the embedded profile credential. An unbound legacy `tavola-gh-token` is not returned for another lookup, and scoped writes do not mirror a global plaintext copy. |
| `github.ts` | Read and write `data/users/<lookupId>.enc.json` | PUT uses the caller’s base SHA. 409/422 is a conflict, not a cue to fetch a fresh SHA for the same stale body. |
| `pending.ts` | Persist unfinished uploads and write blocks | Stores the encrypted envelope, generation, observed SHA, accepted common SHA, and a durable per-account write block. No password or token is written in plaintext. |
| `sync.ts` | Manual and automatic save | One queue per lookup id. Bounded retries. A write block prevents PUT. Resume after retry exhaustion starts a new bounded cycle. A late older upload cannot clear a newer generation. |
| `public/sw.js` | Cache the flat app shell | Cache name `imparare-a-tavola-v14-2`. Activate deletes only caches whose names start with `imparare-a-tavola-`. Navigation prefers the network, then the cache. |

Plaintext progress and the password are not written to `localStorage`. The encrypted cache key is `imparare-enc-<lookupId>`. A recovery copy, when needed, is `imparare-enc-recovery-<lookupId>`.

### Compatibility policy

- Envelope version, learner schema version, and course content version move independently.
- Recognized legacy payloads with no course id migrate to schema 4 / `it-a1` after an encrypted recovery copy is stored. The active course is also written into `courses["it-a1"]`.
- Migration is idempotent: opening the migrated profile again does not duplicate attempts.
- Unknown categories on a recognized pack stay in extras as `unrecognizedAttempts` so a later pack or recovery tool can restore them.
- Older writers that drop new fields are mitigated by merging on SHA conflict and by keeping recovery copies. A cached old app can still write a narrower payload; the next current client reconciles rather than blindly replacing.

### Sync and conflict rules

- Attempts: union by `(id, at)`. Legacy profiles may reuse an attempt id at a later timestamp; those records are kept. The same id and the same timestamp with a different answer, exercise, subject, subtopic, or day is a conflict. Legacy ids are kept; they are not re-issued, which avoids double-counting.
- Preferences: if the two profiles differ, conflict. A settings-only edit is not dropped because the other branch added attempts.
- Lesson history: union by lesson number, day, completion time, and score so both merge orders keep the same records.
- Placement: the later `at` wins when only one sitting is newer; otherwise conflict.
- In-progress lesson: keep the session with more recorded answers when day and lesson match. If the day or lesson differs, a finished or unstarted older session yields to the later sitting. Two incomplete sessions with answers on different days or lessons stay in conflict.
- Reset: a higher `historyEpoch` wins and does not resurrect cleared attempts from a stale device.
- Credentials stay on the signed-in vault and are not merged from the other copy as learning history.

### UI sync states

The shell can show saved locally, pending upload, synchronized, conflict, failed local save, and failed upload. A failed upload is labeled as saved locally with a failed upload, not “Saved automatically”. Retry is available after the bounded reconnect cycle. A failed `localStorage` write stays visible. Late save acknowledgements confirm only the revision that was sent and do not replace newer lesson state.

### Credentials and recovery

Clean-device sign-in fetches the encrypted profile from the published `./data/users/<lookupId>.enc.json` path or the Contents API, then decrypts with the learner password. The write token may live in the encrypted `syncToken` field. Token expiry surfaces as a GitHub auth error and leaves the local encrypted cache in place.

### Recovery and password reset

Existing learners can recover without losing lesson position:

- **Password change.** A signed-in learner enters the current password, a new password, and confirmation on Profile. Course Foundry first stores a local recovery copy of the previous encrypted bytes, re-encrypts the same progress and `syncToken` with the new password, updates the local cache, and syncs or queues the upload.
- **Sync token rotation.** Profile can replace or clear the per-account token. The token is re-encrypted inside the profile and written only to that lookup id’s local store.
- **Backup restore.** The login screen can restore a downloaded JSON backup with email, a new password, and an optional sync token. New backups include lesson number, completed lessons, history, and session so the learner resumes the same plan. Older backups without those fields still restore attempts and profile.
- **CLI.** `scripts/recover-user.mjs --reset-password` re-keys an existing `.enc.json` with the old and new passwords. `--from-backup` builds a compatible envelope from plaintext backup JSON. The app migrates that file to schema 4 on the next open. The script verifies the new envelope and never prints passwords or tokens.

A forgotten password still cannot be recovered from ciphertext alone. Recovery needs the current password, a backup, or the coach CLI with the old password.

This remains a private single-owner / small trusted deployment. Learners who share a GitHub token can still write the same data repository; repository separation would limit application-code exposure, not per-learner isolation. Independent learner isolation would need per-user storage or a small ownership service, which is a later product decision.

## 5. How to add a new language

Example: Spanish A1, course id `es-a1`.

1. Create `src/courses/es-a1/` with the same kind of modules as `it-a1`.
2. Export a `CoursePack` from `src/courses/es-a1/index.ts`.
3. Give every item a `unit` and `seq`, or implement `assignUnit`.
4. Implement `speechFor`, `rankFor`, `milestonesFor`, and `badgesFor`.
5. Register the pack once at startup.
6. Point a learner at the new course by storing `courseId: "es-a1"`. Recognized legacy profiles without a `courseId` continue to open `it-a1`. Schema 4 profiles without a `courseId` are refused. An unregistered id is refused until that pack is installed.
7. After the pack is registered, Profile can switch courses. Each course keeps its own attempts, placement, lesson position, weights, and derived achievements.

The `CoursePack` boundary stays in place. Production still registers only `it-a1` until a real second pack is added. T09 uses synthetic `it-a2` and `es-a1` fixtures.

## 6. Verification summary

Commands:

```bash
npx tsc --noEmit
npx vitest run
npm run build
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4173/imparare-a-tavola/ npx playwright test
```

Expected coverage:

- Typecheck passes.
- Unit tests include the earlier lesson, audio, shuffle, crypto, sync, placement, journey, and curriculum coverage, plus the `es-a1` plugin test, the boundary test, the T01–T08 regression matrix, T09 multi-course tests, and recovery tests.
- A recognized legacy payload with no `courseId` opens as `it-a1` and keeps its attempts. Schema 4 with a missing `courseId` is refused.
- An unknown pack or future schema leaves the original encrypted bytes in place and does not PUT.
- Production build emits a flat `dist/index.html` and `dist/sw.js` with cache `imparare-a-tavola-v14-2`.
- Playwright smoke tests cover desktop 1280×800 and mobile 390×844 under `/imparare-a-tavola/`.

Live GitHub Pages publish, live token rotation, and real learner files were not part of this pass.

## 7. Reliability release v13 and v13.1

The v13 and v13.1 passes keep the `it-a1` v1.1.0 pack, scheduler, and accent-hint baseline unchanged. Finding 11 remains the current product policy: an accent hint still counts as correct and can retire the exercise. That learning-policy change belongs to Phase 4, together with any course-content or scheduler revision. Phase 4 is out of scope for this reliability work.

Write path invariants added in v13:

- `lastObservedSha` records the SHA that was fetched. `lastAcceptedCommonSha` advances only after the remote opened and reconciled.
- A durable write block is stored per lookup id when the remote cannot be decrypted, the profile is unsupported, a conflict is unresolved, or a stale local cache could not be opened with the current password.
- The shared save path refuses PUT while that block is present, including queued jobs, manual saves, password changes, and startup retries.
- Sign-in with the current remote password can open the newer remote even when a stale local cache uses the previous password. The stale encrypted bytes are kept for download, and saving stays blocked until the learner keeps the opened cloud copy.
- Clearing a sync token marks a local disconnect so the next sign-in does not silently re-inherit the remote token.
- Write blocks survive repeated sign-in and offline sign-in until the learner explicitly resolves them.
- An unbound legacy browser token is never assigned to the next account that signs in.
- Retry, reconnect, and startup resume reconcile the queued snapshot with any later local edits before uploading.
- Each tab saves against the revision it loaded. A newer shared revision from another tab triggers re-read and reconcile, or a durable conflict if the branches cannot merge.
- Password changes are deferred while an upload is pending. The current password remains in effect until the queue is synchronized.
- An unreadable pending envelope is retained and never reused as authorization to overwrite the remote with caller state.
- Conflict recovery can export the current copy and the queued-merge or cloud copy, then resolve by keeping one settings branch plus compatible answers. The write block stays set if resolution fails.
- Idle tabs ignore equivalent storage updates so two signed-in windows do not rewrite the encrypted cache in a loop.
- Conflict resolution is one queued operation per profile. It requires a usable sync credential, a readable cloud revision, and a verified read-back before the write block is cleared.
- A settings choice may settle only the two displayed preference sets. A later reset, course mismatch, or incompatible session keeps every branch and asks for a fresh decision.
- Sign-in conflicts store both encrypted branches so the learner can download them after reload.
- The conflict screen shows name, daily goal, self-assessed level, learning goal, and category weights for each copy.
- If a fresh sign-in finds a third cloud preference set, the stored pair stays exportable and the learner may accept only the updated cloud settings, or leave the decision pending.
- A quota error after a confirmed cloud write returns a storage-failed status and keeps the queue, conflict records, and write block for retry.
- An explicit browser credential override is preferred over the embedded profile credential and is never copied into the encrypted profile.
- A settings choice is bound to the ordered encrypted pair that was displayed. If that pair changes before the task starts, the write is refused and the learner is asked to review again.
- Conflict resolution errors appear next to the conflict action buttons as well as in the sync status banner.

## 8. it-a1 v2.0.0 course extension

The production pack is `it-a1` version `2.0.0`: 12 units, 36 lessons, 22 skills, 432 lesson items, and 12 placement items. Units 9–12 add 144 items and four skills: `gr-possessives`, `gr-reflexives`, `ph-people-life`, and `ph-travel-places`. Eight Unit 1–7 items changed from choice to typed translation. Placement items `diag-6` and `diag-11` now measure possessives and reflexives. Pack validation checks structural integrity (unique ids, registered skills, named units, accepted answers) and does not hard-code 288 items or 8 units. Custom lesson-pack exercises may use any unit in the active pack.

An existing learner who finished 34 lessons of the v1.1.0 pack keeps every attempt, `completedLessons` value, and `lessonHistory` row. Schema version, `historyEpoch`, and the `imparare-a-tavola-enc-v1` envelope are unchanged. If that learner still has unseen Unit 7 items, Lesson 35 stays in Unit 7. Units 9–11 stay **Up next** until their items are actually seen. After Units 7 and 8 are covered, later lessons advance through Units 9, 10, 11, and 12 in order.

The Progress roadmap marks a unit **Completed** only when every item in that unit has been seen and no unresolved mistake remains. **In progress** means the unit is current or already started. **Up next** means the unit has no coverage yet.

**Practice / Re-run unit** on the roadmap starts a side sitting for that unit. The sitting prefers rewritten typed-translation items, then unresolved mistakes, then the rest of the unit. Answers append to `attempts`. The sitting does not increment `completedLessons` or rewrite `lessonHistory`. Leaving practice rebuilds the main lesson from remaining content. Sync merge keeps the main lesson session when the other copy is a unit-practice sitting, because practice answers are already in the attempt union.

This pass does not publish GitHub Pages.

## 9. Reliability release v14.1

v14.1 keeps the `it-a1` v2.0.0 pack and the v14 sync model. Two upgrade failures are fixed.

Legacy profiles can contain more than one `Attempt` record with the same `id` and different `at` timestamps, sometimes with different `correct` values. Merge now keys attempts by `(id, at)`, keeps every distinct record, and still conflicts when two records share both `id` and `at` but disagree on the answer fields. Opening a schema 4 profile keeps those reused-id records instead of collapsing them.

If an older build stored an `unresolved-conflict` block and `imparare-conflict-*` copies, sign-in on v14.1 re-checks the cached local copy, any queued upload, the stored conflict copies, and the fresh cloud copy. When those copies now reconcile, the stale block and stored pair are cleared, local progress is kept, and cloud sync continues. A genuine settings, session, placement, or reset conflict stays blocked.

## 10. English-comprehension grading v14.2

Typed items whose expected answer language is English, marked with `answerLanguage: "en"` from pack metadata, use a scoped comprehension matcher. The matcher expands standard English contractions to their full forms and treats the definite article `the` as optional when every remaining content word and the polarity still match. That lets a learner show understanding of the prompt without being marked wrong for `I'm` versus `I am`, or for `dinner` versus `the dinner`.

Target-language typed items, including `Write in Italian:` prompts, fill-in-the-blank drills, and article or grammar answers, keep the previous strict normalized equality. Missing or wrong articles, conjugations, prepositions, and words still fail. Accent-hint behavior for target-language answers is unchanged. English-output items still reject a wrong subject, verb meaning, noun, or negation.

The `it-a1` pack sets `answerLanguage: "en"` on `Write in English:` input items and leaves Italian-output items unmarked, so the UI and placement scorer pass the flag only for English comprehension answers. Natural English paraphrases that the matcher does not invent, such as `making` or `cooking` for a preparing-dinner prompt, live in `acceptedAnswers`.
