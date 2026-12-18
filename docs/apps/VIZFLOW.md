# VizFlow — application design profile

Apply the [master specification](../../DESIGN.md), [component standards](../COMPONENTS.md), and [chart standards](../CHARTS.md). Preserve existing approved business behavior. This profile defines presentation, not new workflows.

### 9.1 VizFlow — Production Simulation / Management Insights

- Executive view: page scope and DTD/MTD/YTD with visible exact dates; KPI portfolio by mill; actual vs plan and variance; ranked drivers only where supported by evidence; insight panel downstream.
- Simulation workspace: historic data and selected forecast KPI(s), planned-input editable grid for remaining KPI(s), assumptions/method, run controls, results with actual/history/cutoff/forecast/bands. Keep inputs separate from predictions.
- Model selector shows authorized available models, checkpoint availability and informative errors; tone control only changes narrative voice, never underlying metrics. Show run state and cancellation where implemented.
- Backtesting: horizon, MAE/RMSE/bias/coverage and evaluation time range when returned; compare like-for-like models on a consistent test set. No implied model performance without evidence.
- “Ask VizFlow” upload/Q&A: accessible source selector, request state, evidence references and limitations; preserve audit trail and no invented citations.
- Exports include filter context, timestamp, forecast assumptions and source/model provenance. Never switch business model because the design requests it.

## Verification

Check both themes, representative responsive layouts, accessible states, real source values, authorization, and current workflow regression. Use fictional data only in isolated design demos.
