# Imparare a Tavola architecture

## 1. Executive summary and refactoring report

Imparare a Tavola is a private daily practice app. The default course, `it-a1`, teaches beginner Italian through food, markets, and the trattoria. This refactor separates teaching content, the learning engine, learner data and background sync, and the user interface so another language or CEFR level can be added as a course pack.

### What the audit found

Italian course material and product copy were mixed into modules that should have been language-agnostic:

- The exercise bank, eight CEFR A1 units, placement questions, culinary ranks, milestones, and badges lived under `src/engine/`.
- Hear-it rules, including `it-IT`, Italian gloss detection, and the `Dov'è` elision, lived in the engine audio helper.
- The scheduler, placement scorer, weekly report, storage validator, and lesson-pack parser imported Italian category ids (`ingredients`, `grammar`, `phrases`) and Italian topic ids directly.
- The React screens hardcoded the product title, “CEFR A1”, Italian notebook copy, culinary titles, and the speech locale `it-IT`.
- Crypto, GitHub sync, and speech sat beside the engine, so a content change and a storage change touched the same layer.
- Encrypted profiles had no `courseId`. A missing course had to keep loading as the Italian A1 course.

### What changed

- `src/courses/types.ts` defines the `CoursePack` contract.
- `src/courses/it-a1/` holds every Italian teaching item, unit, placement question, audio rule, rank, badge, and Italian-specific sentence.
- `src/courses/registry.ts` lists packs and resolves a pack by `courseId`, defaulting to `it-a1`.
- `src/engine/` now schedules lessons, shuffles options, resolves speech, scores placement, and builds progress from a `CoursePack` plus learner state.
- `src/services/` owns the encrypted profile codec, local cache, GitHub Contents API sync, and the Web Speech adapter.
- `src/ui/` renders the active pack. Screens no longer branch on Italian strings.
- The service worker cache is `imparare-a-tavola-v11`.

### What stayed backward-compatible

- The default course is still `it-a1`. Sign-in, sequential lessons, the 2×2 choice grid, stable shuffled options, Hear it, Finish lesson, automatic save, Progress, the Friday report, and Profile behave as before for that course.
- Encrypted profiles still use `imparare-a-tavola-enc-v1`, PBKDF2-SHA256 with 310,000 iterations, and AES-256-GCM.
- A payload with no `courseId` normalizes to `it-a1`. Attempts, weights, lesson counts, and `syncToken` are preserved.
- Login still decrypts the local cache and the remote file, keeps the payload with more progress, and inherits a remote `syncToken` when the chosen copy has none.
- The GitHub token remains in `localStorage["tavola-gh-token"]` unless it is stored only inside the encrypted `syncToken` field.
- Legacy plaintext `tavola-v1` import still works.
- `index.html` and the web manifest still show the default course title on first paint. After boot, the document title follows the active pack.

The published file `data/users/0e45ee3f8fef661a295ebad2.enc.json` was fetched and checked as an `imparare-a-tavola-enc-v1` envelope: PBKDF2-SHA256, 310000 iterations, AES-256-GCM, `updatedAt` `2026-12-20T02:37:44.170Z`. The account password is not in the repository or the environment, so that ciphertext was not decrypted in this pass. The same codec rejects a wrong password, and a constructed legacy payload without `courseId` loads as `it-a1` with its attempts intact. A newly sealed profile also round-trips through the provision script.

## 2. Project architecture diagram

