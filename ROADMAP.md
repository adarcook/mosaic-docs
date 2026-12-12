# Mosaic Implementation Roadmap

This roadmap defines the order in which Mosaic will be built. Each stage has a concrete outcome and a completion gate.

## Status legend

- ✅ **Complete** — the required work has been verified and merged into the relevant repository's `main` branch.
- 🟡 **Partial / verification required** — relevant implementation exists in `main` or an open PR, but the stage completion gate has not been verified and merged end to end.
- ⬜ **Not started** — no implementation that materially advances the stage completion gate has been verified in `main`.

## Active product direction — Personal Second Brain (2026-12-10)

The phone owns personal memory; the replaceable LLM reasons; voice is an interface. This decision supersedes the voice-first release priority below, which is retained as historical context. Existing repositories, contracts and working voice/domain components remain intact.

P0: opt-in local adaptive trigger → bounded local Hebrew transcription → Memory Gate (DISCARD, TEMPORARY, STORE, UPDATE) → local memory in the existing Room database (proposed, subject to code audit) → review/correction/deletion and feedback. Use dynamic weights before model retraining. Distinguish acoustic phrase detection from ranking recognized phrases; do not assume arbitrary Hebrew keywords are supported. Reuse existing Whisper/Tensor G5 and audio services; evaluate existing streaming ASR before choosing a detector. No new dependencies or architecture changes without approval.

Privacy: explicit consent including other participants, visible listening state and immediate stop; no persistent continuous audio, no cloud transfer in P0, bounded temporary buffers and expiry, source/time/context provenance, distinguish facts, opinions and inferences. Evaluate exclusion rules, encryption and backup; do not claim they are implemented. Raw, episodic, semantic and working memory are logical categories, not separate databases. Preserve existing records and migrations.

P1: semantic retrieval, linking, deduplication/update refinement, permission-scoped external LLM gateway and adaptive improvements. P2: voice/TTS quality, voice cloning and latency. Legacy Core/Firebase and domain milestones remain deferred, not deleted or marked complete.

