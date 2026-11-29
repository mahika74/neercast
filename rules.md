# NeerCast — Engineering Rules & Project Rulebook

**Product:** NeerCast  
**Document:** Engineering rules, coding standards and implementation constraints  
**Version:** 1.0  
**Status:** Project baseline — follow throughout MVP implementation  
**Prepared:** 29 November 2026  
**Applies to:** Frontend, backend API, data pipeline, machine-learning code, tests, documentation and deployment

---

## 0. Purpose of this rulebook

This file defines how NeerCast must be built. It is the project's engineering rulebook: what technologies are approved, how code is organised, how data and errors are handled, how quality is tested, and which shortcuts are prohibited.

The goal is not to maximise the number of tools or features. The goal is to produce a reliable, reproducible, explainable and maintainable applied-ML web application.

### 0.1 Which document controls what?

Use the project documents in this order:

1. **`PRD.md`** controls product scope, user needs, requirements, definitions, success criteria and what the product may or may not claim.
2. **`architecture.md`** controls system components, application flows, interfaces, repository structure, storage and how components communicate.
3. **`rules.md`** controls coding practices, approved libraries, testing, error handling, security and day-to-day engineering behaviour.

These documents are complementary. Do not silently change a decision in one document while implementing another. When a genuine conflict or missing decision is found, record it as an explicit decision, resolve it, and update the affected documents before relying on the new behaviour.

### 0.2 Mandatory working rule

Before implementing a task:

1. Read the relevant requirement in `PRD.md`.
2. Check the component and data flow in `architecture.md`.
3. Follow the standards in this file.
4. Implement only the agreed task and its necessary tests.
5. Update documentation when behaviour, interfaces, data definitions or commands change.

Do not invent requirements, metrics, data, endpoints or features to make an implementation appear complete.

---

# 1. Non-negotiable project principles

Every contributor and coding assistant must follow these principles.

1. **Evidence before complexity.** Validate the data and establish baselines before choosing a complex model.
2. **Reproducibility.** The same source snapshots, configuration, code and random seeds should reproduce the same curated data and evaluation outputs, subject to documented library/platform variation.
3. **Raw data is immutable.** Never overwrite source snapshots with cleaned data.
4. **Missing is not zero.** A missing month, blank file or unavailable value must never silently become zero bookings.
5. **Respect section identity.** HMWSSB's operational sections are not GHMC wards. Pre- and post-February-2026 section regimes must remain separate unless an authoritative mapping has been reviewed and documented.
6. **No target leakage.** A feature, transformation or threshold must use only information that would have been available at the forecast cutoff.
7. **Time-aware evaluation.** Use chronological backtesting. Random row-level train/test splitting is not the primary evaluation method.
8. **Baselines are mandatory.** An ML model is not useful merely because it is more sophisticated. Keep the strongest baseline if the candidate does not reliably outperform it.
9. **Safe abstention.** When a section does not meet forecast eligibility rules, show why its forecast is unavailable. Do not fabricate a numeric prediction.
10. **Uncertainty is visible.** Show prediction intervals when they are supported; otherwise state that uncertainty is unavailable.
11. **Separation of responsibilities.** The frontend displays API results; the API serves versioned data products; the offline pipeline owns ingestion, feature engineering, training, evaluation and release generation.
12. **No unsupported claims.** HMWSSB tanker bookings are a measure of reported municipal tanker-booking activity. They are not a direct measure of household water scarcity, water consumption, private tanker demand or service failure.
13. **Small, justified stack.** Do not add a library, database, service or cloud product without a clear requirement and documented reason.
14. **Readable code over clever code.** Prefer explicit, testable functions and clear names over compressed abstractions.
15. **Fail visibly, recover safely.** A failure must be diagnosable and must not corrupt the last valid dataset or forecast release.

---

# 2. Technology stack and approved libraries

The following is the approved MVP stack. Do not replace a major technology without a written architecture decision.

## 2.1 Frontend — approved stack

| Responsibility | Approved technology | Usage rule |
|---|---|---|
| UI framework | React | Use function components and hooks. |
| Build tool and development server | Vite | Use Vite scripts for local development and production builds. |
| Language | TypeScript | Strict mode is mandatory. Avoid `any`. |
| Styling | Tailwind CSS | Use reusable design tokens and consistent component patterns. |
| Routing | React Router | Keep route definitions centralised. |
| API state and caching | TanStack Query | All server state must go through query hooks. |
| Charts | Recharts | Use for analytical charts; include readable labels, units and accessible alternatives. |
| Icons | `lucide-react` | Use icons only where they improve scanning or action clarity. |
| API types | Generated from FastAPI OpenAPI where practical | Do not maintain a second, drifting copy of the API contract. |
| Unit/component testing | Vitest + React Testing Library + `@testing-library/user-event` | Test visible behaviour, not implementation details. |
| Lint/format | ESLint + Prettier | Run before committing. |

### Frontend package policy

- Use the smallest set of dependencies that supports the agreed UI.
- Do not add a second charting library, a second router, a global state framework, or a full UI component framework for the MVP.
- Do not add Redux, Zustand or another global state library unless a concrete state-management need is documented. Route and filter state plus TanStack Query should cover the initial product.
- Use React's local state for small UI-only state such as open/closed panels or selected tabs.
- Use TanStack Query for API data, caching, refetching and server loading/error states.
- Keep API response types generated from the backend OpenAPI document where possible. Frontend-only view models may be authored locally, but must not redefine backend contracts.
- Avoid direct DOM manipulation. Use React state and refs only when required.

## 2.2 Backend API — approved stack

