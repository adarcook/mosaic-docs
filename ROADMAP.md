# Mosaic — Roadmap

**Active direction, 2026-12-24.** [Architecture](ARCHITECTURE.md) and the [single current task](engineering/CURRENT_TASK.md) govern development. Main is the baseline; older PRs are reference only. No stage is complete until its acceptance evidence is recorded and its implementation is integrated into main.

## MVP 0 — Voice foundation (current; not complete)
One repeatable manual offline Pixel voice conversation in Hebrew using the existing microphone, ASR, local Gemma and BlueTTS route. Validate actual spoken input, relevant model answer, complete audible playback and repeated turns. The [single current task](engineering/CURRENT_TASK.md) contains the precise acceptance and evidence. No memory development, new application or infrastructure is part of this slice. Preserve existing memory implementation and user data.

## P0 — Proof of Memory (next; not complete)
One reliable manual, Hebrew, offline Pixel experience. First make model provisioning and sequential engine readiness repeatable with the existing approved voice UI. Then add local memory gate, durable updates and retrieval at the post-ASR boundary, and connect retrieval to Gemma and spoken BlueTTS. Prove a correction survives an app restart; the current answer must come from the local store, not earlier UI text. No raw audio or conversation retention on the new memory path. See current task for exact acceptance.

Existing implementation evidence: Android main includes an integrated voice stack and a local memory implementation; the [2026-12-24 device record](https://github.com/adarcook/mosaic-android/blob/main/docs/personal-memory-p0.md) documents synthetic-input ASR, persisted correction/recall and BlueTTS playback on Pixel. It does not establish real microphone input, listener-rated intelligibility, an end-to-end general Gemma voice turn, or all P0 acceptance requirements. Verify and reuse the existing work after the voice MVP, rather than rebuilding it.

## P1 — Proof of Intelligence (planned)
Use only validated memories from P0. Connect multiple distinct synthetic facts and show a useful evidence-linked inference in spoken Hebrew. Label inference as inference and permit correction. The demonstration should be short enough for an interview: multiple moments → recall → correction → a useful supported insight. No external reasoning or vector infrastructure until a measured need exists and the owner approves it.

## P2 — Lower-friction capture (planned)
Opt-in local adaptive triggers, speaker/consent controls, asynchronous transcription, retention and battery safeguards; no unrestricted ambient capture. Reuse approved voice and wake work only after proof of memory and intelligence. Test voice quality and readiness on the actual Pixel. Optional external reasoning and synchronization are separate, permissioned future work.

## Deferred, not deleted
Nutrition, inventory, fitness, photos, notification tools, Firebase relay, Windows Core enrichment, VPS services and previous voice-first release plans are not acceptance prerequisites. Preserve existing code, contracts, artifacts and data. Consult the [historical roadmap](https://github.com/adarcook/mosaic-docs/blob/49c712537ff898d66b0aa3d7910a9a231e4a44a5/ROADMAP.md) or old branches only when a concrete reuse need arises. No automatic merge of old experiments.
