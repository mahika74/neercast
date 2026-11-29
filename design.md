# NeerCast — Product Design System

**Product:** NeerCast  
**Descriptor:** Predictive Intelligence for Urban Water Systems  
**Document:** `design.md`  
**Version:** 1.0  
**Status:** Visual design baseline — use for all MVP screens and components  
**Prepared:** 29 November 2026  
**Product type:** Responsive, public, read-only web analytics application  
**Primary visual direction:** Professional civic technology + analytical data product

---

## 0. Purpose and authority

This document fixes the visual language and interaction presentation for NeerCast. It defines the product's colors, typography, layout, spacing, reusable components, chart treatment, responsive behaviour and accessibility requirements.

Use the project documents together:

1. `PRD.md` defines **what NeerCast does**, its users, features and product language.
2. `architecture.md` defines **how the application is structured** and how its parts communicate.
3. `rules.md` defines **how the software must be implemented and maintained**.
4. `design.md` defines **how the user interface must look and behave visually**.

This document does not expand the product scope. It must not introduce authentication, live tanker tracking, a map experience, a chatbot, real-time data or other features excluded from the MVP architecture. If a design choice conflicts with the product terminology, data-integrity rules or architecture, the PRD, architecture and rules take precedence.

### 0.1 Non-negotiable design principles

- **Analytical first:** the interface must make data, periods, units, uncertainty and provenance easy to understand.
- **Trust over decoration:** avoid visual effects that make incomplete or uncertain data appear more authoritative than it is.
- **Calm civic-tech identity:** use water-related blue and teal accents on a neutral canvas; do not make the application look like a water-delivery marketplace or a consumer utility app.
- **Consistent semantics:** the same colour, label, component and interaction must mean the same thing on every page.
- **Progressive detail:** show the key result first and make methodology, limits and deeper diagnostics available without hiding them.
- **Accessible by default:** colour is never the only way to communicate status; all controls work with a keyboard; charts have textual equivalents.
- **Responsive, not redesigned:** mobile layouts reorganise the same information and preserve the same terminology and meaning.

---

# 1. Brand and visual identity

## 1.1 Product personality

NeerCast should feel:

- **Reliable:** restrained colours, consistent spacing, visible data freshness and clear caveats.
- **Intelligent:** carefully structured charts, useful comparisons and readable model metadata.
- **Civic-minded:** neutral, respectful presentation of public-service data.
- **Modern:** clean typography, crisp controls and disciplined information hierarchy.

It must not feel playful, gamified, alarmist, futuristic for its own sake or overloaded with gradients and animations.

## 1.2 Wordmark and product naming

- Display the product name as **NeerCast** with exact capitalisation.
- Use the descriptor **Predictive Intelligence for Urban Water Systems** in the landing/overview identity area and methodology context where useful.
- Text wordmark is sufficient for MVP. A custom illustrated logo is not required to begin implementation.
- If an icon is used beside the wordmark, use a simple water/ripple or signal-inspired geometric mark. It must not imply an official HMWSSB identity or affiliation.
- Do not use the HMWSSB logo, government emblem or official seal unless explicit permission and a genuine affiliation exist.

---

# 2. Colour system

The palette has a dark blue primary, a teal secondary, restrained cyan support accents, neutral surfaces and explicit semantic status colours. All values below are fixed design tokens for the MVP. Do not introduce ad hoc hex values in individual components.

## 2.1 Primary brand palette

| Token | Hex | Intended use |
|---|---:|---|
| `brand-900` | `#123F52` | Deep brand text, dark emphasis and selected high-contrast surfaces |
| `brand-800` | `#155E75` | Primary buttons, active navigation, primary links and key actions |
| `brand-700` | `#104D60` | Hover state for primary actions |
| `brand-600` | `#176B87` | Observed-bookings chart series and selected data emphasis |
| `brand-100` | `#E7F2F5` | Selected navigation background, soft brand panel and info tint |
| `brand-50` | `#F3F8FA` | Very subtle brand-tinted surface |

**Primary usage rule:** `brand-800` is the standard action colour. `brand-600` is primarily a data-visualisation colour. Do not use multiple primary shades in the same small component unless the difference conveys a real state.

## 2.2 Secondary and support palette

| Token | Hex | Intended use |
|---|---:|---|
| `teal-800` | `#0F766E` | Forecast series, secondary actions and positive analytical emphasis |
| `teal-100` | `#DCEFED` | Forecast prediction-interval fill and subtle teal surfaces |
| `teal-50` | `#EFF8F6` | Low-emphasis teal background |
| `cyan-800` | `#0E7490` | Links or occasional supporting data series; use sparingly |
| `cyan-100` | `#DFF2F6` | Informational highlight surface |

Teal represents forecast-related information in charts. It does **not** mean that a forecast is guaranteed, successful or lower-risk.

## 2.3 Neutral palette

| Token | Hex | Intended use |
|---|---:|---|
| `canvas` | `#F4F7F9` | Application background behind cards |
| `surface` | `#FFFFFF` | Cards, menus, tables and form controls |
| `surface-subtle` | `#F8FAFB` | Table headers, secondary panels and hover surfaces |
| `surface-inset` | `#EEF3F6` | Input backgrounds where needed and quiet grouped areas |
| `border` | `#DFE7EC` | Standard card, table and input borders |
| `border-strong` | `#C6D3DB` | Stronger separators and input focus-adjacent borders |
| `text-primary` | `#172B36` | Main headings, values, table content and body text |
| `text-secondary` | `#526674` | Supporting copy, descriptions and secondary labels |
| `text-muted` | `#5B6D78` | Timestamps, helper text and low-emphasis labels; do not reduce opacity further |
| `text-disabled` | `#8797A1` | Disabled labels and unavailable controls only |
| `icon-default` | `#526674` | Standard non-interactive icons |

