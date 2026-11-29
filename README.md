# NeerCast

### Predictive Intelligence for Urban Water Systems

NeerCast is a public-data-powered, read-only analytics and applied-ML application focused on historical Hyderabad Metropolitan Water Supply and Sewerage Board (HMWSSB) tanker bookings.

The MVP analyses reported tanker-booking patterns and, only where the data supports it, forecasts next-calendar-month booking counts for eligible operational entities. It exposes data quality, model evaluation, forecast uncertainty and methodology rather than presenting unsupported certainty.

## Scope

- Historical HMWSSB tanker-booking analysis.
- Reproducible ingestion, validation and data-quality reporting.
- Comparisons across HMWSSB divisions and sections only where identities and reporting regimes are verified.
- One-calendar-month-ahead booking forecasts for eligible entities.
- Chronological evaluation against simple forecasting baselines.
- Forecast uncertainty, provenance, model limitations and supported explanations.

**Interpretation boundary:** HMWSSB tanker bookings measure reported activity in this municipal tanker service. They are not direct measurements of household water scarcity, water consumption, litres delivered, private tanker demand, unique households served or service failure. NeerCast is not an official HMWSSB product, booking marketplace, dispatch system or live tanker tracker.

Forecasts will not be fabricated for entities that fail the documented data-eligibility requirements. Missing or empty reporting months will not be treated as zero bookings.

## System overview

NeerCast is a monorepo with four separated responsibilities:

1. **Offline data and ML pipeline** — preserves source snapshots, validates and curates data, performs chronological backtesting, and publishes immutable forecast releases.
2. **FastAPI backend** — serves curated analytical data and validated releases through read-only REST endpoints.
3. **React frontend** — presents overview, demand exploration, forecasts, model performance, and data/methodology.
4. **Versioned data products** — Parquet datasets and immutable release artifacts queried by the backend through DuckDB.

The frontend does not access raw files, DuckDB or model artifacts directly. Model training and release generation do not run inside API requests.

## Technology stack

| Layer | Approved technologies |
|---|---|
| Frontend | React, Vite, TypeScript, Tailwind CSS |
| UI data and charts | TanStack Query, Recharts, React Router |
| Backend | Python, FastAPI, Pydantic |
| Data processing | Pandas, NumPy, PyArrow |
| Analytical storage | Parquet, DuckDB |
| Machine learning | scikit-learn |
| Testing and quality | pytest, Vitest, React Testing Library, Ruff, ESLint, Prettier |
| Deployment | Docker, Render, Netlify |
| Version control and CI | Git, GitHub Actions |

See `architecture.md` and `rules.md` for the authoritative stack and constraints. Runtime pins are recorded in `docs/runtime.md`, `.python-version` and `.nvmrc`.

## Primary data source

The planned primary source is the Telangana Open Data Portal's HMWSSB Water Tankers dataset:

[HMWSSB Water Tankers Data — Telangana Open Data Portal](https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-water-tankers-data)

The source's current availability, schema, field definitions, publication coverage and reuse terms must be revalidated during Phase 0. Do not assume previously observed coverage remains current.

## Repository documentation

| File | Purpose |
|---|---|
| [`PRD.md`](PRD.md) | Product requirements, scope, users, constraints and acceptance criteria |
| [`architecture.md`](architecture.md) | System architecture, data flow, API contracts and repository layout |
| [`rules.md`](rules.md) | Approved technologies, coding, data/ML, testing and security rules |
| [`design.md`](design.md) | Visual system, screens, components, responsive behaviour and accessibility |
| [`task.md`](task.md) | Phased implementation roadmap and task acceptance criteria |
| [`memory.md`](memory.md) | Verified project status, decisions, issues and handoff history |
| [`docs/runtime.md`](docs/runtime.md) | Exact Python and Node.js runtime pins |
| [`LICENSE_DECISION.md`](LICENSE_DECISION.md) | License decision pending source reuse-terms review |

## Project status

**Current phase:** Phase 0 — repository setup and data feasibility gate.

Repository setup is in progress. Data ingestion, full-history audit, exploratory analysis, model training, API implementation, frontend implementation and deployment are not yet complete.

No production forecasts, model scores, live-data claims or validated forecast-eligibility results are asserted by this README.

## License

No repository license has been selected yet. The decision is intentionally deferred until the source dataset's reuse terms and intended repository reuse have been checked. Until then, do not assume that project code or source data is licensed for unrestricted reuse.
