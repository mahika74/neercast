# NeerCast — Project Memory & Handoff Log

**Document:** `memory.md`  
**Version:** 1.0  
**Status:** Living project log — initial baseline created  
**Last updated:** 29 November 2026  
**Project:** NeerCast — Predictive Intelligence for Urban Water Systems  
**Purpose:** Preserve project context, implementation progress, decisions, issues, fixes and handoff notes across development sessions and AI tools.

---

## 0. How to use this file

This file is the persistent working memory for NeerCast. Update it throughout development so that a new developer, collaborator or AI coding assistant can understand the current state without relying on chat history.

### 0.1 What belongs here

Record only information that will help someone continue the project accurately:

- Current project status and active phase.
- Tasks completed, in progress, blocked, deferred or awaiting review.
- Important product, data, ML, architecture and design decisions.
- Bugs, errors, root causes, workarounds and verified fixes.
- Changes to files, APIs, schemas, dependencies, models or deployment.
- Test commands run and their actual results.
- Known limitations, unresolved questions and next actions.
- Relevant Git branch, commit hash, pull request or release identifiers.

### 0.2 Update rules

1. **Update this file at the end of every meaningful work session.** Do not wait until a phase is complete.
2. Update the current status first, then the task register, decisions, issues and session log as applicable.
3. Mark a task complete only after its acceptance checks pass. A code change alone is not proof of completion.
4. Record facts, not assumptions. Label unverified information as `UNVERIFIED` and proposals as `PROPOSED`.
5. For bugs, distinguish `reported`, `reproduced`, `root cause found`, `fixed` and `verified fixed`.
6. Record commands and test results accurately. Never write “tests passed” unless they were actually run and passed.
7. Include file paths and relevant task IDs (for example, `NC-014`) so another person can locate the work.
8. Do not paste secrets, API keys, passwords, access tokens, private personal data or `.env` contents into this file.
9. Do not duplicate entire sections of `PRD.md`, `architecture.md`, `rules.md`, `design.md` or `task.md`. Record the decision or progress summary and link to the authoritative document/section.
10. Preserve history. Correct old entries with a dated clarification rather than silently erasing meaningful decisions or incidents.
11. When a decision changes, update the relevant baseline document and add a decision/change-log entry here in the same work session.
12. Keep this document tool-independent: describe commands, paths, file names and evidence rather than relying on a specific AI tool's internal memory.

### 0.3 Status vocabulary

Use the same task states as `task.md`:

| Status | Meaning |
|---|---|
| `TODO` | Not started. |
| `IN PROGRESS` | Actively being worked on. |
| `BLOCKED` | Cannot proceed; the dependency or reason is recorded. |
| `REVIEW` | Implementation is complete but verification/review is still pending. |
| `DONE` | Acceptance checks passed and evidence is recorded. |
| `DEFERRED` | Intentionally moved out of the current scope; reason is recorded. |

For bugs and decisions, use their own statuses as defined in those sections.

---

# 1. Current project snapshot

> This is the latest verified snapshot at the time this file was created. Update it whenever the status changes.

| Field | Current state |
|---|---|
| Project name | **NeerCast** |
| Product descriptor | Predictive Intelligence for Urban Water Systems |
| Product type | Read-only, web-based ML analytics and decision-support application |
| Initial geography | HMWSSB service area, Hyderabad, Telangana, India |
| Primary data domain | Public HMWSSB municipal tanker-booking and delivery records |
| Primary prediction target | Next-calendar-month HMWSSB tanker-booking count |
| Prediction grain | HMWSSB operational section only where entity history is comparable and eligible; division/city aggregate only when reconciled |
| Primary user experience | React dashboard backed by a read-only FastAPI service |
| Current lifecycle stage | Planning and specification completed; implementation has not started |
| Current phase | Phase 0 — repository setup and data feasibility gate (not started) |
| Active task | None |
| Next task | `NC-011` — revalidate the official HMWSSB tanker source |
| Git repository / URL | Not created or recorded yet |
| Current branch | Not applicable yet |
| Latest commit | Not applicable yet |
| Deployment status | Not deployed |
| Last verified test run | None — no application code exists yet |

## 1.1 Overall status

**Planning baseline:** Established. Five project specification/planning files have been prepared: PRD, architecture, engineering rules, visual design system and task roadmap. This `memory.md` is the sixth project document and the ongoing handoff log.

