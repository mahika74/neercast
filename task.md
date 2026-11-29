# NeerCast — Project Task Roadmap

**Document:** `task.md`  
**Version:** 1.0  
**Status:** Execution checklist — all tasks initially pending  
**Product:** NeerCast — Predictive Intelligence for Urban Water Systems  
**Project type:** Public-data, applied-ML web application  
**Initial geography:** HMWSSB service area, Hyderabad, Telangana, India  
**Primary prediction:** Next-calendar-month HMWSSB tanker booking count for eligible operational entities  
**Prepared:** 29 November 2026

---

## 0. How to use this task file

This file is the implementation checklist for the whole NeerCast project. Complete tasks in order unless a task is explicitly marked as parallel. Do not skip a phase exit gate just to start building the dashboard sooner.

### 0.1 Project document authority

Use the four baseline documents together:

1. `PRD.md` — what NeerCast must do, who it serves, product scope, data interpretation, requirements and acceptance criteria.
2. `architecture.md` — application flow, system components, APIs, data flow, folder structure and deployment topology.
3. `rules.md` — approved stack, coding standards, data/ML constraints, error handling, testing and security rules.
4. `design.md` — visual system, layouts, components, charts, responsive behaviour and accessibility.

`task.md` tells us **what to implement next**. It does not override the four baseline documents. When a task reveals a genuine conflict or missing decision, pause that task, record the issue, resolve it, and update the affected baseline document before continuing.

### 0.2 Task statuses

Use these statuses in the task register:

- `TODO` — not started.
- `IN PROGRESS` — actively being implemented.
- `BLOCKED` — cannot proceed; record the reason and dependency.
- `REVIEW` — implementation is finished and awaiting verification.
- `DONE` — acceptance checks passed and evidence is recorded.
- `DEFERRED` — intentionally moved outside the current phase; record why.

A checkbox may be marked complete only when the implementation and verification are both done. Do not mark a whole phase complete while any mandatory task inside it is incomplete.

### 0.3 Standard workflow for every task

For each task:

1. Read the matching PRD requirement and relevant architecture/rules/design sections.
2. Inspect the current repository before editing anything.
3. State the smallest planned file changes.
4. Implement only the task's scope.
5. Add or update tests for the changed behaviour.
6. Run the applicable formatter, linter, tests and build checks.
7. Review the Git diff for unrelated edits, placeholder data, secrets and rule violations.
8. Update documentation or API types if a contract or command changed.
9. Mark the task `DONE` only after recording the verification result.

### 0.4 Task sizing rule

A task should produce one small, reviewable outcome. If a task takes too many unrelated changes, split it into subtasks before implementation. Do not combine data ingestion, model training, API development and UI work into one large coding request.

### 0.5 Global implementation constraints

- The product is a **read-only analytics website**, not a tanker booking app, household water-shortage detector or live monitoring service.
- The observed target is HMWSSB-reported monthly tanker bookings. It is not litres, unique households, private tanker demand or direct household scarcity.
- Missing months and empty source files are not zero bookings.
- Pre-February-2026 and post-February-2026 HMWSSB boundary regimes remain separate unless an authoritative crosswalk is verified.
- A section-level forecast requires at least 24 valid monthly observations in the same verified regime, at least 80% expected-month coverage and no unresolved identity ambiguity, unless this rule is revised through documented evidence and updated baseline documents.
- Do not produce a numeric forecast for an ineligible entity.
- Model evaluation must use chronological backtesting. No random row-wise split as the primary evaluation.
- A complex ML model must not be selected unless it improves on the strongest baseline under the PRD acceptance gate. A baseline may remain the operational model.
- Forecasts must include a data cutoff, model/dataset version, history count, eligibility status and an interval or an explicit unavailable state.
- No authentication, database server, chatbot, real-time tracking, map, deep-learning framework or automated monthly scheduler in the MVP.
- Never hard-code fake production KPIs, forecasts, model scores, coverage values or explanations.

---

## 1. Phase 0 — Repository setup and data feasibility gate

**Objective:** Establish a reproducible development workspace and prove what the public data can support before committing to modelling scope.

**Why this phase comes first:** The section reorganisation and short post-change history may prevent valid post-change section forecasts. This must be understood before model or UI work begins.

**Depends on:** The four baseline documents being available in the repository.

### 1A. Project workspace and developer environment

- [x] **NC-001 — Create the NeerCast project repository.** Created `mahika74/neercast`; initial clone, commit and push were verified by the user.
- [x] **NC-002 — Add the baseline documents.** Added `PRD.md`, `architecture.md`, `rules.md`, `design.md`, `task.md` and `memory.md` at the repository root. Renamed the old `neercast_prd.md` to canonical `PRD.md`.
- [x] **NC-003 — Add the root README.** Added a README describing scope, architecture, stack, source, documentation and current project status.
- [x] **NC-004 — Add the root `.gitignore`.** Added ignore rules for secrets, Python/Node environments and caches, raw/interim/processed data, generated releases, databases and model artifacts. Runtime ignore-rule tests remain pending.
- [x] **NC-005 — Add `.env.example`.** Added non-secret frontend API, backend data/release path, environment and CORS configuration placeholders.
- [ ] **NC-006 — Add a root license decision.** BLOCKED: `LICENSE_DECISION.md` records that no license will be selected until official source reuse terms are reviewed; no `LICENSE` file was added.
- [ ] **NC-007 — Install and pin the supported Python runtime.** `.python-version` and `docs/runtime.md` currently pin Python `3.14.10`; installation and local version verification are still pending.
- [ ] **NC-008 — Install and pin Node.js LTS.** `.nvmrc` and `docs/runtime.md` currently pin Node.js `26.13.1`; installation and local version verification are still pending.
- [ ] **NC-009 — Verify Git and GitHub workflow.** Repository clone/commit/push has been verified; branch workflow and ignored-file exclusion checks are still pending.
- [x] **NC-010 — Create the initial folder skeleton.** Added the architecture-aligned frontend, backend, pipeline, data, artifacts, reports, docs, scripts and `.github/workflows` directory placeholders.

### 1B. Source inventory and current availability

- [ ] **NC-011 — Re-open the official HMWSSB tanker dataset page.** BLOCKED on direct source verification: the official page could not be retrieved through the current research channel. Third-party OpenCity and Neer Vazhvu records are logged as leads in `docs/data_sources.md`; they are not accepted as official source evidence.
- [ ] **NC-012 — Check for newly published months.** Determine the latest month currently available; do not assume the September 2026 cutoff in the earlier research is still current.
- [ ] **NC-013 — Download the available tanker source files.** Retrieve the complete available history or the portal's official consolidated file, preserving original files.
- [ ] **NC-014 — Record source metadata.** For every retrieved file, record dataset title, original URL, retrieval timestamp, reporting month, original filename, file size and SHA-256 checksum.
- [ ] **NC-015 — Inventory all files.** Produce a machine-readable inventory showing files received, expected periods, unreadable files and duplicates.
- [ ] **NC-016 — Inspect the source schema.** Record exact original column names, data types, date representation, units and any schema changes across file versions.
- [ ] **NC-017 — Confirm source field definitions.** Verify the meaning of `noofbookings` and `delivered` from the source metadata or official documentation; record any unresolved ambiguity.
- [ ] **NC-018 — Verify the reported December 2022 gap.** Check whether the upstream December 2022 file remains empty or absent; record the actual finding.
- [ ] **NC-019 — Review the February 2026 reorganisation evidence.** Save the official source or documentation that establishes the changed section/division structure.
- [ ] **NC-020 — Inspect pre- and post-change labels.** Produce a list of unique division and section labels for each boundary regime.
- [ ] **NC-021 — Search for an authoritative section crosswalk.** Check whether official mapping data explicitly links old and new entities; do not infer mapping from similar names.
- [ ] **NC-022 — Check optional data source feasibility.** Briefly inspect rainfall, reservoir, connection-count and billing/collection sources, but do not add them to modelling until alignment and definitions are proven.
- [ ] **NC-023 — Create `docs/data_sources.md`.** Document each source, provider, URL, fields, temporal coverage, spatial/operational grain, retrieval date, licence/usage notes and known caveats.
- [ ] **NC-024 — Create `docs/data_dictionary.md`.** Define every primary source field and the proposed canonical field, including units and semantic caveats.