| Responsibility | Approved technology | Usage rule |
|---|---|---|
| Runtime language | Python | Use the Python version pinned for the project environment and Docker image. |
| HTTP API | FastAPI | Keep route handlers thin. |
| Request/response validation | Pydantic | Define explicit schemas for all public endpoints. |
| Settings/configuration | Pydantic Settings or the validated settings mechanism selected in the architecture | Read configuration from environment variables, never source-code literals. |
| Data access | DuckDB | Read curated Parquet and forecast release files. Use read-only access in the API. |
| DataFrames | Pandas + NumPy | Use for data manipulation and numerical operations. |
| Parquet engine | PyArrow | Use for Parquet interoperability and explicit schema handling where required. |
| API/backend tests | pytest + HTTPX / FastAPI TestClient | Test request validation, status codes, response contracts and failure paths. |
| Lint/format | Ruff | Use for Python linting and formatting. |

### Backend package policy

- Keep the backend a single modular FastAPI application. Do not split it into microservices.
- The API must be read-only in the MVP. It must not write source data, curated datasets, model artifacts or forecast releases.
- Do not run model training, feature engineering or SHAP computations inside an API request.
- The API may perform lightweight filtering, aggregation and serialization over published data products.
- Use DuckDB parameter binding for values. Never construct SQL by concatenating untrusted query parameters.
- Use Pydantic schemas at the API boundary. Do not return raw Pandas objects or internal exception messages.
- Keep business and data-access logic out of route handlers.

## 2.3 Data engineering and ML — approved stack

| Responsibility | Approved technology | Usage rule |
|---|---|---|
| Tabular ingestion/cleaning | Pandas | Use deterministic, documented transformations. |
| Numerical operations | NumPy | Avoid unnecessary conversion between data types. |
| Analytical storage | Parquet | Store curated data, features, backtests and forecast outputs as documented Parquet datasets. |
| Analytical queries | DuckDB | Query Parquet and published analytical files. |
| Baselines, preprocessing and ML | scikit-learn | This is the fixed ML framework for the MVP. |
| Model persistence | joblib | Persist compatible fitted scikit-learn pipelines only when required. |
| Explainability | SHAP | Add only if compatible with the final selected model and if explanations can be generated and checked reliably. |
| Data pipeline tests | pytest | Test transformations, validation, identity rules and leakage prevention. |
| Exploratory charts | Matplotlib | Use for notebooks/research reports only; production dashboard charts belong in React/Recharts. |

### ML library restrictions

- Start with a seasonal-naive baseline and a simple historical baseline.
- Evaluate a regularised linear model and at least one suitable tree-based scikit-learn candidate.
- Do not install XGBoost, LightGBM, CatBoost, TensorFlow, PyTorch or a forecasting framework for the MVP unless the existing scikit-learn approach has been evaluated and a written decision demonstrates why another dependency is necessary.
- Do not add SHAP by default. First verify compatibility with the estimator, feature pipeline and explanation semantics.
- Do not add an AutoML package. Model selection must remain transparent and reviewable.
- Do not use an LLM or generative AI to create numeric forecasts, fill missing observations or invent model explanations.
- A SHAP value or feature contribution is not a causal explanation. UI copy must not imply causality.

## 2.4 Deployment and developer tools

| Responsibility | Approved technology | Usage rule |
|---|---|---|
| Frontend hosting | Netlify | Host the static production build. |
| API hosting | Render | Host the Dockerised FastAPI service. |
| Containerisation | Docker | Use for a reproducible API runtime and deployment. |
| Version control | Git + GitHub | Commit source, documentation, tests and small fixtures. |
| Python environment | `venv` + `pip` | Keep Python dependencies declared and reproducible. |
| Frontend dependencies | npm | Commit `package-lock.json`; use `npm ci` for clean CI installs. |

### Optional tools that are not part of the MVP baseline

These may be proposed later, but must not be silently introduced:

- PostgreSQL, Supabase, Firebase or another operational database.
- Redis, Celery, message queues or background-worker infrastructure.
- MLflow, cloud model registries or managed feature stores.
- Kubernetes, Terraform or multi-service orchestration.
- Authentication, user accounts, payments or user-specific records.
- Real-time streaming, IoT, GPS tracking or live tanker dispatch.
- Geospatial packages, map tiles or interactive maps unless a verified geographic dataset and a clear user requirement justify them.
- Rainfall, groundwater, reservoir and billing enrichment packages until the relevant sources pass the data feasibility checks.

---

# 3. Runtime, dependency and environment rules

1. Select a currently supported Python runtime and Node.js LTS runtime during repository setup; pin the exact versions in project configuration and Docker. Do not rely on whichever runtime happens to be installed on a developer's machine.
2. Pin direct dependencies to tested versions. Commit `requirements.txt` (or the approved Python dependency lock file) and `package-lock.json`.
3. Do not install packages globally. Use a project virtual environment for Python and local npm dependencies for frontend work.
4. Do not upgrade multiple major dependencies in the same change unless necessary. Verify tests and builds after each meaningful upgrade.
5. Use `.env.example` to document required configuration names and safe sample values. Do not commit real `.env` files.
6. Keep secrets out of code, screenshots, logs, issue comments and Git history.
7. Frontend `VITE_` variables are public. Never put credentials, private tokens or privileged keys in frontend environment variables.
8. Use the same documented API base URL mechanism in development and production.
9. A clean clone must be installable from the documented setup instructions without relying on local files that are not in the repository.
10. Before adding a dependency, ask: can the requirement be met clearly with the approved stack or Python/JavaScript standard library? If yes, do not add another package.

