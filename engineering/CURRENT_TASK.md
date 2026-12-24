# Mosaic | Current task (single live handoff)

**Task M-VOICE-01 — First Voice MVP | Status: IN PROGRESS; physical acceptance pending.**

Technical manager (Miki) owns scope, architecture, acceptance and next-task selection. Codex reads this file at each run, implements and validates only this slice, and records dated progress here. This review branch is the explicitly designated handoff until the documentation is approved and merged; source implementation must start from current Android main, not from this documentation branch or an older experiment. Do not merge without the owner's explicit request.

## Deliverable

One stable, user-initiated Hebrew voice conversation on the Pixel 10 Pro, locally and offline: microphone → existing Hebrew ASR → local Gemma → existing BlueTTS → audible Hebrew answer. Repeat the turn successfully without restarting the app. This is the gateway to personal memory, **not** a memory implementation task. Preserve the existing memory feature and user data; do not add or expand memory, retrieval, or insights.

## Implementation contract

1. Before any changes, read AGENTS.md, the roadmap and relevant architecture, inspect Android main and overlapping open/recently merged PRs, and record the exact source commit and installed package/build identity. Inspect the current integrated `:personal` module and its existing voice components first. Historical standalone `poc/tensor-llm` and Zipformer work are reuse references, not instructions to create another app. Preserve package identity, signing, assets, approved UI and working code.
2. Trace the existing microphone → Hebrew ASR → local Gemma → BlueTTS route. Identify the precise missing or unstable seam using existing diagnostics and tests. Reuse provisioned models and current environment; avoid unnecessary downloads, new runtimes, parallel scripts, dependencies or architectural changes. Preparation/file presence, model load, compute, playback and release/reuse are separate states. Fix only verified blockers using small, readable, reversible changes.
3. Test the real voice path, not a shortcut that bypasses the microphone or Gemma. Use synthetic inputs only for automated component/integration tests. Record redacted phase timings, including capture, ASR, Gemma and TTS/playback. Check interruption/empty speech/failed engine handling, complete playback including the last word, and repeated turns. Do not retain private recordings or content in Git or logs.
4. Run focused and regression tests; follow the existing Android CI build gate for the exact candidate. Identify APK SHA, version, signer and commit before any device handoff. Reuse the existing Pixel bridge when suitable; confirm offline operation with assets provisioned. Never infer a heard response or real microphone success from a build, injected PCM or playback-head frames.
5. Work independently on routine reversible blockers. Stop for a real physical interaction, missing permission or consequential scope/architecture decision. Ask for the one exact action needed, state the failing phase and evidence. Open a small draft PR if code changes are necessary; do not merge or mark the milestone complete. If main already satisfies the implementation, validate it rather than create changes just to create a PR.

## Acceptance (not passed yet)

- With Wi-Fi and mobile data disabled, make a manual spoken Hebrew request into the actual Pixel microphone, receive a relevant response produced by local Gemma and hear the complete response through local BlueTTS.
- Complete at least three consecutive independent spoken turns without restarting the app, a crash, dropped speech, stuck capture, premature playback truncation or handoff errors; recover honestly from an empty/failed turn. This does not require durable cross-conversation memory.
- Record actual timings, model/runtime identity, exact source commit, APK and installed version, test commands and observed results. Separate automated tests, CI/artifact, device smoke and owner-confirmed intelligibility. A pending/failed gate stays pending.
- No new memory functions, cloud inference, Firebase, Core/VPS dependency, notification tools, new app/runtime, background recording or wake-word expansion. No regressions to existing user data or approved functionality.

## Progress — append dated results here (implementer)

- 2026-12-23: previous documentation review prepared a later Proof of Memory slice. Preserved in Git history; its source and acceptance must not replace today's voice-first task.
- 2026-12-24: scope clarified with owner: first MVP is the offline Hebrew voice foundation, before memory. Android main contains integrated voice and local memory work (observed `c0b5ebc8c232353e6f83d96fc74aa37deeaa28a7`). Android's [P0 device record](https://github.com/adarcook/mosaic-android/blob/main/docs/personal-memory-p0.md) reports installation and injected synthetic PCM/ASR, Room and BlueTTS playback evidence on Pixel. It explicitly leaves real microphone input and listener-rated intelligibility pending; lexical memory retrieval does not establish a general Gemma voice turn. Do not redo the implemented memory work.
- Next: verify current main/CI/device identities, inspect the integrated host and real voice route, validate/fix only missing links and record evidence. Report the exact next physical action if needed.

- 2026-12-24 (implementation candidate): inspected Android main `c0b5ebc8c232353e6f83d96fc74aa37deeaa28a7`, recent/open PRs and existing integrated host. Baseline exact-main Android Build passed. USB ADB confirmed Pixel 10 Pro, Personal 0.31/code36 with APK SHA-256 `48a3f49d5d68a86280eebc7432aca2c64a9c6b64941683ec69c37e1fb961c5b8`, Zipformer 0.10.1/code12 and provisioned Gemma file of expected size (fresh signer/model hash not checked). Source inspection verified that the Personal host had microphone/ASR/BlueTTS and lexical memory retrieval only; Gemma was absent from its manifest and dependencies. Candidate [Android draft PR #61](https://github.com/adarcook/mosaic-android/pull/61), commit `fa1191f27cd97b59914de512bd924b7be28ad78e`, adds the explicit non-retaining local voice turn using shared existing Gemma worker, existing ASR/TTS and bounded worker release; no new memory or tools. The Windows connection became unavailable before local candidate build; CI runs started (Android Build 51550790475 / 51550834557, Tensor gate 51550834618, Zipformer voice loop 51550834622). Candidate testing, signer/APK identity, installation and physical acceptance remain pending. Reconnect the Windows machine/Pixel; after exact-head green CI, verify candidate and installed certificate, perform a data-preserving matching-signer update, then perform the three manual offline turns and recovery tests. No merge, no milestone completion.

- 2026-12-24 (CI follow-up): first candidate `fa1191f27cd97b59914de512bd924b7be28ad78e` Tensor 51550834618 and Zipformer 51550834622 passed. Android Build failed at Personal Java compilation, job 159322269875: LiteRT-LM 0.18.0 class-file major 65 requires JDK 21, but integrated CI used JDK 17 (major 61). Corrected only the integrated build JDK to match the existing Tensor build; source/runtime/model unchanged. PR #61 current head `dcf5815efbfa8a4012b27e048b398bda764339ab`; new exact-head Android Build 51551406572 / 51551415228, Tensor 51551415104 and Zipformer 51551415098 queued. No APK or device result yet.

## Sources

- [Android main](https://github.com/adarcook/mosaic-android/tree/main)
- [Current Android build and device evidence](https://github.com/adarcook/mosaic-android/blob/main/docs/personal-memory-p0.md)
- [Architecture](../ARCHITECTURE.md), [roadmap](../ROADMAP.md), [security](../docs/architecture/SECURITY.md)
