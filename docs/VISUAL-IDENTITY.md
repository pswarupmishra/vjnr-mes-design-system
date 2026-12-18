# Visual identity and design tokens

> Companion to [DESIGN.md](../DESIGN.md). The master specification takes precedence. Version 1.0.0.

Use the canonical CSS seed in the application’s shared token module. Preserve semantic roles in both themes; do not duplicate colors in feature code.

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