---

# 4. Repository and module ownership rules

Follow the folder organisation in `architecture.md`. The exact names can evolve only through a documented structure change; ownership boundaries cannot be blurred.

| Area | Owns | Must not own |
|---|---|---|
| `frontend/` | Pages, components, routing, filter state, chart rendering, typed API client | Raw file loading, data cleaning, ML logic, prediction calculations |
| `backend/app/api/` | HTTP routes, query validation, status codes and response wiring | SQL-heavy business logic, data science workflows, model training |
| `backend/app/schemas/` | Pydantic request and response contracts | Database access or UI components |
| `backend/app/services/` | Application-level read/query orchestration and response preparation | Ingestion, model fitting or data-release creation |
| `backend/app/repositories/` | Read-only DuckDB/Parquet access | Forecast training, feature engineering or writing published data |
| `pipeline/` or the ML/data package defined in architecture | Ingestion, validation, boundary identity, curation, features, evaluation and release generation | React code or HTTP route handling |
| `data/` | Raw, interim and processed data layers | Source code or hand-edited analysis results |
| `reports/` | Data audit, EDA and evaluation reports | Unverified claims or manually invented metrics |
| `tests/` and module test directories | Regression tests and fixtures | Production implementation code |
| `docs/` | Methodology, source register, data dictionary, limitations and runbooks | Contradictory duplicate product requirements |

### 4.1 Dependency direction

The allowed dependency direction is:

- Frontend → versioned FastAPI REST API.
- API router → schema + application service.
- Application service → read-only repository.
- Repository → DuckDB + validated published Parquet/release files.
- Offline pipeline → raw source files → validated/curated data → model evaluation → immutable release.

The following connections are prohibited:

- Frontend → Parquet, DuckDB, CSV, model file or pipeline module.
- Frontend → direct model inference or feature engineering.
- API route → training notebook or model-fitting function.
- API → write access to raw/curated data or published forecast release.
- Pipeline → frontend code.

### 4.2 No oversized modules

- Do not put the entire application in one `main.py`, one React component or one notebook.
- Extract reusable logic when it has a clear responsibility and can be tested independently.
- Do not create a generic abstraction for a single trivial use unless it improves clarity or enforces a boundary.
- Keep notebooks exploratory. Any transformation used in the production pipeline must move into a tested Python module.

---

# 5. Coding standards — all languages

1. Use descriptive names that express the domain meaning. Prefer `forecast_month` over `month2`, `bookings` over `value`, and `boundary_regime` over `type`.
2. Keep functions focused. A function should have one clear responsibility and a testable contract.
3. Prefer explicit inputs and outputs. Avoid hidden global state and mutable module-level data.
4. Keep comments for rationale, domain caveats or non-obvious constraints. Do not narrate obvious code line by line.
5. Add docstrings to public functions, data contracts and non-obvious pipeline operations.
6. Do not use wildcard imports.
7. Do not leave unexplained magic numbers, thresholds or business rules in code. Put them in named constants or validated configuration and document their source.
8. Do not silently catch exceptions and continue with partial or misleading output.
9. Do not use bare `except:`. Catch the narrowest useful exception type.
10. Do not use `print()` for production application logging. Use the configured logger.
11. Avoid unnecessary mutation of shared data structures. Make transformations explicit and deterministic.
12. Remove dead code, debug statements, commented-out blocks and unused imports before merging.
13. Do not leave `TODO`, `FIXME` or placeholder logic in a feature described as complete. An intentional follow-up must be tracked and clearly labelled.
14. Never insert fake values into production paths to make a page look populated.
15. Use one naming convention consistently: `snake_case` for Python modules/functions/variables, `PascalCase` for React components and TypeScript types, and `camelCase` for TypeScript variables/functions.
16. Keep units and meanings explicit in names or schema descriptions: `bookings`, `lower_80`, `upper_80`, `report_month`, `data_cutoff`.
17. Treat warnings as items to investigate. Do not suppress warnings globally to hide an unresolved issue.

---

# 6. Python coding standards

- Follow PEP 8 and Ruff's configured rules.
- Use type hints for public functions, service methods, repository methods and non-trivial data contracts.
- Use `pathlib.Path` for filesystem paths.
- Use timezone-aware timestamps for operational event timestamps. Keep reporting months as a clearly defined month value (first day of month in the canonical schema).
- Use context managers for files and database connections where applicable.
- Keep data transformations deterministic and side-effect-light.
- Avoid implicit type coercion for identifiers, counts and dates.
- Validate source columns and data types before downstream transformations.
- Use explicit Pandas column selections rather than passing arbitrary source columns through the pipeline.
- Avoid chained assignment and ambiguous DataFrame mutation. Use explicit `.loc` assignment or construct a new DataFrame.
- Do not use `DataFrame.apply()` for work that has a clear vectorised Pandas/NumPy implementation.
- Avoid row-wise loops for large tabular operations. A loop is acceptable when processing a small number of source files or entities and is easier to audit.
- Do not rely on row order. Sort explicitly before calculating lags, rolling statistics or time-series metrics.
- Use explicit sort keys and reset indices where the algorithm depends on ordering.
- Use `random_state` or an equivalent fixed seed wherever randomness is involved; record it in the run metadata.
- Use SQL parameter binding in DuckDB queries. Do not interpolate user input into SQL strings.
- Never use `eval`, `exec`, dynamic code execution or untrusted deserialisation.
- Load joblib artifacts only from the project's trusted, versioned release location. Never accept a model file supplied by a public user.

### 6.1 Python error handling

