# NeerCast — Product Requirements Document (PRD)

**Product name:** NeerCast  
**Product descriptor:** Predictive Intelligence for Urban Water Systems  
**Version:** 1.0  
**Status:** Scope baseline — implementation begins after the data feasibility gate  
**Prepared:** 29 November 2026  
**Initial geography:** Hyderabad, Telangana, India  
**Primary domain:** Municipal tanker-demand analytics and forecasting  
**Product type:** Data engineering + applied machine learning + decision-support web application

---

## 1. Executive summary

NeerCast is a public-data-powered decision-support product that analyses historical Hyderabad Metropolitan Water Supply and Sewerage Board (HMWSSB) tanker bookings and forecasts future tanker-booking demand where the data supports a reliable forecast.

The product is designed to help urban water researchers, civic-technology practitioners and water-operations planners understand **where reported tanker demand is increasing, how demand changes over time, and what demand may look like in the next month**.

NeerCast will combine a carefully validated tanker-demand history with calendar and lagged-demand features. Reservoir and rainfall information may be introduced as external context only after their time coverage, geography and alignment have been validated. The system will compare machine-learning models against simple forecasting baselines, use chronological backtesting, explain the main forecast drivers, and display uncertainty rather than presenting one number as certainty.

**NeerCast does not measure household water access, household-level scarcity, private tanker demand, water consumption, tanker volume, price, or the cause of a service interruption.** Its primary observed signal is the number of HMWSSB tanker bookings reported in the public dataset. All product language and visualisations must preserve this distinction.

### Product promise

> Use public operational data to anticipate changes in municipal tanker-booking demand, identify areas with elevated reported demand, and make the reliability and limitations of every forecast visible.

---

## 2. Product overview

### 2.1 What NeerCast is

NeerCast is an analytical forecasting application with four connected layers:

1. **Data foundation:** collect, version, validate and standardise public HMWSSB tanker records.
2. **Demand intelligence:** expose monthly trends, section/division comparisons, data coverage and reported booking/delivery statistics.
3. **Predictive engine:** forecast the next month's booking count at an eligible geographic/operational level, benchmark models against baselines, and estimate a prediction range.
4. **Decision-support interface:** present forecasts, elevated-demand signals, model explanations, data freshness and caveats in a clear dashboard.

### 2.2 What NeerCast is not

NeerCast is not:

- A live water-supply monitoring system or a real-time tanker-tracking application.
- A household water-shortage detector.
- A private tanker marketplace, price tracker or booking service.
- A system that predicts which individual household will run out of water.
- A causal model proving that rainfall, groundwater or reservoir levels caused tanker demand.
- An official HMWSSB product or a replacement for the Board's operational systems.
- A ward-level map or population-equity ranking. HMWSSB sections are operational units and must not be treated as GHMC wards.

### 2.3 Product positioning

Existing public material already makes Hyderabad tanker statistics explorable at section level, and a 2026 study has examined city-level monthly tanker-demand forecasting. NeerCast must therefore not position a dashboard, a section ranking, or generic citywide forecasting as a globally unprecedented idea.

The defensible project contribution is the **end-to-end, reproducible forecasting workflow**: data-quality controls, explicit handling of HMWSSB's section reorganisation, section-aware historical evaluation, baseline comparison, uncertainty-aware demand signals, and transparent forecast explanations in one usable application. Any stronger novelty or “first” claim requires a separate systematic review of papers, products, datasets and patents.

---

## 3. Problem statement

### 3.1 The problem

HMWSSB publishes historical tanker-booking and delivery counts by month, division and section. This information can reveal changes in reported tanker demand, but a historical table alone does not tell an analyst what demand may look like in the next month, whether a section's recent demand is unusual relative to its own history, or how dependable a forecast is.

A user who wants to explore this data must currently perform several tasks manually: locate and download monthly files, combine them, inspect missing or inconsistent records, account for section-name changes, calculate historical trends, build a forecast, and decide whether the model is better than a simple seasonal baseline.

NeerCast will bring these tasks into one reproducible workflow and make the analytical limitations visible.

### 3.2 Exact problem to solve

**Given a validated historical series of HMWSSB tanker bookings, estimate the number of bookings in the next calendar month for each eligible operational geography, and identify whether the forecast indicates elevated demand compared with that geography's comparable historical pattern.**

### 3.3 Observed target and interpretation

| Item | Definition |
|---|---|
| Primary prediction target | Monthly count of HMWSSB tanker bookings (`noofbookings`) |
| Primary unit | Number of bookings, not litres, households, or unique customers |
| Time grain | Calendar month |
| Geographic/operational grain | HMWSSB section where entity history is comparable; division or city aggregate only when independently reconciled |
| Forecast horizon | One month ahead |
| Secondary descriptive field | Reported delivered count (`delivered`) |
| Derived descriptive metric | Reported delivery ratio = delivered / bookings, only when denominator is positive and field definitions are validated |
| Interpretation | Reported utility tanker-booking activity; a proxy for demand for this service, not a direct measurement of household scarcity |

### 3.4 What the product may conclude

NeerCast may state:

- “The model forecasts approximately X HMWSSB tanker bookings for this section next month.”
- “The forecast is elevated relative to this section's comparable historical months.”
- “The forecast interval is wide; confidence is limited by short or inconsistent history.”
- “Reported bookings and deliveries differ in this period.”

NeerCast must not state:

- “X households will face water shortage.”
- “This area has no water.”
- “These bookings represent private tanker demand.”
- “Rainfall caused this increase.”
- “Undelivered bookings prove service failure.”

---

## 4. Goals and success criteria

### 4.1 Product goals

1. Create a reliable, auditable dataset from the public HMWSSB tanker files.
2. Make historical demand patterns explorable by month, division and section, while keeping reorganised operational entities separate.
3. Build and evaluate a one-month-ahead forecasting model using time-aware validation.
4. Display a prediction range, data sufficiency and model performance alongside each eligible forecast.
5. Surface elevated-demand signals using a documented, reproducible rule.
6. Explain which historical features influenced a forecast without implying causation.
7. Deliver a polished, deployable portfolio project that demonstrates data engineering, applied ML, model evaluation, API development and product thinking.

