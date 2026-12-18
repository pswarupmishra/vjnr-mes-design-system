# Agent instructions — VJNR MES design system

Read [DESIGN.md](DESIGN.md) and any target repository AGENTS.md before frontend implementation. In a downstream project, merge this guidance with its existing instructions.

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

## Documentation maintenance

DESIGN.md is canonical. Keep companion docs and CHANGELOG.md synchronized. Token changes require contrast validation; changes to semantic states, business thresholds, statistical rules or permissions require the appropriate business/architecture approval. Do not include plant records, secrets or private implementation details in this public repo.