**Implementation:** Not started. No data ingestion, data-cleaning pipeline, EDA, model, API, frontend or deployment task has been completed at this snapshot.

**Task roadmap:** `task.md` contains 363 uniquely identified tasks (`NC-001` through `NC-363`). Repository foundation tasks NC-001–NC-005 and NC-010 are marked complete based on committed files; NC-006 is blocked pending data reuse-terms review; NC-007–NC-009 retain pending verification work. Remaining tasks are pending.

**Immediate priority:** Begin Phase 0. Do not jump directly into modelling or dashboard implementation. First establish the repository and test the actual availability, schema, coverage and identity consistency of the source data.

---

# 2. Project purpose and fixed scope

## 2.1 What NeerCast is

NeerCast is a public-data-powered decision-support web application. It will:

1. Ingest and preserve public HMWSSB tanker datasets.
2. Validate, standardise and document the data.
3. Present historical tanker-booking activity and data coverage.
4. Forecast next-month tanker-booking counts for eligible operational entities.
5. Identify forecast demand that is elevated relative to comparable historical patterns, where the rule can be validated.
6. Compare candidate ML models against simple baselines using chronological backtesting.
7. Display forecast uncertainty, data freshness, source details and model limitations.
8. Explain model outputs without presenting feature contributions as causes.

## 2.2 What NeerCast is not

NeerCast is **not** a household water-shortage detector, a water-consumption measurement system, a tanker-booking marketplace, a live tanker-tracking tool, a real-time water-supply monitor, or an official HMWSSB product. It does not predict which household will run out of water.

The observed target is HMWSSB-reported monthly tanker bookings. Bookings are a proxy for demand for this municipal tanker service, not direct evidence of household scarcity, litres consumed, unique households served, private tanker demand or service failure.

## 2.3 Intended target users

- Urban-water and civic-data researchers.
- Civic-technology practitioners and data analysts.
- Water-operations planners and public-service analysts who need to explore reported demand patterns.
- Recruiters and technical reviewers assessing the project's data engineering, applied ML, API and frontend implementation.

The MVP is read-only and public. User accounts, roles and write workflows are not in scope.

---

# 3. Baseline documents — source of truth

Keep these documents at the root of the project repository. The filenames below are the intended canonical repository names.

| File | Responsibility | Current status |
|---|---|---|
| `PRD.md` | What the product is, problem, users, goals, features, data constraints and acceptance criteria. | Version 1.0 prepared; canonical `PRD.md` is now in the repository. |
| `architecture.md` | Application/data/ML flow, technology stack, folder structure, services and API contracts. | Version 1.0 prepared. |
| `rules.md` | Approved libraries, coding conventions, data/ML restrictions, errors, tests, security and collaboration rules. | Version 1.0 prepared. |
| `design.md` | Brand palette, typography, spacing, layout, components, charts and responsive/accessibility rules. | Version 1.0 prepared. |
| `task.md` | Phased execution checklist with 363 task IDs (`NC-001`–`NC-363`). | Version 1.0 prepared; NC-001–NC-005 and NC-010 updated from verified repository work. |
| `memory.md` | Current status, progress, decisions, issues, changes and cross-tool handoff history. | Version 1.0 created; updated with repository foundation session. |

### 3.1 Document authority

- `PRD.md` is authoritative for product scope and requirements.
- `architecture.md` is authoritative for component boundaries, data flow and system architecture.
- `rules.md` is authoritative for technologies, libraries, coding practices, error handling, testing and security.
- `design.md` is authoritative for the UI visual system and interaction patterns.
- `task.md` is authoritative for task order, dependencies and task acceptance.
- `memory.md` records the current implementation state and the history of decisions/issues. It does not silently override the other documents.

When two documents conflict, do not guess. Record the conflict here, determine the correct decision, update the affected baseline document(s), then resume implementation.

---

# 4. Locked decisions

The following decisions are treated as fixed for the MVP unless new evidence justifies a documented change.