### 1C. Data feasibility audit

- [ ] **NC-025 — Build a one-file source parser prototype.** Parse one representative official file without applying modelling transformations.
- [ ] **NC-026 — Build a full-history parsing audit.** Attempt to parse all available files and list parsing failures separately.
- [ ] **NC-027 — Measure monthly coverage.** Count observed, missing, empty and duplicate source months at the city/system level.
- [ ] **NC-028 — Measure entity-level coverage.** For each exact source section label and regime, count expected, observed and missing months.
- [ ] **NC-029 — Check duplicate records.** Test uniqueness at month + boundary regime + division + section grain.
- [ ] **NC-030 — Check numeric integrity.** Count null, non-numeric, negative and implausible booking/delivery values.
- [ ] **NC-031 — Check section identity ambiguity.** Identify repeated labels, renamed labels, old/new suffixes and any ambiguous records requiring review.
- [ ] **NC-032 — Check aggregation consistency.** Determine whether source rows can safely be summed to division/city totals without overlap or double counting.
- [ ] **NC-033 — Assess section forecast eligibility.** Apply the initial 24-observation, 80%-coverage and identity-resolution rule to each regime-specific entity.
- [ ] **NC-034 — Produce `reports/data_audit/feasibility_report.md`.** Include coverage tables, data quality findings, boundary analysis, limitations and a GO / CONDITIONAL GO / NO-GO recommendation.
- [ ] **NC-035 — Freeze Phase 0 scope.** Decide which historical regime/entities can support backtesting, which post-change entities are descriptive-only, and which aggregates are safe.
- [ ] **NC-036 — Update baseline documents only if evidence requires it.** If Phase 0 proves a material change is needed, record the decision and update PRD/architecture/rules before continuing.

### Phase 0 exit gate

- [ ] All official source files currently available have been inventoried.
- [ ] The source schema and field meanings are documented or unresolved definitions are explicitly flagged.
- [ ] Missing/empty months are distinguished from zero-valued months.
- [ ] Pre-/post-February-2026 identities are separated.
- [ ] The forecastable entities and non-forecastable entities are known.
- [ ] A written GO / CONDITIONAL GO / NO-GO recommendation exists.

**Do not begin model development until this gate passes.** If section-level forecasting is not feasible for a particular regime, retain descriptive analysis for that regime and constrain forecasting to demonstrably comparable historical data.

---

## 2. Phase 1 — Data foundation and reproducible ingestion

**Objective:** Turn the source audit into a deterministic ingestion, validation and curation pipeline.

**Depends on:** Phase 0 exit gate.

### 2A. Pipeline package foundation

- [ ] **NC-037 — Initialise the pipeline Python package.** Create `pipeline/pyproject.toml` and the `neercast_pipeline` source package.
- [ ] **NC-038 — Add approved data dependencies.** Declare Pandas, NumPy, PyArrow, DuckDB, Pandera where useful, and pytest; avoid unapproved ML packages.
- [ ] **NC-039 — Configure Ruff.** Add consistent lint and formatting settings for the pipeline.
- [ ] **NC-040 — Add pipeline configuration.** Centralise source paths, data directories and allowed file formats in `pipeline/src/neercast_pipeline/config.py`.
- [ ] **NC-041 — Add structured logging.** Configure timestamps, severity, component name and pipeline run ID; do not rely on `print()` for operational logs.
- [ ] **NC-042 — Add a pipeline run identifier.** Generate and attach one run ID to audit, ingestion, validation and release logs.
- [ ] **NC-043 — Add a small synthetic test fixture.** Create a tiny clearly labelled fixture for unit tests; never use it as production or demonstration data.

### 2B. Raw ingestion and file manifest

- [ ] **NC-044 — Implement source file discovery.** Find official source files in the configured input directory or approved download location.
- [ ] **NC-045 — Implement file hashing.** Compute SHA-256 checksums before processing.
- [ ] **NC-046 — Implement immutable raw storage.** Copy each original file into `data/raw/hmwssb_tankers/` without editing its contents.
- [ ] **NC-047 — Implement source manifest creation.** Write source URL, filename, retrieval timestamp, size, checksum and reporting period to `data/manifests/`.
- [ ] **NC-048 — Prevent silent raw-file overwrite.** If the same period arrives with different contents, save a new version and flag it for review.
- [ ] **NC-049 — Implement parser for the confirmed official file format.** Parse only explicitly supported formats and fail clearly on an unexpected format.
- [ ] **NC-050 — Map original fields to canonical names.** Preserve original column names in source metadata while mapping target fields to `bookings`, `delivered`, `division_source` and `section_source`.
- [ ] **NC-051 — Normalise reporting month.** Convert year/month fields into a canonical `report_month` value representing the first day of the month.
- [ ] **NC-052 — Add ingestion tests.** Test valid file parsing, malformed rows, unexpected schema, duplicate file version and checksum behaviour.

### 2C. Data schema and quality validation

- [ ] **NC-053 — Define the staging schema.** Add explicit expected source/canonical columns and data types.
- [ ] **NC-054 — Validate required columns.** Fail the relevant file parse when mandatory fields are missing.
- [ ] **NC-055 — Validate month fields.** Reject invalid year/month combinations.
- [ ] **NC-056 — Validate booking counts.** Detect null, non-numeric and negative booking counts.
- [ ] **NC-057 — Validate delivered counts.** Detect null, non-numeric and negative delivered counts without silently changing them.
- [ ] **NC-058 — Detect duplicate composite keys.** Check month + regime + division + section uniqueness.
- [ ] **NC-059 — Detect empty source files.** Mark them as empty source files, not zero-demand observations.
- [ ] **NC-060 — Generate expected month calendars.** Compare observed reporting months against expected calendars at city, division and eligible section grain.
- [ ] **NC-061 — Add validation severity levels.** Distinguish blocking errors, warnings and informational findings.
- [ ] **NC-062 — Quarantine invalid rows.** Write invalid records and reasons to `data/quarantine/` while keeping raw files immutable.
- [ ] **NC-063 — Generate the data-quality report.** Include received files, empty files, missing months, duplicate counts, invalid counts, schema changes and review-required identities.
- [ ] **NC-064 — Add validation tests.** Cover missing columns, bad dates, invalid counts, duplicate keys, empty files and month gaps.

### 2D. Boundary identity, canonical dataset and data contracts

