# accessible-ui

A small React component library built around accessible primitives: predictable
APIs, semantic markup, and documented keyboard and screen-reader behaviour.

It is not a general-purpose design system. The pieces come from
[energy-dashboard](https://github.com/vmluis/energy-dashboard), where they were
built for one concrete interface first; the reusable parts live here and the
dashboard consumes them as a versioned dependency instead of a copy.

## Status

The first module is extracted: the `Intl` formatting helpers the dashboard uses
for consumption, currency, percentages and UTC dates. It is tagged `v0.1.0`.
No React component lives here yet; the chart shell and keyboard controls stay
in the dashboard until they are needed by a second consumer.

## Install

The package is not published to npm yet. Consumers pin the repository to a tag,
and Vite compiles the TypeScript source directly:

```json
{
  "dependencies": {
    "@vmluis/accessible-ui": "github:vmluis/accessible-ui#v0.1.0"
  }
}
```

`pnpm build` emits `dist/` (ESM and declarations) for a future registry release.
[ADR 0001](docs/adr/0001-source-consumption-via-git-tag.md) records why the
source is consumed directly for now.

## Formatting

```ts
import {
  formatKwh,
  formatCurrency,
  formatSignedCurrency,
  formatDate,
  formatMonth,
} from '@vmluis/accessible-ui'

formatKwh(1234.56) // '1,234.6 kWh'
formatCurrency(12.5) // '€12.50'
formatSignedCurrency(-3.2) // '−€3.20'
formatDate(new Date('2025-01-01T12:00:00Z')) // '1 Jan 2025'
formatMonth(2025, 6) // 'July 2025'
```

- `formatKwh(value)` — one decimal place and the `kWh` unit.
- `formatNumber(value)` — whole numbers with grouping.
- `formatCurrency(value)` — euros, two decimals.
- `formatRate(value)` — euros with two to four decimals, for tariff rates.
- `formatPercent(value)` — percentage with one decimal, from a ratio.
- `formatSignedKwh`, `formatSignedCurrency`, `formatSignedPercent`,
  `formatSignedNumber` — the matching format with `+` or `−` for non-zero
  values; zero has no sign.
- `formatDate(value)`, `formatShortDate(value)`, `formatMonth(year, month)` —
  English UTC dates; `month` is zero-based, matching `Date.UTC`.

The formatters keep the dashboard's locale settings (`en-GB`, EUR, UTC) while
there is only one consumer. They will take locale options when a second
consumer needs something different, not before.

## Development

Requires Node 22 and pnpm 12.

```sh
pnpm install
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

CI runs the lint check, the type check, the tests and the build on every pull
request and on `main`.

## License

MIT, see [LICENSE](LICENSE).
