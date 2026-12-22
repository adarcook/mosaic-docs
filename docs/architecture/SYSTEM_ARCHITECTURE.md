# System Architecture

## Current architectural authority — Personal Second Brain (2026-12-20)

**Supersedes the voice-agent-first product framing in the historical sections below.** Android is the primary durable source of truth for personal memories; local capture, memory gate, corrections and retrieval must work without Windows Core or cloud connectivity. The prior description of Windows Core as the primary personal-history store applies only to its optional synchronized analysis/projection role, not authoritative phone memory. Existing Android tools, ASR, BlueTTS and Core remain reusable.

Initial opt-in pipeline: user-initiated Hebrew capture → local/asynchronous ASR → memory gate (`DISCARD/TEMPORARY/STORE/UPDATE`) → Android durable memory with provenance, revisions and user feedback → evidence-grounded retrieval → Hebrew spoken response. Automatic triggers come later and require explicit consent, battery/privacy safeguards and physical device verification. LLMs are replaceable inference engines; model guesses are never trusted facts without confirmation. Cross-device synchronization and Core enrichment are optional later boundaries, not prerequisites. See [ROADMAP](../../ROADMAP.md).


## 1. Purpose

Mosaic is a local-first personal intelligence platform. **The active product is now an on-device Hebrew voice agent that performs useful tasks through permission-scoped Android tools**, starting with reading the last accessible WhatsApp notification aloud. Earlier nutrition and photo UX efforts are parked, not destroyed. See [the voice-first product decision](VOICE_FIRST_PRODUCT_DIRECTION.md).

It is not a single large application and it is not a foundation model trained from scratch. It is a system built around:

- domain-owned applications and local data;
- immediate mobile workflows that remain useful offline;
- optional on-device model assistance for latency-sensitive capture tasks;
- an on-device voice-agent loop with low-power wake-word activation, on-demand ASR, tool use and TTS;
- permission-scoped local context collectors such as Android notifications;
- versioned immutable events;
- asynchronous synchronization through Firebase;
- durable local storage and projections in Mosaic Core;
- scheduled analysis and proactive Insights;
- permissions, provenance and evidence;
- optional remote compute for narrowly defined tasks.

Mosaic Core is primarily an asynchronous personal-intelligence engine. It is not required to be an always-online conversational server or an always-available meal-analysis endpoint.

## 2. Architectural principles

1. **Local-first intelligence** — durable personal history, projections and cross-domain intelligence live on the user-controlled home computer.
2. **Tool-first interaction** — the agent is the primary experience. Optional domain adapters own their records and deterministic operations, and expose explicit typed tools when useful; standalone domain dashboards are not MVP prerequisites.
3. **Immediate mobile utility** — read-only local context tools and their permission checks run on Android without Core or Firebase. Future domain calculations remain deterministic rather than LLM guesses.
4. **Optional domain assistance** — nutrition capture, photo indexing and multimodal analysis can later plug into the agent through replaceable local adapters, but are not on the current critical path.
5. **Asynchronous Core** — Core synchronizes, catches up and performs deeper historical analysis when the home computer is available.
6. **Immutable synchronization events** — corrections create new revisions instead of overwriting historical events.
7. **Durable Insights before notifications** — an Insight is stored before any push signal is sent.
8. **Evidence before inference** — every derived Insight retains source references, assumptions and confidence where applicable.
9. **Replaceable infrastructure** — Firebase, model runtimes, model providers and optional VPS workers are adapters with explicit boundaries.
10. **Least privilege and user isolation** — every cloud and local record is user-scoped and access is explicitly authorized.
11. **Notifications are selective** — FCM is a user-controlled signal, not the source of truth and not a delivery guarantee.
12. **Always-available does not mean always-running LLM** — a tiny wake-word component may remain active, while ASR, the agent model, vision and TTS run only when needed.
13. **Permission-scoped local agency** — notification access, microphone access and Android actions are explicit capabilities. Reading local context does not automatically authorize sending, deleting, purchasing or other externally visible/destructive actions.

## 3. High-level topology