- Raise specific domain exceptions from pipeline/data modules (for example: `SourceUnavailableError`, `SourceSchemaError`, `DataQualityError`, `EntityIdentityError`, `ForecastEligibilityError`, `ReleaseValidationError`).
- Catch exceptions at the boundary where the program can add useful context, log the failure and decide whether to stop, quarantine or return an expected API response.
- Include source file, reporting period, stage and entity identifiers in diagnostic context when available.
- Do not include raw personal data or secrets in exception messages.
- A failed pipeline run must exit with a non-zero status code and must not promote a partial release.
- A record-level validation problem may be quarantined only when the pipeline can retain the original row and write a clear reason to the quality report. Structural schema failure must stop the affected pipeline stage.

---

# 7. Frontend coding standards

1. Use function components and React hooks. Do not introduce class components.
2. Keep components small and purpose-specific. Pages compose feature components; they should not contain all chart, table and fetch logic inline.
3. Type all component props, API responses and important state. Avoid `any`, unsafe casts and `@ts-ignore`. If an escape hatch is unavoidable, document why and isolate it.
4. Put API calls in a central typed API client. Feature hooks use TanStack Query and call that client.
5. Do not scatter direct `fetch()` calls across components.
6. Do not calculate or modify forecast values, ML metrics, demand thresholds or feature contributions in the browser.
7. Keep server state in TanStack Query. Use local React state only for ephemeral interface state.
8. Put shareable filters in the URL query parameters. Refreshing or sharing a filtered URL should preserve the selected view where practical.
9. Make loading, empty, error, unavailable, and insufficient-history states explicit for every data-driven page.
10. Do not show a blank chart when the API returns no data. Explain that there are no validated observations for the selected filters.
11. Show dates, units, data cutoff and selected boundary regime where relevant.
12. Use semantic HTML, keyboard-operable controls, visible focus indicators and accessible labels.
13. Do not use colour as the only indicator of elevated/typical status. Include text or icons with accessible labels.
14. Charts must have meaningful titles, axis labels, units, tooltips and a text/table equivalent for key values.
15. Avoid decorative gauges, water animations, 3D effects and maps that do not support a defined analytical task.
16. Never hard-code sample KPI numbers, forecast results, model scores or live data in production components. Use fixtures only inside tests or a clearly labelled demo/story environment.
17. Avoid layout shifts during loading. Use stable skeletons or placeholders with predictable dimensions.
18. Handle failed requests in the feature/page layer with a clear retry action when a retry is meaningful. Do not build retry loops for deterministic `4xx` errors.
19. Cancel or ignore obsolete requests through TanStack Query's supported mechanisms when filters change quickly.
20. Use a consistent design system for spacing, typography, surfaces, chart legends and status treatments.

---

# 8. API and contract standards

## 8.1 Endpoint rules

- All public endpoints use the `/api/v1` prefix.
- The MVP API is read-only and public; no write, training, upload or administrative action may be exposed without a separate security design.
- Use HTTP methods according to their semantics. MVP data endpoints are `GET`.
- Validate query parameters with Pydantic and reject invalid dates, unsupported enum values and malformed identifiers.
- Use explicit response schemas. Do not return internal ORM/DataFrame objects or unfiltered dictionaries from arbitrary data sources.
- Keep API names, parameter names and response fields consistent with `architecture.md`.
- Include provenance and model/data metadata wherever the endpoint's data depends on a published data product.
- An entity that exists but has no eligible forecast may return its detail with a clear eligibility status and null forecast values. Do not misrepresent that condition as a missing entity.

## 8.2 Standard HTTP behaviour

| Status | Meaning in NeerCast | Expected behaviour |
|---|---|---|
| `200 OK` | Request is valid; data may be empty or forecast may be ineligible | Return a valid typed response with status/reason metadata. |
| `404 Not Found` | Entity or requested resource does not exist | Return a safe, consistent error response. |
| `422 Unprocessable Entity` | Invalid filter, date, enum or request parameter | Return field-level validation detail without exposing internals. |
| `500 Internal Server Error` | Unexpected application failure | Return a generic message and correlation/request ID; log the traceback server-side. |
| `503 Service Unavailable` | Required curated data or release cannot be loaded | Return a service/data availability status. Do not fabricate data. |

## 8.3 Error response format

Use one consistent error response shape across endpoints. A suitable format is:

```json
{
  "error": {
    "code": "INVALID_BOUNDARY_REGIME",
    "message": "The requested boundary regime is not supported.",
    "request_id": "request-correlation-id",
    "details": null
  }
}
```

Rules:

- `code` is stable and suitable for frontend handling.
- `message` is safe for public display and understandable to a user.
- `request_id` allows the developer to find the detailed server log.
- `details` may contain safe field-level validation information; it must not contain stack traces, secrets or local filesystem paths.
- Do not expose raw exception text to the frontend.

## 8.4 API performance and safety

- Add sensible upper bounds to period ranges and result limits.
- Validate sort keys and filter fields against allowlists.
- Use parameterised DuckDB queries.
- Do not return the entire raw dataset when a filtered aggregate or paginated result is sufficient.
- Keep a health endpoint separate from data readiness/metadata. A process can be alive while a forecast release is unavailable.
- Never silently return an old release as though it were current. Include the real `data_cutoff`, `dataset_version` and `model_version`.

---

# 9. Data governance and data quality rules

This is a data-dependent product. Data governance rules are as important as application code rules.

## 9.1 Source handling