| ID | Area | Decision | Rationale / constraint |
|---|---|---|---|
| DEC-001 | Name | The official project name is **NeerCast**. | User explicitly finalised the name. Preserve exact capitalisation. |
| DEC-002 | Product descriptor | **Predictive Intelligence for Urban Water Systems**. | Fixed project descriptor. |
| DEC-003 | Product form | Build a web-based analytics application, not a native mobile app. | Browser-based dashboard is the agreed delivery form. |
| DEC-004 | Geography | Initial focus is HMWSSB service-area data for Hyderabad, Telangana, India. | Scope is intentionally geographically bounded. |
| DEC-005 | Primary target | Forecast next-calendar-month HMWSSB tanker-booking count. | Primary target field is monthly `noofbookings`, subject to source schema verification. |
| DEC-006 | Time grain | Monthly. | The primary published tanker dataset is a monthly series. |
| DEC-007 | Geographic grain | HMWSSB operational section where eligible and comparable. | Do not equate sections with GHMC wards. Aggregates require reconciliation. |
| DEC-008 | Demand interpretation | Tanker bookings are a proxy for reported demand for the municipal tanker service. | Do not call this household water scarcity or water consumption. |
| DEC-009 | Boundary regime | Keep pre-February-2026 and post-February-2026 section regimes separate unless an authoritative crosswalk is verified. | HMWSSB section structure changed; no fuzzy/assumed section mapping. |
| DEC-010 | Forecast eligibility | Initial rule: at least 24 valid monthly observations in the same verified regime, at least 80% expected-month coverage, and no unresolved identity ambiguity or blocking data-quality issue. | Ineligible entities must show an unavailable/insufficient-data state, not a fabricated forecast. Reassess only through evidence and a documented decision. |
| DEC-011 | Model evaluation | Use chronological backtesting; compare with simple baselines. | No random row-wise split as primary forecast evaluation; no target leakage. |
| DEC-012 | Model choice | Prefer the strongest validated baseline if an ML candidate does not reliably outperform it. | Complexity is not evidence of better forecasting. |
| DEC-013 | Forecasting runtime | Train/evaluate offline; serve precomputed, versioned forecast releases through the API. | Do not fit models or compute explanations inside API requests. |
| DEC-014 | API style | One modular, read-only FastAPI application for the MVP. | No microservices or API writes to published datasets. |
| DEC-015 | Frontend | React + Vite + TypeScript + Tailwind CSS. | Approved MVP stack. |
| DEC-016 | Frontend data | React Router + TanStack Query + Recharts + lucide-react. | Keep API state in TanStack Query; charts in Recharts; icons in lucide-react. |
| DEC-017 | Backend/data | Python + FastAPI + Pydantic + Pandas + NumPy + DuckDB + Parquet/PyArrow. | Typed API and reproducible analytical data flow. |
| DEC-018 | ML | scikit-learn + joblib where required; SHAP only if compatible and justified. | Do not add other ML frameworks before evaluating the approved baseline stack. |
| DEC-019 | Tests/quality | pytest; Vitest + React Testing Library; Ruff; ESLint + Prettier. | Required automated quality checks. |
| DEC-020 | Hosting | Netlify for frontend; Render + Docker for API. | Agreed initial deployment target. |
| DEC-021 | Storage | Parquet for versioned analytical datasets and DuckDB for analytical reads. | No operational database is needed for the read-only MVP. |
| DEC-022 | MVP scope exclusions | No authentication, accounts, database server, chatbot/LLM, live GPS/tanker tracking, IoT, real-time streaming, maps, or automated background scheduler. | Add only after a documented scope/architecture decision. |
| DEC-023 | External predictors | Rainfall, reservoir, groundwater, billing and connection data are optional, not assumed requirements. | Include only after schema, time coverage, units, geography, join key and publication lag are validated. |
| DEC-024 | Visual design | Light civic-tech dashboard; Inter typography; fixed blue/teal/neutral design tokens from `design.md`. | Do not invent ad-hoc colours or visual patterns. |
| DEC-025 | Project workflow | Execute `task.md` phase by phase, starting with data feasibility. | Prevent premature modelling/UI work and uncontrolled scope growth. |

---

# 5. Technology and library snapshot

This is a compact reference only. `rules.md` and `architecture.md` contain the full usage policies.

