# Architecture Decision Records

Short records of the significant technical decisions in this project, kept so the reasoning
behind them survives longer than the memory of making them.

**Append only.** Existing records are not edited or renumbered. When a decision changes, a
new record supersedes the old one and the original gains a `Superseded by ADR-00NN` line.

Format: Context → Decision → Alternatives rejected → Consequences.

---

## ADR-0001 — Expo (React Native) over Flutter
**Date:** 2026-08-22 · **Status:** accepted

**Context.** Development happens on a Windows machine. Compiling an iOS application requires
Xcode, which requires macOS; there is no exception to this. The project also has no budget
for paid tooling.

**Decision.** Expo (React Native), SDK 57 / React Native 0.86, TypeScript throughout.

**Alternatives rejected.**

*Flutter* — every iOS build would require a cloud macOS runner, and installing the result on
a physical iPhone requires a paid Apple Developer Program membership. That places a
recurring cost and a 10–25 minute CI round trip in front of the very first on-device run.

*Native (Kotlin + Swift)* — two codebases, and the Swift half cannot be compiled on Windows
at all.

**Consequences.** Expo Go runs the application on physical devices with no paid account and
no native build step, which keeps the entire development phase at zero cost. Every native
module the planned feature set requires — SQLite, camera, image picker, filesystem — is
already bundled in Expo Go.

The corresponding constraint: adding a native module that Expo Go does not bundle forces a
move to a custom development client and loses that workflow. Native dependencies are
therefore treated as a deliberate, documented step rather than a casual addition.

**Where this would be the wrong call.** With a macOS machine available, or targeting Android
exclusively, or for an animation-heavy interface, Flutter's consistent Skia rendering and
more stable ecosystem would likely be the better choice. The decision here is driven by a
hardware constraint, not by a judgement that one framework is better than the other.

---

## ADR-0002 — SQLite (expo-sqlite) with Drizzle ORM for local persistence
**Date:** 2026-08-22 · **Status:** accepted

**Context.** All data is local to the device; there is no backend. The dominant read pattern
is aggregation over training history — average repetitions, maximum weight, training volume
per session, most frequently performed exercise.

**Decision.** `expo-sqlite` with Drizzle ORM and `drizzle-kit` migrations.

**Alternatives rejected.**

*AsyncStorage / MMKV* — key-value stores. Neither can express the aggregate queries the
analytics features are built from. MMKV additionally requires a custom development client,
which contradicts ADR-0001.

*WatermelonDB* — designed for synchronising tens of thousands of records against a backend
that does not exist here. It adds an observable model layer and awkward migrations in
exchange for capabilities this project does not use.

*Realm / Atlas Device SDK* — Device Sync has been deprecated by its vendor. Building on a
platform with a published end-of-life is an avoidable risk.

**Consequences.** Queries are ordinary SQL. Types are generated from the schema definition
and flow into the UI layer, so a schema change surfaces as a compile error rather than a
runtime one. Migrations are versioned and append-only.

The cost is that schema changes require generated migrations rather than an automatically
migrating object store — an acceptable trade for data the user cannot reconstruct.

---

## ADR-0003 — No Redux; SQLite is the single source of truth
**Date:** 2026-08-22 · **Status:** accepted

**Context.** React Native projects commonly adopt Redux or a similar global store by
default. This application has no server.

**Decision.** State is separated into four categories:

1. **Persisted state** lives in SQLite and is read through Drizzle's live queries. It is
   never copied into a store.
2. **Ephemeral UI state** uses local component state.
3. **Cross-screen session state** — specifically the workout currently in progress — lives
   in a single small Zustand store.
4. **User preferences** live in a `settings` table, so there is one storage system rather
   than two.

**Alternatives rejected.**

*Redux / RTK-Query* — its purpose is cache invalidation between a server and a client. With
no server, it would introduce a second copy of data that already lives in SQLite, and every
resulting divergence bug would be self-inflicted.

*React Context for shared state* — re-renders the tree on every logged set.

**Consequences.** One source of truth and no cache-invalidation surface.

Category 3 is the deliberate exception. iOS terminates backgrounded applications without
warning, so the in-progress workout is also written to SQLite as each set is logged. Writes
always go to the store and the database in a single action; the two are never permitted to
diverge, and the store is rehydrated from SQLite on launch.

---

## ADR-0004 — Sparse nullable columns for heterogeneous set data
**Date:** 2026-08-22 · **Status:** accepted

**Context.** A "set" carries different measurements depending on the exercise: weight and
repetitions for a barbell squat, repetitions alone for burpees, duration for a plank,
distance and duration for rowing.

