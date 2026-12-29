# Atlas AI — Intelligent Business Analytics

Atlas is a browser-local decision-support dashboard for sales data. Import actual transaction data exported from an Excel workbook as UTF-8 CSV, explore categories and recent trends, forecast future sales, investigate flagged observations, and download an evidence-oriented CSV report. There is no backend, subscription, API key, or external data upload. The Persian UI is responsive and RTL.

## Run
Open `atlas-demo.html` in a modern browser or serve its directory with any static web server. The UI starts with a clearly labelled, deterministic fictional dataset (84 consecutive days, 336 rows, four categories). The optional portfolio font is loaded locally when present; system fonts otherwise. 

## Import
CSV or TSV, comma/semicolon/tab delimiters; date and revenue columns required, category optional and mappable. Dates use Gregorian `YYYY-MM-DD` (Persian digits accepted); amounts must be numeric in one consistent currency. Negative amounts are preserved as returns. The import validates the entire file and refuses invalid rows rather than silently discarding them. Dates missing between observations are never assumed to be zero. Limits: 5 MB / 10,000 rows. Download the template from the import panel. No data is sent anywhere or stored after closing the page.

## Architecture & evaluation
- **Isolation Forest**: 48 seeded isolation trees, random feature and threshold splits, subsamples up to 128, normalized path-length score. Features are signed log transaction amount and robust within-category deviation (median and MAD scale). Flagged rows also require magnitude of robust deviation ≥2.5. At least 12 total eligible records and five/category; scores are not fraud probabilities. The details show the original amount, group median and score. Sensitivity can be adjusted.
- **Forecasting**: four candidates (last level, seven-day mean, weekly seasonality, least-squares trend) evaluated on a chronological 7–14-day holdout using mean absolute error. Select the lowest holdout MAE; refit on all observed days. Nonnegative histories have nonnegative forecasts. Reject insufficient (<21 days) or gapped histories. Compare MAE to a seven-day mean baseline, report model and observed error, and warn on high relative error. No causal claim or guaranteed forecast interval.
- **Category analysis**: sum and share of observed sales, compare the two most recent 14-day calendar windows when history covers the required time. Divergence suggests investigation, not a causal explanation.
- **Export**: source observations, review flags, forecast, model and test MAE; spreadsheet formula-like text is escaped.

### Tests
`node test-engine.cjs` runs 13 deterministic unit/smoke tests with Node.js. The fictional sample detects all three injected anomaly values; its sample forecast MAE is 2,067,143 vs mean baseline 2,208,776 (synthetic only, not a performance promise). `node test-ui.cjs` is an optional browser end-to-end harness requiring Playwright and a working Chromium executable. Tests cover import validation, forecast guards, deterministic anomaly detection, safe CSV output and script compilation. This app is a portfolio prototype and decision-support tool; investigate flagged data and validate your own forecasts before operational decisions.
