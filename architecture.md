# NeerCast — System Architecture

**Document:** `architecture.md`  
**Version:** 1.0  
**Status:** Architecture baseline for implementation  
**Product:** NeerCast — Predictive Intelligence for Urban Water Systems  
**Product type:** Read-only, web-based machine-learning analytics application  
**Initial geography:** HMWSSB service area, Hyderabad, Telangana, India  
**Primary prediction:** Next-calendar-month HMWSSB tanker booking count for eligible operational entities

---

## 1. Architecture decisions at a glance

NeerCast will be a **React web application backed by a Python FastAPI service**. A separate Python data/ML pipeline will ingest and validate public datasets, create the curated monthly dataset, run model evaluation, and publish versioned forecast outputs. The frontend will never access raw files, DuckDB, or model files directly.

| Layer | Fixed technology | Why it is used |
|---|---|---|
| Frontend | React + Vite + TypeScript | Component-based web interface with a fast development/build workflow and typed code |
| UI styling | Tailwind CSS | Consistent, responsive dashboard styling without a large component framework |
| Navigation | React Router | Client-side navigation between the five product areas and detail pages |
| Server-state / API cache | TanStack Query | Fetching, caching, loading and error states for API data |
| Charts | Recharts | React-native time-series, comparison and forecast-interval visualisations |
| Backend API | Python + FastAPI | Typed, documented REST API; serves analytics and precomputed forecasts |
| API schemas | Pydantic | Validates query parameters and response objects at the service boundary |
| Data processing | Pandas + NumPy | Tabular cleaning, transformation and feature engineering |
| Analytical storage | Parquet + DuckDB | Columnar files for versioned datasets; DuckDB for read-only analytical queries |
| ML and evaluation | scikit-learn | Baselines, regression candidates, preprocessing and chronological evaluation |
| Model serialization | joblib | Persist the selected fitted scikit-learn pipeline when needed |
| Explainability | SHAP, only if compatible with the selected model | Feature contribution explanations; not causal explanations |
| Data validation | Pandera + explicit domain checks | DataFrame schema checks plus NeerCast-specific rules |
| Testing | pytest, Vitest and React Testing Library | Pipeline, API, and frontend testing |
| CI | GitHub Actions | Automated linting, tests and build checks on pushes and pull requests |
| API deployment | Docker container on Render | Reproducible Python runtime and a straightforward public API deployment |
| Frontend deployment | Static React build on Netlify | Static hosting for the public dashboard |

### 1.1 Deliberate MVP exclusions

The following are intentionally **not** part of the initial architecture:

- No Supabase, Firebase, PostgreSQL or separate application database.
- No user accounts, authentication or role management; the MVP is a public, read-only analytics product.
- No Redis, Celery, message queue or always-running scheduler.
- No training or model fitting inside an API request.
- No LLM chatbot, agent framework or vector database.
- No microservices. The backend is one modular FastAPI application, and the offline pipeline is a separately invoked Python package.
- No map integration until valid official operational-section geometries and a defensible mapping are available.
- No deep-learning framework. Monthly data volume and time-series length do not currently justify LSTM/Transformer complexity.

These exclusions keep the system achievable and make the data/ML work—not infrastructure overhead—the core of the project.

---

## 2. System context and component boundaries

NeerCast has four logical subsystems:

1. **Source and data pipeline** — retrieves public tanker files, preserves originals, validates records, handles section identity regimes, and builds curated data.
2. **ML and release pipeline** — creates past-only features, compares baselines and ML candidates, performs chronological backtesting, creates uncertainty/explanation outputs, and publishes a versioned release.
3. **FastAPI backend** — reads curated Parquet and the active release through DuckDB/Python services and exposes a stable REST API.
4. **React frontend** — requests data from the API and presents historical analytics, forecasts, model evaluation and data methodology.

```mermaid
flowchart TB
    SRC[Telangana Open Data Portal\nHMWSSB tanker monthly files]
    OPT[Optional validated context sources\nRainfall / reservoirs / connections]

    subgraph PIPE[Offline data and ML pipeline]
      ING[Ingestion and raw snapshots]
      VAL[Schema and data-quality validation]
      ID[Section identity and boundary-regime checks]
      CUR[Curated monthly dataset\nParquet]
      FE[Past-only feature engineering]
      TRAIN[Baselines + candidate ML models]
      EVAL[Chronological backtesting\nmetrics and interval checks]
      REL[Versioned model release\nforecasts + metrics + model card]
      ING --> VAL --> ID --> CUR --> FE --> TRAIN --> EVAL --> REL
    end

    subgraph API[FastAPI backend]
      ROUTES[Versioned REST endpoints]
      SERVICES[Analytics and forecast services]
      REPO[Read-only data repository\nDuckDB + Parquet]
      ROUTES --> SERVICES --> REPO
    end

    subgraph WEB[React web application]
      PAGES[Overview / Demand Explorer / Forecasts\nModel Performance / Data & Methodology]
      CLIENT[Typed API client + TanStack Query]
      PAGES <--> CLIENT
    end

    SRC --> ING
    OPT -. only after validation .-> ING
    CUR --> REPO
    REL --> REPO
    CLIENT <--> ROUTES
```

