# VendBridge (NexaLink): Product Adoption, Engagement, and Reliability Analytics

A product analytics engagement on three months of mobile app data across five regions and two devices. The audience grew while engagement intensity weakened, and the headline finding is a measurement blocker: the supposedly cumulative installation count decreases on half of all region-device changes, so acquisition metrics cannot be reported until the definition is fixed.

## Business problem

Leadership needed to know whether the app was growing, whether users were transacting more or less intensely, where reliability problems concentrated, and what engagement to expect next. The risk was reporting install growth, acquisition funnel, or campaign returns from a field whose behaviour contradicted its own definition.

## Data and grain

- **Period:** 1 June – 31 August 2023
- **Grain:** one row per date × region × device
- **Volume:** 920 rows = 92 dates × 5 regions × 2 devices
- **Regions:** APAC, Canada, EMEA, LATAM, US; **devices:** Android and iOS

Daily active users (DAU) sums assume region/device counts are mutually exclusive, as supplied. No session denominator was provided, so crash rates cannot be calculated from crash counts alone.

## Tools

- **Python:** data validation, KPI calculation, correlation and forecast modelling
- **Excel:** analytical workbook with reconciled aggregates
- **Tableau:** regional engagement and reliability dashboard views

## Method and definitions

- Validated the installation field for monotonicity before using it: a cumulative count should never decrease.
- Defined engagement intensity as transactions per active user-day, so audience growth and per-user activity are reported separately.
- Compared June and August on a like-for-like monthly-average basis.
- Built a proposed relative engagement leaderboard score for regional comparison, explicitly not a validated business target; it rescales with filters.
- Selected the DAU forecast model (damped Holt) on rolling validation, then reported final holdout performance without switching models retroactively.

## Key findings

| Measure | Result | Denominator / definition |
| --- | ---: | --- |
| Average DAU | 28,885 | Mean daily active users, Jun–Aug 2023 |
| Recorded transactions | 1,390,660 | All regions and devices, Jun–Aug 2023 |
| Transactions per active user-day | 0.5233 | Transactions ÷ active user-days |
| August average DAU vs June | +7.01% | Monthly average DAU |
| Transactions per user-day, Jun → Aug | 0.5643 → 0.5046 (−10.58%) | Engagement intensity |
| LATAM share of crash events | 43.0% | 49,746 of 115,774 recorded crash events |
| Negative installation-count changes | 458 of 910 (50.33%) | Region-device day-to-day changes |
| Forecast holdout MAPE | 18.28% | Damped Holt, final holdout; MAE 4,876 |

- Growth in audience, weaker intensity: August average DAU rose 7.01% versus June, but transactions per active user-day fell 10.58%, so more users each did less.
- The US leads volume and the proposed relative engagement score. LATAM accounts for 43.0% of recorded crash events despite the smallest regional average DAU, making it the reliability investigation priority. iOS recorded 69,308 crashes versus Android 46,466, but without a session denominator these are counts, not crash rates.
- Measurement blocker: 458 of 910 changes in the supposedly cumulative installation count were negative. New-install growth, acquisition funnel, CAC, GMV, revenue, and campaign ROI therefore cannot be defensibly calculated from this data.
- DAU and transactions correlate descriptively (r = 0.781); this does not establish that adding users causes proportional transactions, especially while intensity is falling.
- The damped Holt forecast was selected on rolling validation. Final holdout MAPE was 18.28%; a simple exponential smoothing model was slightly better on the final holdout, but model selection was not changed retroactively. Forward DAU means are low-confidence planning context, not commitments.

## Dashboard

![VendBridge dashboard view 1, adoption and engagement](VendBridge_View_1_Updated.png)

![VendBridge dashboard view 2, reliability and regions](VendBridge_View_2_Updated.png)

![VendBridge dashboard view 3, DAU forecast](VendBridge_View_3_Updated.png)

![VendBridge dashboard view 4, measurement and data quality](VendBridge_View_4_Updated.png)

The dashboard surfaces the installation-count warning alongside average DAU and recorded transactions, so the measurement blocker is visible before any acquisition claim can be made.

## Recommendations

1. **Fix the installation definition first:** confirm whether the field is cumulative installs, active installs, or a reporting artefact, then backfill a corrected series before reporting acquisition.
2. **Investigate LATAM reliability:** prioritise crash reproduction and device/OS breakdowns in LATAM, and add a session denominator so crash rates replace raw counts.
3. **Address engagement intensity:** test onboarding and transaction-flow changes with comparison groups, tracking transactions per active user-day as the guardrail metric, not DAU alone.
4. **Use the forecast as context only:** plan capacity around wide intervals and re-validate once the installation and session definitions are repaired.

## Limitations and what was not claimed

- No new-install growth, acquisition funnel, CAC, GMV, revenue, or campaign ROI: the installation field fails its own definition.
- Crash figures are event counts and shares, not rates; no session or user denominator was supplied.
- Correlations are descriptive only; no causal claims about regions, devices, or campaigns.
- The engagement leaderboard is a proposed relative score, not a validated target, and rescales with filters.
- Forecast accuracy is modest (18.28% holdout MAPE) and intervals are wide; no precise DAU commitment is claimed.

## Definitions used

| Term | Definition in this project |
| --- | --- |
| DAU | Daily active users, summed across regions/devices as supplied |
| Transactions per active user-day | Recorded transactions divided by active user-days |
| Installation count | Supplied field labelled cumulative; fails monotonicity checks |
| Crash share | Region crash events divided by all recorded crash events |
| Engagement score | Proposed relative regional score; not a validated target |

## Data-quality checks

- Grain reconciliation: 92 dates × 5 regions × 2 devices = 920 rows.
- Monotonicity audit of the installation count, which produced the 458/910 negative-change blocker.
- Monthly like-for-like comparison for DAU and intensity, with denominators stated.
- Forecast model selection on rolling validation, holdout reported once, no retroactive switching.
- Every rate reported with its denominator, so count-versus-rate confusion is visible.

## Deliverables

- Python analysis with validation, KPI, and forecast code.
- Excel analytical workbook with reconciled aggregates.
- Tableau dashboard views for engagement and reliability by region and device.
- Business insights report with methods, findings, and limitations.

## How to read these results

Read DAU growth and engagement intensity as two separate stories: the audience grew while each user transacted less. Read installation figures as diagnostics only until the definition is repaired, and crash shares as investigation priorities, not failure rates.

## About the analyst

Jerry Olatoyan is a Calgary-based Data Analyst working in business intelligence, data quality, and CRM data operations.

- Portfolio: https://muse.ai/s/portfolio-site-draft-xyy6xsxt8xqsxwxdxe/JoCuYwDDkEH7FG0NFGWdayDLFXtpympDScpN1r6nqTI
- LinkedIn: https://www.linkedin.com/in/jerry-olatoyan/