The diagram includes both **active** local voice components and **deferred** historical nutrition/Firebase/Core components. The v0.1 personal beta gate is opt-in, no-touch, screen-off wake → immediate fixed local feedback → actually-ready ASR capture → Gemma → read-only notification tool → BlueTTS; domain dashboards and cloud enrichment are not active dependencies. Wake/assistant code already exists experimentally, but is not yet physically accepted for daily use.


```mermaid
flowchart LR
    subgraph Mobile[Android device]
        UI[Mosaic Android UI]
        Wake[Low-power wake-word detector]
        ASR[On-demand local ASR]
        Agent[Local agent / tool router]
        TTS[Local TTS]
        Notify[Notification/context collector]
        Capture[Local meal capture and review]
        LocalModel[On-device multimodal model adapter]
        Room[(Room domain data)]
        Calc[Local calculations]
        Outbox[Immutable event outbox]
        Inbox[Insight inbox]
    end

    subgraph Firebase[Firebase cloud boundary]
        Auth[Firebase Authentication]
        Events[(Firestore user events)]
        Insights[(Firestore user Insights)]
        Devices[(Device registrations and preferences)]
        FCM[Firebase Cloud Messaging]
    end

    subgraph Home[Mosaic Core on Windows 11]
        Consumer[Firebase event consumer]
        Validator[Contract validation]
        EventStore[(Local durable event store)]
        Projection[Domain projections and history]
        Analysis[Scheduled analysis engine]
        Evidence[Evidence and provenance]
        Publisher[Insight publisher]
    end

    subgraph Optional[Optional remote services]
        VPS[VPS workers]
        CloudModels[Selected cloud model APIs]
    end

    Wake --> ASR
    ASR --> Agent
    Agent --> TTS
    Notify --> Agent
    Agent --> Room
    Agent -. tool request .-> UI
    UI --> Capture
    Capture --> Room
    Capture -. optional local inference .-> LocalModel
    LocalModel -. estimate .-> Capture
    UI --> Room
    Room --> Calc
    Room --> Outbox
    UI --> Auth
    Outbox --> Events

    Events --> Consumer
    Consumer --> Validator
    Validator --> EventStore
    EventStore --> Projection
    Projection --> Analysis
    Evidence --> Analysis
    Analysis --> Publisher
    Publisher --> Insights

    Insights --> Inbox
    Publisher -. notification request .-> FCM
    Devices --> FCM
    FCM -. lightweight signal .-> UI

    Analysis -. selected inference .-> CloudModels
    Analysis -. selected heavy task .-> VPS
```

The mobile model adapter is deliberately separate from Core analysis. A future Android runtime may change without changing canonical contracts, Room ownership or the capture/review flow.

The local assistant path is also separate from the asynchronous Core path. Wake-word detection is intentionally lightweight; detecting "Mosaic" activates the heavier ASR → agent → tool → TTS pipeline only for the duration of the interaction. The Windows Core is not required for this loop.

### Voice v0.1 responsive hands-free boundary (2026-10-30)

The first release is a **personal beta** focused on no-touch availability, not maximizing the tool catalog. Android holds only an explicitly enabled wake listener in standby. The wake event must receive prompt feedback from fixed, verified PCM without waiting for ASR/Gemma/TTS initialization. Handoff, microphone readiness and later processing must have distinct cues; the “speak” cue must not precede working capture. Models remain on demand and separately released. A selected Android `VoiceInteractionService` and foreground microphone service must obey Android role/permission/background restrictions and preserve keyguard privacy. The existing signed Zipformer CPU standby implementation requires empirical battery, false-wake, repeated screen-off and interruption measurements; it is not a proven DSP low-power hotword detector.

Release conditions and non-goals are tracked in [Voice v0.1 acceptance](../releases/VOICE_V1_HANDSFREE_ACCEPTANCE.md). Passing a synthetic tool probe or merging individual voice PRs does not satisfy full phone acceptance.

## 4. Component responsibilities

### 4.1 Mosaic Android

Mosaic Android is the primary local agent and must remain useful offline. Its immediate responsibilities are permission-scoped tool dispatch, ASR/LLM/TTS orchestration, explicit user activation and truthful results from Android APIs. Previously built domain data layers are preserved but not the active product.