Do not use pale grey for important text. Disabled text may be lower contrast only when the associated control is genuinely unavailable and its state is also indicated structurally.

## 2.4 Semantic status palette

Statuses describe data or application state. They must not be used as decoration.

| Semantic token | Text/icon | Background | Meaning in NeerCast |
|---|---:|---:|---|
| `status-success` | `#176B4D` | `#E7F5ED` | Data validation passed, release published or operation completed |
| `status-warning` | `#805000` | `#FFF3D6` | Elevated reported booking demand, caution, partial coverage or a warning requiring attention |
| `status-danger` | `#A53B3B` | `#FCEAEA` | Failed operation, invalid data or a blocking error; not a routine high-demand colour |
| `status-info` | `#155E75` | `#E7F2F5` | Informational notice, methodology note or neutral process state |
| `status-neutral` | `#425867` | `#EEF3F6` | Not evaluated, unavailable, not applicable or ordinary metadata |

**Critical interpretation rule:** “Elevated reported booking demand” uses the warning treatment. Do not use red to imply a water emergency or household deprivation. A forecast is not a confirmed event.

## 2.5 Colour application rules

- Use the neutral `canvas` as the page background and white `surface` cards as the main content surfaces.
- Use `brand-800` for the single most important action in a view.
- Use teal for forecast data, not as a second competing primary action colour.
- Use warning amber only for an explicitly defined elevated-demand signal, data limitation or caution.
- Use red only for actual errors or invalid states.
- Never encode “high demand”, “low demand”, “missing”, “forecast” or “observed” by colour alone. Pair the colour with a text label, line style, icon or marker treatment.
- Avoid gradients, rainbow palettes, neon tones, glow effects and large saturated colour blocks.
- Avoid large dark backgrounds. A small dark brand area may be used for a wordmark or selected emphasis, but all analytical content remains on light surfaces.

## 2.6 Contrast requirements

- Normal text must meet WCAG 2.1 AA contrast: at least **4.5:1** against its background.
- Large text and meaningful non-text UI boundaries must meet at least **3:1**.
- Validate final rendered combinations, including hover, focus, disabled, chart labels and tinted status chips. Do not assume a token passes on every surface.
- The listed semantic text/background pairs are intended to be used together. Do not place semantic text colours on arbitrary tinted surfaces.

---

# 3. Typography system

## 3.1 Font families

| Role | Font stack | Use |
|---|---|---|
| Primary UI | `Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif` | Navigation, headings, body text, labels, buttons, tables and dashboard content |
| Data/technical | `"IBM Plex Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace` | Dataset IDs, version hashes, code-like identifiers and technical metadata only |

Use Inter as the preferred font. Self-host the font assets or use an approved local font package if the project chooses to bundle it. Do not make the entire application dependent on a third-party font CDN. The system stack is the required fallback. Do not add a display font or a decorative serif font.

## 3.2 Type scale

| Style token | Size / line height | Weight | Use |
|---|---|---:|---|
| `display` | 32px / 40px | 700 | Optional overview page headline; use sparingly |
| `page-title` | 28px / 36px | 650–700 | Main page heading |
| `section-title` | 20px / 28px | 600 | Major card/section heading |
| `subsection-title` | 16px / 24px | 600 | Table groups, panel headings and card subheads |
| `body` | 14px / 22px | 400 | Standard interface text |
| `body-strong` | 14px / 22px | 600 | Emphasised body labels and table values |
| `small` | 13px / 18px | 400 | Helper text, supporting descriptions and metadata |
| `label` | 12px / 16px | 600 | Form labels, table headings and compact status text |
| `micro` | 11px / 14px | 600 | Rare compact metadata; never use for essential instructions or key data |
| `metric` | 28px / 34px | 650–700 | KPI values and primary forecast values |
| `metric-small` | 22px / 28px | 650 | Secondary metrics |

Use the smallest type scale only for non-critical metadata. Essential data labels, chart axes, table values and form labels must remain comfortably readable at normal viewing distances.

## 3.3 Typography rules

- Use sentence case for page titles, panel headings, buttons and navigation. Do not use all caps for long labels.
- Use `font-variant-numeric: tabular-nums` for booking counts, dates, percentages and KPI values so values align when they update.
- Use consistent number formatting. Show booking counts as whole numbers with grouping separators, e.g. `12,480 bookings`; do not add decimal places to counts.
- Display percentages with one decimal place when the source and denominator support the calculation. Do not show a percentage when the denominator is zero or invalid.
- Use explicit time periods such as `Jan 2026 – Sep 2026`; do not rely on ambiguous date abbreviations.
- Avoid long paragraphs inside cards. Use a short summary and a clearly labelled details area.
- Do not use font size, colour or weight alone to convey data status.

---

# 4. Layout grid and spacing

## 4.1 Application shell

The MVP is a desktop-first analytical dashboard that remains usable on tablet and mobile.

| Element | Desktop specification | Responsive behaviour |
|---|---|---|
| Left navigation | 248px fixed width | Collapses to compact rail on medium screens; becomes a drawer on small screens |
| Top header | 64px high | Remains compact; menu button appears on mobile |
| Main content max width | 1,440px | Fluid width below this limit |
| Main content horizontal padding | 32px | 24px tablet; 16px mobile |
| Page top spacing | 28–32px below header | 24px tablet; 20px mobile |
| Standard content grid | 12 columns, 24px gutter | 8 columns tablet; 4 columns mobile |
| Card gap | 20–24px | 16px tablet; 12px mobile |