- [ ] **NC-065 — Implement boundary-regime assignment.** Assign `PRE_FEB_2026` or `POST_FEB_2026` using the documented reporting boundary rule.
- [ ] **NC-066 — Preserve exact source labels.** Do not strip old/new suffixes or merge labels during standardisation.
- [ ] **NC-067 — Create a section identity registry.** Assign a stable `entity_id` to each exact source identity within its boundary regime.
- [ ] **NC-068 — Add an explicit identity override file.** Create `data/reference/section_identity_overrides.yaml` for reviewed authoritative mappings only.
- [ ] **NC-069 — Validate identity overrides.** Reject unrecognised entities, missing evidence references or conflicting mappings.
- [ ] **NC-070 — Block approximate cross-regime joins.** Add tests proving similar names are not automatically treated as the same section.
- [ ] **NC-071 — Create the curated monthly table.** Build one row per report month + regime-specific entity with source lineage and quality flags.
- [ ] **NC-072 — Add `is_observed` and identity status.** Mark actual source observations separately from missing expected periods and unresolved entities.
- [ ] **NC-073 — Add aggregation reconciliation checks.** Only publish division/city aggregates whose source membership and sum logic have passed review.
- [ ] **NC-074 — Write curated Parquet output.** Save versioned output under `data/processed/` with explicit schema and deterministic ordering.
- [ ] **NC-075 — Generate the section registry.** Publish exact entity IDs, source labels, division labels, boundary regime, identity status and coverage.
- [ ] **NC-076 — Add curation tests.** Verify key uniqueness, lineage retention, no zero-fill of missing months and no unverified identity merges.
- [ ] **NC-077 — Document the canonical schema.** Update `docs/data_dictionary.md` with canonical table fields, definitions and examples.
- [ ] **NC-078 — Add a repeatable audit CLI command.** Implement `python -m neercast_pipeline.cli audit`.
- [ ] **NC-079 — Add a repeatable build-dataset CLI command.** Implement `python -m neercast_pipeline.cli build-dataset`.
- [ ] **NC-080 — Verify clean rebuild.** Delete only generated interim/processed outputs and confirm the curated output can be reproduced from raw snapshots and manifests.

### Phase 1 exit gate

- [ ] Raw files are preserved immutably with checksums and source metadata.
- [ ] Pipeline audit and dataset build commands run from a clean environment.
- [ ] Validation and quarantine reports are generated.
- [ ] Boundary regimes and entity IDs are explicit and tested.
- [ ] Curated dataset schema and data dictionary are complete.
- [ ] A second clean run produces the same logical curated data.

---

## 3. Phase 2 — Exploratory analysis and descriptive analytics

**Objective:** Understand the validated data and create trustworthy descriptive outputs before modelling.

**Depends on:** Phase 1 exit gate.

### 3A. Exploratory analysis

- [ ] **NC-081 — Create the EDA workspace.** Add notebooks or scripts under a clearly named analysis location; keep production logic in the pipeline package.
- [ ] **NC-082 — Analyse monthly coverage.** Visualise observed, missing and empty reporting months.
- [ ] **NC-083 — Analyse city/system booking trend.** Use only aggregates that passed reconciliation.
- [ ] **NC-084 — Analyse section-level booking trends.** Keep each section and boundary regime separate.
- [ ] **NC-085 — Analyse division-level patterns.** Include only validated division memberships.
- [ ] **NC-086 — Inspect seasonality.** Check calendar-month patterns only where sufficient comparable observations exist.
- [ ] **NC-087 — Inspect outliers and abrupt changes.** Flag them for investigation; do not automatically remove legitimate demand spikes.
- [ ] **NC-088 — Analyse booking/delivery fields.** Describe reported counts separately and calculate ratios only if source semantics and denominator conditions are validated.
- [ ] **NC-089 — Compare boundary regimes descriptively.** Show the regime break explicitly; do not imply direct section equivalence.
- [ ] **NC-090 — Write EDA findings.** Summarise patterns, data limitations, modelling implications and rejected assumptions in `reports/data_audit/eda_findings.md`.

### 3B. Descriptive analytics products

- [ ] **NC-091 — Define overview KPI calculations.** Document the precise valid aggregation scope for each KPI.
- [ ] **NC-092 — Define monthly trend output.** Produce monthly booking totals for each safe selectable scope.
- [ ] **NC-093 — Define section ranking output.** Rank sections by bookings for a selected period and boundary regime.
- [ ] **NC-094 — Define section detail output.** Produce one entity's observed history, missing months, source labels and identity status.
- [ ] **NC-095 — Define data coverage output.** Produce the latest validated month, period coverage and quality summary.
- [ ] **NC-096 — Save descriptive outputs as versioned data products.** Use Parquet or the documented release/data-product structure.
- [ ] **NC-097 — Add aggregation tests.** Verify filters, totals, rankings, date windows and the handling of missing periods.
- [ ] **NC-098 — Review terminology.** Confirm all reports say “HMWSSB tanker bookings” or “reported tanker-service demand”, not household scarcity.

### Phase 2 exit gate

- [ ] EDA findings are documented.
- [ ] Every descriptive aggregate has a written inclusion/reconciliation rule.
- [ ] Missing values remain visibly distinct from zero.
- [ ] Section histories remain regime-aware.
- [ ] Descriptive outputs can be rebuilt from the curated dataset.

---

## 4. Phase 3 — Baselines, forecasting design and chronological evaluation

**Objective:** Establish a defensible forecasting benchmark and an evaluation framework before testing advanced models.

**Depends on:** Phase 2 exit gate and confirmed forecastable historical entities from Phase 0.

### 4A. Forecasting dataset and feature contract

- [ ] **NC-099 — Freeze the modelling grain.** Confirm one row per report month and regime-specific entity for the target.
- [ ] **NC-100 — Freeze the target definition.** Use monthly `bookings` as the target and next-calendar-month forecast horizon.
- [ ] **NC-101 — Define forecast origins.** Specify the cutoff month and target month for each backtest fold.
- [ ] **NC-102 — Define the eligible training entities.** Use the Phase 0 entity list and current eligibility policy.
- [ ] **NC-103 — Build calendar features.** Add month number, year/trend index and calendar encodings where justified.
- [ ] **NC-104 — Build lag features.** Add past-only lags such as one-month and twelve-month bookings when those observations exist.
- [ ] **NC-105 — Build rolling features.** Add rolling statistics using shifted/past-only windows; verify their cutoff behaviour.
- [ ] **NC-106 — Add boundary and entity identifiers.** Encode entity/regime information only where the validation design can support it without leakage.
- [ ] **NC-107 — Add optional external features only after validation.** Add rainfall/reservoir/connection data only if coverage, time alignment, geography and source semantics pass a documented gate.
- [ ] **NC-108 — Create a feature dictionary.** Document feature definition, units, availability time, lag and leakage risk.
- [ ] **NC-109 — Add feature-generation tests.** Verify sorting, lag shifts, rolling-window cutoffs, missing history and no future value inclusion.

### 4B. Baseline implementation

- [ ] **NC-110 — Implement seasonal-naive forecast.** Use the same entity's same calendar month in the previous year when available.
- [ ] **NC-111 — Implement historical seasonal median baseline.** Use only comparable observations available before the forecast origin.
- [ ] **NC-112 — Implement simple historical fallback baseline.** Add an expanding or rolling mean only if it is defined in the evaluation protocol.
- [ ] **NC-113 — Define common comparison samples.** Compare models and baselines on the same held-out forecast origins wherever possible.
- [ ] **NC-114 — Add baseline unit tests.** Test prior-year lookup, missing seasonal values, entity/regime isolation and no future leakage.