**Core rule:** the UI consumes API responses; the API consumes validated, versioned data products; only the offline pipeline writes curated data and model releases.

---

## 3. End-to-end application flow

### 3.1 What happens when a user opens NeerCast

1. The browser loads the React application from Netlify.
2. React Router renders the Overview page.
3. TanStack Query requests `/api/v1/health`, `/api/v1/metadata`, and `/api/v1/overview` from the FastAPI service.
4. FastAPI validates query parameters, calls the relevant service, and reads the published data through the repository layer.
5. The repository uses DuckDB to query the curated Parquet dataset and the active forecast release.
6. FastAPI returns JSON containing data values plus period, source, boundary-regime and model metadata.
7. React renders KPI cards, trend charts, tables and caveats. Loading, error, empty and insufficient-data states are handled explicitly.

### 3.2 What happens when a user changes a filter

1. The user chooses a reporting period, boundary regime, division or section.
2. The selected filter state is kept in the frontend URL/query state so the view can be bookmarked and shared.
3. TanStack Query requests the relevant endpoint with those filters as query parameters.
4. FastAPI validates the values and passes them to the analytics service.
5. The service requests a parameterised query from the repository. It does not build SQL by string-concatenating user input.
6. The repository returns records only from the requested valid period and regime.
7. React updates the chart/table and displays the active filter context.

Filter changes **do not retrain a model**. Forecasts are precomputed by the offline pipeline and served as a read-only release.

### 3.3 Demand Explorer to section detail flow

1. The Demand Explorer requests a ranked section list and a monthly trend.
2. The user selects a section row.
3. The frontend navigates to `/demand/sections/:entityId`.
4. The section detail endpoint returns the exact source labels, boundary regime, identity status, observed history, missing-month information and forecast eligibility.
5. If a valid forecast exists for that entity, the page links to or embeds the forecast details. If not, the page shows the precise reason, such as insufficient same-regime history or unresolved identity.

### 3.4 Forecast screen flow

1. The Forecasts page requests the active forecast release for the selected forecast month/regime.
2. FastAPI reads the release's forecast table and model metadata.
3. The frontend displays predicted bookings, lower/upper prediction bounds, model version, data cutoff, history count and eligibility status.
4. A forecast marked ineligible is not shown as a numeric prediction. The UI explains why it is unavailable.
5. The elevated-demand label is shown only when the pipeline has created it using the documented training-history-only threshold rule.

### 3.5 Model Performance flow

1. The Model Performance page requests the published model evaluation summary.
2. The API returns metrics for the model and baselines evaluated on the same held-out forecast origins.
3. The UI displays WAPE, MAE, RMSE, prediction-interval coverage/width, test periods and sample counts.
4. The strongest baseline remains visible, even when it outperforms an ML candidate.

### 3.6 Data & Methodology flow

1. The page requests source metadata and the latest data-quality report.
2. The API returns source links, retrieval dates, latest validated reporting month, missing/empty periods, schema checks and the relevant caveats.
3. The page explains that bookings are a proxy for HMWSSB tanker-service demand—not a direct measurement of household water scarcity.

---

## 4. Offline data pipeline flow

The pipeline is run from the command line by the project developer or maintainer. It is not exposed as a public API route.

```mermaid
flowchart TD
    A[Run ingestion command] --> B[Fetch or import official monthly files]
    B --> C[Save immutable raw snapshots + manifest]
    C --> D[Parse source schema]
    D --> E{Schema valid?}
    E -- No --> Q[Stop run; record schema failure]
    E -- Yes --> F[Validate types, counts, dates and duplicate keys]
    F --> G[Quarantine invalid rows; create quality report]
    G --> H[Assign boundary regime]
    H --> I[Resolve entity identity using reviewed mappings only]
    I --> J[Build curated monthly Parquet]
    J --> K[Generate past-only features]
    K --> L[Run baseline and ML chronological backtests]
    L --> M{Candidate passes evaluation and data gates?}
    M -- No --> N[Retain baseline / mark forecast unavailable]
    M -- Yes --> O[Generate forecast and interval outputs]
    N --> P[Create release manifest and model card]
    O --> P
    P --> R[Validate release files and promote immutable release]
```

### 4.1 Step-by-step responsibilities

| Step | Module | Input | Output | Rule |
|---|---|---|---|---|
| 1 | Ingestion | Official monthly source files | Raw snapshots and source manifest | Preserve source files; never silently overwrite |
| 2 | Parsing | Raw source files | Standardised staging rows | Fail loudly on unexpected schema changes |
| 3 | Validation | Staging rows | Valid rows, quarantine rows, quality report | Missing is not zero; counts must be non-negative |
| 4 | Identity handling | Valid rows + reviewed mapping file | Regime-aware entity IDs | Never join old/new sections based on name similarity alone |
| 5 | Curation | Valid identity-resolved rows | `monthly_tanker.parquet`, section registry | One row per month/regime/division/section entity |
| 6 | Feature engineering | Curated observations | Feature dataset | Only use information available before each target month |
| 7 | Model evaluation | Features + target | Backtest predictions and metric report | Expanding/rolling time-based splits; no random row split |
| 8 | Forecast generation | Selected model + latest valid history | Forecast rows and prediction intervals | Only forecast eligible entities |
| 9 | Release packaging | Forecasts + metrics + metadata | Immutable release directory | Validate all required files before promotion |