### 4.2 Measurable project success criteria

The project is considered successful when all mandatory criteria below are met:

| Area | Success criterion |
|---|---|
| Data ingestion | Every ingested source file is retained with source URL, retrieval date, file checksum and reporting period |
| Data quality | Automated checks detect duplicate keys, missing months, invalid counts, schema changes and suspect section labels |
| Reproducibility | A clean environment can rebuild the curated dataset and reproduce the documented model evaluation |
| Forecasting | At least one model is evaluated using rolling or expanding chronological backtesting |
| Baseline comparison | The ML candidate is compared with at least a seasonal-naive baseline and a simple non-ML baseline |
| Model selection | A complex model is not selected unless it improves on the strongest baseline on held-out periods |
| Uncertainty | Every displayed forecast includes a prediction interval or an explicit “uncertainty unavailable” state |
| Explanation | The model page reports the strongest available contributing features and clearly labels them as associations, not causes |
| Product usability | A user can select a period and geography, inspect historical demand, view eligible forecasts and understand data caveats without reading source code |
| Integrity | No metric, model score, data coverage figure or project outcome is fabricated or hard-coded as a measured result |

### 4.3 Quantitative model acceptance gate

The forecasting model is accepted as an improvement over baseline only if:

- It beats the strongest baseline on the primary held-out error metric across the pre-registered chronological test windows.
- The improvement is stable across more than one forecast origin, rather than appearing in only one favourable month.
- It does not create severe systematic under-forecasting in high-demand months.
- The prediction intervals are empirically checked for coverage and width.

**Preferred primary metric:** WAPE (Weighted Absolute Percentage Error) aggregated over the held-out observations.  
**Required secondary metrics:** MAE and RMSE. Report MAPE only with explicit handling of zero/near-zero actual values.  
**Uncertainty metric:** empirical coverage of the nominal 80% prediction interval and average interval width.

A target of at least 10% relative WAPE improvement over the strongest baseline is a useful project ambition, not a guaranteed result. If no ML model beats the baseline, NeerCast must report that honestly and retain the best-performing baseline as the operational forecast. A rigorous negative result is preferable to an unsupported accuracy claim.

---

## 5. Target users

NeerCast is an analytical tool, not a public consumer service. The initial release has three user groups.

### 5.1 Primary user — Water-operations / planning analyst

**Profile:** An analyst or planner who reviews monthly tanker-service activity across operational areas.

**Needs:**
- Identify sections with high or increasing reported booking demand.
- Compare current demand with previous months and comparable seasonal periods.
- Review a next-month forecast and its uncertainty.
- See which areas have insufficient history for a reliable prediction.

**Primary tasks:** choose a period, inspect section trends, compare sections, review the forecast table, export a report.

### 5.2 Secondary user — Urban researcher / civic-technology analyst

**Profile:** A researcher, student, journalist or civic-technology practitioner exploring public water-service data.

**Needs:**
- Understand source coverage and limitations.
- Reproduce the analysis and inspect the data methodology.
- Compare historical patterns without confusing sections with wards.
- Review model performance and data provenance.

**Primary tasks:** explore historical series, inspect source notes, compare demand patterns, download a methodology or CSV summary.

### 5.3 Secondary user — Technical reviewer / internship evaluator

**Profile:** A recruiter, mentor, faculty member or ML engineer assessing the project's technical quality.

**Needs:**
- See the problem definition, dataset lineage, validation design and model comparison.
- Verify that there is no random train/test split or data leakage.
- Inspect meaningful error metrics and model limitations.
- Understand the end-to-end architecture and reproducibility.

**Primary tasks:** review the model card, methodology page, performance dashboard, repository and deployment.

### 5.4 Not a target user in v1

Individual households seeking emergency water supply, tanker operators, private tanker companies and users seeking household-level water availability are outside the product's validated data capability and are not target users for v1.

---

## 6. Product scope

### 6.1 Geographic and operational scope

- City/system: HMWSSB's Hyderabad service context as represented by the published dataset.
- Primary unit: HMWSSB operational section.
- Secondary unit: division, only when section membership and historical totals are validated.
- City aggregate: only when the section reorganisation and any old/new records have been reconciled; do not blindly sum both old and new labels.
- No ward-level reporting in v1.
- No household-level, street-level or GPS-level prediction.

### 6.2 Time scope

The initial tanker dataset is documented as monthly records beginning in January 2022 and extending through the latest published month available at the time of ingestion. December 2022 has been reported as an empty upstream file and must be represented as missing data, not as zero bookings.

HMWSSB section/division organisation changed in February 2026. The pre-change and post-change records must be represented as separate boundary regimes unless an authoritative crosswalk proves equivalence.

### 6.3 Forecast horizon

- Main forecast horizon: next calendar month.
- No daily or weekly forecast in v1.
- No multi-month 30/60/90-day forecast in v1.
- Forecast generation is run after a new complete monthly source file is validated, or manually by an administrator during development.

### 6.4 Eligibility and abstention rules

NeerCast must not force a forecast for every section. The system must decide whether there is enough comparable history to forecast.

**Initial eligibility policy:**

- A section-level forecast requires at least 24 valid monthly observations within the same verified boundary regime, with at least 80% expected-month coverage and no unresolved identity ambiguity.
- If a section fails this rule, show historical descriptive statistics where available and show “Not enough comparable history for a section-level forecast.”
- The threshold can be revised only after documented backtesting and must be recorded in the model card.
- A panel/global model may use multiple sections, but it cannot make a renamed or newly created section appear to have four years of history by attaching old observations without a validated mapping.
- Division-level or city-level fallback forecasts are allowed only after those aggregate time series are independently reconciled and pass their own data-quality gate.