### 4C. Chronological backtesting

- [ ] **NC-115 — Implement expanding-window backtesting.** Train on past months and evaluate a later next-month target.
- [ ] **NC-116 — Implement rolling-window alternative only if justified.** Document why a finite training window is appropriate before adding it.
- [ ] **NC-117 — Ensure all preprocessing is fold-specific.** Fit imputers, scalers and encoders only on each training fold.
- [ ] **NC-118 — Generate out-of-fold predictions.** Save actual, prediction, entity, regime, origin, target month and model ID.
- [ ] **NC-119 — Implement WAPE.** Define behaviour when the aggregate denominator is zero.
- [ ] **NC-120 — Implement MAE.** Use the same common held-out records.
- [ ] **NC-121 — Implement RMSE.** Use the same common held-out records.
- [ ] **NC-122 — Avoid misleading MAPE.** Do not use MAPE where zero/near-zero actuals make it misleading; document any optional treatment.
- [ ] **NC-123 — Produce per-origin metrics.** Show how performance changes across forecast months.
- [ ] **NC-124 — Produce per-entity diagnostics.** Report entity-level error only where the sample size is sufficient.
- [ ] **NC-125 — Produce baseline comparison report.** Include test windows, observation counts, WAPE, MAE, RMSE and limitations.
- [ ] **NC-126 — Add backtest tests.** Verify chronological order, training cutoff, held-out isolation, common sample alignment and metric edge cases.
- [ ] **NC-127 — Review the benchmark result.** Decide whether the current data supports a useful next-month prediction task and document a continue/revise/stop decision.

### Phase 3 exit gate

- [ ] At least one baseline has been evaluated using chronological backtesting.
- [ ] Backtest predictions and metrics are reproducible.
- [ ] Preprocessing is fitted only on training data within each fold.
- [ ] The strongest baseline and its performance are documented.
- [ ] The benchmark result is credible enough to justify candidate ML evaluation.

---

## 5. Phase 4 — Applied ML, uncertainty and explainability

**Objective:** Test whether a suitable ML model adds measurable value over the baselines and package trustworthy forecasts.

**Depends on:** Phase 3 exit gate.

### 5A. Candidate model evaluation

- [ ] **NC-128 — Implement a Ridge regression candidate.** Use a reproducible scikit-learn pipeline as a simple global/panel benchmark where sample structure permits.
- [ ] **NC-129 — Implement one tree-based scikit-learn candidate.** Use Random Forest or HistGradientBoosting only after confirming dataset size and feature suitability.
- [ ] **NC-130 — Define candidate preprocessing.** Keep numeric/categorical transformations inside a scikit-learn pipeline.
- [ ] **NC-131 — Use controlled hyperparameter search.** Keep search small and nested within historical training periods; avoid tuning against final test outcomes.
- [ ] **NC-132 — Evaluate candidates on identical forecast origins.** Preserve common comparison samples.
- [ ] **NC-133 — Compare candidates with baselines.** Report aggregate and per-origin metrics.
- [ ] **NC-134 — Check high-demand-month errors.** Inspect under-forecasting behaviour on high observed booking months.
- [ ] **NC-135 — Apply the model acceptance gate.** Select an ML candidate only if it meets the PRD's performance and stability requirements.
- [ ] **NC-136 — Retain the strongest baseline when ML does not win.** Document why the baseline is retained; do not force an ML winner.
- [ ] **NC-137 — Save the selected model pipeline.** Use joblib only when a fitted scikit-learn model is required for forecast generation.
- [ ] **NC-138 — Record model configuration.** Save parameters, preprocessing, data cutoff, training period, features and code version.

### 5B. Forecast eligibility and safe abstention

- [ ] **NC-139 — Implement the minimum-history check.** Enforce at least 24 valid months within the same regime unless a reviewed policy change is approved.
- [ ] **NC-140 — Implement the coverage check.** Enforce the initial 80% expected-month coverage requirement.
- [ ] **NC-141 — Implement the identity check.** Reject unresolved or unverified cross-regime entities for section forecasting.
- [ ] **NC-142 — Implement quality-based abstention.** Suppress forecasts when the latest required observations fail validation.
- [ ] **NC-143 — Define stable status codes.** At minimum support eligible, insufficient history, low coverage, identity unresolved and data-quality failure.
- [ ] **NC-144 — Add eligibility tests.** Test all boundary conditions and combinations of eligibility failures.

### 5C. Prediction intervals and elevated-demand indicator

- [ ] **NC-145 — Choose an interval-generation method.** Evaluate a method compatible with the backtesting design and sample size; document assumptions.
- [ ] **NC-146 — Generate lower and upper 80% bounds.** Preserve unrounded numeric bounds in stored outputs.
- [ ] **NC-147 — Evaluate interval coverage.** Calculate empirical coverage on held-out backtest predictions.
- [ ] **NC-148 — Evaluate interval width.** Report mean interval width alongside coverage.
- [ ] **NC-149 — Define insufficient interval state.** If the calibration sample is not adequate, mark interval uncertainty as unavailable rather than inventing bounds.
- [ ] **NC-150 — Implement elevated-demand reference distribution.** Use only same-regime history available before the forecast cutoff.
- [ ] **NC-151 — Implement the documented 75th-percentile rule.** Label a forecast elevated only when the rule and reference sample are valid.
- [ ] **NC-152 — Implement typical/insufficient-history states.** Do not use “safe”, “adequate water” or “shortage” labels.
- [ ] **NC-153 — Test cutoff isolation.** Prove that future target observations cannot affect intervals or elevated-demand thresholds.

### 5D. Explainability and model card

- [ ] **NC-154 — Check whether SHAP supports the selected model.** Add the dependency only if the final estimator and pipeline can be explained reliably.
- [ ] **NC-155 — Generate global feature contribution summary.** Include only validated explanations.
- [ ] **NC-156 — Generate per-forecast contribution output where supported.** Keep it tied to the exact model release and feature row.
- [ ] **NC-157 — Review explanation language.** Label features as model contributions/associations, never causes.
- [ ] **NC-158 — Create the model card.** Record target, horizon, source/data version, training window, entities/regimes, features, preprocessing, backtest method, metrics, baselines, interval coverage and limitations.
- [ ] **NC-159 — Write `docs/methodology.md`.** Explain the problem, data preparation, modelling, backtesting, metrics, uncertainty and limitations.
- [ ] **NC-160 — Write `docs/limitations.md`.** Explicitly define what the product cannot infer from tanker booking records.

### 5E. Immutable forecast release

- [ ] **NC-161 — Define the release folder schema.** Include forecast table, backtest metrics, model card, dataset version and release manifest.
- [ ] **NC-162 — Generate next-month forecasts.** Create values only for eligible entities.
- [ ] **NC-163 — Generate explicit ineligible records.** Include status and reason, with prediction fields null.
- [ ] **NC-164 — Add provenance fields.** Include data cutoff, model version, dataset version, history count and boundary regime.
- [ ] **NC-165 — Validate forecast release schema.** Check required fields, types, bounds and allowed status values.
- [ ] **NC-166 — Add release checksums.** Hash every release file and record those hashes in the manifest.
- [ ] **NC-167 — Publish releases immutably.** Write into a new run-specific directory; never edit an existing release in place.
- [ ] **NC-168 — Promote active release atomically.** Update the active release pointer only after all checks pass.
- [ ] **NC-169 — Test failed release behaviour.** Prove a failed build does not replace the previous active release.
- [ ] **NC-170 — Implement the backtest CLI command.** Implement `python -m neercast_pipeline.cli backtest`.
- [ ] **NC-171 — Implement the release CLI command.** Implement `python -m neercast_pipeline.cli build-release`.