For optional future domains it already owns or may own:

- Room entities for meals, measurements, workouts, Inventory and other mobile domains;
- local creation, correction and display workflows;
- manual meal capture that never requires network connectivity;
- immediate deterministic calculations such as daily protein/calorie totals and remaining target amounts;
- configurable local daily goals;
- the review and confirmation step that turns an estimate into a trusted operational record;
- stable aggregate IDs and revisions;
- an immutable, retry-safe event outbox;
- the local Insight inbox and notification preferences.

Android does not need Core to answer simple questions that can be calculated from current local records.

#### Local voice-agent boundary

The first tested path starts with a user-triggered **foreground** voice turn; background/wake-word support is a separate later slice:

```text
explicit foreground voice turn (wake word later)
  → local Hebrew ASR
  → local Gemma intent / typed tool selection
  → Android tool dispatcher checks permission and side-effect policy
  → typed result / meaningful unavailable error
  → local BlueTTS response
```

The LLM is not kept continuously active. The wake-word component should be independently replaceable and optimized for low memory, thermal and battery cost.

The **first** tool is read-only access to the latest **currently accessible WhatsApp notification**, gated by explicit Android notification-listener approval. It cannot promise arbitrary historical WhatsApp conversations. Later optional tools may query Room-backed nutrition, local photos, workouts, calendar and other granted context.

Actions that create external side effects, including sending a message, deleting data, making purchases or changing protected settings, must pass an explicit action policy and require confirmation when appropriate.

Android platform integration should prefer supported assistant/background APIs. If Mosaic is configured as the device's assistant, Android's voice-interaction facilities are preferred over an unrestricted always-running microphone service.

#### Meal-analysis adapter boundary

Photo-assisted meal analysis is an optional Android capability behind a replaceable application boundary:

```text
MealPhotoInput → MealAnalyzer → MealAnalysis estimate
```

The intended production behavior is:

- prefer an on-device analyzer on capable hardware;
- retain a remote/HTTP analyzer only as a development tool or explicitly selected fallback;
- keep model/runtime details out of the capture UI and canonical meal contract;
- retain assumptions, confidence and original estimated values when available;
- require user review/confirmation before an estimate becomes trusted meal data;
- keep immediate capture working while Core is off.

The exact on-device runtime and model are selected only after benchmarking representative target hardware for accuracy, memory use, latency, thermal behavior and battery impact.

### 4.2 Firebase Authentication

Firebase Authentication provides user identity and a stable `uid` for Android access. It establishes the initial multi-user boundary without making Mosaic Core publicly reachable.

### 4.3 Cloud Firestore event relay

Firestore provides an always-available rendezvous point between Android and Core.

Suggested event path:

```text
users/{uid}/events/{eventId}
```

Its responsibilities are limited to:

- buffering immutable domain events while Core is offline;
- separating user data by authenticated identity;
- supporting mobile offline writes and retry;
- storing limited device and synchronization metadata.

Firestore is not the canonical long-term intelligence database and is not the default transport for meal photos or unconfirmed analysis estimates.

### 4.4 Mosaic Core event consumer

The Core consumer runs on the Windows 11 home computer and processes events only for explicitly configured users.

It:

1. reads missing Firebase events;
2. validates event envelopes and payloads against the pinned `mosaic-contracts` submodule;
3. rejects malformed or unsupported versions;
4. deduplicates using stable `eventId` values;
5. stores accepted events locally with owner and source metadata;
6. updates projections and correction history;
7. records consumer checkpoints for efficiency without treating checkpoints as the correctness boundary.

### 4.5 Local event store and projections

The local event store preserves the exact accepted event, ownership, producer device, timestamps and provenance.

Projections provide usable current views while retaining history, for example:

- the latest meal revision;
- earlier meal corrections;
- daily and weekly nutrition totals;
- Inventory-owned stock state;
- swimming sessions and derived training metrics.

Core does not replace the operational Room databases, but it owns the durable cross-domain view.

### 4.6 Scheduled analysis engine

The analysis engine is catch-up safe and runs when Core is available.

Initial cadence:

- on Core startup: synchronize missing events and complete pending work;
- periodically: update projections and lightweight derived metrics;
- weekly: generate summaries, detected patterns and recommendation candidates.

The engine combines structured queries, calculations and optional model inference. It must distinguish stored facts, deterministic calculations and inferred conclusions.

Immediate meal-photo analysis is not a scheduled Core responsibility; it belongs to the Android capture experience when supported locally.

### 4.7 Insight publisher

An Insight is a durable user-scoped result generated by Core.

Suggested path:

```text
users/{uid}/insights/{insightId}
```

An Insight may include:

- type and schema version;
- title and concise summary;
- detailed content;
- severity or notification eligibility;
- evidence references;
- generated time and covered period;
- assumptions and confidence;
- read, dismissed or archived state.

The Insight is written to Firestore before any notification is attempted.

### 4.8 Firebase Cloud Messaging

FCM provides a lightweight signal that a new Insight is available.

The message contains only minimal routing data, such as:

```json
{
  "insightId": "insight-id",
  "destination": "insight-detail"
}
```

FCM must not contain the full sensitive analysis, and notification delivery is not required for correctness. Android synchronizes the Insight inbox independently, so a missed push does not lose the result.

Notification dispatch respects:

- per-category opt-in;
- quiet hours;
- frequency limits;
- device registration state;
- duplicate suppression;
- privacy-safe preview text.

## 5. Domain boundaries

### Mosaic nutrition and fitness domain

Owns manual and assisted meal capture, corrections, daily targets, measurements and the mobile dashboard. Daily totals and remaining targets are calculated locally in Android.

Model-generated meal values are suggestions until the user confirms them. Confirmed meal data, not raw model output, is the business record that enters the normal synchronization path.

### Mosaic Inventory

Owns products, stock quantities, purchases, expiry dates, conversions and final stock adjustments. Nutrition events may request consumption, but they do not directly mutate Inventory-owned state.

### Mosaic Swim

Owns workout planning, Wear OS recording and swimming-specific operational data. Core may later combine these events with nutrition and measurements to generate weekly Insights.

### Mosaic Photos

Owns local media ingestion, face clustering and photo search. Core receives selected metadata, entities and evidence references rather than duplicating the complete library by default.

### Mosaic Core

Owns accepted cross-domain event history, local projections, provenance, scheduled analysis and proactive Insights. It does not need to serve remote interactive questions continuously or be reachable when the user records a meal.

## 6. Primary data flows

### 6.1 Android-to-Core event flow

```text
User records or corrects confirmed data in Android
→ Room transaction updates operational state
→ immutable event is added to the local outbox
→ Android publishes the event to the user's Firestore path
→ Core later downloads and validates the event
→ Core stores it idempotently
→ projections and history are updated
```

### 6.2 Immediate local calculation flow

```text
User opens the daily dashboard
→ Android queries Room
→ deterministic totals are calculated locally
→ current protein, calories and remaining targets are displayed immediately
```

This flow works without Firebase connectivity and while the home computer is off.

### 6.3 Local meal-capture flow

Manual path:

```text
User enters meal details
→ Android validates local fields
→ confirmed meal is saved to Room
→ daily totals and goal progress update immediately
```

Assisted path on a capable device:

```text
User captures a meal photo
→ Android reads the photo into MealPhotoInput
→ MealAnalyzer runs through the selected on-device adapter
→ an estimate with confidence/assumptions is shown
→ user confirms or corrects it
→ confirmed meal is saved to Room
→ daily totals and goal progress update immediately
```

Neither path requires Mosaic Core to be online.

### 6.4 Local voice interaction flow

```text
User says "Mosaic"
→ low-power wake-word detector activates the interaction
→ local ASR transcribes the request
→ local agent selects retrieval/tools
→ Android executes only permitted tool calls
→ local agent prepares the answer
→ TTS speaks the response
→ heavy inference components return to idle
```

Example:

```text
"Mosaic, read the latest message from my wife"
→ query authorized recent notifications
→ select matching notification
→ speak its text locally
```

Notification-derived message content is local context by default and is not uploaded to Firebase/Core merely because it was read by the assistant.