**Known practical implication:** the public data review currently documents tanker records through September 2026. That gives at most eight monthly observations (February–September 2026) in the post-change regime at the reviewed cutoff—far below the initial 24-month section forecast requirement. The first NeerCast version should therefore demonstrate section-level forecasting and backtesting on the historical pre-change regime, while displaying post-change statistics only where the new records pass validation. It must not pretend that every new section already has a dependable forecast. This is an intentional reliability safeguard, not a missing feature. Re-check the live portal during Phase 0 in case later months have since been published.

---

## 7. Core features and requirements

Priority definitions: **P0 = mandatory for MVP**, **P1 = next release after MVP**, **P2 = future / explicitly deferred**.

### 7.1 MVP feature list

| ID | Feature | Priority | Required behaviour |
|---|---|---:|---|
| F-01 | Data-source ingestion | P0 | Import official monthly HMWSSB tanker files; preserve original raw files and metadata |
| F-02 | Data validation and quality report | P0 | Detect missing periods, empty files, duplicate records, invalid numeric values, changed columns and ambiguous section names |
| F-03 | Boundary-regime management | P0 | Mark records before/after February 2026 as separate regimes; never merge old/new section identities without a verified crosswalk |
| F-04 | Curated demand dataset | P0 | Produce a consistent month-division-section table with source lineage and quality flags |
| F-05 | Historical demand dashboard | P0 | Display total reported bookings, trend over time, top sections, division comparisons and data coverage |
| F-06 | Section detail view | P0 | Show a section's monthly bookings, delivered count where valid, missing periods and boundary-regime label |
| F-07 | Forecast model pipeline | P0 | Train and evaluate eligible forecasting candidates using chronological splits |
| F-08 | Baseline comparison | P0 | Compare ML candidates with seasonal-naive and simple historical baselines |
| F-09 | Forecast dashboard | P0 | Show next-month point forecast, prediction interval, data sufficiency and model/baseline identifier for eligible entities |
| F-10 | Elevated-demand indicator | P0 | Flag a forecast as elevated only when it crosses the documented historical threshold and sufficient comparable history exists |
| F-11 | Model performance page | P0 | Show backtest window, WAPE, MAE, RMSE, baseline comparison and interval coverage |
| F-12 | Explainability | P0 | Show global feature importance and per-forecast explanation where supported; label as model contribution, not causal explanation |
| F-13 | Data provenance and limitations | P0 | Show source links, last updated date, missing-data notes, target definition and known limitations |
| F-14 | CSV export | P1 | Allow download of the currently filtered historical or forecast table with methodology metadata |
| F-15 | Automated monthly source polling | P2 | Add scheduled source checks only after the source access method is stable and permitted |
| F-16 | Interactive map | P2 | Add only after official section boundaries/geometries and stable mapping are available |

### 7.2 Detailed functional requirements

#### F-01 — Data-source ingestion

1. Ingest the HMWSSB monthly tanker dataset from the Telangana Open Data Portal.
2. Store source URL, retrieval timestamp, dataset title, reporting month, original filename, checksum and parser version.
3. Preserve raw files exactly as downloaded; transformations must create a separate curated output.
4. Support a repeatable local command to ingest one file or a complete historical range.
5. Never overwrite a raw file silently. A changed file for an existing reporting month must be versioned and flagged for review.
6. The pipeline must fail visibly if the source schema changes.

**Expected source fields:** `year`, `month`, `division`, `section`, `noofbookings`, `delivered`. The parser must map these to canonical names while retaining the original field names in metadata.

#### F-02 — Data validation and quality report

The validation layer must check:

- Required columns are present and parseable.
- Year and month form a valid calendar month.
- Booking and delivery counts are numeric and non-negative.
- Composite records are unique at the expected grain: month + boundary regime + division + section.
- Empty source files are detected and are not treated as genuine zero-demand observations.
- Missing months are identified at city, division and section level.
- Section names containing labels such as `OLD` or `NEW` are retained and flagged, not automatically cleaned into one identity.
- Implausible sudden changes are flagged for review, not automatically deleted.
- The dashboard distinguishes zero, missing, unavailable and suppressed values.

The quality report must contain: files expected/received, reporting-month coverage, empty files, duplicate count, invalid rows, missing months, sections with identity ambiguity, and a list of records requiring manual review.

#### F-03 — Boundary-regime management

1. Create a `boundary_regime` field with at least `PRE_FEB_2026` and `POST_FEB_2026` values.
2. Preserve source section and division labels exactly in raw data.
3. Do not infer equivalence from a similar name alone.
4. Do not join an old section to a new section unless an authoritative mapping or verified record-level relationship is documented.
5. Do not combine old and new rows into a city total until the source's reporting logic is understood and double counting has been ruled out.
6. Every trend, ranking and forecast must make the relevant regime visible.

#### F-04 — Curated demand dataset

The curated table must include at minimum:

`report_month`, `year`, `month_number`, `division_source`, `section_source`, `boundary_regime`, `bookings`, `delivered`, `source_file_id`, `data_quality_status`, `is_observed`, `identity_status`.

Derived fields such as delivery ratio, lagged bookings and rolling statistics must be generated in a feature table, not written back as if they were source observations.

#### F-05 — Historical demand dashboard

The main dashboard must include:

- A clear label that the data represents HMWSSB-reported tanker bookings.
- Reporting period covered and most recent validated source month.
- Total bookings only for aggregation periods that pass the reconciliation gate.
- Month-over-month and year-over-year change only where the comparison is valid.
- A monthly trend chart.
- Top sections by bookings for the selected boundary regime.
- Division comparison where division membership is valid.
- Filters for date range, division, section and boundary regime.
- An explicit empty state when a filter produces insufficient data.

Do not use a map in v1. A section name is not a geographic coordinate or a ward boundary.

#### F-06 — Section detail view

For a selected section, display:

- Exact source section and division label.
- Boundary regime and identity status.
- Monthly booking history.
- Delivered count and delivery ratio only if source semantics are validated.
- Missing/empty reporting months.
- Historical median and seasonal comparison only when enough comparable observations exist.
- Forecast eligibility status and reason.

#### F-07 / F-08 — Forecast model pipeline and baseline comparison

