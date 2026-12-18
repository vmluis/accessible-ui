# ADR 0001: Consume the library from source through a git tag

## Context

The first module moves from `energy-dashboard` to this repository, and the
dashboard has to consume it as a real pinned dependency. The package is not on
an npm registry and there is no publishing credential, so a registry release is
not available yet. Committing a built `dist/` directory or requiring every
consumer to run a `prepare` build on install would add friction for a package
that only the dashboard uses.

## Decision

`exports` points at the TypeScript source and the dashboard depends on the
repository pinned to a git tag (`v0.1.0`). The consumer's bundler (Vite)
compiles the source like its own modules. `pnpm build` still emits `dist/` with
ESM and declarations so the package is ready for a registry release later.

## Consequences

- The tag pins exact code; updating the dependency is a deliberate version tag
  bump plus a lockfile update.
- The consumer's toolchain must compile TypeScript from `node_modules`, which
  Vite does; a plain `node` consumer cannot import the package until it is built.
- There are no install-time build scripts to allowlist, so CI installs stay
  reproducible with a frozen lockfile.
- Moving to an npm release means changing `exports` to `dist/` and tagging the
  new version; no source change is needed.
