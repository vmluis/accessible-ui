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