| Layer | Approved MVP technology/libraries |
|---|---|
| Frontend framework/build | React, Vite, TypeScript (strict mode) |
| Styling | Tailwind CSS |
| Routing | React Router |
| API/server state | TanStack Query |
| Charts | Recharts |
| Icons | lucide-react |
| Frontend testing | Vitest, React Testing Library, `@testing-library/user-event` |
| Frontend lint/format | ESLint, Prettier |
| Backend API | Python, FastAPI, Pydantic |
| Settings | Pydantic Settings or the validated mechanism specified in `architecture.md` |
| Data manipulation | Pandas, NumPy |
| Analytical storage/query | Parquet, PyArrow, DuckDB |
| ML/evaluation | scikit-learn |
| Model persistence | joblib, only where needed |
| Explainability | SHAP, conditional on compatibility and usefulness |
| API/data testing | pytest, HTTPX / FastAPI TestClient |
| Python lint/format | Ruff |
| Deployment | Docker, Render (API), Netlify (frontend) |
| Version control/CI | Git, GitHub, GitHub Actions |
| Data exploration notebooks | Jupyter if useful; Matplotlib for analysis/report charts |

### 5.1 Dependency restrictions

Do not silently introduce XGBoost, LightGBM, CatBoost, TensorFlow, PyTorch, forecasting frameworks, AutoML, LLM/agent frameworks, PostgreSQL, Supabase, Firebase, Redis, Celery, vector databases, Kubernetes or a second charting/UI framework. A new dependency requires a concrete requirement, a short evaluation of the approved stack, and a documented decision.

---

# 6. Data context and known constraints

## 6.1 Primary data source

The primary source is the public Telangana Open Data Portal dataset for HMWSSB water-tanker bookings and delivery counts. The project must re-open and verify the source during Phase 0; previously observed availability is not proof that the latest source remains unchanged.

Source URL recorded in the planning research:

- HMWSSB Water Tankers Data: https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-water-tankers-data

Other potentially useful sources, subject to separate validation:

- HMWSSB Billing and Collection Data: https://data.telangana.gov.in/dataset/hyderabad-metropolitan-water-supply-and-sewerage-board-hmwssb-billing-and-collection-data
- HMWSSB reservoir statements: https://bms.hyderabadwater.gov.in/wlrreport/showreport1.aspx
- IMD gridded rainfall data: https://imdweb.lwcc.in/
- Telangana groundwater-level records via National Water Data Portal: https://nwdp.nwic.gov.in/en/dataset/ground-water-level-manual-monthly-telangana-ground-water-department

These are candidate sources, not confirmed model inputs. Record source retrieval date, exact file, source schema, reporting periods, units, rights/terms and hash when actually downloaded.

## 6.2 Known data risks

1. HMWSSB section/division organisation changed in February 2026. Historical pre-change and post-change entities cannot be merged by name similarity or guesswork.
2. Previously reviewed public tanker records extended through September 2026. Re-check the portal for newer data before relying on that cutoff.
3. The post-reorganisation series is expected to be too short for the initial 24-month same-regime section eligibility rule. Current-period records may therefore support descriptive reporting but not section-level numeric forecasts.
4. A missing month, absent row, null count, empty source file or unreported period is not zero bookings.
5. `noofbookings` and `delivered` definitions must be verified from the source documentation and files before deriving ratios or interpreting them operationally.
6. Delivery count must not automatically be described as failed/unfulfilled bookings without a verified definition and matching observation unit.
7. HMWSSB operational sections are not GHMC wards. No population-equity or ward-level claim without an authoritative geographic crosswalk.
8. Reservoir records are citywide/daily and need unit and temporal validation before monthly aggregation.
9. The previously reviewed official IMD page documented daily 0.25-degree gridded rainfall for 1901–2024. Do not assume 2025–2026 files exist or treat one citywide series as section-specific rainfall without verification.
10. Billing, water connections, groundwater and weather data must not be merged just because a plausible field name exists; join keys, geographic compatibility, temporal alignment and publication lag must be verified.

## 6.3 Required data policy

- Keep raw source snapshots immutable.
- Save source metadata and checksums.
- Separate `raw/`, `interim/`, and `processed/` datasets.
- Validate schema, date ranges, duplicates, negative values, null identities, unexpected sections and missing months.
- Produce a quality report for every pipeline run.
- Preserve unresolved entity identities and source labels.
- Do not impute or interpolate the booking target.
- Do not fit transforms or imputers using future/test data.
- No forecast may be published for an ineligible entity.

---

# 7. Current task progress

## 7.1 Project documents prepared

These planning artifacts were authored before application implementation:

| Artifact | Status | Notes |
|---|---|---|
| `neercast_prd.md` (canonical repo name: `PRD.md`) | `DONE — planning artifact` | Product scope, problem, users, MVP, data, ML, UX, risks and acceptance criteria. |
| `architecture.md` | `DONE — planning artifact` | End-to-end flow, folder structure, APIs, technology and component connections. |
| `rules.md` | `DONE — planning artifact` | Approved libraries, coding standards, errors, data/ML rules, tests and constraints. |
| `design.md` | `DONE — planning artifact` | Colour, typography, layout, spacing, UI components, charts and responsive behaviour. |
| `task.md` | `DONE — planning artifact` | Phased roadmap with 363 task IDs. All execution tasks remain pending. |
| `memory.md` | `DONE — initial memory created` | This living status/decision/issue/handoff file. |

`DONE — planning artifact` does not mean implementation tasks have been completed. These files still need to be copied into the actual Git repository during Phase 0.

## 7.2 Execution status by phase

| Phase | Name | Status | Exit condition |
|---|---|---|---|
| 0 | Repository setup and data feasibility gate | `TODO` | Repo/environment ready; source schemas and coverage audited; section-regime eligibility and feasible modelling scope documented. |
| 1 | Data ingestion, validation and storage | `TODO` | Reproducible raw-to-curated pipeline with quality report and tests. |
| 2 | Exploratory analysis and descriptive analytics | `TODO` | EDA, historical patterns, data coverage and regime-aware descriptive metrics validated. |
| 3 | Baselines and chronological evaluation | `TODO` | Baseline forecasts and walk-forward backtests with leakage-safe metrics. |
| 4 | Applied ML, uncertainty and explainability | `TODO` | Candidate model evaluated against baseline; prediction intervals and explanations validated or explicitly excluded. |
| 5 | FastAPI backend | `TODO` | Read-only versioned API endpoints, response contracts and tests. |
| 6 | React frontend and UI | `TODO` | Responsive design-system-compliant dashboard with loading/empty/error/insufficient-data states. |
| 7 | End-to-end integration and testing | `TODO` | Browser-to-API-to-data flow verified with realistic fixtures and failure tests. |
| 8 | CI/CD, deployment and portfolio release | `TODO` | Automated checks, hosted frontend/API, documentation and reproducible release. |
| 9 | Post-MVP enhancements | `DEFERRED` | Consider only after the MVP is stable and a clear requirement is established. |

## 7.3 Immediate next actions

Proceed in the order defined in `task.md`:

1. **`NC-001` — Create the NeerCast project repository.** Use the repository name `neercast` unless the user explicitly changes it.
2. **`NC-002` — Add baseline documents.** Copy the five project documents (`PRD.md`, `architecture.md`, `rules.md`, `design.md`, `task.md`) and this `memory.md` into the repository root. Rename the PRD artifact to the canonical repository filename `PRD.md` when copying; do not maintain two diverging PRD copies.
3. Continue the Phase 0 workspace/environment tasks in sequence.
4. Re-check the official datasets, latest coverage and February 2026 section-regime implications before deciding which entities can be forecast.
5. Complete the Phase 0 exit gate before moving to large-scale modelling or dashboard implementation.

---

# 8. Completed work log

Only record work that has actually been completed and verified. At file creation, the only completed work is preparation of planning documents; no software implementation has been performed.

| Date | Task / work item | Outcome | Evidence / files |
|---|---|---|---|
| 2026-11-29 | Establish project identity and product direction | Project name fixed as **NeerCast**; product fixed as a web-based ML analytics application focused on HMWSSB tanker-booking demand. | User confirmation and `PRD.md`. |
| 2026-11-29 | Prepare product requirements | PRD v1.0 prepared. | `PRD.md` (original artifact name `neercast_prd.md`). |
| 2026-11-29 | Prepare system architecture | Architecture v1.0 prepared. | `architecture.md`. |
| 2026-11-29 | Prepare engineering rulebook | Rules v1.0 prepared. | `rules.md`. |
| 2026-11-29 | Prepare visual design system | Design v1.0 prepared. | `design.md`. |
| 2026-11-29 | Prepare phased project roadmap | Task roadmap v1.0 prepared with 363 task IDs. | `task.md`. |
| 2026-11-29 | Create cross-tool project memory | Initial memory/handoff file prepared. | `memory.md`. |

---

# 9. In-progress work

At the initial snapshot, no implementation task is in progress.

Use this template whenever work begins:

### [WORK-ID] — [Short title]

- **Task ID(s):** `NC-XXX`, `NC-XXX`
- **Status:** `IN PROGRESS`
- **Owner/tool:** [Person or tool]
- **Started:** YYYY-MM-DD
- **Goal:** [One-sentence result]
- **Files being changed:**
  - `path/to/file`
