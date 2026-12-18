# Industrial dashboard and chart standards

> Companion to [DESIGN.md](../DESIGN.md). The master specification takes precedence. Version 1.0.0.

## 6. Industrial data presentation

### Scope, dates, provenance

- Display active source scope in each export and drilldown. Distinguish all plants from individual plant totals; never expose unauthorized plant/line scope.
- Use the plant reporting timezone (VJNR default Asia/Kolkata, IST). Transport timestamps with timezone or explicit UTC; render local time with timezone identified. Format dates unambiguously (e.g., 19 Dec 2026, 14:05 IST).
- Use the business calendar, not the browser date, for shift boundaries, DTD/MTD/YTD. Default Indian financial-year start 1 April **where the business KPI uses FY**. Label exact interval and inclusive/exclusive cutoff. Do not assume shift times: use configured calendar.
- Differentiate event time, ingestion time, source watermark and UI refresh. Display last successful source timestamp and refresh status; a browser poll is not evidence of fresh plant data.
- Distinguish no data, zero, invalid, null, not applicable, estimated, delayed, provisional and stale. Show an em dash with accessible explanation for unavailable value, never convert to zero. Suppress NaN/Infinity; return reason rather than an apparently valid number.
- Use authorized source precision. Show units (t, kg/t, %, ppm, mm, kWh/t, ₹ lakh/Cr, etc.) next to numbers and axes; prefer t/MT exactly as business definitions specify. Do not silently convert units or truncate identifiers. Compact Indian currency display is acceptable with full value in tooltip/export.
- Percent changes differ from percentage-point changes. Zero baseline yields “not computable” rather than infinity. Delta must name the comparator and period (plan, previous shift, prior MTD, etc.). Higher is not inherently better: use KPI-defined direction and tolerance.
- Only show status when the rule, period, threshold provenance and data quality are known. If targets are absent, show “No target configured,” not a green state.

### Semantic state vocabulary

| Token pair | UI meaning | Required redundancy |
|---|---|---|
| success / success-bg | Verified good, passed, completed, within applicable criteria | Check icon + label |
| warning / warning-bg | Attention, nearing approved limit, delayed/stale when configured | Triangle + label |
| danger / danger-bg | Critical violation, failure, rejected, hold when policy classifies it as critical | Octagon/alert icon + label |
| info / info-bg | In progress, informational, planned or model-estimated information | Info or progress icon + explicit label |
| neutral / neutral-bg | Not evaluated, unavailable, inactive or no applicable status | Dash/clock icon + exact label |

State mapping varies by domain; maintain one shared mapping per status dictionary and keep labels faithful to source. Never use success/danger colors simply because a series increased/decreased. Alarm acknowledgment is not resolution; show both. Do not invent alarm severity or flash elements. MES analytics is not a substitute for a safety-rated control or protection system.

### KPI card contract

Each card MUST have metric label, value + unit, reporting period/scope (inherit from visible shared context when identical), comparator if available and a meaningful indication of status or uncertainty if applicable. Optional sparkline requires timestamp continuity and accessible alternative. Show exact baseline and delta formula in drilldown. Avoid unlabeled arrows. Make the card clickable only if it has a real drilldown; use keyboard-accessible link/button and visible affordance.

Example (fictional data):
```
HSM production                    MTD · HSM-2
124,800 t                         Plan: 130,000 t
−5,200 t (−4.0% vs plan)           As of 19 Dec 2026, 14:05 IST
[compact actual-vs-plan trend]      View variance
```

## 7. Visualization standards

Use a chart adapter around the charting library already in the application. If adding a new library, prefer one that supports keyboard-accessible alternatives, time series, heatmaps, zoom, legends and export; ECharts is a reasonable candidate for complex workbenches, not a mandatory migration. Grafana embedded panels should use mapped semantic palettes, consistent units and time range, authorized datasource access and an explicit refresh indicator. Never expose a datasource secret or bypass Grafana RBAC for visual convenience.

### Chart framing and encoding

- A panel title describes measure and scope; axis labels name variable and unit; chart subheader identifies aggregation/window or cohort when relevant. Show visible time interval, timezone and source freshness.
- Default plot height 240–320px for dashboard comparison, 360–520px for engineering workbench; allocate more room to multi-series/heatmaps. No chart inside a tiny card except sparklines. Keep legends compact; wrap or scroll separately.
- Axis ticks 12px, title 14–16px; show low-emphasis gridlines; avoid over-dense labels, unnecessary decimal places, 3D, dual axes by default, embellished gauges and animation on live updates.
- Bars start at zero; other axes may be truncated only with clearly visible values and relevant context. For shared comparisons or small multiples, use shared scales by default. For different units use separate aligned panels.
- Plot missing intervals as gaps; interpolate only as a distinct explicitly identified analytical result, never as raw observation. Keep outliers visible (unless explicit user exclusion with count/reason). Highlight selected points with a marker and accessible details.
- Use stable series keys and palette slots across filtering, sorting and theme changes. Limit simultaneous distinguishable series to six where practical; otherwise provide selection or small multiples. Add direct labels, line dashes, marker shapes or patterns to complement colors.
- Tooltip shows exact x/time, each series label, raw/display value with unit, comparison basis, and flags for missing/estimated points. Make equivalent data accessible by focus, selection or tabular companion. Avoid hover-only essential information.
- Use local chart rendering and debounced/resizable layout. Do not recreate chart instances for theme change if the adapter supports updating options; preserve selected time window and series. Resolve CSS variables to actual computed colors for canvas libraries. Capture theme and query scope in export.

