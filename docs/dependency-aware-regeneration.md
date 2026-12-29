# Dependency-aware regeneration in a browser map editor

A procedural map editor has two jobs that pull in different directions. It must generate coherent geographic layers, and it must remain responsive while a user edits a world. In [best-map](https://github.com/XLBen/best-map), a TypeScript and Preact worldbuilding editor, the engine addresses this tension by tracking which derived layers need to be recomputed and by moving computation into a worker.

## Model edits as changes to causes

The [world engine](../core/engine.ts) owns the world, command history and derived data. Commands identify the depth at which the world becomes dirty. This gives the engine a way to select the necessary part of the regeneration pipeline after an edit.

The [recomputation pipeline](../core/engine-recompute.ts) covers elevation, climate, hydrology, vegetation and human features. Some changes can take a shorter path. For example, the names and human-feature cases have an early-return path that avoids recomputing natural layers. Elevation changes can require downstream climate calculations. The important design choice is to record dependencies explicitly so the engine can decide where to begin.

Reproducibility matters when editing history. The elevation path computes from a fixed initial state, and the code describes the derived result as depending on the current causes rather than the sequence of edits. Shared derived arrays also require care. Before certain in-place recomputations, the pipeline makes shared data private so that an undo cache is not inadvertently modified.

## Keep expensive work away from the interface

The [worker](../src/worker.ts) holds the computation engine and communicates state changes to the main thread. Its execution path can yield between stages, allowing cancellation checks at those boundaries. Stage reporting provides progress information for selected operations. Cancellation therefore has a granularity determined by the work between checks.

The [worker launcher](../src/engine-spawn.ts) attempts to run a bundled engine from a data URL. The code also handles size limits and startup failures, with a same-origin worker fallback under specified conditions. This design has implications for isolation. A fallback has different access properties, and the launcher tracks whether an isolated worker has already started. The implementation should be read alongside the browser's content security policy and isolation probe when evaluating security properties.

## Verify the intended properties

The repository defines `npm run golden` for deterministic comparisons in `core/golden`, `npm run typecheck` for TypeScript checking and `npm run build` for type checking and bundling. The [engineering evidence index](ENGINEERING-EVIDENCE.md) describes the scope of these commands and the available verification routes.

A focused source review at [commit 6e755c8](https://github.com/XLBen/best-map/commit/6e755c8ae3ab1422dc7ba714417ddbf10f31521e) checked six structural properties, including the golden script target, the type-checking flags, the dirty-state field, the single-chunk worker check and SHA-256 use in the offline build plugin. All six source checks matched. This was a static inspection. The local clone could not complete because of a network resolution error, so the test suite and production build were not run for this review.

The [offline build plugin](../tools/offline-plugin.ts) illustrates another reproducibility concern. It sorts manifest entries and incorporates file hashes and the service-worker code into a version hash. The manifest separates shell assets from lazy font files. This makes the relationship between build contents and the offline version explicit.

## Takeaway

When an interactive application derives large datasets from editable inputs, a useful design is to make dependencies, ownership and execution boundaries visible in code. The editor's dirty-state tracking, shared-data handling and worker protocol address different parts of that problem. The next step for a performance claim would be a repeatable benchmark on a documented machine and commit.

*Disclosure: This article was prepared with AI assistance from the repository's implementation and documentation. The source checks described above were performed during that review.*