1. Use official/public source files and document the exact source URL, publisher, download/retrieval date, reporting coverage and terms of use.
2. Preserve the original downloaded file without editing it.
3. Record each source snapshot in a manifest with at least: source identifier, URL, retrieval timestamp, reporting period, filename, file hash/checksum, file type and ingestion status.
4. Never overwrite a previous source snapshot. A newly downloaded revision is a new snapshot.
5. Do not assume a source file is unchanged because its URL is unchanged. Compare checksums and schema.
6. Do not scrape around access controls, bypass terms or present a source as official if it is not.
7. Optional rainfall, reservoir, groundwater, water-connection and billing data may be added only after separate validation of its coverage, units, geography, timing and publication delay.
8. Do not merge datasets because their columns look similar. A join requires a documented key, temporal alignment and geographic compatibility.

## 9.2 Raw, interim and curated data

- `raw/`: immutable original source snapshots and manifest files.
- `interim/`: parsed, staged or partially validated records that can be regenerated.
- `processed/`: validated canonical data products used by analytics and modelling.
- `reports/`: machine-generated data-quality and evaluation reports.

Cleaned files must never be saved over raw snapshots. Derived files must be reproducible from code and source snapshots.

## 9.3 Required data checks

At minimum, validate:

- Expected columns and schema version.
- Data types and date parsing.
- Reporting month and calendar validity.
- Duplicate composite keys.
- Negative booking or delivery counts.
- Null/blank division and section labels.
- Empty or missing monthly files.
- Unexpected category or section labels.
- Unusually large changes that require review (flag them; do not delete automatically).
- Cross-month coverage gaps.
- Boundary regime assignment and entity identity status.
- Reconciliation of sums when city/division aggregates are generated.

Every pipeline run must write a quality report stating row counts received, accepted, quarantined and rejected, along with the checks performed and warnings generated.

## 9.4 Missing values and zeros

- A true zero must be supported by an explicit source observation or a validated source definition.
- A missing file, empty file, absent row, null value or unreported month is not zero.
- Do not forward-fill or backward-fill the target booking count.
- Do not interpolate target values for training or displayed observations.
- Imputation for predictors, if ever needed, must be fitted within each training fold and documented.
- Display gaps as gaps, not as zero-height bars or a zero-valued line unless the source confirms zero.

## 9.5 Section and boundary identity

- Retain source division/section labels as received.
- Store a regime-aware internal `entity_id`.
- Treat pre-February-2026 and post-February-2026 operational entities as separate by default.
- Do not map by fuzzy name matching, spelling similarity, assumed geography or manually guessed equivalence.
- Apply cross-regime mapping only after authoritative verification, review and a documented mapping table with source/evidence.
- Preserve unresolved identity states. Do not force ambiguous rows into a known entity.
- Never label HMWSSB sections as GHMC wards without a verified official crosswalk.

## 9.6 Aggregations and derived metrics

- Document the grouping keys and inclusion rules for every aggregate.
- Do not sum overlapping totals or combine old/new section regimes without reconciliation.
- Use booking counts as counts of reported bookings, not unique households or litres.
- Delivery ratios may be shown only when numerator and denominator definitions are validated and the denominator is greater than zero.
- Do not label bookings minus deliveries as failed deliveries or unmet demand without authoritative support for that interpretation.
- Preserve enough source metadata to trace a displayed value back to the source snapshot and transformation.

---

# 10. Machine-learning and forecasting rules

## 10.1 Target and scope lock

The MVP's primary target is **monthly HMWSSB tanker booking count (`bookings` / source `noofbookings`)**. It is not water volume, household water access, household shortage, private tanker demand or a direct measure of total urban water demand.

The MVP forecast horizon is one calendar month ahead. Do not add daily, household-level, ward-level or real-time forecasting without a new feasibility study and scope decision.

## 10.2 Feature engineering

- Features must be available at the real forecast cutoff.
- Sort by entity and month before generating lag/rolling features.
- Shift lag/rolling calculations so the current target cannot enter its own predictors.
- Define whether each predictor is known in advance, observed only after the month closes, or published with a delay.
- Do not use future booking/delivery counts, future reservoir readings, future rainfall or data published after the forecast cutoff.
- Fit scalers, imputers, encoders and feature selectors only on the training fold, not on the entire dataset.
- Keep a feature dictionary with name, definition, source, unit, availability time, missing policy and leakage risk.
- Optional external features remain excluded until geography, time coverage and release lag pass validation.

## 10.3 Forecast validation

- Use expanding-window or rolling-origin chronological backtesting.
- Evaluate the same forecast origins and comparable observations for every model being compared.
- Never shuffle rows for primary time-series evaluation.
- Keep a final chronological holdout if the data volume supports it.
- Compare against at least a seasonal-naive and a simple historical baseline.
- Report WAPE, MAE and RMSE, along with sample count and exact test periods.
- Inspect performance by entity, forecast origin and high-demand periods; do not rely only on one pooled metric.
- Explain metric limitations where the actual values can be zero or highly skewed.
- Record model configuration, feature set, data version, random seed, training cutoff, test windows and dependency versions.
- Do not tune repeatedly against the final holdout and then report that holdout as unseen test data.

## 10.4 Model acceptance and selection

- Model choice is evidence-based; no algorithm is pre-declared the winner.
- Keep the simplest model that meets the acceptance criteria.
- If no ML candidate reliably beats the strongest baseline, keep the baseline and explain the result.
- A candidate cannot be accepted solely because its training score is high.
- Inspect large under-forecasts during high-demand months; average error alone is insufficient.
- Do not publish performance claims without the evaluation window, sample count, baseline and metric definition.

## 10.5 Eligibility and safe abstention