The ML pipeline must be separate from the web application. It must support repeatable data preparation, feature generation, training, chronological evaluation, model comparison and artifact export.

**Required baseline models:**

1. Seasonal naive: forecast the same section's observed value from the same calendar month in the previous year, where available.
2. Historical seasonal median or a simple rolling/expanding mean as a fallback benchmark.

**Candidate ML models:**

- Regularised linear regression / Ridge as a simple global panel benchmark.
- Random Forest or HistGradientBoosting as a non-linear candidate.
- LightGBM, XGBoost or CatBoost only if the validated sample size and dependency support justify them.

The final algorithm is selected by chronological evaluation, not by popularity. Deep learning (LSTM, Transformer, etc.) is out of scope for MVP because the available monthly time series is short and may not justify that complexity.

#### F-09 — Forecast dashboard

Every displayed forecast must include:

- Forecast month.
- Forecast geography and boundary regime.
- Predicted bookings (rounded to a whole number for presentation; retain numeric precision in stored output).
- Lower and upper prediction bounds, preferably an 80% interval.
- Forecasting model/version.
- Data cutoff date.
- Number of valid historical observations used.
- Eligibility/confidence status.
- A short explanation of the main contributing features, where supported.

A forecast must never be displayed without its data cutoff and eligibility status. If no valid forecast can be generated, show the reason rather than an empty chart or fabricated estimate.

#### F-10 — Elevated-demand indicator

The elevated-demand indicator is a decision-support label, not a prediction of water shortage.

Initial rule:

- Calculate a section's historical distribution using only observations available before the forecast cutoff and within the same boundary regime.
- Use the same-calendar-month historical distribution when at least four comparable observations exist; otherwise use a broader within-regime reference distribution only if that choice is documented and statistically defensible.
- Label a forecast `Elevated` when the point forecast exceeds the pre-defined 75th percentile of the valid reference distribution.
- Label `Typical` when the point forecast is within the reference range.
- Label `Insufficient history` when the reference distribution cannot be estimated reliably.

The alert must display the reference rule and sample count. Thresholds must never be calculated using future test observations. Do not call the signal an “emergency”, “shortage alert” or “failure prediction”.

#### F-11 — Model performance page

Display:

- Backtest methodology and dates.
- Forecast horizon and target unit.
- Actual versus predicted values over held-out periods.
- WAPE, MAE and RMSE.
- Performance of each baseline and ML candidate.
- Error by boundary regime and by section where sample size allows.
- 80% prediction-interval coverage and average width.
- Limitations, exclusions and model version.

#### F-12 — Explainability

- Provide global feature importance for the selected model.
- Provide per-prediction explanation only if the technique is valid for the model and feature transformations.
- SHAP may be used for tree-based models after implementation checks.
- Explanations must say “features associated with this prediction” or “model contribution”.
- Never say a feature caused tanker bookings to increase.

#### F-13 — Data provenance and limitations

The product must include a methodology/data page that explains:

- Where each dataset came from.
- What each field means.
- How the records are cleaned.
- How missing months are treated.
- How the February 2026 structural change is handled.
- What the model predicts and does not predict.
- Why forecasts may be unavailable for some sections.
- Model evaluation dates and metrics.
- Known source delays and data-quality concerns.

---

## 8. Data strategy

### 8.1 Primary data source — HMWSSB tanker bookings and deliveries

**Source:** Telangana Open Data Portal — HMWSSB Water Tankers Data  
**URL:** https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-water-tankers-data  
**Expected frequency:** monthly files  
**Documented schema:** year, month, division, section, number of bookings, delivered count  
**Role:** only mandatory source for MVP.

This dataset provides the observed target and operational grouping required for the first version. The team must verify the portal's current licence/usage terms and preserve attribution in the application and repository.

### 8.2 Optional enrichment — billing and collection

**Source:** HMWSSB Billing and Collection Data (Telangana Open Data Portal / OpenCity catalogue).  
**Reference URL:** https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-billing-and-collection-data  
**Potential role:** contextual demand indicators or connection/service activity.

This source is not required for MVP. It may be used only after its time grain, definitions, section identifiers, coverage and join keys are inspected. No assumption may be made that billing/collection data is a direct measure of water availability or tanker demand.

### 8.3 Optional enrichment — water connections

**Catalogue reference:** OpenCity Hyderabad HMWSSB Water Connections Data.  
**Potential role:** an optional denominator for demand normalisation, such as bookings per 1,000 active connections.

Do not add a per-connection rate until monthly connection counts are available at a compatible section and boundary regime, and the numerator/denominator are aligned. A raw bookings count must remain available even if normalisation becomes possible.

### 8.4 Optional enrichment — reservoir statements

**Source:** HMWSSB Statements of Water Levels in Reservoirs  
**URL:** https://bms.hyderabadwater.gov.in/wlrreport/showreport1.aspx  
**Potential role:** citywide hydrological context, such as monthly reservoir storage or draw-off summaries.

This source is daily and citywide rather than section-specific. It may be aggregated to monthly features only after column definitions, units, reservoir aggregation rules, missing dates and historical consistency are validated. It is not a required dependency for a tanker-booking forecast.

### 8.5 Optional enrichment — rainfall

**Source:** India Meteorological Department gridded rainfall data  
**Reference URL:** https://www.imdpune.gov.in/cmpg/Griddata/Rainfall_25_NetCDF.html  
**Potential role:** citywide historical rainfall context.

The official IMD page documents daily 0.25° gridded rainfall for 1901–2024. Do not assume that the same official archive already contains a complete 2025–2026 series. Rainfall must not be included in current forecasts unless the relevant dates, grid extraction and geographic aggregation are available and verified. A single citywide rainfall series must not be represented as section-specific rainfall.

### 8.6 Data-source policy

- Primary model training must remain possible with the tanker dataset alone.
- Optional external feeds must improve held-out forecast performance or provide clearly separated context; they must not be added only to make the architecture look more complex.
- Record the source and retrieval date of every external feature.
- Use only features that would actually have been available at the forecast cutoff.
- No survey collection is required or planned.
- No private, personal or household-level data will be collected.

