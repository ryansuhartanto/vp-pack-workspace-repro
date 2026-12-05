# vp-pack-workspace-repro

`vp pack` ignores the `workspace` option in the `pack` block.

## Reproduce

```sh
bun install
bunx vp pack
```

`vite.config.ts` sets `pack.workspace` to `["packages/*"]`, so `packages/a` and `packages/b` should each get a `dist`. Instead it builds the root package, which has no entry:

```
error: [root] No input files, try "vp pack <your-file>" or create src/index.ts
```

## Cause

`vite-plus/dist/pack-bin.js` passes the `pack` block straight to tsdown's `resolveUserConfig`. Expanding `workspace` into one config per package happens in tsdown's `resolveConfig` (`resolveWorkspace`), which `vp pack` never calls, so the only effect left is the `[root]` name prefix.

## Versions

- vite-plus 1.9.0 (tsdown bundled in `@voidzero-dev/vite-plus-core` 8.4.0)
- Bun 1.4.5
- Node.js 26.14.0
