# 🔄 MLOps, Out-of-Time Logging & Continuous Feedback

Midgley maintains persistent prediction tracking and automated model performance self-evaluation to ensure quantitative estimators adapt to shifting market regimes over time.

---

## 1. MLOps Prediction Logging (src/prediction_logger.py)

* **Out-of-Time Target Calculation:** Every daily run calculates a target evaluation date using business trading days via `pd.bdate_range(start=base_dt, periods=h_days + 1)[-1]` (e.g., run date Monday 2026-08-24 with $h=5$ business days $\rightarrow$ target date Monday 2026-08-31, strictly excluding weekend non-trading days, Issue #380).
* **Persistent Ledger (`data/prediction_history.csv`):** Stores timestamped out-of-time forecasts across all 8 modeled national and metro regions with `run_type` segregation (`LIVE_PROSPECTIVE` vs `RETROSPECTIVE_BACKTEST`, Issue #357).
* **Concurrency Locking & Lost-Update Remediation (Issue #459):** All prediction logging and actuals backfilling operations acquire cross-platform advisory file locks (`file_lock()`) with strict `TimeoutError` raising on timeout. Backfill updates merge evaluated rows by unique `forecast_id` directly against the latest on-disk DataFrame, preventing lost updates from concurrent logging runs.
* **Ground-Truth Backfilling:** As target dates mature, `backfill_actual_prices_and_evaluate()` queries live market settlement prices from `yfinance` for wholesale RBOB futures (`RB=F`) and official observed U.S. EIA weekly retail series by PADD/State (`src/eia_retail_feed.py`, Issue #403) for regional metro pump prices, methodologically distinguishing observed retail ground truth from proxy margin reconstructions (Issue #380).
* **Dynamic Model Version Resolution (Issue #303):** Dynamically binds model tag prefixes to `src.version.get_model_version()` (e.g., `resolve_model_tag(region, model_type)` -> `v1.6-Ipatieff-TulsaOK-Ridge`), eliminating brittle hardcoded version strings across regional runners and prediction logs.
* **Discrete Multi-Horizon Step-Ahead Training & Backfilling (Issue #314 - v0.6.6):** Trains un-interpolated, discrete 1D, 2D, 3D, 4D, and 5D step-ahead estimators via `train_multi_horizon_models()` and backfills historical out-of-time test split predictions via `backfill_new_region_history(..., forecast_horizon_days=h)` into `data/prediction_history.csv` with horizon-aware deduplication.
* **Model Hierarchy Promotion Audit & Fail-Closed Gate (Issues #362, #455):** Aligns evaluation splits strictly with `prepare_chronological_splits()` (`X_test`, `y_test`) and enforces a fail-closed gate (`FAILED_UNAVAILABLE`) if authentic market datasets are missing, prohibiting silent fallback to synthetic data without the explicit `--simulation-mode` flag.

### 1.1 Realized-vs-Predicted Rolling Scoreboard Engine (Issue #209)
* **Rolling Evaluation Windows & Forecast Horizons:** Computes rolling 30-day, 60-day, 90-day, and all-time accuracy metrics across discrete forecast horizons (1-day, 2-day, 3-day, 4-day, 5-day out-of-time projections) via `compute_rolling_scoreboard_metrics` and `compute_horizon_scoreboard_breakdown`:
  - **Mean Absolute Error (MAE)**: $\text{MAE} = \frac{1}{N} \sum |y - \hat{y}|$
  - **Root Mean Squared Error (RMSE)**: $\text{RMSE} = \sqrt{\frac{1}{N} \sum (y - \hat{y})^2}$
  - **Mean Absolute Percentage Error (MAPE)**: $\text{MAPE} = \frac{1}{N} \sum \left|\frac{y - \hat{y}}{y}\right| \times 100$
  - **Directional Hit Rate (%)**: Percentage of correct trend direction calls (UP vs DOWN).
  - **Naive Persistence Baseline Comparison**: Computes MAE of trivial persistence ($\hat{y}_{t+h} = y_t$).
  - **Model MAE Uplift (%)**: $\text{Uplift}_{\text{MAE}} = \frac{\text{MAE}_{\text{naive}} - \text{MAE}_{\text{model}}}{\text{MAE}_{\text{naive}}} \times 100$.
* **REST API Endpoint:** `GET /api/v1/forecast/scoreboard?locale=...&window=30&horizon=5` (returns `summary`, `horizon_breakdown`, `regional_breakdown`, and `recent_evaluations`).
* **Public Dashboard Integration:** Interactive KPI Cards, Forecast Horizon Accuracy Breakdown Matrix, Regional Accuracy Matrix, and Recent Completed Forecast Ledger with Horizon column embedded in `docs/index.html`.

### 1.2 Cloud Relational Database Synchronization (`sync_predictions_to_cloud()`, Issues #82, #301, #302)
* **Supported Cloud Relational Backends**:
  - **Turso Edge SQLite**: HTTPS `/v2/pipeline` REST JSON payloads via `TURSO_DATABASE_URL` & `TURSO_AUTH_TOKEN`. Normalizes `turso://` and `libsql://` URI schemes to `https://` automatically (Issue #301).
  - **Cloudflare D1 Edge Workers**: Dedicated batch synchronization endpoint `POST /api/v1/sync/predictions` in `workers/cache_worker.ts` executing atomic `env.DB.batch()` statements with automated table provisioning (Issue #302). Standalone D1 migrations are provisioned via `scripts/init_d1_schema.sql`.
  - **Neon Serverless Postgres**: HTTP / Postgres connection URL support (`NEON_DATABASE_URL` / `POSTGRES_URL`).
* **Automated Table Schema Management**: Automatically executes `CREATE TABLE IF NOT EXISTS prediction_history (...)` DDL statements and record upserts.
* **100% Offline Fallback**: Operates defensively in background try/except blocks so local CSV logging (`data/prediction_history.csv`) remains fully functional with zero downtime when offline or when cloud credentials are empty. HTTP error bodies are extracted and logged on non-200 responses to streamline debugging.
* **REST API Status & Manual Sync Endpoints**:
  - `POST /api/v1/forecast/cloud-sync`: Manually triggers out-of-time prediction history cloud synchronization.
  - `GET /api/v1/forecast/cloud-status`: Returns active cloud database sync providers, primary store, fallback store, and total local record counts.

---

## 2. Automated Saturday Performance Review Workflow
* **Workflow File:** `.github/workflows/weekly_model_review.yml`
* **Schedule:** Executes automatically every **Saturday at 08:12 AM Central / 13:12 UTC** (`12 13 * * 6`, Issues #378, #380).
* **Rolling Error Metrics:** Evaluates rolling MAE (Mean Absolute Error), RMSE (Root Mean Squared Error), and Directional Hit Rates across 30-day, 60-day, and 90-day evaluation windows.

### 2.1 Vectorize Hindsight Episodic Memory & Qualitative Post-Mortems (Issue #230)
* **Modules:** `src/agent_memory.py` & `src/hindsight_client.py`
* **Retain-Recall-Reflect Triad:** Stores resolved forecast experiences, performs zero-LLM analogy recall, and synthesizes qualitative post-mortems for Saturday weekly model reviews.
* **Proactive Scale-to-Zero Warmup:** Step 0 non-blocking background initialization thread in `run_all.py` wakes Cloud Run scale-to-zero containers (`midgley-hindsight`) concurrently with feature ingestion.
* **Socket Resilience & Retries:** 30.0s configurable socket timeout (`HINDSIGHT_TIMEOUT`) with 2-attempt retries and exponential backoff on HTTP read timeouts or connection resets.
* **Zero-Data-Loss Pending Memory Reconciliation Ledger:** Dual-state SQLite tracking (`cloud_synced` column). Automatically drains queued local experiences to remote pgvector via `sync_pending_memories()` whenever connection is active.
* **Zero-Cost SQLite FTS5 Fallback:** Automatically falls back to local SQLite FTS5 index (`data/agent_memory.sqlite`) with BM25 ranking when offline or unconfigured ($0 paid cost).
* **Dynamic Anomaly Retention & Historical Reconciliation (Issue #557):** In `src/prediction_logger.py` (`backfill_actual_prices_and_evaluate()`), memory retention directly evaluates newly backfilled rows (`evaluated_rows_indices`) rather than sampling static DataFrame tails. Provides automated and manual historical reconciliation via `AgentMemoryManager.reconcile_unretained_prediction_anomalies()` and `scripts/reconcile_hindsight_memory.py` to ensure continuous episodic memory capture.

---

## 3. GitHub Issue Self-Review & Issue Reporter
* **Module:** `src/weekly_issue_reporter.py`
* **Automated Self-Review:** Fetches all open GitHub issues on `KoshiirRa/midgley` via GitHub REST API / `gh` CLI.
* **LLM Impact Evaluation:** Evaluates each issue's potential modeling impact using Gemini 3.8 Flash (with domain-specific fallback), ranks issues, and selects the top issue expected to yield the largest accuracy improvement.

---

## 4. Automated Developer Catalog Monitor
* **Module:** `src/catalog_monitor.py` | **State Ledger:** `data/catalog_monitors_state.json`
* **Catalog Indexes Monitored:** Tracks 10 major public developer lists (`public-apis`, `free-for-dev`, `freestuff.dev`, `free-for-life`, `awesome`, `awesome-selfhosted`, `awesome-quant`, `awesome-python`, `awesome-nodejs`, `api-mega-list`).
* **Automated Feature Requests:** Evaluates newly added catalog tools with Gemini 3.8 Flash and automatically files GitHub Feature Request issues for tools scoring $\ge 7.0/10.0$.

---

## 5. Automated arXiv Research Paper Monitor
* **Module:** `src/arxiv_monitor.py`
* **Query Scope:** Scrapes `export.arxiv.org/api/query` for recent preprints in quantitative finance, econometrics, and energy forecasting within the 7-day review window.
* **Outputs:** Formats abstracts and PDF links into weekly review reports for automated model recalibration.

---

## 6. Automated CORE Open-Access Research Paper Monitor (Issue #53)
* **Module:** `src/core_monitor.py`
* **Query Scope:** Queries `https://api.core.ac.uk/v3/search/works` for recent open-access research papers on energy commodity forecasting, refining rack margins, oil market volatility, and machine learning time-series literature within the 7-day review window.
* **Outputs:** Formats titles, authors, DOIs, PDF links, and abstract snippets into weekly review reports alongside arXiv preprints.

---

## 7. Quantitative Feature Leakage & Factor Decay Auditor (src/feature_auditor.py, Issue #146)
* **Modules:** `src/feature_auditor.py` & `scripts/audit_feature_leakage.py`
* **Point-in-Time Temporal Leakage Detection:** Computes lead/lag cross-correlations ($(f_t, y_{t+k})$ vs $(f_t, y_{t-k})$) across EIA, FRED, NOAA, USDA, and futures series to detect unphysical future returns leakage ($|r| > 0.50$) or inverted lead anomalies.
* **Multi-Horizon Factor IC & Decay Half-Life Analysis:** Evaluates Pearson IC, Spearman Rank IC, and IC Information Ratio across forward horizons $H \in \{1, 3, 5, 10, 14, 20\}\text{ days}$, fitting empirical exponential decay half-lives ($t_{1/2} = -\frac{\ln 2}{\lambda}$) to validate qualitative event shock decay priors.
* **Combinatorial Symmetric Cross-Validation (CSCV) & Overfitting Inference:** Computes Probability of Backtest Overfitting (PBO) and Deflated Sharpe Ratios (DSR / PSR) adjusting for multiple testing.
* **CLI Utility:**
  ```bash
  python3 scripts/audit_feature_leakage.py --region Tulsa_OK --horizons 1,3,5,10,14,20 --output data/feature_audit_report.json
  ```
* **Weekly Review Integration:** Feature leakage pass rates and PBO percentages are automatically embedded into Saturday weekly review issues.

---

## 8. Weights & Biases (W&B) Experiment Tracking & Validation Loss (Issue #80)
* **Module:** `src/wandb_logger.py` | **Dashboard:** [wandb.ai/midgley-gas-forecasting](https://wandb.ai)
* **Experiment Runs & Validation Curves:** Logs quantitative model training runs, hyperparameter sweeps (Ridge $\alpha$, XGBoost max_depth/learning_rate), rolling 30d/60d/90d validation loss curves, and backtest risk metrics (Sharpe, Sortino, Max Drawdown).
* **Feature Importance Artifacts:** Automatically records feature importance tables and SHAP attribution breakdowns as W&B Artifacts.
* **Weekly Review Integration:** Logs rolling degradation tables and out-of-time hit rates during automated weekly Saturday review runs, embedding active W&B run URLs in GitHub issue reports.
* **Zero-Cost Soft Dependency:** Runs in `offline` mode or no-ops silently if `WANDB_API_KEY` is not present, guaranteeing 0 infrastructure cost and offline test resiliency.



---

## 9. Healthchecks.io Pipeline Heartbeats & Dead-Man's Snitch Monitoring (Issue #98)
* **Module:** `src/healthcheck_monitor.py`
* **Primary Role:** Monitors scheduled daily forecasting and Saturday weekly review executions, dispatching `/start`, `/0` (with execution duration/logs), and `/fail` pings to Healthchecks.io endpoints.

---

## 10. Open Source AI Radar Automated Model Discovery (Issue #187)
* **Module:** `src/data_ingestion.py` & `src/api_server.py`
* **Primary Role:** Ingests state-of-the-art open-weights LLMs/SLMs and benchmark capability scores via `GET /api/v1/system/radar` and embeds capability tracking sections in Saturday weekly review issues.

---

## 11. Sapient PRAXIST Autonomous Energy Research Engine (Issue #188)
* **Module:** `src/praxist_engine.py`
* **Primary Role:** Enables autonomous formulation, backtesting, and statistical validation of empirical feature hypotheses ($p < 0.05$) and hyperparameter sweeps, synthesizing research findings into Saturday weekly model reviews.


---

## 5. Intraday Anomaly Revision Alerts & Discord Gateway (Issue #234)
* **Real-Time Notification Dispatcher (`src/discord_notifier.py`):** Formats and sends non-blocking Discord Embed alerts on intraday forecast revisions.
* **Multi-Environment Telemetry:** Distinguishes between production GitHub Actions runs (`[PRODUCTION]`) and local dev-vm testing (`[DEVELOPMENT]`).
* **Catalyst Context:** Delivers full shock telemetry (headline prose, ingestion source, target metro hubs, factor scores, and Wayback Machine archive links) directly to team Discord channels.

---

## 12. System Telemetry & Connector Health Audit Engine (Issue #237)
* **Modules:** `src/connector_telemetry.py`, `src/fallback_telemetry.py`, `src/dashboard_generator.py`
* **7-Day Connector Health Audit:** Computes rolling 7-day health summaries across zero-cost open data feeds (EIA, FRED, USDA, NOAA, AAA, Socrata, USGS), auditing request volumes, error counts, failure rate %, latency, and cache freshness.
* **Zero-Cost LLM Fallback & Dollar Savings Accounting:** Tracks basic tier request routing and offline lexicon executions, recording cumulative spared LLM tokens and dollar savings in `data/fallback_telemetry.json` and rendering on `docs/telemetry.html`.

---

## 13. Model Learning & Longitudinal Adaptation Tracking Suite (Issue #255)
* **Modules:** `src/learning_tracker.py`, `MODEL_LEARNING.md`, `docs/telemetry.html`
* **Longitudinal Learning Curves:** Computes rolling 30-day $\text{MAE}_{\text{model}}$, $\text{MAE}_{\text{naive}}$, Model Uplift %, and LLM Win Rate % across 230+ days of project history.
* **Multi-Window Performance Horizons:** Aggregates empirical statistics across 7-Day, 14-Day, 30-Day, 90-Day, and All-Time evaluation windows.
* **Auto-Generated Learning Journal (`MODEL_LEARNING.md`):** Persistent Markdown ledger recording multi-window scoreboards, PRAXIST parameter evolutions, and categorized episodic reflections.
* **Interactive Web Dashboard Section:** Embedded Chart.js time-series plots and multi-window scoreboards in `docs/telemetry.html`.


---

## 📊 Dynamic Multi-Region Weights & Biases Telemetry (Issue #372)

The weekly audit and continuous feedback loop dynamically iterates across all active metropolitan calibration hubs (`Tulsa_OK`, `Newark_NJ`, `Cincinnati_OH`, `Greenville_NC`, `Charlotte_NC`, `Oakland_CA`, `Port_St_Lucie_FL`, and regional diesel engines) to log:
1. Individual regional error curves and hit rates (`regions/<locale>_mae`, `regions/<locale>_hit_rate_pct`).
2. An interactive, unified W&B Table (`audit/regional_performance_table`) summarizing display names, MAE, RMSE, directional hit rate, and sample size across all markets.

---

## 🛡️ MLOps Ground Truth Integrity & Production History Cleansing (Issues #391, #392, #399)

* **Elimination of Synthetic Ground-Truth Fabrication (Issue #391):** Historical regional actual prices are resolved exclusively from official observed weekly EIA retail series via `EIARetailFeed` (`src/eia_retail_feed.py`), eliminating synthetic offset additions (`RB=F + $0.55`, `RB=F + $2.05`).
* **Unbiased Missing Evaluation Gating (Issue #392):** Unmapped regional hubs or unavailable evaluation dates are preserved as unobserved (`np.nan`) rather than triggering identity fallbacks (`margin_offset = base_price - raw_actual`) that synthetically force `actual_direction = UP`.
* **Economic Plausibility Validation Guards (Issue #399):** `validate_price_plausibility()` strictly validates retail gasoline prices within $[\$1.00, \$10.00]/\text{gal}$ and wholesale futures within $[\$0.50, \$7.00]/\text{gal}$.
* **Production History Cleansing Routine (Issue #399):** `cleanse_prediction_history()` purges test fixture entries (`Test_Region`, `Test_*`) and corrupted rows from `data/prediction_history.csv`.
* **Disk-Backed Actuals Cache (Issue #399):** yfinance futures series downloads are cached in `data/rbob_actuals_cache.json` to prevent repeated network queries during backfill execution.

### Headline Arena Multi-Asset Calibration Tracking (Issues #408, #410, #418)
Midgley benchmarks continuous probability distributions across 4 major macroeconomic commodity and currency assets:
1. **RBOB Gasoline (`RB`):** $\pm0.30\%$ dead zone, settlement against NYMEX prompt close.
2. **Cushing WTI Crude (`CL`):** $\pm0.20\%$ dead zone, settlement against NYMEX prompt close.
3. **Henry Hub Natural Gas (`NG`):** $\pm0.50\%$ dead zone, settlement against NYMEX prompt close.
4. **US Dollar Index (`DXY`):** $\pm0.20\%$ dead zone, settlement against ICE DXY close.

Submissions are scored via CRPS and multi-category Brier score matrices, providing third-party verification of probabilistic calibration.

---

## 4. Horizon-Calibrated Prediction Intervals & Conformal Methods (Issue #358)

Midgley replaces symmetric Gaussian approximations with horizon-segmented empirical residual distributions and distribution-free split conformal prediction intervals:

* **Discrete Horizon Residual Segmentation:** `compute_regional_residual_std()` segments out-of-sample prediction residuals by discrete forecast horizon ($h \in [1..5]$) and regional market, eliminating pooled horizon variance distortions and ensuring uncertainty intervals expand monotonically with multi-day forecasting horizons.
* **Split Conformal Prediction Intervals:** `compute_conformal_prediction_intervals()` calculates nonconformity scores $s_i = |y_i - \hat{y}_i|$ across calibration partitions to guarantee finite-sample $(1 - \alpha)$ distribution-free prediction coverage without normality assumptions.
* **Interval Quality Metrics:** `evaluate_prediction_interval_quality()` continuously reports nominal coverage, empirical coverage percentage ($[90\%, 98\%]$ target on 95% intervals), mean interval width (\$/gal), and pinball quantile loss across out-of-time evaluation runs.