---

## 9. Data preparation and feature engineering

### 9.1 Canonical modelling grain

One row represents one `report_month × boundary_regime × division × section` observation, after identity validation and source reconciliation.

### 9.2 Required feature groups

**Calendar features**
- Month number.
- Quarter.
- Year or a carefully encoded time trend.
- Monsoon/season indicators only if the season definition is documented and used consistently.

**Lag features**
- Previous month bookings (lag 1).
- Two- and three-month lags where observations are valid.
- Same-month-previous-year lag (lag 12) where available.

**Rolling features**
- Trailing 3-month mean and median.
- Trailing 6-month mean where sufficient history exists.
- Trailing 12-month mean/median where sufficient history exists.
- Recent percentage change, with safe handling of zero values.

**Optional external features**
- Monthly rainfall total or anomaly, only for verified dates and geography.
- Monthly reservoir storage/draw-off summaries, only after unit and aggregation validation.
- Connection counts or normalised rates, only after verified section/month alignment.

### 9.3 Leakage prevention

- All lag and rolling features must be shifted so the target month's observations are never included in their own features.
- Rolling statistics must use data available before the target month.
- Scaling, imputation, feature selection and threshold calculation must be fitted within each training fold.
- A random row-level train/test split is prohibited for the primary time-series evaluation.
- Data from after the forecast cutoff must never be used to create a prediction.
- If external data is published after the forecast month, it cannot be used as a predictor for that forecast.

### 9.4 Missing-data policy

- A missing target month is not zero demand.
- Empty upstream files are missing observations and must remain explicitly flagged.
- Do not interpolate target bookings for model scoring.
- Feature missingness may be handled with past-only imputation or missingness indicators inside the training pipeline.
- If target completeness falls below the eligibility threshold, suppress the forecast for that entity.

---

## 10. Machine-learning methodology

### 10.1 Prediction tasks

**Task A — Primary regression**  
Predict the next calendar month's HMWSSB tanker booking count for each eligible operational entity.

**Task B — Elevated-demand signal**  
Convert the regression forecast into an `Elevated`, `Typical` or `Insufficient history` label using the documented historical threshold rule in section 7.2. This is not a separate shortage classifier in MVP.

### 10.2 Evaluation design

Use expanding-window or rolling-origin chronological backtesting.

Recommended process:

1. Establish the earliest training period that supports the seasonal baseline.
2. Train on all observations before a chosen forecast origin.
3. Predict the next month (and optionally a fixed short test block if deployment use requires it).
4. Move the origin forward and repeat.
5. Aggregate metrics across all valid held-out forecasts.
6. Report results separately for the pre- and post-reorganisation regimes where the sample size permits.

All model comparisons must use the same eligible observations and forecast origins. The final report must clearly state the number of predictions and entities evaluated.

### 10.3 Model selection policy

- Start with baselines before training complex ML models.
- Prefer a pooled panel model only when entity identifiers, training sample size and regime handling are sound.
- Use regularised linear models and tree-based models as practical candidates.
- Use quantile regression or a validated residual-based method for prediction intervals.
- Use SHAP for tree-based model interpretation only after checking the model and feature pipeline.
- Do not use an LSTM/Transformer merely to label the project “advanced”.

### 10.4 Forecast uncertainty and confidence

Every forecast must have one of these statuses:

- **Eligible — stronger evidence:** adequate comparable history and empirically supported interval.
- **Eligible — limited evidence:** forecast available, but history or interval calibration is weak.
- **Not eligible:** insufficient or non-comparable history, unresolved identity, or failed data-quality gate.

The status must be determined by explicit rules based on history length, completeness and backtest reliability. It must not be a decorative score invented by the UI.

### 10.5 Model card

Each deployed model version must record:

- Model identifier and creation date.
- Data cutoff date and training period.
- Geographic entities and boundary regimes included.
- Target definition and forecast horizon.
- Features used and external-source versions.
- Preprocessing steps.
- Hyperparameters.
- Backtesting method and forecast origins.
- WAPE, MAE, RMSE and interval coverage.
- Baseline comparisons.
- Known limitations and intended use.

---

## 11. User experience and interface requirements

### 11.1 Primary navigation

The MVP has five navigation areas:

1. **Overview** — high-level demand picture and data status.
2. **Demand Explorer** — historical monthly trends and section/division comparisons.
3. **Forecasts** — eligible next-month forecasts and elevated-demand signals.
4. **Model Performance** — backtests, baseline comparisons, errors and uncertainty.
5. **Data & Methodology** — sources, quality report, definitions and caveats.

### 11.2 Overview screen

Required elements:

- Product header: NeerCast and descriptor.
- Data coverage label: latest validated month and boundary regime.
- KPI cards: bookings in selected period, number of valid sections, latest period and data-quality status. Only show a KPI if its aggregation passes validation.
- Monthly bookings trend.
- Highest-demand sections table.
- Forecast summary for eligible entities only.
- A visible note: “Bookings are a proxy for HMWSSB tanker-service demand, not a direct measure of household water scarcity.”

### 11.3 Demand Explorer screen

Required controls:

- Reporting period selector.
- Boundary-regime selector.
- Division selector.
- Section selector.

Required visuals:

- Monthly demand line chart.
- Ranked section table.
- Optional delivered-count comparison where source definitions are validated.
- Missing-data markers rather than silently connected lines.

### 11.4 Forecasts screen

Required table columns:

- Section/division label.
- Boundary regime.
- Forecast month.
- Predicted bookings.
- Lower and upper interval.
- Demand signal.
- Eligible-history count.
- Forecast status.

Selecting a row opens the entity forecast detail with its historical series, prediction interval, feature contribution summary and limitations.

### 11.5 Model Performance screen

Use a clean comparison table and actual-vs-predicted chart. The user must be able to see whether the selected ML model beats the seasonal baseline. Do not hide a baseline that performs better.

### 11.6 Visual design direction