```mermaid
flowchart TB
  subgraph ui [UI]
    Login[Login]
    App[App shell]
    Progress[Progress / Report / Profile]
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
    ItA1[it-a1 pack]
    Other[Future pack]
  end

  subgraph services [Data, crypto, sync, speech, offline]
    Storage[Normalize and local cache]
    Crypto[PBKDF2 + AES-GCM]
    Auth[Sign-in merge]
    GitHub[GitHub Contents API]
    Speech[Web Speech adapter]
    SW[Service worker v9]
  end

  Login --> Auth
  App --> Session
  App --> Placement
  App --> Weekly
  Progress --> Journey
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
  Auth --> Storage
  App --> Crypto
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
  Auth->>Remote: GET lookupId.enc.json
  Auth->>Local: Read imparare-enc-lookupId
  Auth->>Crypto: Decrypt both copies
  Auth->>Auth: Keep the copy with more progress
  Auth->>Auth: Inherit remote syncToken if needed
  Auth->>Crypto: Re-encrypt chosen state
  Auth->>Local: Write encrypted cache
  Auth->>Engine: withCurrentLesson
  Engine-->>UI: Active course and lesson
  Learner->>UI: Finish lesson
  UI->>Crypto: Encrypt updated state
  UI->>Local: Save encrypted cache
  UI->>Remote: PUT when a sync token is available
  Learner->>UI: Save to GitHub
  UI->>Remote: Manual encrypted save
```

## 3. New project directory structure

```text
.
├── ARCHITECTURE.md              This document
├── index.html                   First-paint shell for the default course
├── public/
│   ├── sw.js                    Offline cache, imparare-a-tavola-v11
│   ├── manifest.webmanifest
│   ├── favicon.svg
│   └── icon.svg
├── scripts/
│   └── provision-user.mjs       Creates or updates an encrypted profile
├── src/
│   ├── main.tsx                 Boots the UI and registers the service worker
│   ├── types.ts                 Learner state, exercises, placement records
│   ├── courses/
│   │   ├── types.ts             CoursePack contract
│   │   ├── registry.ts          registerCourse, listCourses, resolveCourse
│   │   └── it-a1/
│   │       ├── index.ts         Assembles the Italian A1 pack
│   │       ├── bank.ts          Core lesson items
│   │       ├── bank-units.ts    Unit-scoped lesson items
│   │       ├── bank-expand.ts   Extra items so each unit has 36 questions
│   │       ├── placement-items.ts
│   │       ├── curriculum.ts    Unit titles and Italian unit assignment
│   │       ├── categories.ts    Categories, topics, and focus notes
│   │       ├── audio.ts         Italian Hear-it rules
│   │       ├── journey.ts       Culinary ranks, milestones, badges
│   │       ├── copy.ts          Goal, level, and self-level labels
│   │       └── sample-pack.ts   Sample coach lesson pack
│   ├── engine/
│   │   ├── session.ts           Current lesson and next-lesson shift
│   │   ├── scheduler.ts         Curriculum order, mistake cap, reinforcement
│   │   ├── shuffle.ts           Seeded Fisher-Yates option order
│   │   ├── curriculum.ts        Unit lookup and curriculum sort
│   │   ├── audio.ts             Speech resolver driven by the pack
│   │   ├── placement.ts         Placement scoring from pack categories
│   │   ├── mastery.ts           Topic mastery
│   │   ├── weekly.ts            Weekly report and focus plan
│   │   ├── journey.ts           Delegates ranks and badges to the pack
│   │   ├── lessonPack.ts        Validates a coach pack against the course
│   │   ├── coach.ts             Coach export using pack labels
│   │   ├── demo.ts              Sample week from the pack demo cycle
│   │   ├── answers.ts
│   │   ├── dates.ts
│   │   └── hash.ts
│   ├── services/
│   │   ├── crypto.ts            Envelope, PBKDF2-SHA256 310k, AES-256-GCM
│   │   ├── codec.ts             Base64 and timing-safe compare
│   │   ├── storage.ts           Normalize, courseId default, backups
│   │   ├── auth.ts              Local/remote merge and sign-in
│   │   ├── github.ts            Contents API read and write
│   │   ├── sync.ts              Manual and automatic encrypted save
│   │   └── speech.ts            Web Speech adapter
│   └── ui/
│       ├── App.tsx
│       ├── login.tsx
│       ├── progress.tsx
│       ├── learners.tsx
│       └── styles.css
├── tests/                       Unit tests, plugin test, boundary test
│   └── fixtures/legacy-profile.enc.json
└── e2e/smoke.spec.ts            Desktop and mobile smoke flow
```

