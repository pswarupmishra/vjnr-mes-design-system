# VJNR MES — Master Design System

**Version:** 1.0.0 (proposed implementation baseline)  
**Scope:** VJNR MES React applications — VizFlow, FAiQMS, IPQMSi and Value Tracker  
**Date:** 19 December 2026  
**Ownership:** VJNR MES Product / Architecture team (proposed; confirm internally)  
**Status:** Implementation-ready specification; requires application-level validation and business approval before adoption.

This file is the authoritative visual and interaction contract for new or modified frontends. It is not a replacement for business requirements, statistical methodology, API contracts, access-control policies or operational safety procedures. **MUST** denotes a release requirement; **SHOULD** denotes the default with documented exceptions; **MAY** denotes optional behavior. All numerical examples are illustrative, not JSW plant measurements.

## 1. Visual direction

Design for an industrial decision environment: quiet, precise, high information density and clear exception handling. Users should be able to identify **what changed, where, when, against which benchmark, and what action is available** without deciphering decoration.

- Use one original steel-blue action accent, neutral surfaces and a dedicated semantic status family. Keep blue distinct from alarm and quality states.
- Prioritize data over containers. Align metrics and related axes; make comparative values directly comparable.
- Use flat surfaces, subtle borders, disciplined spacing and restrained radius. Reserve elevation for transient overlays.
- Use clear, descriptive sentences and sentence-case labels. No marketing hero areas, gradients, glassmorphism, decorative number labels, mascot imagery, ornamental badges or redundant page introductions.
- Operational views prioritize exceptions and traceability; executive views prioritize outcomes, plan gaps and trends; engineering views prioritize data, analysis controls and provenance.
- Use the approved corporate logo only when supplied. Never fabricate corporate branding or copy another product's interface, assets, wordmark, proprietary font or distinctive styling.
- This specification proposes visual defaults; do not reinterpret existing operational thresholds, formulas, workflows or authorizations as design decisions.

## 2. Research basis and adoption decisions