### 6.5 Passive Insight flow

```text
Core starts or reaches a scheduled analysis window
→ missing events are synchronized
→ projections are updated
→ evidence-backed weekly analysis runs
→ a durable Insight is written to Firestore
→ eligible Insight triggers an FCM signal
→ Android receives or later synchronizes the Insight
→ the user opens the full Insight from the inbox
```

## 7. Example first useful outcome — active product

A user opens the Mosaic voice experience and asks in Hebrew to read the last WhatsApp message. The local agent dispatches a permission-checked read-only notification lookup, then reads its result through BlueTTS. If notification access is unavailable or the latest message content cannot be found, Mosaic says so instead of inventing a message.

The first device acceptance gate covers a completed spoken loop, repeated use, last-word integrity, permissions, no-notification cases, lock-screen privacy, cancellation and worker cleanup. Neither Firebase nor the Windows Core is required.

**Historical deferred capability:** Android nutrition records, deterministic daily protein totals, asynchronous weekly Core Insights, photo indexing and gallery workflows remain available as future domain/tool adapters; they do not define this initial milestone.

## 8. Multiple users and households

Every cloud event, Insight, device registration and local accepted event carries an owner identity.

The first installation may support one configured Firebase user, but the architecture must avoid global unscoped collections. A later household Core may process several authorized users while preserving:

- separate permissions;
- separate notification preferences;
- user-specific evidence and Insights;
- explicit rules for shared household domains such as Inventory.

## 9. Interactive access

On-device interactive access is an intended Android capability and does not require Core reachability.

The preferred direction is a local assistant that can be activated by an explicit wake word, interpret Hebrew speech locally, use permission-scoped tools over local context and answer through TTS. This capability should remain useful while the home computer and Firebase are unavailable.

Interactive access to the deeper Windows Core remains optional and deferred. It may later provide historical or compute-heavy answers when Core is reachable, but the Android assistant must not depend on it for ordinary local actions.

## 10. Non-goals for the voice-first slice and retained passive architecture

- exposing Mosaic Core as a public internet server;
- requiring the phone and home computer to be online simultaneously;
- requiring direct HTTP access to the home Core for meal recording or meal-photo analysis;
- using FCM as persistent storage or a guaranteed queue;
- storing the entire personal-intelligence database in Firestore;
- uploading meal photos to Firebase by default;
- treating model estimates as trusted nutrition facts before confirmation;
- unrestricted autonomous agents;
- keeping a general-purpose LLM continuously active only to detect the wake word;
- covert or permission-bypassing microphone/notification collection;
- fully automatic destructive actions;
- shipping nutrition/photo dashboards as prerequisites for the first usable voice agent;
- claiming full WhatsApp chat-history access from Android notifications;
- automatic stock deduction from uncertain meal estimates;
- complex multi-tenant SaaS administration;
- real-time model-backed conversation from every location.

## 11. Headset microphone voice baseline

Pixel Buds Pro 2 microphone wake with the phone far away within Bluetooth range
is a baseline requirement, pending physical verification. API 31+ communication
routing uses AudioManager.setCommunicationDevice with an enumerated HFP/SCO or
LE headset sink. A2DP playback alone does not provide microphone capture, and
selection acceptance does not prove active input or audible output. Observe
communication-device changes and actual AudioRecord/AudioTrack routing.

The first Android slice is a compiled, unwired route lease with bounded selection,
focus/mode ownership and stop-before-release semantics. It introduces no wake IPC
contract or enabled headset mode. Before integration, define one route owner
across signed companion :wake, request capture and :tts, with explicit handoff,
verified headset input before ready and continuous output checks through cached
ack, answer and rearm. Never infer source identity from the output sink ID.
Stop on route/focus loss; reconnect must revalidate eligibility and permissions.
No silent phone-microphone or speaker fallback. Continuous HFP/LE capture may
consume phone/buds power and affect media; measure before acceptance.

