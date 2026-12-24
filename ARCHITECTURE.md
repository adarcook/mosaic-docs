# Mosaic — Architecture

[System architecture](docs/architecture/SYSTEM_ARCHITECTURE.md) is the detailed design; [roadmap](ROADMAP.md) orders milestones. [Current task](engineering/CURRENT_TASK.md) is the single live execution handoff.

## First MVP boundary (current)

Pixel microphone → existing local Hebrew ASR → local Gemma → local BlueTTS → audible Hebrew response. Validate a repeatable offline turn before expanding memory. The [current task](engineering/CURRENT_TASK.md) governs this slice.

## Personal memory boundary (next milestone)

```text
Pixel (explicit manual capture initially, offline)
 -> existing Hebrew ASR
 -> validated post-ASR text
 -> local Memory Gate and durable fact/revision store
 -> query + retrieved current evidence -> local Gemma
 -> local BlueTTS -> spoken Hebrew
```

Android owns durable personal memory. Models are replaceable reasoning engines, not databases or authorities. User corrections supersede old facts without making earlier values current. Persist typed facts and minimal provenance, not whole conversations. Unconfirmed model interpretations are distinct from facts; ambiguous referents must be clarified.

## Current implementation baseline
Android main now documents the integrated `:personal` APK using the existing voice package ID and components. Inspect the current host and actual storage/runtime boundaries first; the historical standalone `poc/tensor-llm` is a reuse reference, not a separate implementation target. Reuse local ASR, Gemma, BlueTTS and existing approved UI; confirm installed package/build identity before device claims. Provisioned model files, sequential readiness, runtime load, release and reuse are distinct. The existing prepare flow releases each worker before the next, so readiness is not simultaneous engine residency.

## Deferred boundaries
No Windows, Firebase, network, notification permissions, new app or new runtime is required for P0. Existing domain data ownership and versioned contracts remain unchanged. Core and cloud services may later consume explicitly authorized projections, never silently replace the Pixel memory source of truth. Historic system design: [previous architecture](https://github.com/adarcook/mosaic-docs/blob/49c712537ff898d66b0aa3d7910a9a231e4a44a5/ARCHITECTURE.md).
