# Implementation and release checklist

> Companion to [DESIGN.md](../DESIGN.md). The master specification takes precedence. Version 1.0.0.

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