### 4.2 Boundary-regime handling is a first-class pipeline step

- Every record receives a `boundary_regime` value: `PRE_FEB_2026` or `POST_FEB_2026`.
- Source `division` and `section` labels are retained exactly in the raw layer.
- An `entity_id` is a stable internal identifier for a **specific source identity within a boundary regime**, not proof that the section is geographically or operationally equivalent to another label.
- Cross-regime mapping is permitted only through a documented, reviewed, authoritative mapping file.
- The pre- and post-February 2026 regimes are not concatenated into one section history by default.
- Aggregates that could double-count or combine incompatible entities are withheld until reconciled.

### 4.3 Forecast eligibility and safe abstention

The pipeline uses the PRD's initial rule: a section-level forecast requires at least 24 valid monthly observations within the same verified boundary regime, at least 80% expected-month coverage and no unresolved identity ambiguity.

If an entity fails eligibility:

- Keep its valid historical records visible in descriptive analytics.
- Do not create a numeric section forecast.
- Write an explicit status/reason, such as `INSUFFICIENT_HISTORY`, `LOW_COVERAGE`, `IDENTITY_UNRESOLVED` or `DATA_QUALITY_FAILURE`.
- Do not fill the missing forecast with zero, a city average or a made-up estimate.

Because the post-reorganisation regime has only a short history in the currently documented source coverage, post-February 2026 section records are expected to be descriptive-only until sufficient valid observations accumulate. This is an intentional behaviour.

---

## 5. Storage design and data contracts

### 5.1 Why Parquet + DuckDB

The MVP is a read-only analytical application over public aggregate data. It does not need transactional multi-user writes, login records or a separate database server. Parquet stores versioned analytical tables efficiently; DuckDB queries those tables directly inside the API process.

**Chosen approach:**

- Raw files: original source formats (CSV/XLSX/ZIP/NetCDF where applicable), stored as immutable snapshots locally during pipeline development.
- Curated and feature data: Parquet.
- API analytics: DuckDB read-only connections over published Parquet files.
- Forecast outputs and backtest metrics: Parquet/JSON inside immutable release directories.
- Fitted scikit-learn model: joblib artifact, stored only when an online inference use case requires it. MVP forecasts are precomputed.
- No production writes are performed by the public API.

### 5.2 Canonical monthly observation schema

The curated monthly table must include:

| Field | Type | Meaning |
|---|---|---|
| `report_month` | DATE (first day of month) | Calendar month represented by the observation |
| `year` | INTEGER | Source/report year |
| `month_number` | INTEGER | Month number, 1–12 |
| `boundary_regime` | STRING | `PRE_FEB_2026` or `POST_FEB_2026` |
| `entity_id` | STRING | Internal ID for a source section identity within a regime |
| `division_source` | STRING | Exact source division label |
| `section_source` | STRING | Exact source section label |
| `bookings` | INTEGER, nullable | Reported monthly tanker bookings |
| `delivered` | INTEGER, nullable | Reported monthly delivered count |
| `source_file_id` | STRING | Reference to source manifest record |
| `data_quality_status` | STRING | `VALID`, `REVIEW`, `INVALID` etc. |
| `is_observed` | BOOLEAN | Whether the source contains an actual observation for this month/entity |
| `identity_status` | STRING | `VERIFIED_WITHIN_REGIME`, `UNRESOLVED`, or documented mapping status |

**Uniqueness key:** `report_month + boundary_regime + entity_id`.  
**Null policy:** a missing observation is null/absent with a quality flag, not `bookings = 0`.  
**Raw-value policy:** preserve source values and source labels; do not erase upstream anomalies during normalisation.

### 5.3 Supporting data products

| File | Format | Purpose |
|---|---|---|
| `source_manifest.json` | JSON | URLs, retrieval time, filenames, checksums, reporting months and parser version |
| `monthly_tanker.parquet` | Parquet | Canonical observed target data |
| `section_registry.parquet` | Parquet | Regime-aware entity identity and source labels |
| `data_quality_report.json` | JSON | Coverage, missing months, empty files, duplicates, invalid records and review flags |
| `features.parquet` | Parquet | Past-only model features and target alignment |
| `backtest_predictions.parquet` | Parquet | Actual/predicted values by model, entity and forecast origin |
| `metrics.json` | JSON | WAPE, MAE, RMSE, interval coverage/width and sample counts |
| `forecasts.parquet` | Parquet | Current next-month predictions and status for each entity |
| `model_card.md` | Markdown | Data cutoff, methods, evaluation and known limitations |
| `release_manifest.json` | JSON | Release ID, checksums, dataset version, model version and creation time |

### 5.4 Immutable release structure

Every published release is written to a new folder. The pipeline must never partially overwrite the active release.

