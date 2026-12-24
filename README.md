# Mosaic — Personal Second Brain

Mosaic is a private, local-first second brain on Pixel. It remembers useful facts over time, connects evidence across moments, and speaks useful insights in Hebrew.

## Start here
- [Architecture](ARCHITECTURE.md) — product and ownership boundaries.
- [Roadmap](ROADMAP.md) — ordered milestones, not a parallel task queue.
- [Current task](engineering/CURRENT_TASK.md) — the **one live agent handoff**, including acceptance and progress. Read it before each implementation run.
- [Architecture index](docs/architecture/README.md) — supporting design and historical references.

The implementation baseline is each repository's `main`. The owner may explicitly designate the current documentation review branch as the task handoff until it is integrated; that does not authorize a merge or make review-branch code authoritative. Otherwise old branches, PRs and experiments are reference material. The first milestone is the offline Hebrew voice foundation; memory and insights follow.

## Repositories
- `mosaic-android`: Pixel application, local capture, Hebrew ASR, durable personal memory, local inference and Hebrew speech output.
- `mosaic-docs`: canonical technical direction and current work.
- `mosaic-contracts`: versioned shared schemas; no new cross-component schema is required for the first local slice.
- `mosaic-core`: existing optional Windows processing and analysis foundation, not authoritative Pixel memory.
- `mosaic-server`: optional future services; not required for P0.

Earlier domain features, Windows/Firebase designs and voice/tool experiments remain available as implementation references. The [previous documentation baseline](https://github.com/adarcook/mosaic-docs/blob/49c712537ff898d66b0aa3d7910a9a231e4a44a5/README.md) is preserved in Git history. Do not remove working code or user data merely because a feature is deferred.