Reviewed the primary [VoltAgent/awesome-design-md repository](https://github.com/VoltAgent/awesome-design-md), its [README](https://github.com/VoltAgent/awesome-design-md/blob/main/README.md) and [MIT license](https://github.com/VoltAgent/awesome-design-md/blob/main/LICENSE), and retrieved the nine individual Markdown files listed in Appendix A.

The repository uses machine-readable front matter plus prose to describe token roles, visual hierarchy, component geometry, responsive rules and agent guidance. It is a valuable design-reference collection, not an installed component framework or a compliance certification. Several entries analyze marketing pages rather than production applications, and some omit complete interaction or light/dark states. In the inspected Linear folder, the listing contained DESIGN.md and README.md rather than the preview files described in the repository README. Do not assume every entry has a preview.

| Inspected source | Transferable principle | VJNR MES decision |
|---|---|---|
| Linear | Multiple neutral surface levels; limited accents; compact controls | Dark console surfaces, disciplined action color and dense workbench controls |
| Stripe | Tabular figures, data grouping, primary/secondary action distinction | Aligned numeric KPIs, units, financial and production comparisons; no gradient or brand typography |
| IBM | Four-pixel rhythm, low-elevation structure, enterprise component consistency | Systematic spacing, flat panels, forms and tables |
| SAP | Persistent navigation context and subordinate product tabs | Plant/line/date scope, module rail and breadcrumbs |
| Palantir | Two-polarity technical presentation and machine-readable context | Original analytical workbench with clear lineage, identifiers and timestamps; no brand indexing motif |
| Retool | Ruled comparison rows and structured internal-tool layout | Dense editable planning grids, split-pane investigations and aligned key/value pairs |
| Sentry | Different densities for operational/reference content; visible primary action | Incident and processing-state visibility, not its marketing colors or illustrations |
| Databricks | Distinct metadata typography and structured content blocks | Model, run, dataset and source details in AI and engineering tools |
| Vercel | Fine-grained neutral states and consistent compact control geometry | Restrained focus, hover, disabled and technical metadata styling |

The following tokens, layouts and requirements are an original synthesis for VJNR MES, not an imitation of the source interfaces. The reference files do not establish any plant-specific KPI threshold or statistical rule.

## 3. Design tokens — canonical CSS contract

Implement the following as a shared CSS module (suggested: `src/design-system/tokens.css`). Components MUST consume semantic custom properties rather than hard-coded color values. This block is the canonical implementation seed. All units are CSS pixels unless stated otherwise; rem-based type respects browser font settings.

```css
:root {
  color-scheme: light;
  --bg: #F1F5F8;
  --surface: #FFFFFF;
  --surface-raised: #FFFFFF;
  --surface-inset: #E7EDF3;
  --surface-hover: #EAF1F6;
  --surface-selected: #E1EFF8;
  --text: #172B3D;
  --text-secondary: #455C70;
  --text-muted: #536B7F;
  --border: #CAD5DF;
  --border-control: #71869A;
  --action: #145D88;
  --action-hover: #104D72;
  --action-pressed: #0C3C5D;
  --on-action: #FFFFFF;
  --link: #145D88;
  --focus: #145D88;
  --success: #14633E;
  --success-bg: #E5F4EA;
  --warning: #825000;
  --warning-bg: #FFF1D1;
  --danger: #A42130;
  --danger-bg: #FCE8E9;
  --info: #18577D;
  --info-bg: #E2F0FB;
  --neutral: #475D70;
  --neutral-bg: #E6EDF3;
  --disabled-bg: #E7EDF3;
  --disabled-text: #536B7F;
  --overlay: rgb(15 31 46 / 48%);
  --shadow-popover: 0 4px 12px rgb(15 31 46 / 12%);
  --shadow-dialog: 0 12px 36px rgb(15 31 46 / 20%);
  --chart-grid: #D4DFE8;
  --chart-axis: #536B7F;
  --chart-actual: #145D88;
  --chart-plan: #536B7F;
  --chart-forecast: #7043A1;
  --chart-band: #7043A1;
  --chart-spec: #A42130;
  --chart-control: #825000;
  --chart-center: #455C70;
  --series-1: #145D88;
  --series-2: #087D73;
  --series-3: #7043A1;
  --series-4: #AD5A13;
  --series-5: #A13268;
  --series-6: #536B7F;
  --heat-low: #E6F3F8;
  --heat-mid: #74AEC7;
  --heat-high: #145D88;
  --heat-negative: #285CA0;
  --heat-neutral: #F0F3F6;
  --heat-positive: #B34E25;

  --font-sans: "Inter", "Segoe UI", system-ui, sans-serif;
  --font-mono: "IBM Plex Mono", "Consolas", ui-monospace, monospace;
  --text-xs: .75rem;
  --text-sm: .8125rem;
  --text-base: .875rem;
  --text-md: 1rem;
  --text-lg: 1.125rem;
  --text-xl: 1.375rem;
  --text-kpi: 1.875rem;
  --text-kpi-lg: 2.25rem;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 10px;
  --radius-pill: 999px;
  --header-height: 56px;
  --sidebar-width: 232px;
  --sidebar-collapsed: 56px;
  --control-height: 36px;
  --row-height: 36px;
  --touch-target: 44px;
  --duration-fast: 120ms;
  --duration-normal: 180ms;
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --bg: #101C28;
  --surface: #172635;
  --surface-raised: #203142;
  --surface-inset: #111F2D;
  --surface-hover: #26394B;
  --surface-selected: #24445C;
  --text: #EAF2F8;
  --text-secondary: #BCD0E0;
  --text-muted: #9CB2C5;
  --border: #354B5F;
  --border-control: #8199AE;
  --action: #86C8F0;
  --action-hover: #A5D9F7;
  --action-pressed: #6DB6E6;
  --on-action: #102838;
  --link: #86C8F0;
  --focus: #A5D9F7;
  --success: #8DE2AC;
  --success-bg: #193C2F;
  --warning: #FFD17D;
  --warning-bg: #42331E;
  --danger: #FFACB4;
  --danger-bg: #492A34;
  --info: #A5D9F7;
  --info-bg: #203D50;
  --neutral: #BCD0E0;
  --neutral-bg: #2A3D4D;
  --disabled-bg: #26394B;
  --disabled-text: #9CB2C5;
  --overlay: rgb(0 0 0 / 65%);
  --shadow-popover: 0 4px 12px rgb(0 0 0 / 30%);
  --shadow-dialog: 0 12px 36px rgb(0 0 0 / 45%);
  --chart-grid: #344B60;
  --chart-axis: #9CB2C5;
  --chart-actual: #86C8F0;
  --chart-plan: #BCD0E0;
  --chart-forecast: #C3A6FF;
  --chart-band: #C3A6FF;
  --chart-spec: #FFACB4;
  --chart-control: #FFD17D;
  --chart-center: #BCD0E0;
  --series-1: #86C8F0;
  --series-2: #70D6C1;
  --series-3: #C3A6FF;
  --series-4: #FFBA72;
  --series-5: #F7A5D0;
  --series-6: #BCD0E0;
  --heat-low: #203748;
  --heat-mid: #447D9B;
  --heat-high: #A5D9F7;
  --heat-negative: #83B6FF;
  --heat-neutral: #26394B;
  --heat-positive: #FFAC77;
}

* { box-sizing: border-box; }
body { margin: 0; background: var(--bg); color: var(--text);
       font: 400 var(--text-base)/1.5 var(--font-sans); }
:focus-visible { outline: 2px solid var(--focus); outline-offset: 2px; }
.numeric { font-variant-numeric: tabular-nums lining-nums; text-align: end; }
@media (prefers-reduced-motion: reduce) {
  :root { --duration-fast: 0ms; --duration-normal: 0ms; }
}
@media (pointer: coarse) {
  :root { --control-height: 44px; --row-height: 44px; }
}
[data-density="comfortable"] { --row-height: 44px; --control-height: 44px; }
```

### Token application

- `--bg`: workspace; `--surface`: cards, toolbars and tables; `--surface-inset`: nested chart/list areas; `--surface-raised`: menus and overlays.
- Decorative lines use `--border`. Interactive boundaries requiring contrast use `--border-control`. Do not rely on a subtle line alone to convey a focus or selected state.
- Primary buttons use action/on-action; secondary buttons use surface/text with border-control; ghost controls use text or link and hover surface.
- Semantic foregrounds MUST be paired with their corresponding background and text/icon label. A severity can be critical regardless of brand accent.
- Use a consistent theme for data and chrome; no automatic CSS inversion of charts, logos or images.
- Font files must be locally hosted or approved internal assets, with their respective licenses. Use system fallback when unavailable. No external CDN dependency by default.
- Do not customize application-specific colors independently. Extend centrally only through documented review.

## 4. Typography, spacing and layout primitives

| Role | Size / line height | Weight | Use |
|---|---|---|---|
| Display KPI | 36 / 44 | 650–700 | Single executive lead metric |
| KPI value | 30 / 36 | 600 | Dashboard card |
| Page title | 22 / 30 | 650 | One H1 per page |
| Section title | 18 / 24 | 600 | Dashboard area or workbench region |
| Panel title | 16 / 22 | 600 | Chart/card/modal subheading |
| Standard body | 14 / 21 | 400 | Instructions, forms, table text |
| Compact labels | 13 / 18 | 500 | Navigation, filters, dense table headers |
| Metadata | 12 / 16 | 400–500 | Units, provenance, timestamps, chart ticks |

Use tabular numerals for numeric columns and metrics; right-align numeric columns, left-align text and identifiers. Monospace only for technical IDs, query fragments, version and model identifiers where helpful. No tiny text for alarms, status or actionable controls.

Scale: 4/8/12/16/20/24/32/40/48. Standard panel padding 16; dense data panels 12; executive sections 20–24. Grid gap 16 desktop and 12 small screens. Group related controls in 8–12 spacing; distinguish sections by 20–24. Radius 6 for inputs/buttons, 10 for panels, 4 for badges; pills only for compact chips or toggles. Charts and tables share alignment. No default card shadow; popovers and dialogs alone use elevation tokens.

## 5. Application shell and responsive behavior

Common anatomy, in order:
1. Fixed-height global header: product name, authorized plant/site context, current user, theme toggle and relevant global controls.
2. Persistent module sidebar: grouping by task; icon and concise text, active item with selected fill, text and an unmistakable edge marker. Avoid scrolling entire application inside multiple nested containers.
3. Page header: breadcrumbs when hierarchical; page title, relevant actions, compact data freshness/timezone.
4. Shared scope/filter bar: plant → shop → line → product/supplier/grade/parameter as applicable; date/shift; active filter chips; Apply/Reset where appropriate.
5. Main: relevant metrics, analytical view, exception queue or drilldown. Keep decision-critical evidence first.

Use CSS grid, fluid widths and min-width:0 for panels. Do not impose a marketing max-width on analysis pages. A wallboard may use wider gutters. Panels can scroll horizontally only where a genuine data matrix needs it; reserve a local scroll region with sticky identifiers and header. Never overflow the entire page horizontally.

| Viewport width | Shell | Grid / panel behavior |
|---|---|---|
| ≥ 1600 | Full sidebar, 24px gutters | 12-column grid, 4–6 KPI columns if each card has ≥ 200px available |
| 1280–1599 | Full sidebar, 16px gutters | 12 columns; 3–4 KPI cards; comparison panels 6/6 or 8/4 |
| 1024–1279 | Collapsible sidebar (default rail) | 8 columns; 2–3 KPI cards; wide analysis stack if needed |
| 768–1023 | Rail or drawer, 12px gutters | 4–8 columns; 2 KPI cards; filters wrap / drawer |
| < 768 | Accessible navigation drawer; no permanent sidebar | One-column layout; touch targets ≥44px; essential summary before dense detail; avoid forcing editing workflows into unreadable grids |

Use actual available panel width (container queries or grid templates) in addition to viewport breakpoints. At narrow widths, move secondary actions to an overflow menu, retain explicit labels for key actions and present full-width chart on demand. Tabular analytics retain column names and accessible scrolling, with optional prioritized columns rather than silently discarding values. Test at 1920×1080, 1440×900, 1280×720, 1024×768, 768×1024 and 390×844, and with browser zoom up to 200%.

### Screen archetypes

- **Executive:** header + filters, 4 primary KPIs, 2 comparative trend/variance views, exception or insight table, further analysis on scroll. Avoid equal-size cards when one result warrants more space.
- **Operations:** compact scope and freshness, high-priority exceptions and current state, production/quality detail grid, drilldown panel. Do not push critical status below decorative material.
- **Engineering workbench:** compact toolbar, parameter/entity selector, primary canvas (at least 60% of desktop content width when a side panel exists), synchronized detail and evidence. Collapse or resize optional inspector.
- **Administration/CRUD:** page actions, search, status counts, table, drawer or dedicated form. Show permissions and save outcome when relevant.
- **Wallboard/public read-only:** no editing chrome; larger metrics and explicit last successful refresh; rotate only if user opted in; stop rotating when user interacts.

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

## 8. Reusable React components

Build a shared design-system layer adjacent to app code. Existing frameworks and dependencies take precedence; wrap proven primitives instead of implementing inaccessible widgets from scratch.

| Component | Required API / behavior |
|---|---|
| AppShell / SideNav / PageHeader | Authorized routes, active route, breadcrumbs, header actions, responsive navigation |
| ThemeProvider | light/dark/system, per-user preference, theme tokens, chart update, no flash on start |
| ScopeBar / DateRangeControl / ShiftSelector | Controlled scope, calendar, date interval, apply/reset, validation, URL synchronization where safe |
| Button / IconButton | variant: primary/secondary/ghost/destructive, size, loading, disabled, accessible name; only one dominant action per task group |
| Field / Select / DateInput | Persistent label, helper/error association, required state, accessible keyboard use; numerical unit and range visible |
| Panel / ChartPanel | Title, contextual actions, loading/error/empty states, source/period metadata, flexible content, accessible alternatives |
| KpiCard / MetricDelta | metric, value, unit, period, benchmark, directionality, quality state, optional sparkline, drilldown |
| StatusBadge / SeverityMarker | Semantic intent with label/icon; no color-only meaning; consistent dictionary mapping |
| DataTable / MatrixTable | Column schema, sort, filter, stable row ID, selection, sticky header, pagination/virtualization, numeric format, keyboard navigation; explicit export scope |
| FilterChip / Tabs | Close/reset action, keyboard support, selected state and counts only when meaningful |
| DetailDrawer / Dialog | Labeled title, initial and restored focus, modal focus trap when applicable, escape/close; unsaved-change guard |
| Toast / InlineAlert / ErrorBoundary | Outcome and recovery, non-blocking updates, persistent critical errors, accessible announcement; sanitized error details |
| DataFreshness / SourceMeta | Source watermark, last success, refresh state, timezone, invalid/stale indicator |
| JobProgress | Job ID, processing state, determinate progress only if reported; cancel/retry if supported |
| InsightPanel | Model/run/source, factual evidence, generated narrative, limitations, feedback/action, no autonomous mutation |
| ExportMenu | CSV/PDF/PPT/PNG only where implemented; current vs full authorized dataset, scope/interval/provenance, job feedback |

### Interaction sizing and states

- Compact inputs/buttons 36px minimum desktop; dense table rows 36px; comfortable/touch 44px. Icon graphics typically 16–20px in labeled buttons; icon-only hit area at least 36px desktop and 44px touch. Use one icon library such as existing Lucide implementation; no decorative emoji as UI icons.
- Buttons use action tokens with hover/pressed, disabled and loading variants. Loading preserves width and label or clear progress label; prevent double submissions. Destructive action must be explicit and require confirmation when irreversible or operationally material.
- Forms: show inline field errors (not just red outlines), preserve valid inputs on failure, mark required fields and validate before save. Focus first invalid field on submit. Show permitted ranges/units from business rules. Pending changes must not be represented as committed.
- Data tables: fixed column types and units; right-align numbers; headers clearly sorted with direction; totals and subtotals visually distinct; avoid zebra striping when row shading conveys status. Hover highlight is not selection; selected row has checkbox or explicit selected state. Preserve scroll/filter context after drilldown and refresh.
- Use side drawers for read-only detail; width 440–560px where space allows. Large analysis occupies a page or full-width split view. Dialogs for focused forms/confirmation, not broad analytical tables. On mobile use full-screen detail.
- Skeletons match expected geometry but do not display invented numbers; preserve prior data with a “Refreshing” or “Stale” label during passive refresh. First load, no result, permission denial, source outage and partial results need distinct recoverable states.
- Live refresh must not dismiss a dialog, alter a user's selected row, reset scroll or overwrite dirty input. Show concurrent-change conflict with review/reload where supported. No fake “Saved” before server acknowledgment.

### Typed presentation contract (illustrative, adapt to existing APIs)

```ts
type Intent = "success" | "warning" | "danger" | "info" | "neutral";
type DataState = "valid" | "stale" | "missing" | "invalid" |
                 "provisional" | "not-applicable" | "not-evaluated";
interface MetricView {
  id: string;
  label: string;
  value: number | null;
  unit: string;
  from: string; to: string; timezone: string;
  sourceAsOf: string | null;
  state: DataState;
  comparator?: { label: string; value: number | null; };
  direction?: "higher-better" | "lower-better" | "range" | "neutral";
  intent?: Intent;
  statusLabel?: string;
}
interface ChartSeriesView {
  id: string;
  label: string;
  unit: string;
  role: "actual" | "plan" | "forecast" | "control" | "specification" | "category";
  points: { x: string | number; y: number | null; state?: DataState }[];
}
```

These are presentation models, not new backend endpoints. Map verified API output through adapters. Use finite-value validation; never infer a business decision from null or omitted fields. Prefer existing library functions for locale-aware formatting.

## 9. Application profiles

All profiles use the same primitives, colors, navigation logic and state models. A profile changes composition and information density, not global semantics.

### 9.1 VizFlow — Production Simulation / Management Insights

- Executive view: page scope and DTD/MTD/YTD with visible exact dates; KPI portfolio by mill; actual vs plan and variance; ranked drivers only where supported by evidence; insight panel downstream.
- Simulation workspace: historic data and selected forecast KPI(s), planned-input editable grid for remaining KPI(s), assumptions/method, run controls, results with actual/history/cutoff/forecast/bands. Keep inputs separate from predictions.
- Model selector shows authorized available models, checkpoint availability and informative errors; tone control only changes narrative voice, never underlying metrics. Show run state and cancellation where implemented.
- Backtesting: horizon, MAE/RMSE/bias/coverage and evaluation time range when returned; compare like-for-like models on a consistent test set. No implied model performance without evidence.
- “Ask VizFlow” upload/Q&A: accessible source selector, request state, evidence references and limitations; preserve audit trail and no invented citations.
- Exports include filter context, timestamp, forecast assumptions and source/model provenance. Never switch business model because the design requests it.

### 9.2 FAiQMS — Ferroalloy Quality and Supplier Analysis

- Supplier/material/specification/element/date filter bar; material sample counts and data quality; supplier × FA matrix with elements (C, Mn, etc.) as columns where scoped by supplier.
- Show two distinct WE/Nelson results per matrix cell (labeled W/E and N or full names in expanded context), not an unexplained blended severity. Expose count, evaluated/not evaluated, baseline ID, version and evidence in cell drilldown.
- SQC page: chart + CL/UCL/LCL and LSL/USL + rules table and samples. When versions differ, show effective dates and configured policy.
- On-demand calculations: scoped submission, asynchronous progress if supported, cache/result freshness metadata. Do not display old results under new filters.
- Auto baseline and resampling controls must be explicit, permission-gated if required, and clearly distinguish original from derived observations. Never modify thresholds or baseline policies in a visual refactor.
- Keep supplier/material comparison numeric and scannable; do not use full-card red fills for low-level issues.

### 9.3 IPQMSi — Integrated Process Quality / RCA Workbench

- Primary navigation by genealogy, quality exceptions/auto hold, RCA, extraction, multivariate analysis and reporting as implemented.
- Show coil/material identity and upstream/downstream lineage, selected plant/shop/line; genealogy links show direction and event state. Distinguish known, unresolved and inferred relationships.
- RCA workbench: aligned multi-coil traces with shared cursor/range, selected markers, stack trace view, heatmap, distribution/KDE, DTW, change-point/correlation/PCA where existing results support them. Label raw versus normalized values and transformation/metric used.
- Display time, coil position or process stage as the x-axis with unit and alignment method. Keep comparisons shareable by scope; evidence drawer contains source tags, samples and extraction job information.
- Auto hold is a business workflow, not a color. Display hold/release/acknowledgment state and reason, authorized actor and time where available. Never create a release action without approval and validated server control.
- Extraction job requires status, selected columns/time range, downloaded record count if available and clear retry/download outcome. Configure chart point limits independently of data exports.

### 9.4 Value Tracker — Value Generation / KPI Portfolio

- Read-only executive portfolio view omits sidebar where existing public-dashboard design requires it; show value, owner, status, progress, ETA, trend and last update as authorized.
- Administration view supports KPI cards, comments, stage/status, target, actual, unit and notes. Keep Planned / In Progress / Completed / Continuous Improvement exactly as business-defined.
- Waterfall explains change or verified benefit components; distinguish proposed, projected and realized benefits and period (monthly, annualized, cumulative). Avoid double counting and summing overlapping initiatives without validation.
- Percent completion conveys task progress, not financial realization. Preserve last saved revision on edit conflicts. Missing ETA or owner is explicit.
- Skill/radar chart optional; prefer aligned bar comparison with defined scale and role context. Show verified financial units and approval basis if present.

## 10. Accessibility and interaction reliability

Target WCAG 2.2 AA-level accessibility; verify with the actual implementation, not this document alone.
- Normal text contrast ≥ 4.5:1 and large text ≥ 3:1. Essential graphic/control boundaries and visible focus must meet ≥ 3:1 against adjacent colors where applicable. Charts, status labels, inputs and both themes require real contrast testing including hover, disabled and selected combinations.
- Use native landmarks, semantic headings, button/link distinctions, accessible names, form labels, correct ARIA roles only when necessary and logical tab order. Provide skip-to-content.
- Menus, dialogs, date controls, tables and tab lists work with keyboard and screen readers; don't hide focus behind sticky headers. Avoid positive tabindex.
- Chart has concise text summary and accessible table or data alternative; keyboard or explicit control can select series/range/point. Do not depend on hover, color, drag or gesture only.
- Respect user reduced-motion settings; no incessant pulsing or flashing status. Keep focus stable as late data arrives. Use appropriate live regions for non-intrusive refresh outcomes; avoid announcing every changing measurement.
- Support UI zoom and text resizing. Use locally licensed icon/font assets. Do not truncate critical IDs or status without an accessible way to read them.
- For dense tables, test header associations and virtualized-row accessibility; provide paginated accessible view if virtualization compromises it.

## 11. Light/dark theme, export and print

- Default to user/system preference; persist explicit selection in per-user settings where available, otherwise device preference. Initialize the theme attribute before render to avoid unwanted flash; support system changes only when “System” is selected.
- Both themes share exact semantics, geometry, data scale and interaction behavior. Toggle never changes data, limits or scope. Dark mode is a readable slate instrument panel, not pure black/neon.
- Set theme-aware CSS variables on document root; update chart adapter via token lookup and preserve zoom/selection. Portaled components must inherit tokens.
- Print/PDF defaults to light theme, expands essentials, repeats table headers, includes scope, timestamp and source. Preserve distinctions with labels, line patterns and legends even in grayscale.
- CSV must include units and exact raw values/approved display metadata where meaningful; sanitize spreadsheet formula-injection risks in user-controlled exported text (without mutating numeric source values). Do not export hidden unauthorized data, confidential debug details or secrets.

## 12. Engineering, integration and performance

Recommended project-local structure (adapt to current repo; no structural rewrite without approval):
```text
DESIGN.md
AGENTS.md
src/
  design-system/
    tokens.css
    theme/
    components/
    charts/
    formatters/
    index.ts
  features/
    <existing modules>/
  pages/
```

- Centralize tokens and typed utilities; consume components via stable exports. CSS Modules, existing Tailwind setup or existing UI library adapters are acceptable. Map utility classes to semantic tokens, never scatter new literals. Reuse existing dependencies; document any additions and license implications.
- Keep UI presentation, data fetching and business rules separate. Do not change API routes, authorization, SQL, database schema, model configuration, statistical rules or calculation behavior for visual consistency.
- Use server-driven filtering/pagination for large datasets; client virtualization only where appropriate. Abort outdated queries, prevent stale responses replacing newer scope; debounce high-frequency input and preserve user edits.
- Large jobs are asynchronous only if existing API supports it; avoid sending unbounded data. Queue processing, progress and cancellation reflect actual backend capability.
- Maintain clear loading/success/error outcomes; show sanitized user-friendly messages and correlation/job ID where available, never secrets or stack traces.
- Security: frontend permissions are convenience, not enforcement. Server checks every query, drilldown, mutation and export. Avoid sensitive data in local storage, URLs or telemetry. AI inputs/output must be treated as untrusted text; no unsafe HTML injection.
- Deployment: accommodate same-origin reverse proxy and existing FastAPI container setup; do not hard-code localhost or service URLs. During updates or refresh, preserve pending form edits, retry only safe operations, and show connection/re-authentication and conflict status. Follow existing deployment policy.
- Performance goals (proposed, measure in UAT): stable interface during refresh; interaction feedback within 100ms on representative plant client; visible load/error state promptly; initial route shell ≤2s at p75 under an agreed network/device/test dataset. Measure separately backend latency, first usable render and chart render. Do not present these goals as measured SLAs.

## 13. Codex / AI coding agent mandatory instructions

Before creating or modifying a screen:
1. Read root DESIGN.md, AGENTS.md and applicable nested instructions; inspect package manifest, existing shell, tokens, components, chart adapters, screens, APIs and tests. Record current layout and functionality.
2. Identify screen archetype and application profile. Specify actual data, benchmark, unit, time scope and user action; if business meaning is unclear, request clarification instead of inventing logic.
3. Reuse components and token roles. Implement missing primitives in shared layer only when necessary. No one-off hex values, arbitrary font scales or duplicate widget CSS. Preserve approved branding.
4. Design both light and dark modes and all states (loading, refresh, empty, no permission, failure, stale, selected, disabled, validation; where relevant conflict and partial data).
5. Use real API contracts or conspicuously labeled mock data in isolated development stories; production builds must never silently fall back to mock metrics.
6. Do not add/deactivate business workflows, RBAC, statistical rules, model checkpoints, SQL or database schema changes without explicit request and validation. Preserve export formats and existing URL behavior unless approved.
7. Implement minimal coherent diff; stop and ask for approval if requirements conflict with operational rules. Do not replace an entire framework to obtain appearance.
8. Run lint/build/test using existing project scripts; render representative pages in both themes and inspect screenshot at target breakpoints. Test keyboard, zoom, long labels, missing data, permission cases, data refresh and chart export. Fix unintended clipping, overflows, unreadable charts and failing tests.
9. Report changed files, component reuse, decisions, exceptions, actual test results, untested scenarios and risks. Never claim a rendered/tested result that was not executed.

### Recommended AGENTS.md addition (merge, do not overwrite existing instructions)

```md
## Frontend design contract
For any frontend change, read the root DESIGN.md and applicable nested instructions first.
Use its semantic tokens, reusable components, screen archetypes and application profile.
Preserve existing business logic, API contracts, authorization and statistical computation.
Implement and test both themes and all relevant data/interaction states.
If DESIGN.md conflicts with business requirements, raise the conflict; do not invent thresholds or permissions.
Run the repository's lint, test and build commands and inspect representative rendered screens.
Report actual verification results and deviations.
```

Example Codex task: “Refactor the FAiQMS supplier analysis page to comply with DESIGN.md. Reuse existing SQC endpoints and rule calculations. Implement the shared scope bar, dual WE/Nelson cell indicators, accessible drilldown and light/dark themes. Preserve all permissions, filters and export semantics. Run tests and visual checks and report any differences.”

## 14. Release acceptance and governance

| Gate | Measurable release evidence |
|---|---|
| Token compliance | No unauthorized raw colors/spacing/font values in feature code; shared token exceptions documented |
| Visual consistency | Before/after screenshots; approved shell/components, density, typography and alignment |
| Responsive | Target viewports and zoom tested, no clipping or accidental page-level horizontal scroll |
| Themes | Both modes with actual chart, table, overlay, hover, focus and status states |
| Accessibility | Automated accessibility scan plus manual keyboard and contrast checks; chart alternatives |
| Data accuracy | Compare representative KPI/table/chart/export values, units, dates, filters and totals with approved source; include zero, missing, stale and edge cases |
| Functional regression | Existing permissions, actions, filters, workflows and statistics verified; refresh/edit conflict tests where applicable |
| Failure recovery | Loading, permission denied, timeout, offline/reconnect and partial results tested as supported |
| Engineering | Existing lint/typecheck/test/build pass; dependency/license review; actual results logged |
| UAT | Business/process owner validates domain labels, thresholds, shift calendar and actions; product/architecture owner approves design exceptions |

Adoption path: first implement tokens, theme provider and shared shell; then KPI, table, status and chart wrappers; then migrate one representative page per application; validate with screenshots and business owners; extend incrementally. Centralize versioned design tokens/components when cross-repo reuse is feasible, with changelog and backward-compatible releases. Keep DESIGN.md versioned at each repo root or synchronized from a canonical internal source. A local override requires named owner, justification, affected component, review date and migration plan. Semantic status changes require business owner approval.

## Appendix A — retrieved reference specifications

Source repository: https://github.com/VoltAgent/awesome-design-md (README advertises 134 specifications at retrieval, not an independently counted inventory). Reference paths below were retrieved from the default branch through GitHub on 19 December 2026. Blob SHA records reviewed file identity; links point to the human-readable current path and may change in the future.

| Reference | Retrieved Git blob SHA |
|---|---|
| [README](https://github.com/VoltAgent/awesome-design-md/blob/main/README.md) | cb87e4641eb933668270ca1536caa1c25b121146 |
| [Linear](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/linear.app/DESIGN.md) | 88bcd11faa4f050982c7e84ca70bdf43d660ed6a |
| [Stripe](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/stripe/DESIGN.md) | 589bd23baeb1344444f087043c060afd6239371f |
| [IBM](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/ibm/DESIGN.md) | dbef1c5b20357a8953e6832e5d383a866a66f11a |
| [SAP](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/sap/DESIGN.md) | 551aaa764072663769b57f027797a318ae0694cb |
| [Palantir](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/palantir/DESIGN.md) | bf1d20a8ebcdc629bb1a6c8a14594abe66be3feb |
| [Retool](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/retool/DESIGN.md) | b0090d0048daa8343cc04bd5a5b5ac2bf30b203c |
| [Sentry](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/sentry/DESIGN.md) | 8fb6eb8a48882679216860bb8a01879d7036bffe |
| [Databricks](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/databricks/DESIGN.md) | 9a8061bb591e078b2a8bd0c7847b9dace4b1bf52 |
| [Vercel](https://github.com/VoltAgent/awesome-design-md/blob/main/design-md/vercel/DESIGN.md) | 987140b5394c2a4ada4ef324f2d19ef66caf4338 |

Additional context: the original collection's MIT license applies to its repository content; it does not establish ownership of the analyzed brands or grant rights to their proprietary fonts, marks or artwork. This document uses independently defined tokens and paraphrased design principles. It neither requires nor includes third-party design assets.

## Appendix B — scope and assumptions

- Application profiles are based on the user's described VJNR MES workflows; the underlying current source repositories, live screens, plant-specific thresholds, RBAC and shift calendars were not audited as part of this design-spec creation.
- Default steel-blue palette, type scale, sizing, breakpoints, theme and recommended folder structure are proposed choices. Validate against corporate brand policy, plant client/browser constraints and business owner preferences.
- This is a specification, not a deployed component library. Contrast, UAT, responsive and performance acceptance must be verified in each real implementation.

**Token validation at authoring:** calculated relative-luminance contrast for 57 foreground/background pairs in each theme (114 checks total). The specified 4.5:1 text/semantic pairs and 3:1 interactive-boundary/focus/series-on-surface pairs passed the selected mathematical checks. This does not certify actual rendered charts, translucent overlays, browser behavior, complete accessibility compliance, or all possible component/token combinations. The release gates above still apply.