- Professional civic-tech / analytical dashboard aesthetic.
- Light neutral canvas, restrained blue/teal water-oriented accent palette, high-contrast text.
- Prioritise readable charts, precise units, accessible colours and visible data provenance.
- Avoid decorative maps, gauges and animated water effects that do not carry analytical meaning.
- Use labels such as “Bookings”, “Forecast bookings” and “Prediction interval”; never use ambiguous labels such as “Water demand” without defining the measure.

### 11.7 Accessibility and responsive behaviour

- Desktop-first analytical layout, usable on tablet and mobile.
- All charts must have a text/table equivalent.
- Use keyboard-accessible filters and navigation.
- Do not rely on colour alone to distinguish elevated/typical states.
- Provide loading, error, empty and insufficient-data states.

---

## 12. Technical architecture

### 12.1 Recommended MVP stack

| Layer | Technology | Responsibility |
|---|---|---|
| Data ingestion and processing | Python, Pandas, NumPy | Download/import, validate, clean and transform source records |
| Data storage | Parquet + DuckDB or SQLite | Reproducible local analytical store for the first version |
| ML | scikit-learn; LightGBM/XGBoost/CatBoost only if justified | Baselines, model training, chronological evaluation and inference |
| Explainability | SHAP where compatible | Feature contribution explanations |
| API | FastAPI | Serve filtered analytics, forecast outputs and model metadata |
| Frontend | React + Vite + TypeScript | Product dashboard and interaction layer |
| Charts | Recharts or an equivalent React chart library | Historical trends, comparisons and forecast intervals |
| Testing | pytest + frontend test tooling | Data, model, API and UI validation |
| Deployment | Docker optional; one frontend host + one API host | Public read-only demonstration |
| Version control | Git + GitHub | Code, data documentation, model cards and reproducibility |

The architecture must remain modular. The data/ML pipeline must be runnable without the frontend, and the frontend must consume versioned API responses rather than loading model files directly.

### 12.2 High-level data flow

```text
Telangana Open Data Portal
          |
          v
   Raw source snapshots
          |
          v
 Schema + quality validation
          |
          v
 Boundary-regime / identity checks
          |
          v
     Curated dataset
          |
          v
 Feature engineering (past-only)
          |
          v
 Baselines + ML training + backtests
          |
          v
 Model artifact + model card
          |
          v
       FastAPI
          |
          v
   React / Vite dashboard
```

### 12.3 Suggested repository structure

```text
neercast/
├── README.md
├── PRD.md
├── LICENSE
├── .gitignore
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── schemas/
│   │   └── services/
│   ├── tests/
│   └── requirements.txt
├── data/
│   ├── raw/                 # source snapshots; do not commit large files blindly
│   ├── interim/
│   ├── processed/
│   └── data_dictionary.md
├── ml/
│   ├── ingestion/
│   ├── validation/
│   ├── features/
│   ├── baselines/
│   ├── training/
│   ├── evaluation/
│   ├── explainability/
│   └── model_cards/
├── frontend/
│   ├── src/
│   └── package.json
├── reports/
│   ├── data_audit/
│   └── model_evaluation/
├── scripts/
├── docs/
│   ├── methodology.md
│   ├── data_sources.md
│   └── limitations.md
└── tests/
```

The exact structure may be adjusted during implementation, but ingestion, validation, modelling, serving and UI responsibilities must remain separate.

---

## 13. API contract — MVP endpoints