### Phase 4 exit gate

- [ ] At least one candidate ML model has been honestly compared with the baselines.
- [ ] The selected model meets the PRD acceptance gate, or the strongest baseline is retained.
- [ ] Forecast eligibility, uncertainty and elevated-demand states are implemented and tested.
- [ ] The model card and methodology documentation are complete.
- [ ] Forecast release files are versioned, validated and immutable.

---

## 6. Phase 5 — FastAPI backend

**Objective:** Expose validated analytical data and published releases through a stable, read-only REST API.

**Depends on:** Phase 2 descriptive data contracts; Phase 4 release contract. Some health/configuration work may be done earlier, but product endpoints must use real validated outputs.

### 6A. Backend foundation

- [ ] **NC-172 — Initialise the backend package.** Create `backend/pyproject.toml` and the FastAPI application package.
- [ ] **NC-173 — Add approved backend dependencies.** FastAPI, Pydantic, Pydantic Settings/selected settings mechanism, DuckDB, Pandas, PyArrow, pytest and HTTPX/TestClient.
- [ ] **NC-174 — Configure Ruff.** Add backend lint and formatting settings.
- [ ] **NC-175 — Implement validated settings.** Read data directory, release directory, active release path, environment and CORS origins from configuration.
- [ ] **NC-176 — Implement structured API logging.** Add request/correlation IDs and safe exception diagnostics.
- [ ] **NC-177 — Implement the FastAPI app entry point.** Create `app/main.py` and central router registration.
- [ ] **NC-178 — Implement CORS allowlist.** Permit only configured frontend origins.
- [ ] **NC-179 — Implement `/health`.** Return service liveness and API version without pretending data releases are available.

### 6B. Repository and service layers

- [ ] **NC-180 — Implement DuckDB read-only client.** Open curated files/read-only data access without write permissions in the API.
- [ ] **NC-181 — Implement demand repository.** Add parameterised read queries for trend and section history.
- [ ] **NC-182 — Implement release repository.** Read the active release manifest and forecast artefacts.
- [ ] **NC-183 — Implement metadata repository/service.** Return dataset version, latest validated month, coverage and actual release cutoff.
- [ ] **NC-184 — Implement overview service.** Compose validated KPIs and trend summary without putting business logic in route handlers.
- [ ] **NC-185 — Implement demand service.** Compose trend, ranking and section detail data.
- [ ] **NC-186 — Implement forecast service.** Compose forecast rows, eligibility reasons and provenance from the published release.
- [ ] **NC-187 — Implement performance service.** Return model and baseline evaluation on common held-out origins.
- [ ] **NC-188 — Add repository tests.** Test filtered queries, parameter binding, missing files and invalid filters.

### 6C. API schemas and endpoints

- [ ] **NC-189 — Define common response/error schemas.** Use stable error codes, safe messages and request IDs.
- [ ] **NC-190 — Define metadata schema.** Include dataset version, latest validated month, coverage and active release details.
- [ ] **NC-191 — Define overview schema.** Include only validated KPIs and trend output.
- [ ] **NC-192 — Define demand schemas.** Define monthly trends, ranked sections and section detail payloads.
- [ ] **NC-193 — Define forecast schemas.** Include forecast status, null numeric values when ineligible, interval, signal and provenance.
- [ ] **NC-194 — Define performance schema.** Include metrics, test periods, observation counts, baselines and interval evaluation.
- [ ] **NC-195 — Implement `GET /api/v1/metadata`.** Return current validated metadata.
- [ ] **NC-196 — Implement `GET /api/v1/overview`.** Return the overview summary.
- [ ] **NC-197 — Implement `GET /api/v1/demand/trend`.** Support documented month, regime and geography filters.
- [ ] **NC-198 — Implement `GET /api/v1/demand/sections`.** Return the filtered ranking.
- [ ] **NC-199 — Implement `GET /api/v1/demand/sections/{entity_id}`.** Return section history, labels, regime and identity status.
- [ ] **NC-200 — Implement `GET /api/v1/forecasts`.** Return eligible and ineligible forecast rows with clear statuses.
- [ ] **NC-201 — Implement `GET /api/v1/forecasts/{entity_id}`.** Return one entity forecast and model context.
- [ ] **NC-202 — Implement `GET /api/v1/model/performance`.** Return metrics and backtest metadata.
- [ ] **NC-203 — Implement `GET /api/v1/data/quality`.** Return the latest validated quality summary.
- [ ] **NC-204 — Implement `GET /api/v1/data/sources`.** Return source links and retrieval metadata.
- [ ] **NC-205 — Apply query validation.** Return `422` for malformed months or unsupported regime values.
- [ ] **NC-206 — Apply entity not-found behaviour.** Return `404` for unknown IDs.
- [ ] **NC-207 — Apply data/release unavailable behaviour.** Return documented safe `503` or partial availability response; never label stale data as current.
- [ ] **NC-208 — Apply safe unexpected error handling.** Return a generic `500` response and retain detailed server-side logs only.
- [ ] **NC-209 — Add API contract tests.** Test every endpoint's successful, empty, invalid, unavailable and ineligible cases.
- [ ] **NC-210 — Verify OpenAPI documentation.** Check that generated request and response schemas match the agreed contract.
- [ ] **NC-211 — Generate or verify frontend API types.** Use the OpenAPI schema where practical; do not hand-maintain a conflicting duplicate.

### Phase 5 exit gate

- [ ] All documented read-only endpoints exist and return validated data.
- [ ] Parameter validation and standard errors work.
- [ ] Ineligible forecasts return null prediction fields and an explicit reason.
- [ ] No training, source ingestion or release promotion is exposed through public API routes.
- [ ] Backend tests pass and OpenAPI matches the actual implementation.

---

## 7. Phase 6 — React frontend and design system

**Objective:** Build the dashboard screens using the fixed NeerCast visual system and real backend API data.

**Depends on:** The API contracts being stable. Static layout work can begin in parallel after Phase 0, but all final displayed data must come from the API.

### 7A. Frontend setup and shared foundation

- [ ] **NC-212 — Initialise the Vite React app.** Create the project under `frontend/` using TypeScript.
- [ ] **NC-213 — Enable strict TypeScript.** Keep strict mode on and avoid `any`.
- [ ] **NC-214 — Add approved frontend dependencies.** React Router, TanStack Query, Recharts and `lucide-react`.
- [ ] **NC-215 — Configure Tailwind CSS.** Add the styling setup required by the installed Tailwind version.
- [ ] **NC-216 — Configure ESLint and Prettier.** Add consistent lint and format scripts.
- [ ] **NC-217 — Configure Vitest and React Testing Library.** Add DOM test environment and user-event support.
- [ ] **NC-218 — Add the Inter font setup.** Self-host or use the agreed local package; retain the documented system fallback.
- [ ] **NC-219 — Add design tokens.** Implement the exact brand, teal, neutral, semantic, spacing, radius and typography tokens from `design.md`.
- [ ] **NC-220 — Add application entry point.** Create `main.tsx`, providers and the central app component.
- [ ] **NC-221 — Add React Router routes.** Register Overview, Demand Explorer, Section Detail, Forecasts, Forecast Detail, Model Performance and Data & Methodology routes.
- [ ] **NC-222 — Add TanStack Query provider.** Configure query defaults and central error/refetch behaviour.
- [ ] **NC-223 — Add typed API client.** Read the API base URL from `VITE_API_BASE_URL` and centralise fetch/error handling.
- [ ] **NC-224 — Add shared API query hooks.** Create hooks for metadata, overview, demand, forecasts, performance, quality and sources.
- [ ] **NC-225 — Add global loading/error primitives.** Create reusable skeleton, inline error, retry, empty and unavailable components.