```text
artifacts/
└── releases/
    ├── 2026-11-29T120000Z/       # example release ID; actual ID generated at runtime
    │   ├── forecasts.parquet
    │   ├── backtest_predictions.parquet
    │   ├── metrics.json
    │   ├── model_card.md
    │   ├── release_manifest.json
    │   └── model.joblib           # optional; only if needed
    └── active_release.json        # points to one validated release ID
```

`active_release.json` is updated only after all release checks pass. If a new run fails, the previous good release remains active. The API reads only the release referenced by `active_release.json`.

---

## 6. Frontend architecture

### 6.1 Frontend responsibilities

The frontend is responsible for:

- Navigation and page layout.
- User-selected filters and URL state.
- API calls and caching.
- Charts, tables, KPI presentation and explanatory text.
- Loading, empty, error and insufficient-data states.
- Consistent units, labels, caveats and accessibility.

The frontend is **not** responsible for:

- Reading CSV/Parquet files.
- Cleaning data or computing model features.
- Training or evaluating ML models.
- Calculating elevated-demand thresholds.
- Computing forecasts or prediction intervals.
- Recreating model-performance metrics independently.

### 6.2 Frontend routes

| Route | Page | Main API data |
|---|---|---|
| `/` | Overview | Metadata, overview KPIs and trend summary |
| `/demand` | Demand Explorer | Trend, ranked section table and filter options |
| `/demand/sections/:entityId` | Section detail | Section history, data quality and forecast eligibility |
| `/forecasts` | Forecasts | Forecast table and active model release metadata |
| `/forecasts/:entityId` | Forecast detail | Forecast, interval, signal and supported feature contributions |
| `/model-performance` | Model Performance | Backtest metrics, predictions and baseline comparison |
| `/data-methodology` | Data & Methodology | Source register, quality report, definitions and limitations |

### 6.3 Component organisation

- `app/` — app bootstrap, route definitions and global providers.
- `components/layout/` — sidebar, header, page container and shared layout.
- `components/ui/` — buttons, select controls, cards, badges, tables and empty states.
- `features/overview/` — KPI cards and overview trend visualisation.
- `features/demand/` — filters, demand chart, ranked sections and section details.
- `features/forecasts/` — forecast table, interval visualisation and demand-signal labels.
- `features/performance/` — model comparison and backtest visualisations.
- `features/methodology/` — source, quality and limitation views.
- `lib/api/` — typed API client and endpoint functions.
- `hooks/` — shared query hooks and filter state helpers.
- `types/` — generated API types and frontend-only view types.

### 6.4 Data-fetching conventions

- Use TanStack Query for all remote API state.
- Use a single configured API base URL from `VITE_API_BASE_URL`.
- Use generated TypeScript types from the backend OpenAPI schema where possible; do not manually duplicate API response definitions across files.
- Query keys must include all relevant filter values.
- Use a short stale time for static metadata and a longer stale time for an immutable forecast release; refresh only when metadata reports a new release.
- Display API `data_as_of`, `data_cutoff`, `boundary_regime` and `model_version` fields wherever relevant.

---

## 7. Backend architecture

### 7.1 Backend responsibilities

FastAPI is a thin application/service layer. It:

1. validates the request and query parameters;
2. calls a focused service function;
3. retrieves analytical data through repository functions;
4. validates/serialises the response with Pydantic;
5. returns JSON with metadata and appropriate HTTP status codes.

It does not perform source ingestion or train models in request handlers.

### 7.2 Backend internal layers

```mermaid
flowchart TD
    HTTP[HTTP request]
    ROUTER[API router / endpoint]
    SCHEMA[Pydantic request and response schemas]
    SERVICE[Application service]
    REPO[Repository interface]
    DUCK[DuckDB read-only query layer]
    FILES[Curated Parquet + active release]
    HTTP --> ROUTER --> SCHEMA --> SERVICE --> REPO --> DUCK --> FILES
    FILES --> DUCK --> REPO --> SERVICE --> SCHEMA --> ROUTER
```

- **API layer:** route definitions, HTTP status codes and query parameter validation.
- **Schema layer:** response models, enum values, date formats and nullable fields.
- **Service layer:** business rules such as valid filter combinations, summary calculations and forecast-status interpretation.
- **Repository layer:** parameterised data access and DuckDB queries. No forecasting logic is embedded here.
- **Configuration layer:** file locations, CORS origins, environment and release selection.

### 7.3 API endpoint contract

All endpoints use the `/api/v1` prefix. The API is read-only in the MVP.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Liveness and API version |
| GET | `/metadata` | Latest validated month, dataset version, active release and coverage |
| GET | `/overview` | Validated overview KPIs and summary trend |
| GET | `/demand/trend` | Monthly bookings for selected filters |
| GET | `/demand/sections` | Ranked section records for a period/regime |
| GET | `/demand/sections/{entity_id}` | Section history, labels, identity and quality status |
| GET | `/forecasts` | Forecast table for a forecast month/regime |
| GET | `/forecasts/{entity_id}` | One entity's forecast and supporting metadata |
| GET | `/model/performance` | Backtest metrics and baseline comparisons |
| GET | `/data/quality` | Current data-quality report |
| GET | `/data/sources` | Source register and retrieval metadata |