Use the PRD's initial eligibility rule unless a reviewed scope change updates it:

- At least 24 valid monthly observations within the same verified boundary regime.
- At least 80% expected-month coverage.
- No unresolved entity identity ambiguity.
- No blocking data-quality issue for the target history.

If an entity fails any required gate:

- Retain its valid historical data for descriptive analytics.
- Do not generate or display a numeric section forecast.
- Provide a machine-readable eligibility status and human-readable reason.
- Do not substitute zero, a division average or a citywide prediction.

The post-reorganisation section data may not yet meet this requirement. This is an expected data constraint, not a defect to conceal.

## 10.6 Prediction intervals and elevated-demand signals

- Prediction intervals must be generated by a documented method and evaluated empirically on chronological test data.
- A nominal 80% interval must not be described as reliable unless coverage and interval width have been measured and reported.
- If no defensible interval is available, display “uncertainty unavailable” rather than inventing lower/upper bounds.
- Elevated-demand thresholds must use only historical observations available before the forecast cutoff.
- Define the comparison reference population clearly (for example, comparable months within the same entity and regime) and show the sample count.
- Do not imply that an elevated forecast means a shortage will occur.
- A threshold crossing is a statistical signal, not an alert from HMWSSB or a service-failure notification.

## 10.7 Explainability

- Explain only the final selected model and only with a method compatible with it.
- Record the explanation method and the features included.
- Use language such as “contributed to this model estimate” or “associated with the prediction”.
- Never use “caused”, “resulted in” or other causal wording unless a separate causal analysis supports it.
- Explanations must not be shown for an ineligible or unavailable forecast.

---

# 11. Error handling and recovery policy

Error handling must preserve data integrity, provide clear user feedback and leave enough diagnostic information for the developer.

## 11.1 Error categories and required behaviour

| Failure | Pipeline/API behaviour | User-facing behaviour |
|---|---|---|
| Source download/network failure | Mark source attempt failed; keep prior raw snapshots and last valid curated release untouched. | Show the last validated data cutoff and that the latest refresh failed, if status is available. |
| Source schema changed | Stop the affected ingestion stage; save diagnostic report; do not guess column mappings. | Show that the data source is unavailable for the affected update; do not present unvalidated new records. |
| Empty source file/month | Record the empty period as empty/missing according to source semantics. Do not convert to zero. | Show a data gap or source caveat. |
| Invalid row | Quarantine with reason if safe; retain original row; report counts. | Exclude invalid row from analytics and show quality caveat where material. |
| Duplicate key | Apply only a documented deduplication rule; otherwise stop/quarantine for review. | Do not display double-counted observations. |
| Identity ambiguity | Mark unresolved and exclude from section-level modelling. | Show history separately or mark forecast unavailable. |
| Feature generation failure | Fail the affected pipeline stage; do not publish partial model input as complete. | No new forecast release is promoted. |
| Model/backtest failure | Retain prior validated release; record failed run; no performance claim. | Show forecast data availability/status from the active release with its real cutoff. |
| Forecast eligibility failure | Write an explicit non-eligible status. | Show why no numeric prediction is available. |
| Parquet/DuckDB read failure | Return `503` for affected data capability; log diagnostics. | Show an actionable service/data error state. |
| Invalid API query | Return `422` with safe field-level details. | Explain which filter or parameter is invalid. |
| Unknown entity | Return `404`. | Show not found, not a fabricated empty section. |
| Unexpected API exception | Return `500`, log traceback with request ID. | Show a generic error and request ID; never show traceback. |
| Frontend network failure | Preserve safe page layout and allow retry. | Show an error state; do not silently replace data with fake values. |

## 11.2 Pipeline transaction/release rule

A pipeline run must behave as an all-or-nothing release process:

1. Write new outputs to a new temporary/run-specific directory.
2. Validate schemas, files, row counts, expected metadata and eligibility outputs.
3. Run required quality and evaluation checks.
4. Create a release manifest with dataset version, model version, data cutoff, creation time and file checksums.
5. Promote the release only after every required check passes.
6. Update `active_release.json` atomically after promotion.
7. If any required step fails, leave the previous active release unchanged.

Never overwrite the active release in place. Never mark an unvalidated release as current.

## 11.3 Logging requirements

Logs should include:

- Timestamp and severity.
- Application/component name.
- Request/correlation ID for API requests.
- Pipeline run ID for offline processing.
- Stage name and source ID where relevant.
- Safe entity/month context where relevant.
- Error code and exception class.
- Stack trace for unexpected server-side failures only.

Logs must not include secrets, credentials, authentication tokens, private user information or unnecessarily large raw source rows.

## 11.4 Frontend error-state requirements

Every data-dependent page must define:

- Initial loading state.
- Empty result state.
- Invalid filter state where applicable.
- API/service error state.
- Stale-data or latest-refresh-failed state where relevant.
- Forecast unavailable / ineligible state.
- Retry action only when retry can reasonably resolve the issue.

Do not use one generic blank card for all error conditions. Tell the user what is unavailable and whether the rest of the page remains usable.

---

# 12. Security, privacy and responsible reporting