### 7B. Shared layout and reusable components

- [ ] **NC-226 — Build the application shell.** Implement sidebar, top header and responsive content frame.
- [ ] **NC-227 — Build the sidebar navigation.** Use the five primary product areas and their required active states.
- [ ] **NC-228 — Build page heading component.** Standardise title, description and optional contextual metadata.
- [ ] **NC-229 — Build KPI card.** Support label, value, unit, context and unavailable state.
- [ ] **NC-230 — Build filter controls.** Support date/month range, boundary regime, division and section when the endpoint supports them.
- [ ] **NC-231 — Synchronise supported filters with URL state.** Ensure filter selections can be bookmarked and shared.
- [ ] **NC-232 — Build status badges.** Support Elevated, Typical, Insufficient history, Unavailable and validation states with label plus colour.
- [ ] **NC-233 — Build a data table component.** Support loading, empty, error, sorting/pagination only where required and responsive overflow.
- [ ] **NC-234 — Build a chart panel component.** Standardise chart title, unit, legend, tooltip and footnote layout.
- [ ] **NC-235 — Build the methodology/caveat note component.** Present bookings as a proxy for HMWSSB tanker-service demand.
- [ ] **NC-236 — Build confirmation-free retry interaction.** Retry only the failed query; preserve valid content where possible.

### 7C. Overview page (`/`)

- [ ] **NC-237 — Add the Overview page layout.** Follow the screen order in `design.md`.
- [ ] **NC-238 — Connect metadata and overview queries.** Remove static placeholder KPIs once API values are available.
- [ ] **NC-239 — Add the data context row.** Show latest validated month, active regime/coverage and dataset state.
- [ ] **NC-240 — Add validated overview KPI cards.** Do not render a KPI if its aggregation failed validation.
- [ ] **NC-241 — Add the monthly bookings trend chart.** Preserve missing periods and use the observed-series colour.
- [ ] **NC-242 — Add the top sections table.** Display selected time period and boundary regime.
- [ ] **NC-243 — Add the eligible forecast summary.** Distinguish forecasted values from observed bookings.
- [ ] **NC-244 — Add the persistent interpretation caveat.** Make it visible without overwhelming the dashboard.
- [ ] **NC-245 — Test Overview loading, empty and API-error states.** Verify no fake numeric values appear.

### 7D. Demand Explorer and section detail

- [ ] **NC-246 — Add the Demand Explorer layout.** Include page description, filter bar, monthly trend and section ranking.
- [ ] **NC-247 — Connect demand filters to the URL.** Keep chart and table scope synchronised.
- [ ] **NC-248 — Connect the trend chart endpoint.** Display booking counts with explicit units and month labels.
- [ ] **NC-249 — Connect the section ranking endpoint.** Use the selected boundary regime and reporting period.
- [ ] **NC-250 — Add section row navigation.** Navigate using `entity_id`, not display-name matching.
- [ ] **NC-251 — Add Demand Explorer no-result state.** Keep current filters visible and explain that no records match.
- [ ] **NC-252 — Build Section Detail page.** Show exact source name, division, regime, identity status and coverage.
- [ ] **NC-253 — Add section historical chart.** Show missing months as gaps and never join incompatible regimes.
- [ ] **NC-254 — Add section data-quality summary.** Show observation count, missing periods and available reported fields.
- [ ] **NC-255 — Add section forecast eligibility panel.** Show forecast details only when eligible; otherwise show the API's reason.
- [ ] **NC-256 — Test section navigation and entity identity.** Confirm that same-name labels from different regimes remain distinct.

### 7E. Forecasts and forecast detail

- [ ] **NC-257 — Build Forecasts page layout.** Include forecast month, release context, filters and forecast table.
- [ ] **NC-258 — Connect active release metadata.** Display dataset version, model version and actual data cutoff.
- [ ] **NC-259 — Build forecast table columns.** Include entity, regime, forecast month, predicted bookings, lower/upper interval, signal, eligibility and model metadata.
- [ ] **NC-260 — Render elevated and typical states correctly.** Elevated uses warning amber; Typical must not imply safe water supply.
- [ ] **NC-261 — Render ineligible rows without numeric predictions.** Show status and reason with null number fields.
- [ ] **NC-262 — Build Forecast Detail page.** Include summary, history-versus-forecast chart, interval and provenance.
- [ ] **NC-263 — Distinguish observed and forecast series visually.** Use the fixed chart tokens and line treatments.
- [ ] **NC-264 — Add feature contribution panel when supported.** Do not show made-up explanations or causal language.
- [ ] **NC-265 — Add forecast unavailable and stale-release states.** Distinguish no release, partial coverage and ineligible entity.
- [ ] **NC-266 — Test forecast status and interval rendering.** Include unavailable, null and malformed-response cases.

### 7F. Model Performance and Data & Methodology

- [ ] **NC-267 — Build Model Performance page layout.** Include evaluation method, model/release metadata, metrics and test-window context.
- [ ] **NC-268 — Connect performance endpoint.** Use real metrics and held-out sample counts.
- [ ] **NC-269 — Build model-versus-baseline comparison table.** Always include the strongest baseline.
- [ ] **NC-270 — Add actual-versus-predicted or error-by-period visualisation.** Use only stored backtest predictions.
- [ ] **NC-271 — Add interval coverage and width panel.** Render only when supported by validated results.
- [ ] **NC-272 — Build Data & Methodology page.** Include source register, dataset coverage, quality notes, model method and limitations.
- [ ] **NC-273 — Connect quality and source endpoints.** Display actual retrieval times and latest validated month.
- [ ] **NC-274 — Add definitions and non-claims.** Explain bookings, delivery counts, boundary regimes, intervals and demand signals.
- [ ] **NC-275 — Add downloadable CSV only if already included in the approved P1 scope.** Do not let this task delay MVP; otherwise mark it deferred.
- [ ] **NC-276 — Test methodology content.** Ensure source URL, cutoff, version and caveat details are visible and accurate.

### 7G. Visual, responsive and accessibility QA

- [ ] **NC-277 — Verify colour tokens.** Check the actual UI against `design.md` and remove arbitrary colours.
- [ ] **NC-278 — Verify typography scale.** Check Inter, system fallback, headings, labels and tabular numerals.
- [ ] **NC-279 — Verify spacing and component geometry.** Use the documented 4px scale, radii, button/input heights and card padding.
- [ ] **NC-280 — Verify desktop layout.** Check sidebar, header, grid, card density and 1,440px maximum content width.
- [ ] **NC-281 — Verify tablet layout.** Check compact navigation, chart/table sizing and filter wrapping.
- [ ] **NC-282 — Verify mobile layout.** Check drawer navigation, stacked cards, filter usability and table overflow.
- [ ] **NC-283 — Verify keyboard navigation.** Ensure all interactive elements are reachable and operable by keyboard.
- [ ] **NC-284 — Verify screen-reader labels.** Add accessible names to icon-only buttons, filters, charts and status indicators.
- [ ] **NC-285 — Verify contrast.** Check text and meaningful UI boundaries against WCAG 2.1 AA requirements.
- [ ] **NC-286 — Verify chart alternatives.** Provide readable chart titles, axis labels, units, legends and equivalent table/context where needed.
- [ ] **NC-287 — Verify every page state.** Test loading, empty, error, unavailable, partial coverage and insufficient history states.