The exact schemas may be refined during implementation, but the following endpoint responsibilities are fixed.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/v1/health` | Service health and version |
| GET | `/api/v1/metadata` | Latest data month, sources, model version and coverage |
| GET | `/api/v1/overview` | Validated overview KPIs and trend series |
| GET | `/api/v1/demand/trend` | Monthly bookings for selected filters |
| GET | `/api/v1/demand/sections` | Ranked section-level demand records |
| GET | `/api/v1/demand/sections/{section_id}` | Section history, regime, identity and quality details |
| GET | `/api/v1/forecasts` | Current eligible forecast table |
| GET | `/api/v1/forecasts/{entity_id}` | Forecast detail, interval and feature contributions |
| GET | `/api/v1/model/performance` | Backtest metrics and baseline comparisons |
| GET | `/api/v1/data/quality` | Latest data-quality report |

All API responses must include enough metadata to identify the reporting period and boundary regime. Forecast responses must include `data_cutoff`, `forecast_month`, `model_version`, `history_count`, `eligibility_status` and prediction bounds where available.

No authentication is required for the public read-only MVP. Administrative source ingestion and model-training actions must not be exposed as unauthenticated public endpoints.

---

## 14. Non-functional requirements

### 14.1 Reliability

- A failed source download must not corrupt the last valid curated dataset.
- A failed model training run must not replace the last valid model artifact.
- If the API cannot load the current model, the product must show a service/data status rather than silently serve stale predictions as current.

### 14.2 Performance

- Typical dashboard API responses should return within 2 seconds under normal demo traffic.
- Filter changes should not require retraining a model.
- Forecast inference must use a pre-trained model artifact; model training is an offline process.

### 14.3 Reproducibility

- Pin dependencies for the release.
- Record data versions and random seeds where applicable.
- Document commands to rebuild the dataset, run tests, train models and launch the application.
- Keep evaluation outputs and model cards versioned.

### 14.4 Security and privacy

- The MVP uses public aggregate data only.
- Do not collect household identifiers, phone numbers, addresses or personal information.
- Do not commit API keys, credentials or local environment files.
- Validate and sanitise query parameters and exported filenames.

### 14.5 Maintainability

- Use typed API schemas.
- Add unit tests for data validation, feature creation and target/feature alignment.
- Add regression tests for known empty months and section-regime boundaries.
- Keep model logic outside route handlers and frontend components.

---

## 15. MVP acceptance criteria

The MVP is ready for public demonstration only when all the following are true:

### Data
- [ ] The full available primary tanker dataset has been downloaded and its source history documented.
- [ ] Raw source snapshots and retrieval metadata are preserved.
- [ ] December 2022 (if still empty in the upstream source) is flagged as missing, not zero.
- [ ] Duplicate, missing, invalid and ambiguous records are reported.
- [ ] February 2026 and later records are handled as a separate boundary regime.
- [ ] No old/new section mapping or aggregate is created without verification.

### Analytics
- [ ] Historical trends and section rankings use validated observations only.
- [ ] The dashboard visibly labels bookings as the observed measure.
- [ ] Delivery ratios are shown only after definition and denominator validation.
- [ ] Every displayed aggregate has a documented inclusion rule.

### Machine learning
- [ ] Seasonal-naive and simple historical baselines are implemented.
- [ ] At least one ML candidate is evaluated using chronological backtesting.
- [ ] No random row-wise split is used as the primary evaluation.
- [ ] Leakage tests verify that lag/rolling features use only past observations.
- [ ] WAPE, MAE and RMSE are reported for common held-out observations.
- [ ] Prediction interval method and empirical coverage are documented.
- [ ] Section forecasts are suppressed when entity eligibility rules fail.
- [ ] The elevated-demand threshold uses training/history data only.
- [ ] The model card is complete.

### Product
- [ ] Overview, Demand Explorer, Forecasts, Model Performance and Data & Methodology screens work.
- [ ] Empty, loading, error and insufficient-history states are implemented.
- [ ] Each forecast displays a data cutoff, prediction interval or explicit unavailable state, and model version.
- [ ] No unsupported household-scarcity or shortage claims appear in the interface.
- [ ] The public deployment and repository README describe the data limitations accurately.

---

## 16. Delivery roadmap

### Phase 0 — Data feasibility and source audit

**Objective:** prove that the data can support the stated prediction problem before building the UI.

Deliverables:
- Download and inventory all available tanker files.
- Confirm schema and monthly coverage.
- Create the canonical data dictionary.
- Quantify missing months, duplicates, invalid values and section identity changes.
- Inspect the February 2026 old/new section reporting pattern.
- Decide which entities and periods are eligible for historical modelling.
- Produce a short data feasibility report with a clear GO / CONDITIONAL GO / NO-GO decision for section-level forecasting.

**Exit condition:** the team can state exactly which period and entities can be modelled without silently joining incompatible sections.

### Phase 1 — Data foundation

**Objective:** build a reproducible, tested data pipeline.

Deliverables:
- Raw ingestion scripts.
- Schema validation and quality report.
- Boundary-regime and identity handling.
- Curated monthly dataset.
- Automated tests and data dictionary.

### Phase 2 — Exploratory analysis and baseline forecasting

**Objective:** understand the data and establish a credible benchmark.

Deliverables:
- Section/division trend analysis.
- Seasonality and missingness analysis.
- Baseline forecasts.
- Chronological backtest framework.
- Initial model performance report.

### Phase 3 — Applied ML and uncertainty

**Objective:** test whether ML adds value over baseline.

Deliverables:
- Candidate global/panel regression model.
- Feature engineering pipeline.
- Walk-forward/expanding-window comparison.
- Prediction interval method.
- Elevated-demand reference rule.
- Model card and explainability outputs.

### Phase 4 — Product application

**Objective:** turn the validated analytics and model output into a usable product.

Deliverables:
- FastAPI endpoints.
- React dashboard screens.
- Filter interactions and entity detail page.
- Forecast and performance views.
- Provenance and limitations page.

### Phase 5 — Validation, deployment and portfolio release

**Objective:** verify end-to-end behaviour and publish a credible demonstration.

Deliverables:
- End-to-end tests.
- Deployment configuration.
- Screenshots/demo walkthrough.
- README, architecture diagram, methodology, data source documentation and model card.
- Final project report with measured results only.

### Phase 6 — Enhancements after MVP

Possible later additions, only when supported by data:
- Verified rainfall and reservoir features.
- Demand normalisation by valid water-connection counts.
- Monthly source refresh monitoring.
- Official section-boundary visualisation.
- More granular forecasts if reliable data coverage expands.
- Scenario analysis with explicit assumptions.

---

## 17. Risks, constraints and mitigations

| Risk | Why it matters | Required mitigation |
|---|---|---|
| Section reorganisation in Feb 2026 | Old and new operational sections may not be directly comparable | Separate regimes; require a verified crosswalk before joining |
| Short post-reorganisation history | Too few observations for a dependable seasonal section forecast | Suppress forecasts until entity-level eligibility is met; use historical pre-change backtesting transparently |
| Empty or missing monthly file | Missing data can be mistaken for zero demand | Preserve missingness; never impute target zero |
| Duplicate old/new labels | City/division totals may be double-counted | Reconcile source reporting logic before aggregation |
| Public data is a proxy | Bookings do not directly measure shortage or total water demand | Use precise product language and limitations everywhere |
| Unclear delivered-count semantics | Difference between bookings and delivered may be misinterpreted | Show only as a reported count; do not infer causes or failed service without source definitions |
| Small time-series sample | Complex ML may overfit and appear better by chance | Baselines, simple models, multiple temporal folds, regularisation |
| External data misalignment | Rainfall/reservoir data may have different spatial or temporal grain | Keep optional; validate alignment and availability before model use |
| Source updates or schema changes | Pipeline may silently become incorrect | Preserve snapshots, validate schema, flag changes, version curated data |
| False precision | A point estimate can be mistaken for certainty | Show prediction interval, history count, cutoff and status |

---

## 18. Explicitly out of scope

The following are excluded from the first release:

- Household-level shortage prediction.
- Private tanker booking, dispatch, routing or price prediction.
- Live GPS tracking or real-time sensor ingestion.
- Daily/hourly tanker-demand forecasts.
- Predicting water volume in litres when the source provides booking counts only.
- Ward-wise maps or ward-level rankings without validated official mapping.
- Claims about water inequality, household deprivation or service failure based only on booking counts.
- Automated policy recommendations or resource-allocation decisions.
- Deep-learning models unless future data scale justifies them.
- A chatbot/LLM assistant; it is not necessary to solve the core problem.
- Multi-city expansion before Hyderabad's data pipeline and evaluation are validated.

---

## 19. Product language and reporting rules

Use these terms consistently:

| Preferred wording | Avoid |
|---|---|
| HMWSSB tanker bookings | Household water demand |
| Reported tanker-service demand | Water scarcity measurement |
| Forecast bookings | Predicted water shortage |
| Elevated booking demand | Emergency / shortage alert |
| HMWSSB section | Ward, unless a verified mapping exists |
| Reported deliveries | Successful household delivery, unless defined by source |
| Model contribution / associated feature | Cause / causal driver |
| Prediction interval | Guaranteed range |

Every public report must state the time period, source, forecast horizon, unit, boundary regime, data cutoff and relevant limitations.

---

## 20. Definition of done

NeerCast v1.0 is complete when:

1. The source data can be ingested and validated reproducibly.
2. Historical booking patterns can be explored without mixing incompatible boundary regimes.
3. A forecasting model and baselines have been evaluated with leakage-safe chronological backtesting.
4. Every forecast is accompanied by uncertainty, eligibility and provenance information.
5. Elevated-demand signals are derived from a documented historical rule.
6. The application exposes model performance and limitations rather than hiding them.
7. The deployed product and GitHub repository can be independently understood and reproduced by a technical reviewer.
8. No feature or result overstates what the public data actually measures.

---

## 21. Reference sources and research notes

The following sources inform the scope and data assumptions. Re-check them at implementation time because source availability, coverage and schemas can change.

1. **Telangana Open Data Portal — HMWSSB Water Tankers Data**  
   https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-water-tankers-data

2. **Telangana Open Data Portal — HMWSSB Billing and Collection Data**  
   https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-billing-and-collection-data

3. **HMWSSB — Statements of Water Levels in Reservoirs**  
   https://bms.hyderabadwater.gov.in/wlrreport/showreport1.aspx

4. **India Meteorological Department — 0.25° Gridded Rainfall NetCDF Data**  
   https://www.imdpune.gov.in/cmpg/Griddata/Rainfall_25_NetCDF.html

5. **OpenCity — Hyderabad HMWSSB dataset catalogue**  
   https://data.opencity.in/dataset/?organization=hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb

6. **Published project/data-source notes describing HMWSSB tanker schema, coverage and February 2026 section re-cut**  
   https://github.com/SundareshPrasanna/neer-vazhvu/blob/main/docs/cities/hyderabad/data-sources.md

7. **Neer Vazhvu — Hyderabad tanker statistics**  
   https://www.neervazhvu.org/hyderabad/tanker

8. **Forecasting Urban Water Tanker Demand Using Hydrometeorological Signals: A Machine Learning Approach for Hyderabad, India (published 7 July 2026)**  
   https://www.oxfordjss.org/july-2026-vol-9-issue-1/forecasting-urban-water-tanker-demand-using-hydrometeorological-signals%3A-a-machine-learning-approach-for-hyderabad%2C-india

9. **Government of Telangana — G.O. Ms. No. 55, 11 February 2026 (reorganisation of the Core Urban Region into three municipal corporations)**  
   https://ipass.telangana.gov.in/viewpdf.aspx?enc=olSBrXl6rl1gh1Zl%2FgAtCGca%2FCR3RYtQYOLxLKxZ5D0Ad9wcJJ0ayrbjsrCqAWCo8AUo4WjhZbPYwe4uV4i5KGJk7GH9uz5rqknOneMdIFKaAC7CQA3zaQGb4VGigy2MUR4X79w1VckVoKwXiOlFqmfQ5lSQCgJG4wWymgV70D1tAhOIrFsZZYkgSg7IjFUK1lEN5sd%2FCDiv0i+0br46rusNv1cKG1zsyK7Ja+yZXWs%3D

### Research caveats

- Public data-source documentation indicates monthly tanker records from January 2022 with the fields `year`, `month`, `division`, `section`, `noofbookings` and `delivered`; December 2022 has been reported as an empty file.
- Public research notes identify a February 2026 HMWSSB section re-cut and caution against combining old and new section labels without treating the reporting eras separately.
- A July 2026 study has already explored Hyderabad city-level monthly tanker-demand forecasting using a relatively short monthly series. NeerCast's contribution must therefore be its rigorously engineered, boundary-aware and explainable forecasting product—not an unsupported claim to be the first Hyderabad tanker forecast.
- The official IMD 0.25° rainfall page currently documents daily gridded data for 1901–2024. Do not assume 2025–2026 historical coverage without checking the current official download availability.

---

## 22. Scope-freeze decisions

The following decisions are fixed for NeerCast v1 unless a documented data audit proves that a change is necessary:

1. **Name:** NeerCast.
2. **Descriptor:** Predictive Intelligence for Urban Water Systems.
3. **Geography:** Hyderabad HMWSSB service context only.
4. **Core prediction:** next-calendar-month HMWSSB tanker-booking count.
5. **Primary unit:** HMWSSB section, subject to same-regime data eligibility.
6. **Target interpretation:** reported tanker-service demand proxy, not household water scarcity.
7. **Primary source:** public HMWSSB tanker bookings and deliveries dataset.
8. **Forecast horizon:** one month ahead.
9. **MVP modelling:** baselines + tabular ML candidates + chronological evaluation; no deep learning.
10. **MVP product:** React dashboard + FastAPI + reproducible Python data/ML pipeline.
11. **Boundary handling:** pre-February 2026 and post-February 2026 section regimes are separate until verified mapping exists.
12. **Uncertainty:** prediction interval and eligibility status are mandatory for every forecast.
13. **No fabricated capability:** unavailable or unsupported forecasts must be explicitly withheld.
14. **Novelty claims:** no “first ever” claim without a systematic prior-art review.

**Implementation rule:** Do not begin frontend polish or advanced model tuning until Phase 0 produces a documented data audit and a GO / CONDITIONAL GO decision. The product's credibility depends first on proving what can be predicted from the available public data.
