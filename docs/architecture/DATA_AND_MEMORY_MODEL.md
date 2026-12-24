# Data and Memory Model

## Pixel P0 — next milestone (design requirements; verify against existing implementation)
One authoritative local fact store in the installed voice host. Keep schema small and typed:
- Stable fact ID; subject, attribute, normalized value and applicable time; current status.
- Created and updated timestamps; source/provenance identifier, input kind, confirmation/uncertainty state; revision relationship to the prior value.
- Retain only necessary structured evidence, not a raw sentence, PCM or full chat as provenance. A deterministic validated user-stated fact is different from a model inference. No embeddings or generated summary is authoritative.

Memory Gate:
- DISCARD: no durable input or fact, no raw diagnostic retention on this path.
- TEMPORARY: explicit bounded lifetime; inaccessible after expiry and removed per retention policy.
- STORE: create attributable validated fact or deduplicate an equivalent existing fact.
- UPDATE: validated correction to the same fact, atomic revision and current-value switch; ambiguous or hypothetical changes do not silently update. Repeated or stale events must not roll a confirmed correction back.

Recall selects current validated records; revision history is for provenance/correction, not competing current facts. Missing or conflicting evidence yields an honest clarification. Provide a local correction/deletion path; explicit deletion must respect the user's retention choice, not treat unlimited history as mandatory. Verify local boundaries and access; no claim of encryption or deletion beyond tests.

## Deferred Core models
Earlier Source/Artifact/Event/Observation/Relationship/Evidence models and PostgreSQL/pgvector recommendations concern optional Core processing and projections, not Pixel P0. Preserve existing shared domain contracts; inspect and version them only if cross-component transport is approved. See [historical model](https://github.com/adarcook/mosaic-docs/blob/49c712537ff898d66b0aa3d7910a9a231e4a44a5/docs/architecture/DATA_AND_MEMORY_MODEL.md).