### Phase 6 exit gate

- [ ] All required MVP screens and detail routes are implemented.
- [ ] The frontend uses the API rather than local hard-coded production values.
- [ ] Filters keep chart/table scope in sync and are reflected in the URL where specified.
- [ ] Forecasts preserve uncertainty, provenance and eligibility states.
- [ ] Design tokens, responsive rules and accessibility checks pass.
- [ ] Frontend lint, tests and production build pass.

---

## 8. Phase 7 — End-to-end integration and product validation

**Objective:** Verify that the complete chain works from public source data to the user-facing dashboard.

**Depends on:** Phases 1–6.

### 8A. Local integration

- [ ] **NC-288 — Configure the local data paths.** Ensure backend and pipeline read the intended processed data and release directories.
- [ ] **NC-289 — Build a fresh curated dataset.** Run the pipeline from raw snapshots using the documented CLI.
- [ ] **NC-290 — Build the latest validated release.** Run backtest/release commands and verify the manifest.
- [ ] **NC-291 — Start the FastAPI service locally.** Confirm `/health` and `/api/v1/metadata` respond.
- [ ] **NC-292 — Start the React frontend locally.** Confirm the UI can reach the configured API base URL.
- [ ] **NC-293 — Verify Overview end-to-end.** Check displayed KPIs and trend values against the curated data products.
- [ ] **NC-294 — Verify Demand Explorer end-to-end.** Change each supported filter and validate the returned scope.
- [ ] **NC-295 — Verify Section Detail end-to-end.** Open multiple entities and confirm exact identity/regime details.
- [ ] **NC-296 — Verify Forecasts end-to-end.** Match visible forecast rows against the versioned release output.
- [ ] **NC-297 — Verify Model Performance end-to-end.** Match visible metrics against the stored evaluation report.
- [ ] **NC-298 — Verify Data & Methodology end-to-end.** Compare source dates, data versions and quality figures with the current manifest/report.

### 8B. Data and model integrity checks

- [ ] **NC-299 — Trace one KPI to source.** Demonstrate the path from a source row through curation and API response to the displayed value.
- [ ] **NC-300 — Trace one forecast to model output.** Demonstrate target month, cutoff, history count, model version and release provenance.
- [ ] **NC-301 — Confirm no future leakage.** Re-run the leakage tests and inspect a sample backtest fold manually.
- [ ] **NC-302 — Confirm no boundary mixing.** Verify old and new section labels are never silently concatenated.
- [ ] **NC-303 — Confirm missingness presentation.** Verify missing months and empty source files are not rendered as zero bookings.
- [ ] **NC-304 — Confirm ineligible forecasts are suppressed.** Verify no numeric estimate is exposed when the eligibility gate fails.
- [ ] **NC-305 — Confirm baseline visibility.** Verify the model performance screen does not hide a stronger baseline.
- [ ] **NC-306 — Confirm explanation language.** Search UI and docs for causal or household-shortage claims and correct them.
- [ ] **NC-307 — Confirm no sample/demo values leak into production.** Search code and fixtures for example entity IDs, placeholder predictions and sample metric values.

### 8C. Failure and recovery checks

- [ ] **NC-308 — Test missing curated dataset behaviour.** The API must return a safe unavailable state rather than a fabricated empty dataset.
- [ ] **NC-309 — Test missing active release behaviour.** Historical analytics may remain available while forecast routes report release unavailability.
- [ ] **NC-310 — Test corrupted Parquet/release file behaviour.** Log a diagnostic and return a safe API error.
- [ ] **NC-311 — Test API downtime behaviour.** Frontend shows a useful error and retry state.
- [ ] **NC-312 — Test failed release promotion.** Previous active release remains unchanged.
- [ ] **NC-313 — Test stale data indication.** A previously published release must never be labelled current if its cutoff is old.

### 8D. Final functional acceptance

- [ ] **NC-314 — Execute the PRD MVP acceptance checklist.** Record evidence for every Data, Analytics, ML and Product criterion.
- [ ] **NC-315 — Execute the architecture end-to-end checklist.** Confirm the defined boundaries and flows remain intact.
- [ ] **NC-316 — Execute the design QA checklist.** Record visual, responsive, interaction and accessibility findings.
- [ ] **NC-317 — Fix all release-blocking defects.** Keep non-blocking enhancements out of the MVP release branch.
- [ ] **NC-318 — Prepare a release candidate.** Freeze the dataset release, model/release manifest and frontend/backend versions for final validation.

### Phase 7 exit gate

- [ ] Every key UI value can be traced to a validated data product or model release.
- [ ] No high-severity data, model, API or UI integrity defect remains.
- [ ] Required end-to-end paths and failure states pass.
- [ ] The release candidate is reproducible from documented commands.

---

## 9. Phase 8 — CI, deployment and public demonstration

**Objective:** Publish a stable public read-only application and a reproducible GitHub repository.

**Depends on:** Phase 7 exit gate.

### 9A. Continuous integration

- [ ] **NC-319 — Create GitHub Actions workflow.** Add `.github/workflows/ci.yml` for pull requests and pushes.
- [ ] **NC-320 — Add pipeline lint/format checks.** Run Ruff on the pipeline package.
- [ ] **NC-321 — Add pipeline unit tests.** Run the relevant pytest suite.
- [ ] **NC-322 — Add backend lint/format checks.** Run Ruff on the backend package.
- [ ] **NC-323 — Add backend API tests.** Run pytest with the backend test suite.
- [ ] **NC-324 — Add frontend lint checks.** Run ESLint.
- [ ] **NC-325 — Add frontend tests.** Run Vitest/React Testing Library tests.
- [ ] **NC-326 — Add frontend production build.** Run `npm run build` in CI.
- [ ] **NC-327 — Verify clean installation.** Use lockfiles and `npm ci`; install Python packages from declared project dependencies.
- [ ] **NC-328 — Add CI status documentation.** Document required checks and how to run them locally.

### 9B. Docker and backend deployment

- [ ] **NC-329 — Create backend Dockerfile.** Use a pinned compatible Python runtime and install only backend runtime dependencies.
- [ ] **NC-330 — Define production data packaging.** Include only the curated dataset and active release required by the read-only API.
- [ ] **NC-331 — Configure Render service.** Set build/start commands and health check using the deployed environment.
- [ ] **NC-332 — Configure environment variables.** Set data paths, release paths, CORS origins and runtime environment without committing secrets.
- [ ] **NC-333 — Deploy backend to Render.** Verify service health and API documentation.
- [ ] **NC-334 — Smoke-test deployed API.** Check health, metadata, overview, demand, forecast, performance and data endpoints.
- [ ] **NC-335 — Verify deployment data version.** Confirm the hosted API reports the expected dataset and active release IDs/cutoff.

### 9C. Frontend deployment