P0 sequence: audit current Android main and open audio PRs (#57, #58, #41, #54); establish consent/stop and bounded capture; reuse local ASR; implement a small deterministic gate and tests; persist/review using existing Room; add bounded feedback weights. No automatic merge. Verify exact PR-head CI (unit tests and assembleDebug) before device handoff. Physical Pixel acceptance remains mandatory.

Proposed acceptance targets (not measurements): trigger recall ≥90%, precision ≥85%, false activations ≤2/hour; eight hours screen-off with ≤5 percentage points additional battery drain versus matched baseline; Hebrew WER ≤15%; memory precision ≥90%, recall ≥80% against labeled examples; restart persistence, deletion and stop verified; zero cloud transfer and zero continuous persistent recordings. Record sample sizes, conditions and failures. Targets may need revision after baseline measurement.

Current status: specification only; no P0 implementation or device acceptance claimed. Historical numbered stages retain their existing status. Next: inspect existing audio pipeline and CI before implementation.

## Historical product direction

**Historical direction:** voice-first, tool-first Mosaic on Android (2026-10-17), with **Voice v0.1 hands-free personal beta** prioritized on 2026-10-30. The earlier nutrition-first roadmap remains historical implementation context, not the current feature order. See [Voice-first product decision](docs/architecture/VOICE_FIRST_PRODUCT_DIRECTION.md) and [Voice v0.1 release gate](docs/releases/VOICE_V1_HANDSFREE_ACCEPTANCE.md).

```text
Explicit opt-in screen-off wake (release validation pending)
  → local Hebrew ASR
  → local Gemma agent and typed tool selection
  → permission-scoped Android tool
  → structured result
  → local BlueTTS answer

Future optional context:
domain tools (photos, nutrition, swimming, local memory)
and asynchronous Android → Firebase → Windows Core → Insights
```

The first user-visible job is reading the latest **accessible WhatsApp notification** aloud by explicit request, without claiming unrestricted chat-history access. Start read-only. Add actions with side effects only behind separate permissions and confirmation.

**Paused as product focus:** nutrition capture/dashboards, photo gallery/indexing, fitness/swimming dashboards, Firebase/Windows Core enrichment and meal-analysis UI. Do not delete merged code, canonical contracts or user records. Future useful domain capabilities should be exposed as local tools where appropriate, not built into prerequisite standalone app flows.

Android must handle supported local requests without Internet or Windows Core. Opt-in screen-off wake and fast, model-independent audible acknowledgement are now v0.1 acceptance requirements. The existing Android assistant + signed companion wake experiment is not yet a verified daily-use solution; foreground-service restrictions, private lock-screen behavior and battery drain must pass device testing. Large models remain on demand, not permanently loaded.

The architecture for immutable events, Firebase identity/relay, offline Windows Core catch-up and evidence-backed Insights remains available for later use; this pivot does not mark those stages Complete.

See also [system architecture](docs/architecture/SYSTEM_ARCHITECTURE.md), [passive/Core separation](docs/architecture/PASSIVE_INTELLIGENCE.md), [security](docs/architecture/SECURITY.md), [Firebase sync](docs/architecture/FIREBASE_SYNC.md) and [API/events](docs/architecture/API_AND_EVENTS.md).

## Current status

_Last re-baselined against the five repositories on 2026-09-06._

Status tracks completion gates, not merely the presence of code. Open PR work remains work in progress even when CI or device smoke testing succeeds.

| Stage | Status | Notes |
|---|---|---|
| 0. Architecture and initial contracts | ✅ Complete | Initial architecture and Phase 1 contracts are merged into `main`. |
| 1. Windows Core foundation | 🟡 Partial / verification required | Foundation from `mosaic-core` PR #1 is merged into `main`; clean Windows 11 verification is still required. |
| 2. Firebase identity and relay foundation | ⬜ Not started | Firebase project, Auth, Firestore paths, Rules and emulator tests are not implemented. |
| 3. Android meal recording and local dashboard | 🟡 Partial / verification required | Room/dashboard foundations are in `main`; PRs #18–#20 have merged. Draft PR #21 for canonical local revisions was closed without merge; Stage 3 remains partial and is now deferred. |
| 4. Android event outbox and Firebase publishing | ⬜ Not started | Immutable contract events, offline queue and authenticated publishing are not implemented. |
| 5. Core Firebase consumer and contract validation | ⬜ Not started | Core Firebase consumption is not implemented. |
| 6. Durable local event storage | ⬜ Not started | Idempotent accepted-event storage, ownership and recovery are not implemented. |
| 7. Meal projection and correction history | ⬜ Not started | Canonical event-driven meal projection and retained correction history are not implemented. |
| 8. Scheduled analysis and Insight generation | ⬜ Not started | Weekly, catch-up-safe, evidence-backed Insight generation is not implemented. |
| 9. Insight synchronization and Android inbox | ⬜ Not started | Durable Core-to-Android Insight delivery through Firestore is not implemented. |
| 10. FCM notification delivery | ⬜ Not started | Selective push signaling and device preferences are not implemented. |
| 11. Meal analysis assistance | 🟡 Partial / deferred | The replaceable Android `MealAnalyzer` boundary from PR #19 is merged. Production meal analysis remains deferred as an optional future tool. |
| 12. Inventory module inside Android | ⬜ Not started | Uses the integration boundary established by meal contracts. |
| 13. Fitness and swimming domains | 🟡 Partial / deferred | Android training foundations exist in `main`; the cross-domain event, analysis and Insight completion gate is not implemented. |
| 14. Optional VPS services | ⬜ Not started | Added only for capabilities Android, Firebase and Core do not cover. |
| 15. Broader personal intelligence | ⬜ Not started | Photos, documents, projects and controlled automations. |

## Historical focus — Voice v0.1 personal beta

> **First shippable experience:** user opts in once while unlocked, puts the phone in their pocket, says “מוזאיק” with the screen off, promptly hears a pre-rendered acknowledgement, then hears a truthful ready cue and completes a local spoken read-only WhatsApp-notification request without touching the phone.

**Release gate:** [Voice v0.1 hands-free acceptance](docs/releases/VOICE_V1_HANDSFREE_ACCEPTANCE.md). Current merged Android 0.22 already has experimental wake, assistant-role, foreground turn service and cached feedback; these are not proof of reliable screen-off use. The stacked #50 → #51 → #52 tool-agent PRs are open and unmerged.

1. Instrument and verify wake-detected → acknowledgement latency and ready-cue → genuinely available capture. Do not block feedback on Gemma/BlueTTS model loading.
2. On the Pixel 10 Pro, verify sustained screen-off wake, no-touch full turn, safe locked notification handling, cancellation and repeated rearm; measure false wakes and battery drain.
3. Verify the integrated ASR → typed tool → Gemma → TTS flow, failure states, build/signing and data-preserving installation.
4. Review and merge only current validated dependencies (#50, #51, #52 in order), then tag the v0.1 personal beta when all specified physical acceptance gates pass. Old experimental draft PRs and optional bridge #47 are not automatically release scope.

The previously recorded stages are retained for traceability, with **Stage 0 last Complete** and Stage 1 Windows verification still outstanding. Deferred stages remain not Complete. The current product milestone is independent of Stage 3 nutrition.

---



## Stage 0 — Architecture and initial contracts — ✅ Complete

### Goal

Establish repository boundaries and a shared versioned language for data exchanged between components.

### Repositories

- `mosaic-docs`
- `mosaic-contracts`

### Merged deliverables

- system architecture and repository responsibilities;
- multi-repository architecture decision;
- canonical meal, event, sync and Inventory-consumption schemas;
- valid JSON examples and contract validation script;
- initial trust and deployment boundaries;
- initial Phase 1 implementation plan.

### Completion gate

A meal record and event batch can be represented in implementation-neutral JSON and validated against canonical schemas.

### Completion evidence

- `mosaic-docs` architecture PR #1 merged into `main`;
- `mosaic-contracts` Phase 1 contracts PR #1 merged into `main`.

---

## Stage 1 — Windows Core foundation — 🟡 Partial / verification required

### Goal

Run the first reliable Mosaic Core foundation directly on Windows 11 without Docker.

### Repository

- `mosaic-core`

### Deliverables

- `mosaic-contracts` as a Git submodule pinned to a reviewed commit;
- PowerShell setup, validation and contract-update scripts;
- Python virtual environment and package configuration;
- schema loader and `$ref` registry;
- event-type and event-version schema registry;
- contract tests and complete Windows installation instructions.

### Completion gate

On the home computer, a clean clone with submodules can run the setup script, load every schema, validate the canonical examples and pass all tests.

### Current state

The foundation from `mosaic-core` PR #1 is merged into `main`. This stage becomes ✅ **Complete** only after the clean Windows 11 completion check succeeds. Merge state and runtime verification are tracked separately.

---

## Stage 2 — Firebase identity and relay foundation — ⬜ Not started

### Goal

Create a secure cloud rendezvous point so Android and Core do not need to be online or directly reachable at the same time.

### Repositories and services

- Firebase project configuration
- `mosaic-android`
- `mosaic-core`
- `mosaic-docs`

### Deliverables

- separate development Firebase project;
- initial sign-in provider and stable user identity strategy;
- user-scoped Firestore paths for events, Insights and devices;
- Core-consumer metadata model;
- Firestore Security Rules;
- Rules tests using the Firebase Emulator Suite;
- credentials and configuration kept outside Git;
- initial retention and deletion assumptions.

### Completion gate

Two test users are isolated by Rules, authenticated clients can access only their own paths, and unauthenticated or cross-user access is rejected in emulator tests.

### Boundary

Firebase begins after Android has a stable confirmed local record. Meal capture and daily progress must not depend on this stage. Raw meal photos and unconfirmed model estimates are not part of the default event relay.

---

## Stage 3 — Android meal recording and local dashboard — 🟡 Partial / deferred

### Goal

Provide a useful offline nutrition experience before Core or Firebase analysis is available.

### Repository

- `mosaic-android`

### Deliverables

- Room entities for meals and components;
- manual meal creation, editing and deletion/correction semantics;
- stable meal and component IDs;
- quantity, unit, preparation state and nutrition values;
- optional Inventory item references;
- daily protein and calorie totals;
- configured daily goals;
- deterministic remaining-goal calculation;
- local history by date;
- immediate updates after a meal is recorded or corrected;
- restart persistence;
- capture UI that does not require a model or Core connection.

### Current state — 2026-09-06

> Historical snapshot: PRs #18, #19 and #20 subsequently merged, while #21 was closed unmerged. This Stage 3 work is paused in favor of the on-device agent, and remains partial.

Already in `mosaic-android/main`:

- Room-backed persisted meals through a temporary `MealAnalysis`-centric compatibility representation;
- local daily nutrition totals and history display;
- photo capture/review UI and editing of an analysis before saving;
- app/module foundations for nutrition, training and photos.

Open PR #18 — `Add daily nutrition goals and remaining progress`:

- locally persisted calorie and protein goals;
- consumed / goal / remaining progress on Today;
- deterministic remaining calculation clamped at zero;
- unit tests for below-goal, above-goal and invalid input behavior.

Open stacked PR #19 — `Add offline manual meal capture and analyzer boundary`:

- manual meal entry works without network or Core;
- manual meals update the existing local dashboard immediately;
- `MealAnalyzer` accepts image bytes/MIME through an implementation boundary rather than binding the UI to HTTP;
- the old server call is retained behind `HttpMealAnalyzer` as a legacy/development adapter;
- the intended future production adapter is on-device;
- Fit unit tests were added to Android CI;
- CI passed Fit unit tests, database/photos compilation and app assembly on the PR head;
- the stacked branch was installed on a physical Android device and the new capture experience was smoke-tested successfully.

The PRs remain open and therefore none of this new work is considered merged completion evidence yet.

### Remaining work for Stage 3

- review and merge PR #18 and PR #19 after local verification;
- edit/correct and delete already-saved meals offline;
- migrate the temporary `MealAnalysis`-centric storage to canonical `MealRecord` semantics;
- stable meal/component IDs and revision behavior;
- verify restart persistence after creation and correction;
- verify accurate totals and remaining goals after corrections/deletions.

### Completion gate

A user can record and correct meals offline, restart the application, and immediately see accurate daily totals and the remaining amount toward the configured protein and calorie goals without Core, Firebase or a model call.

---

## Stage 4 — Android event outbox and Firebase publishing — ⬜ Not started

### Goal

Convert confirmed Android records into retry-safe immutable events and publish them to the authenticated user's Firestore event space.

### Repository

- `mosaic-android`

### Deliverables

- mapping between canonical Room records and contract DTOs;
- stable aggregate IDs and increasing revisions;
- immutable meal-created and meal-updated events;
- local outbox with pending, sent and failed states;
- Firebase Authentication integration;
- Firestore event publishing;
- duplicate-safe document IDs based on `eventId`;
- retry, reconnection and permission-failure handling;
- visible synchronization state.

### Completion gate

A meal created offline produces a contract-valid immutable event, uploads after connectivity returns, remains scoped to the authenticated user and does not create a second cloud event when retried.

---

## Stage 5 — Core Firebase consumer and contract validation — ⬜ Not started

### Goal

Allow Core to consume cloud events for explicitly configured users and reject invalid input before business storage.

### Repository

- `mosaic-core`

### Deliverables

- secure Firebase credential and configuration loading;
- mapping of allowed Firebase users to local Core users;
- polling or listener-based event consumption;
- envelope and typed-payload validation using the pinned contracts submodule;
- unsupported-version and malformed-event handling;
- checkpoint metadata for efficiency;
- diagnostic or dead-letter handling;
- no reliance on client Security Rules as the only Core authorization control.

### Completion gate

Core downloads a canonical event for an allowed user, validates it successfully, rejects malformed or unsupported events and ignores events for unconfigured users.

---

## Stage 6 — Durable local event storage — ⬜ Not started

### Goal

Persist accepted events safely and preserve their original form, ownership and provenance across Core restarts.

### Repository

- `mosaic-core`

### Deliverables

- initial local database; SQLite is acceptable for the first single-machine slice;
- unique `eventId` enforcement;
- Firebase UID, producer device, source and received-time metadata;
- transaction-safe ingestion;
- idempotent processing independent of checkpoints;
- migrations, restart tests and backup procedure.

### Completion gate

An accepted Firebase event survives restart, remains deduplicated after repeated consumption and can be retrieved exactly with its ownership and source metadata.

---

## Stage 7 — Meal projection and correction history — ⬜ Not started

### Goal

Turn accepted events into a useful current meal view while retaining every prior revision.

### Repository

- `mosaic-core`

### Deliverables

- normalized meal and component projections;
- revision ordering and conflict rules;
- user-scoped queries by meal ID and date range;
- correction history without destructive overwrite;
- provenance links from projection fields to source events;
- optional Inventory references retained as metadata.

### Completion gate

A meal can be created, corrected and queried after restart; Core exposes the latest valid revision while all earlier revisions remain accessible and attributable to the correct user.

---

## Stage 8 — Scheduled analysis and Insight generation — ⬜ Not started

### Goal

Turn synchronized confirmed history into useful proactive intelligence without requiring the user to ask Core a question.

### Repository

- `mosaic-core`

### Deliverables

- scheduled analysis runner;
- catch-up behavior when the computer was offline;
- per-user analysis checkpoints;
- initial weekly nutrition summary;
- detected-pattern and recommendation-candidate outputs;
- evidence references to exact meals and revisions;
- clear distinction between stored facts, deterministic calculations and inference;
- deterministic Insight IDs or equivalent deduplication;
- analysis-run history and failure diagnostics.

### Initial Insight examples

- days in which the protein goal was reached;
- average protein difference between training and rest days;
- repeated evening hunger or late protein concentration;
- missing or incomplete logging periods;
- recommendation candidates that state their evidence and uncertainty.

### Completion gate

After new meal data is synchronized, Core can run a weekly analysis exactly once for the relevant period and produce a durable evidence-backed Insight without user interaction.

This is the first Core intelligence milestone.

---

## Stage 9 — Insight synchronization and Android inbox — ⬜ Not started

### Goal

Deliver Core outputs to Android reliably even if push notifications are delayed or never arrive.

### Repositories

- `mosaic-core`
- `mosaic-android`

### Deliverables

- versioned Insight contract;
- user-scoped Firestore path such as `users/{uid}/insights/{insightId}`;
- durable Insight publication by Core;
- Android Insight synchronization;
- local Room storage for downloaded Insights;
- unread, read, dismissed and archived states;
- evidence and source display;
- duplicate-safe Insight synchronization;
- retry and offline behavior.

### Completion gate

A weekly Insight created by Core appears in the correct user's Android Insight inbox, survives app restart and remains available even when no push notification was received.

This completes the first useful passive end-to-end slice.

---

## Stage 10 — FCM notification delivery — ⬜ Not started

### Goal

Notify the user selectively when a durable Insight is available, without treating notification delivery as the source of truth.

### Repositories and services

- `mosaic-android`
- `mosaic-core` or a trusted Firebase notification dispatcher
- Firebase Cloud Messaging

### Deliverables

- per-installation device registration;
- FCM token refresh and stale-token removal;
- notification preferences by category;
- quiet hours and maximum notification frequency;
- severity and notification-worthiness rules;
- privacy-safe notification payload containing an `insightId`, not the full analysis;
- deep link to the relevant Insight;
- retry and delivery-attempt tracking;
- deduplication so one Insight does not repeatedly notify the same device;
- fallback behavior where Android still discovers the Insight through normal synchronization.

### Completion gate

A durable weekly Insight triggers at most one allowed notification per registered device, respects preferences and quiet hours, opens the correct Insight when tapped, and remains discoverable when FCM delivery fails.

---

## Stage 11 — Meal analysis assistance — 🟡 Partial / deferred

### Goal

Reduce manual entry while preserving user control and the distinction between estimates and confirmed facts.

### Architecture direction

```text
Camera → MealPhotoInput → MealAnalyzer
                         ├─ on-device adapter (preferred production path)
                         └─ remote/HTTP adapter (development or explicit fallback)
                                  ↓
                           analysis estimate
                                  ↓
                         user review/correction
                                  ↓
                     canonical MealRecord
```

The capture UI must not depend on a specific model runtime. The runtime/model can be replaced without changing the canonical meal record or local dashboard.

### Deliverables

- photo- or text-assisted meal analysis;
- replaceable local or remote model adapter;
- preferred on-device production path for immediate mobile analysis on capable hardware;
- `meal-analysis` kept separate from canonical `MealRecord`;
- review, confirmation and correction flow;
- retained assumptions, confidence and original estimate;
- only confirmed output becomes a trusted revision;
- representative-device benchmarking before selecting a production runtime/model.

### Current state

- a tested server-side meal-analysis path exists from earlier work;
- Android PR #19 introduces the replaceable `MealAnalyzer` application boundary and retains HTTP only as a legacy/development adapter;
- no on-device ML runtime or production meal model has been selected or bundled;
- model selection is intentionally deferred until representative Android hardware can be benchmarked for accuracy, memory, latency, battery and thermal behavior.

Because PR #19 is open, the Android boundary is still work in progress rather than merged stage evidence.

### Completion gate

A generated estimate can be corrected and converted into a canonical meal record without losing the original estimate, assumptions or confidence, and normal capture does not require the home Core to be online.

---

## Stage 12 — Inventory module inside Android — ⬜ Not started

### Goal

Add household stock management as a first-class domain module within `mosaic-android`.

### Deliverables

- products, stock, purchases, expiry dates and adjustments;
- Inventory screens and Room storage;
- optional meal-to-stock links;
- explicit raw-to-cooked conversions with confidence and confirmation;
- processing of `inventory.consumption.requested`;
- Inventory remains the owner of final deductions;
- Inventory-related passive Insights and optional notifications.

### Completion gate

A confirmed meal may request consumption from a linked item, uncertain conversions require confirmation and stock history remains auditable.

---

## Stage 13 — Fitness and swimming domains — 🟡 Partial / deferred

### Goal

Apply the proven contracts, Firebase relay, local storage, scheduled analysis, Insight and notification pattern to training data.

### Deliverables

- body measurements and weight;
- strength workouts;
- Wear OS and swimming-session ingestion;
- pace, consistency, decay and weekly-load projections;
- combined nutrition and training analysis;
- evidence-backed weekly summaries and recommendation candidates;
- selective FCM notifications for useful results.

### Completion gate

Core produces a passive weekly Insight that combines confirmed meals, measurements and training sessions, with evidence for every source, and delivers it to Android.

---

## Stage 14 — Optional VPS services — ⬜ Not started

### Goal

Add VPS services only when a capability is not appropriately provided by Android, Firebase or the local Core.

### Candidate responsibilities

- remote model inference when an on-device or Core-local option is inappropriate;
- external webhooks and integrations;
- scheduled cloud workflows that must run while Core is offline;
- media processing too expensive for the phone;
- controlled remote commands;
- vendor-independent relay if Firebase is later replaced.

The VPS must not silently become the canonical personal-intelligence database or the mandatory meal-analysis path.

### Completion gate

A concrete capability requires the VPS, has explicit authentication and retention rules, and can fail without corrupting Core's durable local state or blocking the Android offline experience.

---

## Stage 15 — Broader personal intelligence — ⬜ Not started

### Goal

Expand Mosaic beyond health after identity, synchronization, storage, analysis, permissions and evidence systems are proven.

### Candidate domains

- local photo search and face/place/object metadata;
- documents, email, calendar and notes;
- software projects and repositories;
- controlled tools, scheduled workflows and personal automations.

Every new domain must define ownership, contracts, cloud exposure, permissions, retention, provenance, correction, Insight behavior and notification policy.

---

## Historical implementation sequence — Voice agent (deferred)

The former sequence was a voice-agent product slice, not a renumbering or completion of the original infrastructure stages:

1. Verify the current on-device spoken-turn candidate on Pixel in repeated safe real-world requests (ASR accuracy, final word, latency, TTS, memory and cleanup).
2. Introduce a minimal typed, permission-scoped, read-only Android notification tool.
3. Connect Gemma's tool choice and result handling; speak the last accessible WhatsApp notification through local TTS.
4. Test permission denial, no notification, sensitive lock-screen content, cancellation, and repeatability.
5. Add subsequent local tools only when they unlock actual user actions; evaluate wake-word/assistant activation separately.

**Deferred, not abandoned:** Stage 1 Windows Core verification, nutrition and photos UI, Firebase event path, meal projections, periodic Core analysis, Inbox/FCM and broader domain capabilities. Their status gates remain unchanged until actual verified implementation is merged to `main`.

## Historical first useful product milestone — Voice agent (deferred)

A user on the Pixel can explicitly start a session, ask in Hebrew to read the latest WhatsApp message, have the local agent invoke an authorized Android notification tool, and hear a spoken result — or a truthful no-access / no-message response — **without the home computer or cloud**. No reply/send/delete action is authorized by this milestone.

A real completed device turn and its failure tests are required. Passing CI or having a draft PR alone is not completion.



## Working rule

The project has one primary implementation focus at a time. A stage is marked ✅ **Complete** only when its completion gate is verified and the relevant implementation is merged into `main`.
