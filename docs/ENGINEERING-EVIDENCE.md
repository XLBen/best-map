# Engineering evidence

This index links implementation and verification sources for the Worldbuilding Map Editor. Commands are provided for reproduction. The results below are repository documentation claims unless explicitly marked as independently run.

## Architecture

- [Developer guide](开发说明.md) describes the world model, command validation, dirty-layer recomputation and worker architecture.
- [World engine](../core/engine.ts) manages command history and derived data.
- [Isolated engine build](../tools/isolated-engine.ts) bundles the computation worker.
- [Offline build plugin](../tools/offline-plugin.ts) produces the service worker and third-party licence inventory.

## Verification

| Check | Command | Evidence and scope |
| --- | --- | --- |
| Type checking | `npm run typecheck` | TypeScript compiler check |
| Fast tests | `npm run test:fast` | Excludes slower suites as defined in package.json |
| Full tests | `npm test` | Vitest suite; README reports 292 files and 3,350 tests at the time of writing. Counts may change. |
| Golden tests | `npm run golden` | Deterministic output comparisons |
| Production build | `npm run build` | Type checking and Vite bundling |
| Browser smoke | `npm run smoke` | Requires a built application and Chrome |

See [package scripts](../package.json) and [README](../README.md). These commands are not evidence of a passing run on your machine. Consult the [Actions run history](https://github.com/XLBen/best-map/actions) for available hosted results.

## Performance

`npx tsx tools/bench.ts --globe` reports stage timings. `node tools/bench-median.mjs 5 -- --globe` runs repeated measurements. The [benchmark script](../tools/bench-median.mjs) supports alternating runs against a Git commit. Compare results on the same machine and record the commit, environment, arguments and repetitions. No independent performance measurement is claimed here.

## Limitations

The [change log](更新记录.md) documents compatibility and platform limitations, including untested devices. The [developer guide](开发说明.md) provides details of the processing pipeline and testing approach.