**Common query parameters:**

- `start_month` and `end_month` in `YYYY-MM` format where the endpoint uses a period range.
- `boundary_regime` with an allowed enum value.
- `division` and `entity_id` for supported filters.
- `forecast_month` in `YYYY-MM` format for forecast endpoints.

Invalid dates or unsupported regime values return `422 Unprocessable Entity`. Unknown `entity_id` values return `404 Not Found`. If a forecast is unavailable because an entity fails eligibility, the entity detail can still return `200 OK` with `forecast.status` and `forecast.reason`; it must not fabricate a numeric result.

### 7.4 Example forecast response shape

This is a contract illustration, not measured project output:

```json
{
  "entity_id": "pre-2026-example-entity",
  "division_source": "Example Division",
  "section_source": "Example Section",
  "boundary_regime": "PRE_FEB_2026",
  "forecast": {
    "status": "ELIGIBLE",
    "reason": null,
    "forecast_month": "2026-12",
    "predicted_bookings": 125,
    "lower_80": 98,
    "upper_80": 154,
    "demand_signal": "ELEVATED",
    "reference_rule": "Same-regime historical 75th percentile",
    "reference_sample_count": 5
  },
  "provenance": {
    "data_cutoff": "2026-11-30",
    "history_count": 36,
    "model_version": "model-release-id",
    "dataset_version": "dataset-version-id"
  }
}
```

For an ineligible entity, the `forecast` object uses a status such as `INSUFFICIENT_HISTORY` and null prediction fields. The example values above are illustrative only and must not appear in the live application.

### 7.5 API error and availability behaviour

- `200`: valid response, including a valid empty dataset state or a documented forecast-ineligible state.
- `404`: requested entity or resource does not exist.
- `422`: invalid filter format or unsupported parameter value.
- `500`: unexpected server error; return a safe error message and log the detailed exception server-side.
- `503`: required curated data or active release cannot be loaded. Historical endpoints may remain available if only the forecast release is missing.

The API must not silently serve an old release as current. Metadata always reports the actual active release and its data cutoff.

---

## 8. Machine-learning architecture

### 8.1 Offline training vs online serving

**Training and evaluation are offline.** The pipeline is run as a repeatable command. Model fitting must not happen when a user visits a page or sends an API request.

**Serving is read-only in MVP.** The pipeline writes the forecast table and metadata to an immutable release; FastAPI reads and returns these outputs. This keeps API latency predictable and avoids accidental retraining from UI filters.

A fitted joblib model can be included in the release for reproducibility or later inference, but the MVP API does not need to load it for every request.

### 8.2 Model development sequence

1. Create the leakage-safe training table from curated observations.
2. Establish seasonal-naive and historical-mean/median baselines.
3. Evaluate a regularised linear model and one tree-based scikit-learn candidate.
4. Run expanding-window or rolling-origin chronological backtests using the same forecast origins for every candidate.
5. Compare WAPE, MAE and RMSE; inspect error by entity and high-demand periods.
6. Evaluate the 80% prediction interval's empirical coverage and average width.
7. Retain the strongest reliable baseline if no ML candidate improves on it.
8. Produce forecast outputs only for entities that pass the eligibility gate.
9. Generate explainability output only when supported by the selected model and feature pipeline.
10. Write the model card, metrics and release manifest.

No algorithm is considered the winner before the backtest. The technology stack is fixed to scikit-learn for MVP, while the final estimator remains an evidence-based model-selection decision.

### 8.3 Feature and leakage rules

- Lag and rolling features are shifted so a target month's bookings cannot enter its own predictors.
- Preprocessing is fitted within each training fold.
- Thresholds for elevated demand use only observations available before the forecast cutoff.
- A feature is included only if it would have been known at the time the forecast is made.
- Optional rainfall, reservoir or connection data is excluded until its geography, temporal coverage, field meaning and publication lag are validated.
- Random row-level train/test splitting is not permitted for the primary result.

### 8.4 Forecast output schema

Each forecast row should include:

- `entity_id`, source division/section labels and `boundary_regime`;
- `forecast_month` and `data_cutoff`;
- `predicted_bookings`, `lower_80`, `upper_80` (nullable if no reliable interval is available);
- `demand_signal` (`ELEVATED`, `TYPICAL`, `INSUFFICIENT_HISTORY`);
- `eligibility_status` and `eligibility_reason`;
- `history_count`, `history_coverage`;
- `model_version`, `dataset_version`;
- supported feature contribution summary.

All forecast values refer to booking counts, not litres, households or a direct scarcity measure.

---

## 9. Repository structure

The following is the selected monorepo layout. Keep it consistent rather than creating multiple alternative folder structures during implementation.