The layout should not stretch analytical content edge-to-edge on very wide monitors. Keep the main content centred within the maximum width. Dense tables may scroll horizontally inside their own container; the whole page must not acquire unnecessary horizontal scrolling.

## 4.2 Spacing scale

Use a 4px base unit. All component spacing must use these tokens or a documented combination of them.

| Token | Value | Typical use |
|---|---:|---|
| `space-1` | 4px | Icon-to-label gap, compact internal alignment |
| `space-2` | 8px | Label-to-control gap, small component padding |
| `space-3` | 12px | Compact card spacing, chip gap |
| `space-4` | 16px | Standard component spacing and card internal gaps |
| `space-5` | 20px | Card padding on compact layouts |
| `space-6` | 24px | Standard desktop card padding and grid gaps |
| `space-8` | 32px | Page-level grouping and section spacing |
| `space-10` | 40px | Major section separation |
| `space-12` | 48px | Large page-level separation |
| `space-16` | 64px | Exceptional hero/intro spacing only |

Do not use arbitrary values such as 13px, 27px or 37px for routine spacing. If a real layout requirement cannot be met by the scale, document the exception and apply it consistently.

## 4.3 Component geometry

| Component | Standard specification |
|---|---|
| Standard card | 12px radius, 1px border, 24px desktop padding |
| Compact card | 12px radius, 1px border, 16–20px padding |
| Button | 40px minimum height, 8px radius, 14px semibold label |
| Compact button | 32–36px height; only for secondary dense actions |
| Large primary action | 44px height |
| Input/select | 40–44px height, 8px radius, 1px border |
| Filter chip | 28–32px height, fully rounded or 8px radius; choose one pattern consistently per chip type |
| Badge | 22–24px height, compact horizontal padding, pill shape |
| Table row | 48–56px minimum height depending on content |
| Icon-only button | 36–40px square with visible accessible name/tooltip |
| Tooltip | Auto width up to 280px; readable text and 8–12px padding |

## 4.4 Borders and shadows

- Cards use a 1px `border` on white, with no default heavy shadow.
- Use a subtle shadow only for floating elements such as menus, popovers and dialogs.
- Use `border-strong` for selected inputs and clearly separated regions.
- Do not use decorative nested cards inside cards. Group related information with spacing, headings and dividers first.
- Use shadows to express elevation, not to make every content block look clickable.

---

# 5. Navigation and page structure

## 5.1 Primary navigation

The fixed MVP navigation contains exactly the five areas defined in the PRD:

1. Overview
2. Demand Explorer
3. Forecasts
4. Model Performance
5. Data & Methodology

Use `lucide-react` outline icons consistently at 18–20px. Suggested icons: `layout-dashboard`, `chart-line`, `chart-no-axes-combined` or `trending-up`, `activity`, and `database`/`book-open-check`. Use the closest available exact icon name supported by the installed library version. Do not use emoji as navigation icons.

### Sidebar appearance

- Background: `surface`.
- Divider: `border` on the right edge.
- Logo/wordmark at the top with a clear 24px mark area.
- Navigation items: 40–44px height, 8px radius, 12px horizontal padding.
- Default text/icon: `text-secondary`.
- Hover background: `surface-subtle`.
- Active background: `brand-100`; active label/icon: `brand-800`; add a subtle 3px leading indicator if it improves scanning.
- Keep the active state obvious without using a full saturated blue block.
- A small footer area may contain `Data & Methodology` only if it does not duplicate the main navigation; otherwise use it for the latest data-as-of label or app version.

## 5.2 Top header

The header is a compact utility bar, not a second navigation system.

It may contain:

- Mobile navigation trigger.
- Breadcrumb or current page context on detail pages.
- Latest validated data month / data freshness indicator.
- A methodology link or concise data-status indicator.

It must not contain a user avatar, account menu, notifications centre or profile control because the MVP has no user accounts or alerting system.

## 5.3 Page heading pattern

Every page begins with:

1. A clear page title.
2. One short explanatory sentence describing what the page shows.
3. Relevant page-level filters or actions, aligned to the right on wide screens and stacked below the title on small screens.
4. Any required data-cutoff, boundary-regime or limitation note.

Do not repeat the full product descriptor below every page title.

---

# 6. Reusable UI components

All reusable components belong in `frontend/src/components/ui/` or the relevant feature folder defined in `architecture.md`. Feature-specific components should not be promoted into the global UI library unless they are genuinely reusable.

## 6.1 Buttons

### Primary

- Background `brand-800`, white text.
- Hover `brand-700`.
- Active/pressed: darker primary tone with no layout shift.
- Focus: visible 2px focus ring with sufficient offset.
- Disabled: muted background and disabled text; preserve readable disabled state.
- One primary action per local context wherever possible.

### Secondary

- White background, `border` outline, `text-primary` label.
- Hover `surface-subtle`.
- Use for secondary navigation or reversible low-risk actions.

### Tertiary / ghost

- Transparent background, `brand-800` text.
- Use for low-emphasis in-context actions such as “View details”.
- Do not use ghost buttons for destructive or critical actions.

The MVP is read-only, so destructive buttons are not expected. Do not create decorative “Delete”, “Edit”, “Refresh model” or “Run training” actions that the backend does not support.

## 6.2 Form controls and filters

- Every select, date/range selector and input must have a visible label or an accessible name.
- Control height: 40px standard; 44px for touch-heavy mobile controls.
- White background, `border`, 8px radius, 12px horizontal padding.
- Focus border uses the primary colour plus a visible outer focus ring.
- Disabled and unavailable states must be distinguishable from an ordinary selected value.
- Show active filters as removable chips only when the filter is actually applied and can be changed.
- When a filter change triggers an API request, retain the selected value and display loading feedback without flashing the entire page unnecessarily.
- Do not silently clear a filter when another filter changes. If a combination is invalid, explain which selection needs to change.

