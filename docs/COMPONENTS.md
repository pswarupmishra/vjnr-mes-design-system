# Reusable component standards

> Companion to [DESIGN.md](../DESIGN.md). The master specification takes precedence. Version 1.0.0.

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