**Decision.** A single `sets` table with nullable `weight_kg`, `reps`, `duration_seconds`
and `distance_m` columns, plus a `modality` enumeration on `exercises` that determines which
inputs are rendered.

**Alternatives rejected.**

*Entity-attribute-value* (`set_id, key, value`) — maximally flexible, but turns
`MAX(weight)` into a filtered self-join and makes trend queries difficult to read. The
dominant read pattern here is aggregation, which EAV optimises against.

*A JSON column* — compact and flexible, but `json_extract` does not index well and it
discards the static typing that motivated ADR-0002.

**Consequences.** Analytics queries remain ordinary indexed SQL. The cost is null-heavy rows
— roughly one byte each in SQLite — and a migration if a genuinely new measurable quantity
is introduced. The schema follows the read pattern rather than normalisation for its own
sake.

---

## ADR-0005 — Vendor content behind a provider interface; user data never references vendor IDs
**Date:** 2026-08-22 · **Status:** accepted

**Context.** Exercise metadata and media come from a third-party dataset whose licence is
restrictive and internally inconsistent (see `MEDIA-LICENSE.md`). The dataset may have to be
replaced.

**Decision.** `catalog_exercises` holds disposable vendor metadata keyed by
`(source, external_id)`. `exercises` holds application-owned identity with a locally
generated UUID and an *optional* `(catalog_source, catalog_ref)` pointer. All
user-generated data — `workout_exercises`, `sets`, `personal_records` — references the UUID
only. Loading is abstracted behind an `ExerciseCatalogProvider` interface with more than one
implementation.

**Alternatives rejected.**

*Use the vendor's identifier as the primary key* — simplest to build, and makes any dataset
replacement a migration across the user's entire training history, with silent data loss
wherever a record fails to match.

*Defer the abstraction until it is needed* — by the time it is needed, vendor identifiers
are already embedded in user data and the cheap fix no longer exists.

**Consequences.** Replacing the dataset becomes a re-seed plus a name-based relink; no row
of training history is modified. Exercises absent from a new dataset are archived rather
than deleted, so historical records always resolve. The cost is one additional table and a
linking step during seeding.

A second provider implementation is built alongside the first specifically because an
interface with a single implementation tends to encode that implementation's assumptions
rather than abstract over them.

---

## ADR-0006 — Fractional ordering positions
**Date:** 2026-08-22 · **Status:** accepted

**Context.** Exercises are reorderable within a workout and within a saved plan, including
during an active session.

**Decision.** `workout_exercises.position` is a `REAL`. Inserting between two neighbours
uses their midpoint. Positions are renormalised to integers lazily, when the smallest gap
approaches float precision limits.

**Alternatives rejected.**

*Integer positions with a uniqueness constraint* — every move renumbers all following rows
inside a transaction, and the constraint makes intermediate states invalid.

*A linked list* (`prev_id` / `next_id`) — constant-time moves, but ordering requires a
recursive query and a single broken pointer corrupts the entire sequence.

**Consequences.** A reorder is a single-row update with no transaction and no constraint
conflict. The costs are an occasional renormalisation pass and the fact that float positions
cannot be compared for equality.

---

## ADR-0007 — Android-first development loop; iOS verified periodically
**Date:** 2026-09-08 · **Status:** accepted

**Context.** ADR-0001 established Expo largely to keep iOS reachable from a Windows machine.
In practice the always-available test device is a Samsung Galaxy S24; an iPhone is available
only intermittently.

**Decision.** Day-to-day development runs on the Android device through Expo Go. iOS is
verified on a borrowed iPhone through Expo Go at feature milestones rather than
continuously. Standalone iOS builds and the Apple Developer Program membership they require
are deferred until distribution is actually intended.

**Alternatives rejected.**

*An Android emulator via Android Studio* — a large installation providing a worse test
surface than a physical device that is already available. Deferred until a second Android
form factor is genuinely needed.

*Browser (`expo start --web`)* — useful for early layout work, but SQLite and camera
behaviour differ enough that it cannot be trusted for verification.

*Buying macOS access* — unnecessary while Expo Go covers both platforms at no cost.

**Consequences.** The feedback loop is a physical device with sub-second reloads, on the
platform where iteration is cheapest. Nothing about the codebase becomes Android-specific;
the same bundle runs unchanged on iOS.

The accepted risk is that platform differences accumulate silently between iOS checks —
safe-area insets, keyboard avoidance behaviour, font metrics and shadow rendering are the
usual offenders. Mitigation: iOS verification is scheduled at each feature milestone rather
than left until the end, and platform-specific styling is confined to the shared UI
primitives rather than scattered across screens.

---

<!-- Next: ADR-0008 -->
