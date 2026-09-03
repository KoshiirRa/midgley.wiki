# 🔄 MLOps, Out-of-Time Logging & Continuous Feedback

Midgley maintains persistent prediction tracking and automated model performance self-evaluation to ensure quantitative estimators adapt to shifting market regimes over time.

---

## 1. MLOps Prediction Logging (src/prediction_logger.py)

* **Out-of-Time Target Calculation:** Every daily run calculates a target evaluation date as un_date + 5 days (e.g. run date 2026-08-24 -> target date 2026-08-29).
* **Persistent Ledger (data/prediction_history.csv):** Stores timestamped out-of-time forecasts across all 8 modeled national and metro regions.
* **Ground-Truth Backfilling:** As target dates mature, ackfill_actual_prices_and_evaluate() queries live market settlement prices from yfinance and fills in actual market prices alongside recorded predictions.

### 1.1 Realized-vs-Predicted Rolling Scoreboard Engine
* **Rolling Evaluation Windows:** Computes rolling 30-day, 60-day, 90-day, and all-time accuracy metrics (compute_rolling_scoreboard_metrics):
  - **Mean Absolute Error (MAE)**: $\text{MAE} = \frac{1}{N} \sum |y - \hat{y}|$
  - **Root Mean Squared Error (RMSE)**: $\text{RMSE} = \sqrt{\frac{1}{N} \sum (y - \hat{y})^2}$
  - **Mean Absolute Percentage Error (MAPE)**: $\text{MAPE} = \frac{1}{N} \sum \left|\frac{y - \hat{y}}{y}\right| \times 100$
  - **Directional Hit Rate (%)**: Percentage of correct trend direction calls (UP vs DOWN).
  - **Naive Persistence Baseline Comparison**: Computes MAE of trivial persistence ($\hat{y}_{t+5} = y_t$).
  - **Model MAE Uplift (%)**: $\text{Uplift}_{\text{MAE}} = \frac{\text{MAE}_{\text{naive}} - \text{MAE}_{\text{model}}}{\text{MAE}_{\text{naive}}} \times 100$.
* **REST API Endpoint:** GET /api/v1/forecast/scoreboard?locale=...&window=30
* **Public Dashboard Integration:** Interactive KPI Cards, Regional Accuracy Matrix, and Recent Completed Forecast Ledger embedded in docs/index.html.

---

## 2. Automated Saturday Performance Review Workflow
* **Workflow File:** .github/workflows/weekly_model_review.yml
* **Schedule:** Executes automatically every **Saturday at 08:00 AM Central / 13:00 UTC**.
* **Rolling Error Metrics:** Evaluates rolling MAE (Mean Absolute Error), RMSE (Root Mean Squared Error), and Directional Hit Rates across 30-day, 60-day, and 90-day evaluation windows.

---

## 3. GitHub Issue Self-Review & Issue Reporter
* **Module:** src/weekly_issue_reporter.py
* **Automated Self-Review:** Fetches all open GitHub issues on KoshiirRa/midgley via GitHub REST API / gh CLI.
* **LLM Impact Evaluation:** Evaluates each issue's potential modeling impact using Gemini 2.5 Flash (with domain-specific fallback), ranks issues, and selects the top issue expected to yield the largest accuracy improvement.

---

## 4. Automated Developer Catalog Monitor
* **Module:** src/catalog_monitor.py | **State Ledger:** data/catalog_monitors_state.json
* **Catalog Indexes Monitored:** Tracks 6 major public developer lists (public-apis, ree-for-dev, reestuff.dev, ree-for-life, wesome, wesome-selfhosted).
* **Automated Feature Requests:** Evaluates newly added catalog tools with Gemini 2.5 Flash and automatically files GitHub Feature Request issues for tools scoring $\ge 7.0/10.0$.

---

## 5. Automated arXiv Research Paper Monitor
* **Module:** src/arxiv_monitor.py
* **Query Scope:** Scrapes xport.arxiv.org/api/query for recent preprints in quantitative finance, econometrics, and energy forecasting within the 7-day review window.
* **Outputs:** Formats abstracts and PDF links into weekly review reports for automated model recalibration.
