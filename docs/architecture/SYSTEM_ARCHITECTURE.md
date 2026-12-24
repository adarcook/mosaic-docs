# System Architecture — Personal Second Brain

## MVP 0 topology (current)
User-initiated actual Pixel microphone capture → existing local Hebrew ASR → local Gemma → local BlueTTS. Validate repeated offline spoken turns before memory expansion. Preserve existing memory and device data; this slice introduces no new memory functionality.

## P0 memory topology (next milestone)
Single Android voice host with user-initiated capture. Local ASR produces validated text; one shared post-ASR path owns the memory decision and retrieves current facts; local Gemma receives only relevant context; BlueTTS speaks the grounded answer. The phone owns memory and must work with Wi-Fi and mobile data disabled after assets are provisioned.

## Runtime boundaries and readiness
- On Android main, inspect the integrated `:personal` build and actual runtime/storage boundaries documented in [the Pixel setup record](https://github.com/adarcook/mosaic-android/blob/main/docs/personal-memory-p0.md). Reuse existing voice components; historical standalone `poc/tensor-llm` work is reference only. Do not create parallel stores or a new app.
- Establish model provisioning/identity, model-file verification, sequential engine readiness, then load/reuse/release and failure states honestly. Existing readiness is sequential: VoiceActivity prepares ASR, Gemma and TTS, disposes workers before advancing, and retains a file-verification state. It does not establish all engines are permanently resident or no reload occurs. Keep valid installed models, avoid redundant setup/downloads, handle routine failure locally and log phase timings without personal content.
- The approved UI and existing ASR and TTS mechanisms are the baseline; change them only where required to close this product loop. The test bridge assists delivery and process smoke, not spoken/memory acceptance.

## Memory and routing (next milestone; not current implementation scope)
A validated post-ASR text boundary already exists in VoiceActivity.continueStage. LlmService creates a fresh conversation and receives the current text. The last displayed transcript/answer restored from preferences is UI/diagnostic state, not semantic memory. Do not retrieve from this state or raw PCM to make a test pass.

For each new turn, distinguish a recall query from a candidate fact or correction, validate subject/attribute/time and source, and apply the memory gate: DISCARD, TEMPORARY, STORE or UPDATE. Resolve a correction against explicit identity/context; if ambiguous, ask, do not overwrite. Only the authoritative current record enters retrieval. Pass typed relevant context to Gemma; it must not fabricate a missing fact or perform tool actions as a consequence of a memory instruction. Use existing local Hebrew TTS to return the validated answer. See [memory model](DATA_AND_MEMORY_MODEL.md) and [security](SECURITY.md).

## Integration and later stages
No new cloud endpoint, Firebase, Windows dependency, new repository, notification tooling, vector store or always-on capture is required. Existing domain records, Core, contract schemas and past voice experiments are preserved and are optional references for future work. Later evidence-linked insights must identify supporting records and uncertainty; future external model access needs a privacy gateway and explicit permissions.

## Evidence
See [current task](../../engineering/CURRENT_TASK.md) for the precise test and reporting contract. Source baseline and historical architecture: [previous system design](https://github.com/adarcook/mosaic-docs/blob/49c712537ff898d66b0aa3d7910a9a231e4a44a5/docs/architecture/SYSTEM_ARCHITECTURE.md).