## 4. Component reference

### Course pack layer

**`CoursePack`** is the contract a language course must satisfy.

| Field | Role |
| --- | --- |
| `id` | Stable course id, such as `it-a1` |
| `languageCode` | Target language code, such as `it` |
| `speechLocale` | Speech locale, such as `it-IT` |
| `targetLanguageName` | Display name of the language being learned |
| `uiLanguage` | Interface language |
| `cefrLevel` | Level label |
| `title`, `subtitle` | Product title and short level label |
| `units[]` | Ordered units with title and focus |
| `lessonsPerUnit` | Lessons that belong to one unit |
| `items[]` | Lesson exercises, already assigned a unit |
| `placementItems[]`, `placementConfig` | Built-in placement sitting and size limits |
| `categories[]`, `topics[]` | Course parts, topic labels, and focus notes |
| `ranks[]`, `milestones[]`, `badges[]` | Progress path metadata |
| `theme` | Theme and background colors |
| `copy`, `files`, `levels` | Course-specific sentences, download names, and level labels |
| `demoCycle` | Sample-week pattern |
| `sampleLessonPack` | Template a coach can load |
| `speechFor` | Text to speak before and after an answer |
| `assignUnit` | Places an imported exercise in a unit |
| `rankFor`, `milestonesFor`, `badgesFor` | Progress evaluation for this course |
| `selfLevelLabel` | Labels for the starting-level choices |

Invariant: a pack is data plus course-specific functions. It does not read learner storage or call GitHub.

**Registry.** `resolveCourse(courseId)` returns the registered pack. A missing or unknown id returns `it-a1`. `registerCourse` adds another pack without changing the engine.

**`it-a1`.** Owns the Italian bank, placement sitting, Hear-it rules, culinary ranks, and Italian copy. Item ids, unit titles, and `it-IT` stay inside this folder.

### Learning engine

| Module | Input | Output | Invariant |
| --- | --- | --- | --- |
| `session.ts` | Learner state and pack | Current or next lesson | A finished lesson stays on screen until the learner continues. The next calendar day opens the next unfinished lesson. When no unseen or unresolved items remain, the course stays complete instead of opening another lesson. |
| `scheduler.ts` | Bank, attempts, lesson number, unit count | Session items | Normal lessons use only unseen items and unresolved mistakes. A correctly answered item is retired. Mistake repeats are capped at `floor(lessonSize * 0.10)` while unseen items remain. A short lesson is served as-is. |
| `shuffle.ts` | Options and seed | Stable order | The same seed always yields the same order. The correct answer is not fixed in the first slot. |
| `curriculum.ts` | Units, lessons per unit, bank | Current unit and sorted bank | Lesson 1 starts unit 1. Later lessons stay inside the mapped unit when unseen items remain. |
| `audio.ts` | Pack, exercise, answered flag | `{ text, lang }` | `lang` is always `pack.speechLocale`. A blank is spoken with a pause before the answer and as the filled sentence after it. |
| `placement.ts` | Pack questions and answers | Placement result and weights | Pillars follow the pack categories. |
| `mastery.ts` | Recent attempts | Mastery status | Empty history is `fresh`. |
| `weekly.ts` | Attempts, goal, date, pack | Weekly report | Topic notes come from the pack. |
| `journey.ts` | Pack and journey input | Rank, milestones, badges | Titles come from the pack evaluator. |
| `lessonPack.ts` | JSON and pack | Lesson pack or error | Imported ids cannot collide with the course bank. Speech locale is stamped from the pack. |

The practice model is spaced review of unresolved mistakes, plus topic boosts after misses. It is not a separate SM-2 scheduler.

### Data, crypto, and background services

