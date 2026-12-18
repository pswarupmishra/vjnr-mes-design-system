# Value Tracker — application design profile

Apply the [master specification](../../DESIGN.md), [component standards](../COMPONENTS.md), and [chart standards](../CHARTS.md). Preserve existing approved business behavior. This profile defines presentation, not new workflows.

### 9.4 Value Tracker — Value Generation / KPI Portfolio

- Read-only executive portfolio view omits sidebar where existing public-dashboard design requires it; show value, owner, status, progress, ETA, trend and last update as authorized.
- Administration view supports KPI cards, comments, stage/status, target, actual, unit and notes. Keep Planned / In Progress / Completed / Continuous Improvement exactly as business-defined.
- Waterfall explains change or verified benefit components; distinguish proposed, projected and realized benefits and period (monthly, annualized, cumulative). Avoid double counting and summing overlapping initiatives without validation.
- Percent completion conveys task progress, not financial realization. Preserve last saved revision on edit conflicts. Missing ETA or owner is explicit.
- Skill/radar chart optional; prefer aligned bar comparison with defined scale and role context. Show verified financial units and approval basis if present.

## Verification

Check both themes, representative responsive layouts, accessible states, real source values, authorization, and current workflow regression. Use fictional data only in isolated design demos.