```text
neercast/
│
├── README.md
├── PRD.md
├── architecture.md
├── .gitignore
├── .env.example
├── LICENSE
│
├── frontend/                         # React web client
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── tailwind.config.ts             # if using config-based Tailwind setup
│   ├── index.html
│   └── src/
│       ├── main.tsx
│       ├── app/
│       │   ├── App.tsx
│       │   ├── router.tsx
│       │   └── providers.tsx
│       ├── components/
│       │   ├── layout/
│       │   └── ui/
│       ├── features/
│       │   ├── overview/
│       │   ├── demand/
│       │   ├── forecasts/
│       │   ├── performance/
│       │   └── methodology/
│       ├── hooks/
│       ├── lib/
│       │   └── api/
│       ├── types/
│       ├── styles/
│       └── test/
│
├── backend/                          # FastAPI read-only API
│   ├── pyproject.toml
│   ├── Dockerfile
│   ├── app/
│   │   ├── main.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   └── logging.py
│   │   ├── api/
│   │   │   └── v1/
│   │   │       ├── router.py
│   │   │       └── endpoints/
│   │   │           ├── health.py
│   │   │           ├── metadata.py
│   │   │           ├── overview.py
│   │   │           ├── demand.py
│   │   │           ├── forecasts.py
│   │   │           ├── performance.py
│   │   │           └── data.py
│   │   ├── schemas/
│   │   │   ├── common.py
│   │   │   ├── overview.py
│   │   │   ├── demand.py
│   │   │   ├── forecast.py
│   │   │   └── performance.py
│   │   ├── services/
│   │   │   ├── metadata_service.py
│   │   │   ├── overview_service.py
│   │   │   ├── demand_service.py
│   │   │   ├── forecast_service.py
│   │   │   └── performance_service.py
│   │   └── repositories/
│   │       ├── duckdb_client.py
│   │       ├── demand_repository.py
│   │       ├── forecast_repository.py
│   │       └── release_repository.py
│   └── tests/
│       ├── api/
│       ├── services/
│       └── repositories/
│
├── pipeline/                         # Offline ingestion and ML package
│   ├── pyproject.toml
│   ├── src/
│   │   └── neercast_pipeline/
│   │       ├── cli.py
│   │       ├── config.py
│   │       ├── ingestion/
│   │       │   ├── fetch.py
│   │       │   └── parse.py
│   │       ├── validation/
│   │       │   ├── schemas.py
│   │       │   ├── checks.py
│   │       │   └── quality_report.py
│   │       ├── identity/
│   │       │   ├── boundary_regimes.py
│   │       │   └── registry.py
│   │       ├── curation/
│   │       │   └── build_dataset.py
│   │       ├── features/
│   │       │   └── build_features.py
│   │       ├── models/
│   │       │   ├── baselines.py
│   │       │   ├── candidates.py
│   │       │   └── train.py
│   │       ├── evaluation/
│   │       │   ├── backtesting.py
│   │       │   └── metrics.py
│   │       ├── forecasting/
│   │       │   ├── eligibility.py
│   │       │   ├── intervals.py
│   │       │   └── generate.py
│   │       ├── explainability/
│   │       │   └── explain.py
│   │       └── releases/
│   │           ├── package_release.py
│   │           └── validate_release.py
│   └── tests/
│       ├── ingestion/
│       ├── validation/
│       ├── features/
│       ├── evaluation/
│       └── forecasting/
│
├── data/                             # Local pipeline data; most files are git-ignored
│   ├── raw/
│   │   └── hmwssb_tankers/
│   ├── quarantine/
│   ├── interim/
│   ├── processed/
│   ├── reference/
│   │   └── section_identity_overrides.yaml
│   └── manifests/
│
├── artifacts/
│   └── releases/                     # Immutable model/forecast releases
│
├── reports/
│   ├── data_audit/
│   └── model_evaluation/
│
├── docs/
│   ├── data_dictionary.md
│   ├── data_sources.md
│   ├── methodology.md
│   ├── limitations.md
│   └── model_card_template.md
│
├── scripts/                          # Small developer convenience scripts
│   ├── run_data_audit.py
│   ├── build_dataset.py
│   ├── run_backtest.py
│   └── build_forecast_release.py
│
└── .github/
    └── workflows/
        └── ci.yml
```

### 9.1 Folder ownership rules

| Location | Owns | Must not own |
|---|---|---|
| `frontend/` | UI, routes, filters, chart rendering, API client | Data cleaning, ML logic, model artifacts |
| `backend/app/api/` | HTTP endpoints and request/response handling | SQL business logic, feature engineering, model training |
| `backend/app/services/` | Application-level response composition and rules | Direct frontend concerns or source ingestion |
| `backend/app/repositories/` | Read-only DuckDB/Parquet queries | ML training or writing source data |
| `pipeline/` | Ingestion, data quality, identity, features, model evaluation and release creation | HTTP route handling or React code |
| `data/raw/` | Original downloaded files | Curated outputs or manually edited data |
| `data/processed/` | Curated datasets for local development | Raw source files |
| `artifacts/releases/` | Immutable outputs generated by the ML pipeline | Hand-edited forecast numbers |
| `reports/` | Audits and evaluation reports | Application runtime code |
| `docs/` | Methodology, data definitions and operational documentation | Secret credentials |

### 9.2 Git policy

Commit:
- Source code, tests, PRD, architecture and methodology documentation.
- Small manifests and data dictionaries.
- Small, permitted example fixtures that are clearly identified as examples.
- A release manifest and model card for published project results where practical.