### Required MVP filters

- Reporting period.
- Boundary regime.
- Division.
- Section.

Only show filters that are supported by the current page and API response. Do not show a map filter, live status filter or household selector.

## 6.3 KPI cards

KPI cards appear on the Overview page and in relevant detail contexts.

Structure:

1. Small label (12–13px, semibold, secondary colour).
2. Primary value (28px, bold, tabular numerals).
3. Optional unit or time context.
4. Optional secondary comparison only when the comparison is mathematically and temporally valid.
5. Optional small status/helper line.

Rules:

- Use 3–4 cards in a row on wide screens; stack or use a 2-column grid on mobile if legibility permits.
- Do not put a miniature decorative sparkline in every KPI card.
- Never hard-code a sample value in a production component.
- If an aggregate is invalid or unavailable, show `Not available` with the reason; do not show zero as a fallback.
- Each KPI must define its period and unit. “Bookings” without a selected period is not sufficient.

## 6.4 Cards and panels

- Cards use white surfaces, 1px borders and 12px radius.
- Every chart/data card has a title and, where needed, a short description.
- Secondary metadata such as data cutoff and boundary regime sits below the title or in a compact right-aligned metadata area.
- Use consistent card padding. Do not change padding arbitrarily between feature areas.
- A card is not clickable unless its entire surface has a clear action and keyboard behaviour. Prefer a specific “View details” link.

## 6.5 Tables

Tables are a primary analytical UI component.

- Header background: `surface-subtle`.
- Header label: 12px semibold, `text-secondary`.
- Body: 13–14px, `text-primary`.
- Row divider: `border`.
- Row hover: subtle `surface-subtle`; hover must not imply clickability if a row is not interactive.
- Numeric values are right-aligned and use tabular numerals.
- Labels and section names are left-aligned.
- Keep units in column headings or adjacent labels; do not repeat units in every cell if the column meaning is unambiguous.
- Make sort state visible with an icon and accessible label.
- Keep table headings visible on long scrolling tables where practical.
- Mobile tables may scroll horizontally inside their own bounded container. Never silently omit important columns; alternatively use a clearly labelled stacked row layout.
- Provide an empty state and a no-results state distinct from loading and error states.

### Forecasts table minimum information

The Forecasts table must show the PRD-required fields: section/division label, boundary regime, forecast month, predicted bookings, lower and upper interval, demand signal, eligible-history count and forecast status. Responsive layouts may move secondary metadata into a detail view, but must not remove it from the product.

## 6.6 Badges and status labels

- Use compact pill badges with semantic text and optional icon.
- Standard labels: `Eligible`, `Insufficient history`, `Elevated`, `Typical`, `Unavailable`, `Data issue`, `Validated`.
- A badge must describe a real state returned by the API or derived by an explicitly documented frontend presentation rule.
- Do not infer a status from a number in the browser.
- Do not use colour as the only status signal.

## 6.7 Tooltips, popovers and dialogs

- Use tooltips for brief definitions, units or secondary technical terms; do not hide essential content exclusively inside a tooltip.
- Tooltips must work on keyboard focus as well as pointer hover.
- Use popovers for small supplementary controls only. Use a dialog for a genuine confirmation or substantial focused explanation.
- Keep dialog actions explicit. The user must be able to close a dialog using an accessible close control and, where appropriate, Escape.
- Avoid nested popovers/dialogs.

## 6.8 Icons

- Use `lucide-react`, as approved in `rules.md`.
- Default icon size: 18px; compact 16px; major page icon 20–22px.
- Use consistent stroke width (normally 1.8–2px).
- Pair unfamiliar or ambiguous icons with text.
- Use icons for navigation, status and action scanning—not as decoration in every card.
- Never use emoji as a substitute for a standard UI icon.

---

# 7. Data visualisation system

Charts are analytical instruments, not decoration. Every chart must answer a specific question and show its metric, unit, time period, selected scope and data caveats.

## 7.1 Fixed chart colour mapping

| Data meaning | Colour | Additional visual encoding |
|---|---|---|
| Observed HMWSSB tanker bookings | `brand-600` (`#176B87`) | Solid line; circular markers only where useful |
| Forecast bookings | `teal-800` (`#0F766E`) | Dashed line or clearly differentiated forecast segment |
| Prediction interval | `teal-100` (`#DCEFED`) | Semi-transparent filled band behind/around forecast line |
| Baseline prediction | `#7B8D99` | Thin dashed line |
| Elevated-demand reference threshold | `#A66B00` | Thin dashed reference line, with explicit label |
| Secondary historical comparison | `#5B6F8A` | Distinct line style/marker as well as colour |
| Missing/unknown period | No value colour | Visible gap or separately labelled missing-data marker |

Do not use the same solid line style for observed values and forecast values. The chart legend must state “Observed bookings”, “Forecast bookings”, “Prediction interval” and “Baseline” as applicable.

## 7.2 Chart container layout

Every chart panel must have:

- A meaningful title phrased as an analytical question or clear measure.
- A short subtitle or context line when geography, period or units are not obvious.
- A compact legend that maps to the visual encodings.
- Axis labels with units; do not assume the user knows the unit.
- Tooltips with exact period and value.
- A text or table equivalent for key information.
- A source/cutoff note when the data freshness or boundary regime could affect interpretation.

Recommended minimum chart heights:

- Main overview time series: 300–340px desktop.
- Demand Explorer main time series: 320–360px desktop.
- Small comparison chart: 220–260px desktop.
- Mobile chart: 240–280px with readable axes and touch-friendly tooltip behaviour.

## 7.3 Chart behaviour

- Use a line chart for monthly trends and forecasts.
- Use horizontal bars for ranked section comparisons where labels are long.
- Use grouped bars only when categories and periods can be compared fairly.
- Use a table for precise ranking and exact numeric inspection; a chart does not replace it.
- Preserve missing months as gaps. Never interpolate a visual line across missing observations unless the product explicitly shows the imputed values and labels them as imputed.
- Keep axes honest. Do not truncate axes to exaggerate small changes.
- Avoid 3D charts, pie charts for booking trends, gauge widgets, decorative map fills and animated chart transitions that obscure comparison.
- Do not show a prediction interval if it was not calculated and validated. Show `Uncertainty unavailable` instead.
- If data is not eligible for forecasting, show the historical series and a clear eligibility message rather than plotting an invented forecast.

## 7.4 Chart motion

- Prefer no animation for the initial render of analytical charts.
- Small state transitions may use 120–180ms ease-out.
- Respect `prefers-reduced-motion`.
- Never animate forecast values as though they are being generated live.
- Avoid pulsing alerts, moving water textures, flowing backgrounds or continuous decorative animation.

---

# 8. Screen-by-screen design specification

This section fixes the visual composition of every MVP page. The layout is a guide to hierarchy, not permission to add unapproved functionality.

## 8.1 Overview — `/`

**Purpose:** Give the user a reliable snapshot of reported municipal tanker-booking activity and the current published forecast/data state.

### Layout order

1. Global app shell: sidebar + top header.
2. Page heading: `Overview` with one-sentence explanation.
3. Data context row: latest validated reporting month, active boundary regime/coverage note and dataset status.
4. KPI row: bookings in selected period, number of valid sections, latest validated month and data-quality status. Only show a KPI when its underlying aggregation passes validation.
5. Main content grid:
   - Left 8 columns: monthly tanker-booking trend.
   - Right 4 columns: highest reported booking sections table/list.
6. Forecast summary panel: eligible next-month forecasts only, with a clear route to the Forecasts page.
7. Persistent caveat note: bookings are a proxy for HMWSSB tanker-service demand, not a direct measurement of household water scarcity.

### Visual emphasis

- Page title and data freshness are immediately visible.
- KPI values should not dominate the main trend chart.
- The chart should use the observed-bookings colour and preserve missing periods.
- The section ranking must show its selected period and boundary regime.
- The forecast summary must visually distinguish forecast values from observed values.

## 8.2 Demand Explorer — `/demand`

**Purpose:** Let a user inspect how recorded tanker bookings change across reporting periods and operational sections.

### Layout order

1. Page title and brief description.
2. Filter bar: reporting period, boundary regime, division and section.
3. Active filter summary / result count.
4. Full-width monthly demand trend chart.
5. Ranked section table with exact booking counts and relevant period/regime context.
6. Optional reported delivered-count comparison only when the source field definitions and aggregation pass validation.

### Interaction

- Changing a filter updates URL/query state and refetches the relevant API result.
- The chart and table must show the same selected scope.
- Selecting a section navigates to its section detail route.
- If a filter combination has no data, show a no-data message and retain the filters so the user can correct them.

## 8.3 Section detail — `/demand/sections/:entityId`

**Purpose:** Explain one operational section's reported booking history and data comparability.

### Layout order

1. Breadcrumb: Demand Explorer → section label.
2. Page title with exact source section name.
3. Entity context panel: division, boundary regime, identity/comparability status and coverage period.
4. Historical monthly bookings chart, including visible gaps.
5. Compact summary of valid observations, missing periods and available reporting fields.
6. Forecast eligibility panel:
   - If eligible: link to the forecast detail and show concise forecast summary.
   - If ineligible: show the specific reason, such as insufficient same-regime history or unresolved identity.
7. Source and interpretation caveat.

Do not place sections from different boundary regimes on one continuous series unless the pipeline has validated the entity crosswalk and marked the comparability decision.

## 8.4 Forecasts — `/forecasts`

**Purpose:** Present the latest published, eligible one-month-ahead forecasts.

### Layout order

1. Page title and selected forecast month.
2. Model release context: dataset version, model version, data cutoff and evaluation state.
3. Filters supported by the API: boundary regime, division and demand signal.
4. Forecast table with all PRD-required fields.
5. Clear states for:
   - No eligible forecasts.
   - Forecast file unavailable.
   - Partial coverage.
   - Data release not current to the latest source month.

### Visual rules

- Forecast count is the main numeric value.
- Lower and upper interval must be grouped and labelled clearly.
- `Elevated` uses warning amber and includes the reference rule when inspected.
- `Typical` uses a neutral status treatment; it must not imply “safe” or “adequate water supply”.
- `Unavailable` and `Insufficient history` use neutral grey/blue treatments, not green or red.

## 8.5 Forecast detail — `/forecasts/:entityId`

**Purpose:** Explain one forecast, its history, uncertainty, status and supported feature contributions.

### Layout order

1. Breadcrumb and entity name.
2. Forecast summary card: forecast month, predicted bookings, interval, signal and eligibility.
3. Observed history + forecast chart. Historical and forecast portions must have distinct line treatments.
4. Forecast context: model version, data cutoff, boundary regime, history count and dataset version.
5. Feature contribution panel, only where explanations are supported and available.
6. Limitations and interpretation note.

Feature contribution wording must use “contributed to this model output” or “was associated with the prediction”. Never use “caused”, “resulted in” or “root cause”.

