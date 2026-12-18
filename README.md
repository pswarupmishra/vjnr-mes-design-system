# VJNR MES Design System

An original visual and interaction specification for industrial React applications: VizFlow, FAiQMS, IPQMSi and Value Tracker. This repository contains documentation rather than a deployed UI library.

## Visual identity

| Role | Light | Dark |
|---|---|---|
| Workspace | `#F1F5F8` | `#101C28` |
| Panel | `#FFFFFF` | `#172635` |
| Primary action | `#145D88` | `#86C8F0` |
| Text | `#172B3D` | `#EAF2F8` |
| Success | `#14633E` | `#8DE2AC` |
| Warning | `#825000` | `#FFD17D` |
| Critical | `#A42130` | `#FFACB4` |

Prioritize legibility, density, meaningful comparisons, statistical provenance and accessible operational states. The steel-blue visual identity is an original synthesis, not a replica of another product.

## Documentation

| Document | Purpose |
|---|---|
| [DESIGN.md](DESIGN.md) | Canonical master specification and source references |
| [AGENTS.md](AGENTS.md) | Instructions for AI coding agents |
| [Visual identity and tokens](docs/VISUAL-IDENTITY.md) | CSS token seed, themes, typography, layout |
| [Component standards](docs/COMPONENTS.md) | Shared components, states, accessibility |
| [Chart and statistical standards](docs/CHARTS.md) | Industrial data, SQC, forecasts, chart encodings |
| [Adoption and release checklist](docs/ADOPTION.md) | Incremental integration and verification |
| [VizFlow](docs/apps/VIZFLOW.md) | Simulation and management insights |
| [FAiQMS](docs/apps/FAIQMS.md) | Supplier quality and SQC |
| [IPQMSi](docs/apps/IPQMSI.md) | RCA and process quality |
| [Value Tracker](docs/apps/VALUE-TRACKER.md) | KPI and benefits portfolio |
| [CHANGELOG.md](CHANGELOG.md) | Version history |

## Adopt in an existing project

```bash
git clone https://github.com/pswarupmishra/vjnr-mes-design-system.git
```

Copy `DESIGN.md` to the target React repository root. Merge the applicable instructions from `AGENTS.md` with existing repository guidance rather than overwriting it. Start with one representative screen, then migrate shared components incrementally. Preserve business logic, API contracts, authorization and statistical methods.

## Status and scope

Version 1.0 is a proposed implementation baseline. The selected token contrast checks passed during authoring; rendered application accessibility and UAT remain implementation responsibilities. No plant measurements, credentials, proprietary artwork or production source code are included. Example quantities are fictional. This is not a claim of corporate endorsement or certification.

Design-reference research is attributed in the master document. No third-party design specifications are redistributed here. Public visibility does not itself grant an open-source license; no new license has been selected.