Do not commit by default:
- Large raw source files or repeated source downloads.
- Local virtual environments, `node_modules`, caches and temporary files.
- `.env` files, API keys or credentials.
- Large generated model files unless their size and licensing have been reviewed.

Use `.gitignore` for local raw/interim data. The deployment build should package only the curated data and active release required for the public read-only application. If files become too large, use an appropriate artifact/object store later; do not add that infrastructure before it is needed.

---

## 10. How the parts connect

| From | To | Interface | What is passed |
|---|---|---|---|
| Public data portal | Pipeline ingestion | HTTPS download/manual import | Original monthly dataset files |
| Ingestion | Validation | Local staged files + manifest | Parsed source records and file metadata |
| Validation | Identity resolver | Validated DataFrame + quality flags | Rows safe for identity processing |
| Identity resolver | Curation | Regime-aware entity records | Verified entity ID and original source labels |
| Curation | Feature engineering | Parquet dataset | Monthly observed booking history |
| Feature engineering | Model/evaluation | Feature DataFrame/Parquet | Past-only features and aligned target |
| Model/evaluation | Release builder | Predictions, metrics, model metadata | Approved evaluation and forecast outputs |
| Release builder | API repository | Immutable Parquet/JSON files | Forecast table, metrics, data cutoff and release ID |
| Curated data | API repository | Parquet files queried by DuckDB | Historical observation and registry tables |
| React frontend | FastAPI | HTTPS REST + JSON | Filters and resource requests |
| FastAPI | React frontend | JSON response | Data, forecasts, quality and model metadata |

**There is no direct connection from the frontend to the ML training package.** The only supported frontend-to-backend interface is the versioned REST API.

---

## 11. Environment configuration

### Frontend environment

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
```

In production, set the same variable to the deployed API base URL. It is public client configuration, not a secret.

### Backend environment

```env
NEERCAST_ENV=development
NEERCAST_DATA_DIR=../data/processed
NEERCAST_RELEASES_DIR=../artifacts/releases
NEERCAST_ACTIVE_RELEASE_FILE=../artifacts/active_release.json
CORS_ORIGINS=http://localhost:5173
```

Use a validated settings class. Production paths and allowed frontend origins must be configured by the deployment environment. Do not place credentials in this file; the MVP should not require any private API keys.

---

## 12. Local development and execution order

Use separate terminals for the API, frontend and offline pipeline.

### 12.1 One-time setup

1. Install a supported Python runtime and Node.js LTS.
2. Create a Python virtual environment for the pipeline and backend; install each package from its `pyproject.toml`.
3. Install frontend dependencies with `npm ci` from `frontend/`.
4. Copy `.env.example` to local environment files as needed and set the local API URL.
5. Run the data feasibility audit before implementing model training or polishing the dashboard.

### 12.2 Pipeline sequence

The exact CLI flags are to be implemented with these responsibilities:

```bash
# 1. Inspect source files and create the data-quality report
python -m neercast_pipeline.cli audit

# 2. Build the curated monthly dataset after reviewing audit findings
python -m neercast_pipeline.cli build-dataset

# 3. Run baseline and ML chronological backtesting
python -m neercast_pipeline.cli backtest

# 4. Generate and validate a forecast release
python -m neercast_pipeline.cli build-release
```

The commands above define the intended interface; they become executable as the corresponding CLI commands are implemented. Do not assume they work before the code exists.

### 12.3 Start the API

```bash
cd backend
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

FastAPI documentation is available locally at `/docs` while the development server is running.

### 12.4 Start the frontend

```bash
cd frontend
npm run dev
```

Open the Vite local URL shown in the terminal. The frontend calls the FastAPI service using `VITE_API_BASE_URL`.

---

## 13. Testing strategy

### 13.1 Pipeline tests

- Required source columns and source-schema changes.
- Month parsing and invalid date handling.
- Non-negative numeric booking/delivery fields.
- Empty source file versus true zero observation handling.
- Duplicate composite keys.
- Missing-month detection.
- Boundary-regime assignment and identity mapping safeguards.
- No cross-regime join without an approved mapping.
- Lag and rolling feature alignment (no target leakage).
- Chronological split ordering.
- Forecast eligibility and abstention cases.
- Elevated-demand threshold calculated from historical training data only.
- Release manifest/checksum validation and atomic promotion behaviour.

### 13.2 Backend tests

- Health and metadata endpoint responses.
- Filter validation and date parsing.
- Repository query correctness and parameterisation.
- Boundary-regime filtering.
- Ineligible forecast response shape.
- Missing active release behaviour.
- API response metadata includes data cutoff and model/dataset version where applicable.

### 13.3 Frontend tests

- Navigation and filter interactions.
- Query loading, empty and error states.
- Insufficient-history presentation.
- Correct units and boundary-regime labels.
- Forecast interval and model metadata display.
- No numeric forecast is rendered for ineligible entities.
- Accessible labels and keyboard-operable controls.

### 13.4 End-to-end acceptance flow

A reviewer must be able to open the public application, inspect historical bookings, select a boundary regime and section, view a forecast only when eligible, compare model performance to baselines, and read the source/methodology limitations—all without needing access to the code or local machine.