## 8.6 Model Performance — `/model-performance`

**Purpose:** Allow the user to judge whether the selected model is useful and whether it beats simple alternatives.

### Layout order

1. Page title and evaluation methodology summary.
2. Model release and backtest metadata.
3. Metrics table comparing the selected model with all evaluated baselines on the same held-out forecast origins.
4. Actual-versus-predicted chart or error-by-period chart.
5. Prediction interval coverage/width panel when available.
6. Limitations: sample count, held-out windows, regime coverage and any known evaluation caveats.

The strongest baseline must remain visible. Do not style the selected ML model as the winner unless the reported evaluation supports that conclusion.

## 8.7 Data & Methodology — `/data-methodology`

**Purpose:** Make data origins, definitions, quality and analytical boundaries understandable.

### Layout order

1. Page title and a short explanation of public-data provenance.
2. Source register: source name, provider, source URL, data fields, retrieval date and coverage.
3. Latest validated reporting month and dataset/release identifiers.
4. Data-quality summary: missing months, empty files, schema changes, duplicate checks and unresolved identity issues.
5. Definitions: bookings, reported delivered count, boundary regime, forecast, prediction interval and elevated-demand signal.
6. Model methodology: target, horizon, baseline models, backtesting method, key metrics and release version.
7. Limitations and non-claims.

This page must be readable by a non-technical civic-data user. Technical details may be grouped under expandable sections but may not be omitted from the product.

---

# 9. Loading, empty, error and unavailable states

These states must be designed and implemented deliberately. Do not leave a blank card or show placeholder values as if they were real data.

| State | Visual treatment | Required copy/behaviour |
|---|---|---|
| Initial loading | Skeleton matching final card/table/chart geometry | Keep page structure stable; do not show fake numeric KPIs |
| Refreshing | Small inline progress indicator | Preserve existing valid content where possible and label refresh state |
| Empty dataset | Neutral icon + concise heading | Explain that no records are available for this scope/period |
| No filter results | Neutral state inside result area | Explain that the selected filters return no records; provide a clear filter adjustment path |
| Insufficient history | Neutral status panel | Explain why a forecast is unavailable; do not render a numeric forecast |
| Unresolved section identity | Warning/info panel | Explain that entity comparability is not established across regimes |
| Partial coverage | Warning banner or badge | State which period/source/regime is incomplete |
| API error | Error panel with retry action when retry is safe | Use a human-readable message; do not expose stack traces or raw exception text |
| Data validation issue | Warning/error status based on severity | Link to methodology/quality details; never silently suppress invalid rows from the UI if their absence affects interpretation |
| Forecast unavailable | Neutral panel | Distinguish no published release from a published release with an ineligible entity |

### State rules

- Skeletons must approximate the final layout; avoid full-page spinners for normal API loading.
- Do not display `0` when data is unknown, missing, invalid or unavailable.
- Show `—` only where it is accompanied by a tooltip or nearby definition that explains the unavailable value.
- Retry controls must call the actual refetch action and show its outcome.
- An error state must never look like a successful empty result.

---

# 10. Responsive behaviour

## 10.1 Breakpoint guidance

Use the Tailwind project's configured breakpoints consistently. The intended layout bands are:

| Band | Approximate viewport | Layout |
|---|---:|---|
| Small/mobile | Below 640px | Single-column content, navigation drawer, stacked filters and cards |
| Medium/tablet | 640–1023px | Compact/collapsible navigation, two-column cards where space permits |
| Large/desktop | 1024–1439px | Full sidebar and analytical grid |
| Wide desktop | 1440px and above | Centred content with max width; do not stretch cards indefinitely |

If Tailwind's default breakpoint values are used, map layouts to those project breakpoints rather than creating a second conflicting breakpoint system.

## 10.2 Mobile rules

- Sidebar becomes a menu drawer; it must not occupy permanent horizontal space.
- Page padding is 16px.
- KPI cards use a 2-column grid where values remain readable; otherwise stack them.
- Filters wrap into a vertical stack or a clearly labelled filter panel.
- Charts retain labels and a usable tooltip; do not shrink them until axes are unreadable.
- Tables use contained horizontal scrolling or a clearly labelled compact row representation.
- Critical caveats remain visible and must not be hidden behind hover-only interactions.
- Touch targets should be at least 44px high/wide where practical.

## 10.3 Tablet rules

- Keep the content hierarchy identical to desktop.
- Collapse the sidebar or use a narrower rail when the content width becomes constrained.
- Place filters on a second row if required; do not compress text until controls become ambiguous.
- Use 2-column KPI and content grids where the chart and table remain legible.

---

# 11. Accessibility and interaction standards

- Target WCAG 2.1 AA for the MVP.
- Every interactive element must be keyboard reachable and have a visible focus state.
- Use semantic HTML: navigation, main, section, headings, buttons, labels, tables and links must be used for their intended purpose.
- Maintain a logical heading hierarchy: one H1 per page, then H2/H3 according to content structure.
- Do not use a clickable `div` where a button or link is appropriate.
- Provide accessible names for icon-only buttons.
- Associate visible form labels with their controls; placeholder text is not a replacement for a label.
- Announce loading and request errors where appropriate without causing excessive screen-reader announcements.
- Never use colour as the only signal for selected, elevated, forecast, missing or error states.
- For every important chart, provide an accessible summary and a nearby data table or equivalent textual representation.
- Use clear focus rings and sufficient target spacing.
- Respect browser zoom and text resizing; the layout must remain usable at 200% zoom.
- Respect `prefers-reduced-motion` and avoid motion that is not necessary to understand the data.

---