- **Dependencies:** [Tasks, data, access or decisions]
- **Work completed so far:**
  - [Specific verified progress]
- **Remaining:**
  - [Specific remaining items]
- **Latest verification:** [Command/test and actual result, or `NOT RUN`]
- **Blocker:** [None or precise blocker]
- **Next action:** [Smallest next action]

---

# 10. Blocked and deferred items

At the initial snapshot, there are no implementation blockers because implementation has not started. The following are known **gates/risks**, not bugs:

| ID | Item | Status | Why it matters | Resolution path |
|---|---|---|---|---|
| GATE-001 | Current source-file availability and latest publication date | `OPEN — Phase 0` | Dataset may have changed since earlier review. | Re-open the official portal and record the exact downloaded source snapshot and retrieval date. |
| GATE-002 | Post-February-2026 section history | `OPEN — Phase 0` | May not meet the 24-month same-regime forecast rule. | Quantify valid months per current section; permit descriptive-only views where forecast eligibility fails. |
| GATE-003 | Old/new section crosswalk | `UNVERIFIED` | Required before stitching pre-/post-change histories. | Search for authoritative HMWSSB documentation; otherwise keep regimes separate. |
| GATE-004 | Definitions of booking and delivery fields | `OPEN — Phase 0` | Prevents incorrect operational interpretation and derived metrics. | Inspect source metadata, file headers and publisher documentation; record definitions. |
| GATE-005 | Optional external predictors | `DEFERRED UNTIL VALIDATED` | Rainfall/reservoir/groundwater/billing/connection data may have incompatible geography, coverage or timing. | Validate each candidate source independently before joining or modelling. |

Add any new blockers here with a clear owner and next action. Do not mark a gate resolved based on an assumption.

---

# 11. Decision log

The locked decisions in Section 4 are the initial decision register. Add material new decisions below. Update the related baseline documents whenever a decision changes scope or system behaviour.

### Decision entry template

#### DEC-XXX — [Decision title]

- **Date:** YYYY-MM-DD
- **Status:** `PROPOSED` / `ACCEPTED` / `REJECTED` / `SUPERSEDED`
- **Area:** Product / Data / ML / Architecture / API / UI / Security / Deployment
- **Context:** [What question needed a decision?]
- **Decision:** [Exact choice]
- **Reason/evidence:** [Why this choice is appropriate]
- **Alternatives considered:** [Other options and why not selected]
- **Impact:** [Files, data, interfaces, tasks or users affected]
- **Documents updated:** [Paths and relevant sections]
- **Approved by:** [User/team]

Do not turn a suggestion into a fixed decision until it is explicitly accepted and the source documents are aligned.

---

# 12. Bug and issue tracker

No implementation bugs have been reported or reproduced at this initial snapshot. Do not invent bug records for data risks or open design questions; use Section 10 for gates and Section 11 for decisions.

### Bug entry template

#### BUG-XXX — [Concise issue title]

- **First observed:** YYYY-MM-DD
- **Status:** `REPORTED` / `REPRODUCED` / `ROOT CAUSE FOUND` / `FIX IN PROGRESS` / `FIXED — NOT VERIFIED` / `VERIFIED FIXED` / `WONTFIX`
- **Severity:** Critical / High / Medium / Low
- **Affected area:** Data pipeline / ML / API / Frontend / Deployment / Documentation
- **Environment:** [OS, runtime, dependency versions, environment]
- **Task ID:** `NC-XXX` if applicable
- **Expected behaviour:** [What should happen?]
- **Actual behaviour:** [What happened? Include exact error text where safe.]
- **Reproduction steps:**
  1. [Step]
  2. [Step]
- **Evidence:** [Log excerpt, screenshot path, failing test, request/response]
- **Root cause:** [Known explanation or `NOT YET KNOWN`]
- **Fix:** [Exact code/config/data change]
- **Verification:** [Test/command and observed result]
- **Commit/PR:** [Identifier or `NOT COMMITTED`]
- **Follow-up:** [Any remaining risk]

### Issue-handling rules

- Never claim a bug is fixed merely because an exception disappeared locally; reproduce the original case and run a regression test.
- Record exact stack traces in secure development logs when necessary, but do not paste credentials or secrets here.
- If the issue comes from source data, keep the raw source unchanged and document any quarantine/normalisation behaviour in the data-quality report.
- If a fix changes product interpretation, API contracts, task order or architecture, update the corresponding baseline document.