- [ ] **NC-336 — Configure Netlify project.** Connect the GitHub repository and select the frontend build directory/command.
- [ ] **NC-337 — Set production API URL.** Configure `VITE_API_BASE_URL` for the deployed API.
- [ ] **NC-338 — Configure SPA route fallback.** Ensure React Router deep links resolve correctly.
- [ ] **NC-339 — Deploy frontend to Netlify.** Publish the static production build.
- [ ] **NC-340 — Verify production navigation.** Open every route directly and through in-app navigation.
- [ ] **NC-341 — Verify production CORS.** Confirm the browser can call the backend from the deployed origin.
- [ ] **NC-342 — Verify production data states.** Check no-data, insufficient-history and unavailable states in the hosted app.

### 9D. Portfolio and project handover

- [ ] **NC-343 — Finalise root README.** Add overview, problem statement, key features, architecture diagram, stack, setup instructions and screenshots.
- [ ] **NC-344 — Add local setup instructions.** Document exact environment setup and pipeline/API/frontend commands.
- [ ] **NC-345 — Add data reproduction instructions.** Document how to audit sources, rebuild curated data, run backtests and generate a release.
- [ ] **NC-346 — Add model evaluation results.** Report actual test periods, sample counts, WAPE, MAE, RMSE, interval coverage and baseline comparisons.
- [ ] **NC-347 — Add known limitations.** Explain boundary changes, missing months, eligibility rules and what booking counts do not measure.
- [ ] **NC-348 — Capture genuine application screenshots.** Use the deployed product and real validated data; do not fabricate charts or KPI values.
- [ ] **NC-349 — Record a product walkthrough.** Demonstrate Overview → Demand Explorer → Section Detail → Forecasts → Model Performance → Data & Methodology.
- [ ] **NC-350 — Review public repository hygiene.** Check secrets, large files, raw dataset licensing, generated artefacts and accidental temporary files.
- [ ] **NC-351 — Tag the MVP release.** Create a version tag only after every release gate passes.
- [ ] **NC-352 — Freeze MVP scope.** Move all remaining P1/P2 and future enhancements to the post-MVP backlog.

### Phase 8 exit gate

- [ ] GitHub Actions checks pass.
- [ ] FastAPI is deployed and responds correctly.
- [ ] React frontend is deployed and all routes work.
- [ ] Production uses the expected dataset and release version.
- [ ] README, methodology, model card and screenshots are complete.
- [ ] No secrets, unauthorised data or fabricated results are published.

---

## 10. Phase 9 — Post-MVP backlog (do not start during MVP)

These items are not required to complete the first release. They may be considered only after the MVP is stable and the data supports them.

### P1 — Useful improvements

- [ ] **NC-353 — Add filtered CSV export.** Export the currently selected historical/forecast table with source, period, unit and methodology metadata.
- [ ] **NC-354 — Improve report downloads.** Add an optional summary report only after the CSV/data export is stable.
- [ ] **NC-355 — Add stronger data refresh diagnostics.** Improve visibility into changed source files and month-to-month source updates.

### P2 — Conditional research/engineering improvements

- [ ] **NC-356 — Reassess rainfall enrichment.** Add only after spatial/temporal alignment and incremental predictive value are demonstrated.
- [ ] **NC-357 — Reassess reservoir enrichment.** Add only after reservoir metric definitions, coverage and timing are validated.
- [ ] **NC-358 — Reassess connection-count normalisation.** Add only if section-aligned connection denominators are reliable and comparable.
- [ ] **NC-359 — Reassess official section mapping.** Add cross-regime comparisons only when an authoritative crosswalk or defensible geometry exists.
- [ ] **NC-360 — Reassess an interactive map.** Only after official section geometries and mapping pass the validation gate.
- [ ] **NC-361 — Reassess scheduled source polling.** Only after the portal access method is stable, permitted and monitored for failure.
- [ ] **NC-362 — Reassess more advanced models.** Add other libraries or model families only when data scale and baseline evidence justify them.
- [ ] **NC-363 — Reassess additional forecast horizons.** Do not add multi-month horizons without a separate target definition and chronological evaluation.

---

## 11. Cross-phase quality checklist

Run this checklist before marking any phase complete.

### Data integrity

- [ ] Original source data is preserved and traceable.
- [ ] Every transformed dataset has documented lineage and a version.
- [ ] Missing, empty, zero and invalid values are distinct.
- [ ] Boundary regimes and section identity are explicit.
- [ ] Aggregations have reconciliation evidence.

### Machine learning integrity

- [ ] Target, horizon and forecast origin are defined.
- [ ] Features use only information available before the prediction target.
- [ ] Preprocessing is fitted separately inside each training fold.
- [ ] Evaluation is chronological and repeatable.
- [ ] Baselines are visible and compared on common test periods.
- [ ] Model selection follows measured results, not project branding.
- [ ] Interval coverage and width are assessed.
- [ ] Ineligible entities receive no numeric forecast.

### Backend integrity

- [ ] API is read-only.
- [ ] Route handlers remain thin.
- [ ] DuckDB values are parameterised.
- [ ] Request/response schemas are explicit.
- [ ] Error responses are safe and consistent.
- [ ] Release/data version and data cutoff are reported accurately.

### Frontend and design integrity

- [ ] API data is not replaced with fabricated constants.
- [ ] Loading, empty, error and unavailable states are implemented.
- [ ] Observed and forecast values are visually distinct.
- [ ] Forecast interval, eligibility and provenance are visible.
- [ ] The fixed design tokens are consistently used.
- [ ] Keyboard operation, semantic labels and contrast are verified.

### Engineering integrity

- [ ] Code is typed, modular and within the architecture's ownership boundaries.
- [ ] Tests cover the main flow and important failure paths.
- [ ] Lint, formatting and build checks pass.
- [ ] Logs do not expose secrets or unnecessary raw source records.
- [ ] No unrelated dependencies or infrastructure were added.
- [ ] Documentation reflects actual behaviour and commands.

---

## 12. Recommended execution order at a glance

Follow this exact top-level order:

1. **Phase 0 — Repository setup and data feasibility.** Establish the source facts and forecastable scope.
2. **Phase 1 — Data foundation.** Build immutable ingestion, validation, identity handling and curated data.
3. **Phase 2 — EDA and descriptive analytics.** Understand the dataset and validate aggregation rules.
4. **Phase 3 — Baselines and chronological evaluation.** Establish the benchmark before training ML candidates.
5. **Phase 4 — Applied ML and release pipeline.** Test candidate models, uncertainty, eligibility and release packaging.
6. **Phase 5 — FastAPI backend.** Serve the validated data and model release through stable endpoints.
7. **Phase 6 — React frontend.** Build the designed dashboard on top of the API.
8. **Phase 7 — End-to-end integration.** Trace data and forecast results through the entire system.
9. **Phase 8 — CI, deployment and portfolio release.** Publish the project only after all acceptance gates pass.
10. **Phase 9 — Post-MVP improvements.** Start only after the initial release is complete.

### What we should build first

The first implementation target is **NC-001 through NC-036 (Phase 0)**. In particular, complete the official data inventory, current-month availability check, source schema audit, boundary-regime analysis and forecast eligibility assessment before spending time on UI polish or advanced modelling.

---

## 13. Final project rule

**One task at a time. One verified outcome at a time.** Do not move to the next task simply because code has been written. Move forward when the current task has been tested, its output is understood, and its acceptance condition is met.

NeerCast succeeds by being accurate, reproducible and transparent. A smaller feature that is correct is better than a larger feature that hides uncertainty or overstates what the data can prove.