# 12. Motion and micro-interactions

NeerCast is a decision-support interface. Motion should be minimal and should never make analytical data appear live when it is not.

| Interaction | Behaviour |
|---|---|
| Button hover/press | Subtle colour/background change; no scale bounce |
| Navigation change | Immediate page transition; no large animated slide |
| Filter selection | Control state updates immediately; show inline loading while API request runs |
| Card/menu opening | 120–180ms fade or small position transition |
| Chart rendering | No artificial count-up or live-draw animation |
| Table sorting | Immediate predictable sort; announce sort state accessibly |
| Error/alert appearance | Static message; no pulsing or shaking |

Do not animate booking numbers from zero, animate forecast lines into existence, use continuous water/ripple effects, or simulate live data updates.

---

# 13. Content and data-label standards

Use the terminology fixed in `PRD.md` and `rules.md`.

| Preferred UI wording | Do not use |
|---|---|
| `HMWSSB tanker bookings` | `Household water demand` |
| `Bookings` / `Tanker bookings` | `Water consumed` |
| `Forecast bookings` | `Water shortage prediction` |
| `Reported delivered count` | `Households served` unless verified |
| `Elevated reported booking demand` | `Water crisis` / `emergency` |
| `HMWSSB section` / `operational section` | `GHMC ward` unless a verified crosswalk exists |
| `Prediction interval` | `Guaranteed range` |
| `Feature contribution` | `Cause` / `root cause` |
| `Latest validated month` / `Data cutoff` | `Live data` unless it genuinely is live |

### Number and date presentation

- Booking counts: whole number with grouping separators.
- Date labels: `Sep 2026` for chart ticks where space is constrained; use full month and year in tooltips and explanatory text.
- Forecast period: explicitly show `Forecast for Oct 2026` (example only; use actual API data).
- Ratios: display as percentages only when denominator validity is established.
- Unknown values: label `Not available`, `Not evaluated` or a specific reason; do not convert them to zero.
- Always identify whether a value is observed or forecast.

---

# 14. Design tokens and implementation mapping

The tokens below are the single source of truth for frontend visual styling. Keep them in `frontend/src/styles/tokens.css` and import them from the global stylesheet in `frontend/src/styles/`. Map them into Tailwind theme configuration/utilities so React components consume named tokens rather than hard-coded hex values.

## 14.1 CSS custom properties

```css
:root {
  /* Brand */
  --color-brand-900: #123F52;
  --color-brand-800: #155E75;
  --color-brand-700: #104D60;
  --color-brand-600: #176B87;
  --color-brand-100: #E7F2F5;
  --color-brand-50: #F3F8FA;

  /* Secondary */
  --color-teal-800: #0F766E;
  --color-teal-100: #DCEFED;
  --color-teal-50: #EFF8F6;
  --color-cyan-800: #0E7490;
  --color-cyan-100: #DFF2F6;

  /* Neutral */
  --color-canvas: #F4F7F9;
  --color-surface: #FFFFFF;
  --color-surface-subtle: #F8FAFB;
  --color-surface-inset: #EEF3F6;
  --color-border: #DFE7EC;
  --color-border-strong: #C6D3DB;
  --color-text-primary: #172B36;
  --color-text-secondary: #526674;
  --color-text-muted: #5B6D78;
  --color-text-disabled: #8797A1;
  --color-icon-default: #526674;

  /* Semantic */
  --color-success: #176B4D;
  --color-success-bg: #E7F5ED;
  --color-warning: #805000;
  --color-warning-bg: #FFF3D6;
  --color-danger: #A53B3B;
  --color-danger-bg: #FCEAEA;
  --color-info: #155E75;
  --color-info-bg: #E7F2F5;
  --color-neutral-status: #425867;
  --color-neutral-status-bg: #EEF3F6;

  /* Chart */
  --chart-observed: #176B87;
  --chart-forecast: #0F766E;
  --chart-interval: #DCEFED;
  --chart-baseline: #7B8D99;
  --chart-threshold: #A66B00;
  --chart-comparison: #5B6F8A;

  /* Geometry */
  --radius-card: 12px;
  --radius-control: 8px;
  --radius-pill: 999px;

  /* Typography */
  --font-sans: Inter, ui-sans-serif, system-ui, -apple-system,
    BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, SFMono-Regular,
    Menlo, Consolas, monospace;
}

html {
  font-family: var(--font-sans);
  color: var(--color-text-primary);
  background: var(--color-canvas);
  font-synthesis: none;
  text-rendering: optimizeLegibility;
}

.numeric {
  font-variant-numeric: tabular-nums;
}
```

The implementation may add shadow, spacing and type-size tokens that correspond exactly to the values in this document. It must not create a second palette or a parallel spacing scale.

## 14.2 Tailwind usage policy

- Use Tailwind utilities backed by the named design tokens.
- Prefer semantic utility names such as `bg-canvas`, `bg-surface`, `text-primary`, `text-secondary`, `border-default`, `bg-brand`, `text-forecast` and `bg-status-warning` after mapping them in the project's Tailwind setup.
- Do not scatter raw hex codes through JSX or TSX.
- Do not use arbitrary Tailwind values for ordinary colours, spacing, radius or typography.
- If a one-off exception is necessary, define the token centrally and explain why it is not covered by the current system.
- Keep component variants explicit: primary, secondary, ghost; success, warning, danger, info, neutral.

---

# 15. Frontend component inventory

The following is the required minimum component set. Components may be grouped into fewer files if each remains focused, but the visual and behavioural contracts must be preserved.

