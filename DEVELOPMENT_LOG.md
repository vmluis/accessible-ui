# Development log

Dated notes on what changed, why, and what comes next. Newest entries at the
bottom; history is appended, not rewritten.

## 2026-12-10 — Repository reserved

The repository exists so the extraction has a destination, but no component
lives here yet. The first version of the library will come from the pieces that
prove reusable in [energy-dashboard](https://github.com/vmluis/energy-dashboard),
not from a speculative API.

The first candidates, in order: number and date formatting, the chart shell and
its keyboard controls, and the cost model if it stays free of UI concerns.
Anything used once stays in the dashboard. The dashboard is the only consumer
until the library is published as a tagged dependency; no component is copied
between the two repositories.

## 2026-12-18 — Formatting module extracted

The dashboard reached its MVP with green CI, so `accessible-ui` now starts
paying for itself. The `Intl` formatting helpers moved here whole: consumption,
currency, tariff rates, percentages, signed changes and UTC dates, with their
tests and the same `en-GB` / EUR / UTC behaviour. The API stays as it was in
the dashboard; locale options wait until a second consumer needs them.

The package is `@vmluis/accessible-ui`, versioned `0.1.0` and tagged `v0.1.0`.
It is consumed from source through a git tag while there is no registry
release, and `pnpm build` emits `dist/` with ESM and declarations;
[ADR 0001](docs/adr/0001-source-consumption-via-git-tag.md) records the
trade-off. The CI workflow now type-checks, tests and builds the package
instead of checking that two docs files exist.

`energy-dashboard` drops its local copy of the module and imports the helpers
from the pinned package; the lockfile records the tag's commit.

Next: keep the chart shell and keyboard controls in the dashboard until they
need a second consumer, then decide whether they move here as components.

## 2026-12-23 — Lint gate with oxlint

CI now checks the library with oxlint before type-checking. typescript-eslint
8.77 does not support the workspace's TypeScript 7.1 yet, so this repository
also pins oxlint 1.99.0 as a dev dependency and runs it through `pnpm lint`.

`.oxlintrc.json` enables the correctness and suspicious categories as errors
with the TypeScript, unicorn, oxc, Vitest and import plugins. No rule is
disabled and the current three source files pass without suppression.

Verified with a frozen lockfile: `pnpm lint` clean (3 files, 154 rules),
`pnpm typecheck` clean, 6 tests passing and `pnpm build` clean. A temporary
`debugger` statement made the gate fail as expected.

Next: keep the formatting module stable until a second consumer needs a new
export or locale option.