| Encoding | Color token | Line/marker |
|---|---|---|
| Actual/history | chart-actual | 2px solid; selected point marker |
| Plan/target | chart-plan | 2px dashed; labeled |
| Forecast | chart-forecast | 2px dashed/dot-dash; begins after cutoff |
| Forecast interval | chart-band | 15–25% fill; bounds labeled in legend and tooltip |
| Specification limit | chart-spec | 2px solid/dash with explicit USL/LSL labels |
| Statistical control limit | chart-control | 1.5–2px dashed with UCL/LCL labels |
| Center line | chart-center | 1.5px dotted, labeled CL |
| Other categories | series-1…6 | Stable identifiers, distinct marker/shape |
| Heat magnitude | heat-low → heat-mid → heat-high | Sequential numeric legend |
| Signed heat/correlation | heat-negative → heat-neutral → heat-positive | Zero-centered legend; explicit min/max; separate missing swatch |

Specification status and control-rule violation can coexist and MUST appear separately; never infer either solely from the visual color. Use an explicit status marker/annotation over the base series.

### Recommended chart selection

| Question | Preferred visual | Guardrail |
|---|---|---|
| Is production on plan over time? | Actual/plan lines or paired bars | Same unit and time window |
| Which line/supplier contributes most? | Sorted horizontal bar | Show totals/denominator; not a pie by default |
| Why did total change? | Waterfall | Reconcile component effects to final total; disclose residual |
| What is the composition? | Stacked bar / limited donut | Mutually exclusive categories; total vs count labels |
| Where are delays/quality exceptions? | Heatmap or exception matrix | Explicit legends, missing cells separate |
| Is a process stable? | SQC control chart | Baseline/version, limits, sample order and rule flags |
| Are process variables associated? | Scatter / correlation matrix | Sample size, statistic, filter scope, not causal claim |
| How do values distribute? | Histogram, KDE, boxplot | Unit, sample count, bin/bandwidth or quartile definition |
| How did materials transform? | Sankey / lineage graph | Weighted connectors; explicit direction, quantities, yield/loss and unresolved links |
| Which items need action? | Sorted exception table or quadrant | Define thresholds and axes, expose records |
| Forecast risk? | History, prediction and quantile band | Cutoff, horizon, model, interval definition, backtest evidence |
| Skill or capability comparison? | Aligned bars; optional radar with common scales | No aggregated score unless defined; label dimensions |

### SQC / process capability

FAiQMS and IPQMSi statistical views must preserve existing validated computations. The UI shall not choose the baseline or set a sigma multiplier, rule set or specification version silently.
- Show sample selection and chronology, count, parameter/unit, supplier/material/line/grade where relevant, baseline time span, baseline identifier/version, specification version(s), and statistical method (individuals, subgroup-based chart, etc.).
- Keep process control limits separate from engineering specification limits. If they change during the selected interval, segment/annotate by effective version; avoid reporting a single capability statistic across incompatible populations unless methodology explicitly allows it.
- Display WE/Nelson rule results independently, including rule number/name, flagged sample(s), rule evaluation window, criticality as returned by approved logic and “not evaluated” reasons. Incomplete/insufficient data are not passing tests.
- Mark observation violations with symbols and detailed explanation; differentiate out-of-spec from out-of-control.
- Show Cp/Cpk/Pp/Ppk only when method, limits, sample suitability and calculation are available. Distinguish missing vs insufficient population. No visual baseline recalculation; explicit user action with current/proposed baseline diff and provenance if permitted.
- On-demand SQC results show submitted scope, progress/elapsed time where known, cancel/retry where supported, and stale result status if scope changes. Never fabricate progress.

### Timeseries and forecasting

- History and forecast separated at a labeled cutoff. Distinguish planned assumptions (inputs), forecast output and subsequently observed actuals.
- Show model/checkpoint version, training/history window, horizon, frequency, planned regressor assumptions, run timestamp, prediction interval meaning (quantiles/coverage) and backtest metrics by horizon when available.
- Never call a quantile interval a guaranteed confidence interval or claim causality from correlation. Make actual data, simulated values and AI narrative visually distinct.
- Resampling and normalization require method, interval, aggregation, gap handling and original unit or transformed scale in the view. Preserve access to raw data.
- For high-volume traces, use an extrema-aware visualization downsample; display point counts and method and never change source statistics/alert decisions. Full-resolution export must be obtainable subject to authorization and limits.
