# IPQMSi — application design profile

Apply the [master specification](../../DESIGN.md), [component standards](../COMPONENTS.md), and [chart standards](../CHARTS.md). Preserve existing approved business behavior. This profile defines presentation, not new workflows.

### 9.3 IPQMSi — Integrated Process Quality / RCA Workbench

- Primary navigation by genealogy, quality exceptions/auto hold, RCA, extraction, multivariate analysis and reporting as implemented.
- Show coil/material identity and upstream/downstream lineage, selected plant/shop/line; genealogy links show direction and event state. Distinguish known, unresolved and inferred relationships.
- RCA workbench: aligned multi-coil traces with shared cursor/range, selected markers, stack trace view, heatmap, distribution/KDE, DTW, change-point/correlation/PCA where existing results support them. Label raw versus normalized values and transformation/metric used.
- Display time, coil position or process stage as the x-axis with unit and alignment method. Keep comparisons shareable by scope; evidence drawer contains source tags, samples and extraction job information.
- Auto hold is a business workflow, not a color. Display hold/release/acknowledgment state and reason, authorized actor and time where available. Never create a release action without approval and validated server control.
- Extraction job requires status, selected columns/time range, downloaded record count if available and clear retry/download outcome. Configure chart point limits independently of data exports.

## Verification

Check both themes, representative responsive layouts, accessible states, real source values, authorization, and current workflow regression. Use fictional data only in isolated design demos.