1. Use public aggregate datasets only for the MVP.
2. Do not collect, infer or store household names, phone numbers, precise home addresses, customer IDs or personal records.
3. Do not add account registration or authentication to the public read-only MVP.
4. Never commit passwords, tokens, API keys, signing secrets or production credentials.
5. Validate and constrain all API query parameters.
6. Use parameterised SQL and allowlisted sort/filter fields.
7. Keep CORS allowlists environment-configured; do not allow arbitrary origins in production.
8. Do not expose local filesystem paths, stack traces, secret environment values or raw internal exception messages through the API.
9. Escape or safely render user-controlled/source-controlled text in the UI. Treat external labels and source content as data, not trusted HTML.
10. Avoid logging large or sensitive data payloads.
11. Check source licence and redistribution conditions before committing or packaging source data.
12. Clearly state that NeerCast is an independent analytical project and is not an official HMWSSB service.
13. Do not publish claims that could cause alarm or stigmatise a locality. Phrase elevated demand as a model signal, include its basis and show uncertainty.
14. Do not present any dashboard output as an emergency alert, service guarantee or official water-supply advisory.

---

# 13. UI, visualisation and language standards

## 13.1 Terminology lock

Use the following terms consistently:

| Use this term | Do not substitute with |
|---|---|
| HMWSSB tanker bookings | Household water demand, total water demand |
| Forecast bookings | Water shortage prediction |
| Reported delivered count | Successful household delivery unless validated |
| Elevated reported booking demand | Water crisis, shortage emergency |
| HMWSSB section / operational section | GHMC ward, neighbourhood unless a verified crosswalk exists |
| Prediction interval | Guaranteed range or certainty band |
| Model feature contribution | Cause or root cause |
| Data cutoff | Live/current data unless it truly is current |

## 13.2 Chart rules

- Every chart must answer a specific analytical question.
- Label the measure and unit. For booking counts, use “Bookings” or “Tanker bookings”.
- Show the date range and selected geographic/operational scope.
- Distinguish observed values from forecast values visually and in the legend.
- Show prediction intervals only when available and validated.
- Preserve gaps in the time series; do not connect missing observations as if they were measured.
- Provide tooltips or labels with exact values and periods.
- Provide a tabular or textual alternative for key chart information.
- Avoid misleading truncated axes, decorative 3D effects and unsupported map boundaries.
- Do not colour missing values as zero or as a low-demand result.

## 13.3 Required forecast context

Where a forecast is displayed, show or make readily available:

- Forecast month.
- Predicted booking count, if eligible.
- Prediction bounds or explicit uncertainty-unavailable status.
- Boundary regime and entity label.
- Data cutoff.
- Model version and dataset version.
- History count/coverage and eligibility status.
- Elevated-demand reference rule and sample size, where a signal is shown.
- A short interpretation/caveat that bookings are a proxy for municipal tanker-service demand.

---

# 14. Testing and quality gates

Tests are required for all data transformations and user-visible behaviour. A page rendering without crashing is not sufficient evidence of correctness.

## 14.1 Python pipeline tests

At minimum, test:

- Source parsing for each supported input format.
- Schema drift and missing required columns.
- Month parsing and canonical month alignment.
- Empty file and absent month handling.
- Negative, null and duplicate count handling.
- Boundary regime assignment.
- Entity mapping acceptance and rejection cases.
- Composite-key uniqueness.
- Aggregation reconciliation.
- Lag and rolling-feature shifts.
- Train/test chronological separation.
- Fold-specific preprocessing to prevent leakage.
- Forecast eligibility thresholds.
- Elevated-demand threshold calculated from pre-cutoff history only.
- Prediction interval output validation.
- Release manifest and checksum creation.
- Failure does not change the active release.

## 14.2 Backend API tests

At minimum, test:

- Health and metadata endpoints.
- Each endpoint's valid response schema.
- Valid and invalid date filters.
- Unsupported boundary regimes.
- Unknown entity IDs.
- Empty data results.
- Ineligible forecast responses with null numeric fields and a reason.
- Missing active release behaviour.
- DuckDB/Parquet failure behaviour.
- Safe generic 500 response and server-side diagnostic log.
- Maximum range/limit validation.

## 14.3 Frontend tests

At minimum, test:

- Route navigation.
- Filter changes and URL synchronisation.
- Loading, empty, error and retry states.
- Historical trend rendering with gaps.
- Distinction between observed and forecast values.
- Forecast interval rendering and unavailable state.
- Ineligible entity presentation.
- Metadata/caveat visibility.
- Accessible labels and keyboard operation for primary filters.

## 14.4 Minimum checks before merge

A change is not ready to merge until the relevant checks pass:

**Python**

```bash
ruff check .
ruff format --check .
pytest
```

**Frontend**

```bash
npm run lint
npm run test
npm run build
```

If project scripts use different exact names, update this rulebook and README rather than leaving misleading commands.

## 14.5 Test data policy

- Use small, synthetic or explicitly redistributable fixtures for automated tests.
- Do not make tests depend on a live public portal or network access.
- Store expected test outputs with fixtures and explain the assertions.
- Make regression tests for known empty months and boundary-regime cases.
- Never use synthetic test rows in production analytics or label synthetic output as observed HMWSSB data.

---

# 15. Git, collaboration and change management

## 15.1 Git rules

- Use meaningful commit messages describing the change, for example `feat(api): add section demand endpoint` or `fix(pipeline): preserve empty reporting months`.
- Keep commits focused; avoid mixing unrelated UI, data and model changes.
- Do not commit `.env`, cache files, virtual environments, `node_modules`, build directories, temporary files, large raw datasets or generated local artifacts unless explicitly approved.
- Commit dependency manifests and lock files.
- Do not force-push shared branches without agreement.
- Do not commit failing or knowingly broken code to the main branch.
- Review `git diff` before every commit, especially for accidental data, secrets and generated files.

## 15.2 Branch guidance

Use short-lived feature branches for meaningful work. Suggested prefixes:

