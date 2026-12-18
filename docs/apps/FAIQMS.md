# FAiQMS — application design profile

Apply the [master specification](../../DESIGN.md), [component standards](../COMPONENTS.md), and [chart standards](../CHARTS.md). Preserve existing approved business behavior. This profile defines presentation, not new workflows.

### 9.2 FAiQMS — Ferroalloy Quality and Supplier Analysis

- Supplier/material/specification/element/date filter bar; material sample counts and data quality; supplier × FA matrix with elements (C, Mn, etc.) as columns where scoped by supplier.
- Show two distinct WE/Nelson results per matrix cell (labeled W/E and N or full names in expanded context), not an unexplained blended severity. Expose count, evaluated/not evaluated, baseline ID, version and evidence in cell drilldown.
- SQC page: chart + CL/UCL/LCL and LSL/USL + rules table and samples. When versions differ, show effective dates and configured policy.
- On-demand calculations: scoped submission, asynchronous progress if supported, cache/result freshness metadata. Do not display old results under new filters.
- Auto baseline and resampling controls must be explicit, permission-gated if required, and clearly distinguish original from derived observations. Never modify thresholds or baseline policies in a visual refactor.
- Keep supplier/material comparison numeric and scannable; do not use full-card red fills for low-level issues.

## Verification

Check both themes, representative responsive layouts, accessible states, real source values, authorization, and current workflow regression. Use fictional data only in isolated design demos.