Official Android references: [routing](https://developer.android.com/develop/connectivity/bluetooth/ble-audio/audio-manager),
[AudioManager selection](https://developer.android.com/reference/android/media/AudioManager#setCommunicationDevice(android.media.AudioDeviceInfo)),
[focus](https://developer.android.com/media/optimize/audio-focus).

Headset integration follow-up (2026-10-31): HeadsetRouteService now owns one
foreground communication lease across companion :wake, request capture and :tts.
Signed IPC carries an opt-in flag and transient sink/input IDs/type; controller
requires companion code10 in headset mode. AudioRecord prefers and verifies the
source before ready; communication AudioTrack output verifies the sink with silent
pre-roll before speech, guards writes and pauses/flushes on rerouting. An early
authenticated detection callback requests a model-independent 80ms ack; native
cleanup/Binder-death still gates request handoff. Headset turns do not request
screen wake. Ambiguous/missing headset routes pause; there is no app fallback.
Audio routing callbacks are asynchronous, so disconnect leakage and screen-off
reliability remain physical acceptance gates. These details supersede the initial
unwired status above; no model/backend or cloud contract changes.


Headset installation/service follow-up, 2026-10-31: the user supplied the original
matching key and the guarded exact-source update succeeded. Current installation
is Voice 0.27.1/code31 (`8dfa345`) + wake0.9/code10, retaining data/models and grants.
The missing-key block above is historical. Background restore now observes return
to normal audio mode under existing consent, deduplicates/bounds retries and never
restarts after explicit Stop. A live ordinary process-termination probe produced
a fresh system-bound assistant and a restore attempt without Activity launch;
headset capture paused because no Bluetooth headset was currently available.
This proves rebinding/attempted restoration only. Full headset screen-off speech,
reboot, audio interruption recovery and battery acceptance remain pending in #58.


ASR-43 correction, 2026-10-31: the owner's acoustic trial on 0.27.1 failed.
Headset input was briefly verified with screen off, then Android reset controller
communication mode after about six seconds while recording occurred in another
UID. Brief route health was not sustained acceptance. Android #58 changes the
ownership contract: foreground wake companion code11 owns its own standby
focus/mode/input and ack; after mic/route cleanup and observed process death,
controller code32 acquires capture/playback routing. It releases communication
routing during ASR/Gemma thinking and reacquires before TTS. This supersedes the
single cross-UID lease design. No silent keepalive or mode-refresh workaround.
Wake contract v2 rejects incompatible headset owners. Companion adds normal
MODIFY_AUDIO_SETTINGS and mediaPlayback FGS for its own route/ack; no new Bluetooth
runtime grant or raw-audio retention. Physical >60s screen-off input, acoustic
wake and full request/rearm must be reverified; no completion claim.


ASR-44 diagnostic follow-up: owner reported no acoustic response on 0.28 despite
fresh verified-input health and no detected/dispatch markers. Wake acceptance is
failed, not pending success. Owner agreed to a coordinated 20s same-input probe in
volatile RAM: compare native KWS against the same pinned greedy ASR, then retain
only closed boolean/variant-code diagnostics. No raw audio/transcript files or
arbitrary text logs; no production wake matching/threshold broadening. Debug-only
one-shot setup requires existing listening consent and is consumed once. Pending
results belong in Android #58/ASR-44; no release or roadmap completion.


ASR-45 background-turn correction: a later ack-only attempt had confirmed wake
and dispatch but no request capture/ready marker. Controller code34 now schedules
accepted-wake capture from Activity creation/new intent independently of UI resume,
only after the existing visible microphone/playback FGS is promoted. Generation
checks prevent duplicate/stale starts and preserve explicit Stop/timeouts. Manual
push-to-talk and all role/runtime/keyguard rules remain. No screen-wake request,
model/threshold/route/volume change. Exact-source install and actual screen-off
full-turn verification remain required; this is not release acceptance.

ASR-45 delivery refinement: the failed manual Activity was observed STOPPED with
Pending New Intents. Headset wake candidate code34 therefore uses a separate,
non-exported lock-visible turn host that finishes afterward, preserving manual
UI lock visibility and the existing VoiceActivity preference file. It requests no
screen wake and still waits for FGS promotion before capture. Physical delivery/
screen-off turn acceptance is pending; internal Activity orchestration remains.