- `feat/` — new functionality.
- `fix/` — bug fixes.
- `data/` — source, quality or curation changes.
- `ml/` — feature, training or evaluation changes.
- `docs/` — documentation-only changes.
- `test/` — test-focused changes.

For a solo project, branches are still useful for isolating risky model/data experiments from the stable application.

## 15.3 Change control

A change requires an explicit architecture/PRD review before implementation if it:

- Changes the prediction target, horizon, geographic level or forecast eligibility rule.
- Adds an external dataset or changes the meaning of an existing field.
- Joins pre- and post-February-2026 section identities.
- Changes the API contract or a public endpoint.
- Adds a database, authentication, background worker, microservice or major dependency.
- Changes the ML evaluation protocol, baseline or success metric.
- Changes what the product claims about water scarcity, delivery or service quality.

Update the impacted documentation in the same change. Do not let code and project documents drift apart.

---

# 16. AI coding assistant rules

Any AI assistant contributing code must follow these instructions:

1. Read `PRD.md`, `architecture.md` and `rules.md` before proposing or changing project structure.
2. Inspect the actual repository before assuming a file, function, dependency or feature exists.
3. Do not claim to have run tests, scripts, builds or deployments unless they were actually executed and their result was observed.
4. Do not fabricate dataset rows, metric values, model scores, forecast results, coverage or citations.
5. Do not silently replace the chosen stack or introduce new infrastructure.
6. Do not rewrite unrelated files or reformat the whole repository for a small task.
7. Before changing an API response, identify and update its Pydantic schema, endpoint tests, generated frontend types and consumers.
8. Before changing a data transformation, add/adjust tests for missing values, duplicates, boundary identities and relevant edge cases.
9. Before changing a model, rerun the same chronological backtests and compare against the same baselines.
10. Explain any assumption that cannot be established from the repository or data source. Prefer a safe unavailable state over guessing.
11. Provide a concise summary of changed files, checks executed and known limitations.
12. Do not mark a feature complete if it contains placeholder data, mocked production responses, missing error states or untested critical logic.

### Required task workflow for an AI coding assistant

For each task, follow this sequence:

1. **Inspect:** open the relevant files and identify the current implementation.
2. **Plan:** state the smallest set of files and changes required.
3. **Implement:** make changes within the approved module boundaries.
4. **Test:** add or update tests and run the applicable checks.
5. **Review:** inspect the diff for unrelated changes, hard-coded data, secrets and violations of this rulebook.
6. **Report:** list what changed, which checks passed/failed, and any remaining limitation.

If a requirement is ambiguous, do not invent a product behaviour. Implement only the unambiguous portion and flag the decision required.

---

# 17. Explicitly prohibited shortcuts

The following are not acceptable, even for a portfolio demonstration:

- Randomly splitting monthly observations and presenting the result as time-series forecasting performance.
- Converting missing months or empty source files into zero bookings without source evidence.
- Joining section histories across reorganisations by approximate name matching.
- Reporting an ML score without a baseline, test dates and sample count.
- Hiding baseline performance because an ML model performs worse.
- Hard-coding example predictions, KPI values or model scores in the live dashboard.
- Returning a numeric forecast for an ineligible section.
- Treating a prediction interval as a guaranteed range.
- Describing bookings as households, litres or direct water shortage.
- Claiming a feature caused demand based only on model explanation values.
- Retraining a model from a page load or public API request.
- Exposing model training, ingestion or release-promotion endpoints publicly without a security design.
- Placing Pandas, DuckDB or model code in React components.
- Putting data cleaning, feature engineering or ML fitting in FastAPI route handlers.
- Catching every exception and returning a fake empty dataset.
- Silently falling back to old forecast data while labelling it current.
- Adding an unrelated feature because it looks impressive in a demo.
- Using real user/household data when the approved project is based on public aggregate sources.
- Marking work as done without tests and evidence.

---

# 18. Definition of done

A task is complete only when all applicable conditions below are satisfied:

- [ ] It solves a specific requirement in the PRD or an approved engineering task.
- [ ] It follows the component boundaries in `architecture.md`.
- [ ] It uses approved libraries or includes a documented dependency decision.
- [ ] It has typed inputs/outputs and clear names.
- [ ] It handles expected failure, empty and unavailable states.
- [ ] It has tests covering the main path and material edge cases.
- [ ] Relevant lint, test and build checks pass.
- [ ] It does not introduce fabricated data, leakage, unsupported claims or hidden fallback behaviour.
- [ ] Documentation and API types are updated if contracts, commands or behaviour changed.
- [ ] The Git diff contains only intended changes and no secrets or accidental large data files.
- [ ] The developer can explain how the change works and how it was verified.

## 18.1 MVP release gate

NeerCast may be called MVP-complete only when:

- The primary data source has been audited and documented.
- Raw snapshots, data manifest and quality report are reproducible.
- Curated data respects missing months and boundary-regime identity.
- Historical analytics are derived only from validated data.
- Baseline and ML evaluation use chronological backtesting.
- The chosen model meets the PRD acceptance gate, or the product honestly reports that the baseline is retained / a forecast is unavailable.
- Forecast eligibility, uncertainty, provenance and limitations are visible.
- FastAPI exposes the documented read-only endpoints with tests.
- React implements the agreed product screens and all required UI states.
- Netlify and Render deployments work from documented configuration.
- The repository README explains setup, data sources, limitations, model evaluation and reproduction commands.

---

# 19. Final rule

**When accuracy, reproducibility and a polished demonstration conflict, choose accuracy and reproducibility.** NeerCast must be a credible applied-ML product—not a dashboard that looks impressive by hiding data limitations or overstating what its model knows.