| Module | Responsibility | Invariant |
| --- | --- | --- |
| `crypto.ts` | Seal and open profiles | Format `imparare-a-tavola-enc-v1`. New payloads store `courseId`. |
| `storage.ts` | Normalize saved state | Missing `courseId` becomes `it-a1`. Unknown category ids are dropped. |
| `auth.ts` | Sign-in merge | The copy with more attempts or completed lessons wins. A missing local token is filled from the remote payload. |
| `github.ts` | Read and write `data/users/<lookupId>.enc.json` | Lookup id is the first 24 hex characters of SHA-256 of the trimmed lowercase email. |
| `sync.ts` | Save after a lesson or on request | Token order is override, then profile `syncToken`, then the local token key. |
| `speech.ts` | Speak a line | The caller supplies the locale. Missing speech synthesis returns `unavailable`. |
| `public/sw.js` | Cache the flat app shell | Cache name `imparare-a-tavola-v11`. Navigation prefers the network, then the cache. |

Plaintext progress and the password are not written to `localStorage`. The encrypted cache key is `imparare-enc-<lookupId>`.

### UI

The UI reads `resolveCourse(state.courseId)` and passes that pack into each screen. Brand, goal text, unit titles, ranks, badges, category labels, Hear it, and download names all come from the pack. The warm layout, 2×2 choices, mobile tab bar, Progress, Report, Profile, and Finish lesson auto-save are unchanged for `it-a1`.

## 5. How to add a new language

Example: Spanish A1, course id `es-a1`.

1. Create `src/courses/es-a1/` with the same kind of modules as `it-a1`: items, units, placement, categories, speech rules, ranks, and copy.
2. Export a `CoursePack` from `src/courses/es-a1/index.ts`. Required metadata:
   - `id: "es-a1"`
   - `languageCode: "es"`
   - `speechLocale: "es-ES"`
   - `targetLanguageName`, `uiLanguage`, `cefrLevel`, `title`, `subtitle`
   - `units`, `lessonsPerUnit`, `items`, `placementItems`, `placementConfig`
   - `categories`, `topics`, `ranks`, `milestones`, `badges`, `theme`, `copy`
3. Give every item a `unit` and `seq`, or implement `assignUnit` so imported coach items receive them.
4. Implement `speechFor(exercise, answered)` for that language. The engine will speak the result with `speechLocale`.
5. Implement `rankFor`, `milestonesFor`, and `badgesFor` for that course’s progress path.
6. Register the pack once at startup, next to the default pack:

```ts
import { esA1 } from "./es-a1";
registerCourse(esA1);
```

7. Point a learner at the new course by storing `courseId: "es-a1"` in that learner’s encrypted profile. Profiles without a `courseId` continue to open `it-a1`.

No engine, service, or UI file needs a Spanish branch. The plugin test already registers a mock `es-a1` pack and runs it through the scheduler, option shuffle, speech resolver, weekly report, and encrypted serializer.

A second CEFR level of the same language is another pack, for example `it-a2`, with its own units, items, and ranks.

## 6. Verification summary

Commands run in this refactor:

```bash
npx tsc --noEmit
npx vitest run
npm run build
PLAYWRIGHT_BASE_URL=http://127.0.0.1:4173/imparare-a-tavola/ npx playwright test
```

Results:

- Typecheck passed.
- Unit tests: 14 files, 45 tests passed. That includes the earlier lesson, audio, shuffle, crypto, sync, placement, journey, and curriculum coverage, plus the `es-a1` plugin test and the boundary test.
- The boundary test scans `src/engine`, `src/services`, and `src/ui` and finds no `it-IT`, Italian product strings, unit titles, culinary ranks, or sampled Italian item ids.
- A legacy payload with no `courseId` normalizes to `it-a1` and keeps its attempts and weights.
- The published legacy envelope is a valid `imparare-a-tavola-enc-v1` file. A wrong password is rejected. The live file was not decrypted because the account password is not available here.
- Production build emitted a flat `dist/index.html` and `dist/sw.js` with cache `imparare-a-tavola-v11`.
- Playwright smoke tests passed on desktop 1280×800 and mobile 390×844 under `/imparare-a-tavola/`: sign-in, Progress, shuffled choices, Hear it, Finish lesson, automatic save, and continue to the next lesson.