| Component | Responsibility |
|---|---|
| `AppShell` | Sidebar, top header and main content frame |
| `Sidebar` | Five primary navigation destinations and active state |
| `TopBar` | Page context, freshness indicator and mobile menu trigger |
| `PageHeader` | Title, description and page actions/filters |
| `DataFreshnessBadge` | Latest validated month and data cutoff context |
| `BoundaryRegimeBadge` | Clearly identify the operational regime associated with data |
| `KpiCard` | Label, value, unit, period and optional valid comparison |
| `PanelCard` | Shared card surface and heading layout |
| `FilterBar` | Reporting-period, regime, division and section filters |
| `ActiveFilterChips` | Visible applied filters and removal controls |
| `DemandTrendChart` | Observed monthly bookings with missing-period handling |
| `ForecastTrendChart` | Observed and forecast segments plus prediction interval |
| `RankedSectionsTable` | Section-level reported booking comparison |
| `ForecastsTable` | Eligible forecast list and required metadata |
| `ModelMetricsTable` | Model/baseline evaluation comparison |
| `StatusBadge` | Consistent semantic status rendering |
| `DataCaveat` | Visible explanation of measure limitations |
| `EmptyState` | No-record or no-results state |
| `InsufficientDataState` | Forecast/data ineligibility explanation |
| `ErrorState` | Safe error message and optional retry action |
| `LoadingSkeleton` | Stable loading geometry for cards, charts and tables |
| `Tooltip` | Short definition or supporting detail |

All components that display backend-provided values must use typed API data. Do not make a component fabricate a default value to avoid an empty state.

---

# 16. Design QA checklist

A screen is not considered visually complete until all applicable checks pass.

## Brand and consistency

- [ ] Correct NeerCast name and descriptor are used.
- [ ] No unofficial HMWSSB branding or implied government affiliation appears.
- [ ] All colours use the documented tokens.
- [ ] Typography follows the approved scale and font stacks.
- [ ] Spacing, radius, borders and control heights are consistent.
- [ ] Navigation and active states are consistent across routes.

## Data integrity and chart presentation

- [ ] Every metric has a clear label, unit and period.
- [ ] Observed and forecast values are visually distinct and labelled.
- [ ] Prediction interval appears only when supplied and validated.
- [ ] Missing months remain visible as gaps or explicitly marked missing values.
- [ ] Boundary regime and data cutoff are visible wherever necessary.
- [ ] No zero value is substituted for missing or unavailable data.
- [ ] No unsupported map, ward or household-level inference is shown.
- [ ] Forecast language does not imply certainty or causation.

## Interaction and responsiveness

- [ ] All controls have visible labels and keyboard operation.
- [ ] Focus states are visible.
- [ ] Loading, empty, no-results, unavailable and error states exist.
- [ ] Buttons perform real supported actions.
- [ ] Mobile navigation and filters work without horizontal page overflow.
- [ ] Tables remain usable on narrow screens.
- [ ] Charts have accessible summaries and data alternatives.
- [ ] Reduced-motion preferences are respected.

## Visual quality

- [ ] No decorative chart, map, gauge or animated effect is present without analytical purpose.
- [ ] Main page hierarchy is immediately understandable.
- [ ] Cards do not contain unnecessary nested cards.
- [ ] Important caveats are visible without hover.
- [ ] Text remains readable at 200% zoom.
- [ ] The interface has been checked at mobile, tablet, desktop and wide-desktop widths.

---

# 17. Explicit visual anti-patterns

Do not implement the following in NeerCast MVP:

- A full-screen dark dashboard theme.
- A saturated blue or teal gradient across the page.
- Glassmorphism, glow, neon outlines or blur-heavy surfaces.
- Large decorative water drops, waves, ripples or animated water backgrounds.
- Gauges, speedometers or circular progress displays for monthly booking counts.
- Maps or section boundary polygons without validated official geometry and identity mapping.
- Red “crisis” banners for ordinary elevated booking forecasts.
- Green “safe” indicators suggesting households have adequate water.
- Fake live indicators, animated live counters or simulated real-time updates.
- Unlabelled abbreviations, unexplained acronyms or units.
- Hover-only content or interactions that are inaccessible on touch/keyboard.
- Hard-coded example metrics in the production dashboard.
- Generic AI-generated insight cards that are not backed by a defined data or model result.

---

# 18. Final design lock

The MVP visual identity is fixed as follows:

| Design decision | Final choice |
|---|---|
| Visual style | Professional, light, civic-tech analytics dashboard |
| Primary brand | Deep water blue `#155E75` |
| Primary data series | Observed bookings in `#176B87` |
| Secondary brand / forecast | Teal `#0F766E` |
| Forecast uncertainty | Light teal fill `#DCEFED` |
| Main background | Cool light neutral `#F4F7F9` |
| Cards | White `#FFFFFF`, 1px neutral border |
| Main text | `#172B36` |
| Supporting text | `#526674` |
| Elevated demand | Amber warning treatment, never emergency red |
| Typography | Inter with system fallback; monospace only for technical identifiers |
| Layout | 248px desktop sidebar, 64px header, 12-column content grid |
| Spacing | 4px base scale |
| Card radius | 12px |
| Control radius | 8px |
| Icons | `lucide-react` |
| Charts | Recharts, with observed/forecast distinction and accessible alternatives |
| Responsive target | Mobile, tablet, desktop and wide desktop |
| Accessibility | WCAG 2.1 AA target |
| Motion | Minimal, functional, reduced-motion aware |

**Final rule:** All MVP pages must use this design system. A new colour, font, spacing value, component variant or visual pattern must not be introduced casually. Add or change a token centrally, document the reason, and check that it remains consistent with `PRD.md`, `architecture.md` and `rules.md`.