---

# 13. Change log

Use this section for meaningful changes to approved behaviour or project structure. Routine formatting-only edits do not need a change-log entry.

| Date | Change ID | What changed | Reason | Files/documents updated | Migration/compatibility notes |
|---|---|---|---|---|---|
| 2026-11-29 | CHG-001 | Initial NeerCast planning and project-memory baseline established. | Prepare a consistent, portable specification before implementation. | `PRD.md`, `architecture.md`, `rules.md`, `design.md`, `task.md`, `memory.md`. | No application code or data schema exists yet. |

### Change entry template

#### CHG-XXX — [Short change title]

- **Date:** YYYY-MM-DD
- **Trigger:** [New evidence, bug, user request, constraint or review]
- **Previous behaviour/decision:** [Before]
- **New behaviour/decision:** [After]
- **Reason:** [Evidence and trade-offs]
- **Affected files/contracts/data:** [List]
- **Tasks added/changed:** [Task IDs]
- **Migration/backward compatibility:** [Required action or `NOT APPLICABLE`]
- **Verification:** [Tests and outcome]

---

# 14. Data and model experiment log

Use this section to preserve experiment settings and results. Never record a metric without its dataset version, target, split design and evaluation window.

No data ingestion, EDA, baseline, model training or backtesting has been performed at the initial snapshot.

### Experiment entry template

#### EXP-XXX — [Experiment name]

- **Date:** YYYY-MM-DD
- **Task ID:** `NC-XXX`
- **Question/hypothesis:** [What is being tested?]
- **Dataset version:** [Manifest ID/hash/path]
- **Target and grain:** [e.g., monthly bookings per eligible section]
- **Boundary regime:** [Explicit regime]
- **Time period:** [Train / validation / test dates]
- **Backtesting design:** [Rolling/expanding origin, forecast horizon, folds]
- **Features:** [Only features available at forecast cutoff]
- **Baseline(s):** [Seasonal-naive, historical etc.]
- **Candidate model/configuration:** [Estimator and settings]
- **Metrics:** [MAE, WAPE or other approved metrics, interval coverage/width]
- **Results:** [Actual measured results]
- **Interpretation:** [What can and cannot be concluded]
- **Decision:** [Keep / reject / investigate]
- **Artifacts:** [Notebook, report, model, predictions, commit]
- **Reproducibility command:** [Exact command]

---

# 15. API, schema and deployment change notes

Use this section when API routes, request/response schemas, data schemas, model release formats, environment variables or deployment settings change.

At the initial snapshot, no API endpoint, production schema, deployment environment or deployed release exists.

For each change, record:

- Date and task/decision ID.
- Old and new contract/schema version.
- Exact files changed.
- Whether frontend/backend consumers must change together.
- Whether old data/model releases remain readable.
- Migration or rollback instructions.
- Tests and deployment verification.
- Hosted URL/release identifier once deployed (public URLs only; never include secrets).

---

# 16. Session log — cross-tool handoff notes

Add one entry at the end of every meaningful coding/research session. It should be detailed enough that another person or AI can continue from the last known state without asking the user to repeat established context.

### Session entry template

#### SESSION-YYYY-MM-DD-NN — [Short description]

- **Date/time and timezone:** YYYY-MM-DD HH:MM, Asia/Kolkata
- **Person/tool:** [Who worked on it]
- **Starting task/phase:** [Task ID and phase]
- **What was inspected:** [Files, data, commit, environment]
- **What changed:** [Specific edits/outputs]
- **Tasks completed:** [IDs, only if verified]
- **Tasks still in progress:** [IDs and exact state]
- **Tests/commands run:** [Exact command and pass/fail result]
- **Bugs/issues found:** [BUG IDs or `NONE`]
- **Decisions made:** [DEC IDs or `NONE`]
- **Unresolved questions/blockers:** [Exact next dependency]
- **Git state:** [Branch, commit, uncommitted changes]
- **Next recommended action:** [One smallest next step]

---

# 17. Handoff checklist for a new developer or AI tool

Before making changes, the next person/tool must:

1. Read this `memory.md` completely, especially Sections 1, 3, 4, 7, 10 and 16.
2. Read the current `task.md` and identify the next incomplete task. Do not assume the next task from this snapshot is still pending; inspect the latest task states.
3. Read the relevant sections of `PRD.md`, `architecture.md`, `rules.md` and `design.md` before changing product, architecture, ML or UI behaviour.
4. Inspect the actual Git working tree, current branch, latest commit and existing files. Never assume the repository is empty or that the memory snapshot is still current.
5. Inspect the actual installed runtime and dependency versions before suggesting installation or code changes.
6. Avoid repeating tasks already recorded as `DONE`; verify their evidence where necessary.
7. Continue with the smallest incomplete task and change only the files needed for it.
8. Run the required tests/checks and record the real results.
9. Update `task.md` and `memory.md` before ending the work session.
10. If any baseline decision must change, record the reasoning and update the authoritative document(s) before implementation continues.

### Recommended handoff instruction

> You are continuing development of NeerCast. First read `memory.md`, `PRD.md`, `architecture.md`, `rules.md`, `design.md` and `task.md`. Treat these files as the project's source of truth. Inspect the current repository and Git state before editing. Follow the next incomplete task in `task.md` in small steps. Do not invent completed work, dataset facts, model scores or test results. Preserve all data-interpretation and boundary-regime constraints. After implementation, run the relevant tests, update task statuses and append a dated session note, decisions, bugs and changes to `memory.md`.

---

# 18. Final project memory rule

**The memory file must describe the real state of the project, not the intended state.** Keep it current, evidence-based and portable. Any person or tool taking over NeerCast should be able to tell what is finished, what is unfinished, what is blocked, why important decisions were made, what failed, what changed and exactly what to do next.


---

# 19. Repository foundation session — 2026-11-29

## Verified GitHub work

- Repository access was confirmed for `mahika74/neercast`; connected GitHub permissions reported push access.
- Existing initial commit was preserved: `4e870407ce569b7fe32ecfc1cfbaea63e005899e` (`docs: add NeerCast project specifications`).
- Canonical PRD was created as `PRD.md`; the superseded `neercast_prd.md` was deleted after copying its content.
- Added `README.md`, `.gitignore`, `.env.example`, `.python-version`, `.nvmrc`, `LICENSE_DECISION.md`, source/methodology/limitations/model-card/runtime documentation, and the reviewed identity-override placeholder.
- Added folder placeholders for frontend, backend, pipeline, data, artifacts, reports, scripts and GitHub Actions workflows.
- Updated `task.md` to record NC-001–NC-005 and NC-010 as complete. NC-006 remains blocked pending official source reuse-terms review. NC-007 and NC-008 have runtime pin files but local installation/version checks remain pending. NC-009 still needs ignore-rule and branch workflow verification.
- Changes were committed directly through GitHub. The current `main` history contains the original planning commit followed by the repository foundation file commits and task/memory status updates.

## Not yet done / not claimed

- No local Windows environment commands were run by the assistant.
- Python/Node installations and runtime versions have not been verified on the user's machine.
- Ignore-rule behaviour has not been tested locally.
- The official HMWSSB source has not yet been revalidated in this session; no data snapshot was downloaded.
- No data parser, ingestion pipeline, data audit, EDA, model, API, frontend application, CI, Docker or deployment has been implemented.
- No license was selected and no source data was committed.

## Next action

Continue with NC-011 onward: re-open the official Telangana Open Data Portal source, record retrieval date/current publication and reuse terms, inspect available source files, then audit schema, field semantics, coverage, missing months and February 2026 section-regime changes before forecasting feasibility is decided.


## Phase 0 source research addendum — 2026-11-29

- Attempted to open the official Telangana Open Data Portal HMWSSB tanker dataset page; the research channel returned an internal/access error. This is not evidence that the portal itself is offline.
- Found third-party corroboration on OpenCity: monthly CSV resource listings through February 2024, six fields (`year`, `month`, `division`, `section`, `noofbookings`, `delivered`), metadata marked updated 25 November 2025, and a Public Domain label. These details are not treated as the current official source metadata or definitive licensing.
- Found a third-party Neer Vazhvu Hyderabad tanker page reporting coverage January 2022–September 2026, an empty December 2022 source file, and a February 2026 operational re-cut. This is a lead only; its aggregates and coverage are not adopted into NeerCast until checked against original official files.
- Added these links and explicit verification steps to `docs/data_sources.md`.
- NC-011 remains incomplete until official metadata and raw monthly files are directly verified. NC-006 remains blocked until the official reuse terms are reviewed.