---

## 14. Deployment architecture

### 14.1 MVP deployment topology

```mermaid
flowchart LR
    USER[User's browser]
    NETLIFY[Netlify\nReact static build]
    RENDER[Render\nDockerised FastAPI]
    DATA[Packaged curated Parquet\nand active release]
    USER --> NETLIFY
    NETLIFY <-->|HTTPS JSON API| RENDER
    RENDER --> DATA
```

- Netlify serves the compiled frontend assets.
- Render runs the FastAPI Docker container.
- The API image includes the curated Parquet files and the validated active release needed for the demonstration.
- The public API is read-only. No user-specific records or writable production database are required.
- CORS permits only the deployed frontend origin plus local development origin.
- The pipeline is run separately by the maintainer. A validated release is bundled into a new backend deployment.

### 14.2 Release update procedure

1. Run source ingestion and validation locally or in a controlled CI job.
2. Review the quality report and resolve data/identity errors.
3. Build the curated dataset and run chronological evaluation.
4. Build and validate a new immutable release.
5. Confirm the metrics, model card, eligibility statuses and data cutoff.
6. Package the curated data and active release into a new API deployment.
7. Deploy the backend, then verify `/health`, `/metadata`, `/data/quality` and the forecast endpoints.
8. Confirm the frontend shows the new dataset and release versions.

If a release fails validation, do not deploy it. Keep the previous known-good deployment active and document the failed run.

### 14.3 CI checks

GitHub Actions should run on pull requests and pushes:

- Python formatting/lint checks.
- Python pipeline and API tests.
- Frontend lint and type-check.
- Frontend unit tests.
- Frontend production build.
- Optional Docker build verification.

CI should not automatically fetch large public datasets or retrain a model on every commit. Data refresh and model release are controlled workflows.

---

## 15. Architecture rules that must not be broken

1. **Source truth:** raw public files are preserved; curated data is reproducibly generated.
2. **No false zero:** missing or empty monthly data is not converted into zero bookings.
3. **No unverified geographic joins:** HMWSSB sections are operational units, not GHMC wards; old/new identities remain separate without authoritative mapping.
4. **No leakage:** all model features and thresholds use information available before the forecast cutoff.
5. **No API training:** model training and evaluation are offline pipeline operations.
6. **No frontend ML:** the browser renders API outputs; it does not calculate predictions.
7. **No unsupported forecast:** ineligible entities return a clear status and no fabricated prediction.
8. **No hidden baseline:** baseline metrics remain visible even if an ML model performs better.
9. **No false certainty:** intervals, sample counts, data cutoff and model version accompany forecasts.
10. **No scarcity claim:** tanker bookings are a service-demand proxy, not direct evidence of household water shortage.
11. **No silent release replacement:** only validated, versioned releases can be promoted.
12. **No unnecessary infrastructure:** do not introduce authentication, database servers, queues, cloud ML platforms or microservices unless a concrete requirement justifies them.

---

## 16. Build order

Implement the system in this order. Do not start with visual polish or model complexity.

| Order | Workstream | Completion output | Why it comes here |
|---:|---|---|---|
| 1 | Repository skeleton and environment | Monorepo, Python packages, Vite app, lint/test setup | Gives all work a consistent home |
| 2 | Phase 0 data audit | Source inventory, coverage report, identity findings and GO/CONDITIONAL GO/NO-GO decision | Confirms the forecasting target is feasible |
| 3 | Data ingestion and validation | Reproducible raw-to-quality-report pipeline | Makes data trustworthy |
| 4 | Identity and curated dataset | Regime-aware entity registry and curated Parquet | Prevents invalid section histories |
| 5 | EDA and baselines | Trend analysis and benchmark report | Establishes what the data can predict |
| 6 | Candidate ML and evaluation | Chronological backtest results and model card | Demonstrates whether ML adds value |
| 7 | Forecast release builder | Versioned forecast, interval, signal and metadata files | Creates the API's forecast source |
| 8 | FastAPI | Read-only endpoints and contract tests | Exposes a stable data interface |
| 9 | React dashboard | Five product areas and detail routes | Makes results accessible to users |
| 10 | Integration, deployment and documentation | Public demo, verified workflows and final technical docs | Produces a reproducible finished project |

---

## 17. Definition of architecture completion

The architecture is considered implemented when:

- The documented repository structure exists and responsibilities are separated.
- A developer can run the data audit, build the curated dataset and produce an evaluation/release without using the frontend.
- The API can serve historical analytics and a validated forecast release without training a model during requests.
- The frontend communicates only through the versioned API and presents all required metadata and limitation states.
- Tests cover identity boundaries, missing values, leakage prevention, forecast eligibility and API response contracts.
- A new release can be validated and deployed without overwriting the currently active release prematurely.

**Architecture baseline:** React + Vite + TypeScript frontend; FastAPI/Pydantic backend; Python/Pandas/NumPy/scikit-learn offline pipeline; Parquet + DuckDB data layer; versioned precomputed forecast releases; Netlify frontend deployment and Render API deployment.
