# 🤖 Multi-Agent Architecture Specifications

The Midgley forecasting system operates an ensemble of 8 specialized, loosely coupled agents that extract qualitative event signals, decay impact vectors over time, forecast base commodity futures, calibrate to localized retail metro regions, simulate counterfactual shocks, log out-of-time predictions, evaluate model errors, and render public web dashboards.

---

## 1. Event, Weather & Social Media Extraction Agent

* **DefusedXML Remote Feed Hardening (`defusedxml` - Issue #351):** All unauthenticated upstream XML feeds (arXiv, BSEE, EDGAR 8-K, NHC, RSS syndication) are parsed using `defusedxml.ElementTree` to defuse Billion Laughs and XML entity expansion exploits.

* **Modules:** `src/event_analyzer.py`, `src/firecrawl_scraper.py`, `src/finlight_feed.py`, `src/key_movers_feed.py`, `src/noaa_weather.py`, `src/nhc_hurricane.py`, `src/bsee_shutins.py`, `src/usace_locks.py`, `src/geopolitical_feeds.py`, `src/executive_social_feed.py`, `src/bts_transportation.py, src/alternative_data_feeds.py`, `src/data_ingestion.py`
* **Primary Role:** Converts raw, unstructured financial headlines, market key movers (`src/key_movers_feed.py`), NOAA weather alerts, NOAA NHC Hurricane advisories, BSEE offshore Gulf platform shut-ins, SEC EDGAR 8-K refinery operator operational disruption disclosures, EIA-930 hourly grid stress & diurnal load modeling, expanded EIA weekly petroleum balance & PADD inventory series, USDA biofuel & RIN D6 offset pricing, EIA state/metro retail gasoline surveys, FERC Form 6 PPI-indexed pipeline tariffs, USACE LPMS Ohio River streamflow lock delays, global maritime chokepoints and inland waterway draft/shipping constraints, executive social media posts, options volatility (Cboe OVX), Baker Hughes drilling rig counts, and U.S. BTS Freight Transportation Index (TSI) & Truck Tonnage (BTSTransportationConnector, Issue #74) into structured numerical impact vectors with bitemporal vintage persistence (`data/*_vintages.json`).
* **LLM Engine:** Google Gemini 2.5 Flash (`google-genai` SDK) with multi-provider failover (OpenAI `gpt-4o-mini` / Anthropic `claude-3-5-haiku`), `ZeroCostProviderHook` (Kaggle GPU Open-Source LLM hook readiness for Issue #102), and a 100% offline rule-based NLP lexicon fallback.
* **Batch Extraction Itemized Fallback (Issue #334):** `extract_batch_event_features_llm()` validates structured output counts against requested batches. If a size mismatch (`len(parsed_list) != len(uncached)`) or JSON parsing failure occurs, it executes itemized single-headline extractions across the LLM cascade before defaulting to the offline lexicon.
* **Basic Tier Zero-Cost API Routing (Issue #196):** Requests authenticated with `basic` API tier keys automatically bypass paid Cloud LLMs, routing through `ZeroCostProviderHook` ($0 paid token spend) and logging token savings to `data/fallback_telemetry.json`.
* **Quota Safety Valve:** `src/finlight_feed.py` enforces a persistent 150 call/month safety cap ledger at `data/finlight_quota.json` (with a 10 call/day burst limit) out of the 250 free tier API allowance.
* **Intraday Anomaly Gate & Cloudflare Queues Buffer:** Fast-path regex trigger gate evaluating headline shock intensity (**|overall_price_pressure| >= 0.40** or **supply_disruption >= 0.50**). Enforces contextual energy validation on generic tariff mentions while strictly excluding non-energy macro trade policy and agricultural cooking oils (`canola`, `cooking oil`, `palm oil`, `olive oil`, `soybean oil`). Integrated with Cloudflare Queues (`intraday-event-queue` producer/consumer with DLQ `intraday-event-dlq` - Issue #194) to buffer high-frequency headline bursts and incoming webhooks asynchronously before origin execution.
* **Edge & Origin 24-Hour Deduplication Engine (Issue #239):** Integrates global Cloudflare D1 edge deduplication (`seen_rss_headlines` in `midgley-cache-d1` with 24h TTL) and a 48-hour rolling evaluated ledger (`data/evaluated_headlines.json`) with publisher attribution normalization regex stripping syndication tags, eliminating repeated LLM scoring calls for routine or non-energy articles.
* **NOAA Weather & `wxs.us` Integration:** Ingests lightweight terminal endpoints from `t.wxs.us` to achieve 90%–95% token savings and 0-token deterministic SPC convective risk mapping (High: 1.0, Moderate: 0.8, Enhanced: 0.6, Slight: 0.4, Marginal: 0.2).
* **Self-Hosted ArchiveBox Client (`src/archive_service.py`, Issue #97):** Dispatches asynchronous web page snapshot captures to self-hosted ArchiveBox instances (`POST /api/v1/core/add/`) via non-blocking thread pools, with local markdown snapshot fallback (`data/archived_events_ledger.json` + `data/archives/`).

---

## 2. Exponential Memory Fusion Agent
* **Module:** `src/feature_engineering.py`
* **Primary Role:** Solves point-shock memory persistence by modeling event decay over 2–3 week horizons using dynamic category-specific half-life decay curves (`CATEGORY_HALF_LIVES_DAYS`).
* **Decay Function:**

$$
\text{Memory}_{t} = \text{Memory}_{t-1} \cdot e^{-\frac{\ln(2)}{t_{1/2}(\text{category})}} + \text{NewShock}_t
$$

* **Dynamic Half-Life Parameters ($t_{1/2}$):**
  - `supply_disruption` (structural physical outages, refinery fires, pipeline shut-ins, hurricane damage): **$t_{1/2} = 14.0\text{ days}$**
  - `geopolitical_risk` (Hormuz/Suez chokepoints, military conflict, sanctions): **$t_{1/2} = 7.0\text{ days}$**
  - `opec_action` (OPEC+ production quota policy shifts): **$t_{1/2} = 5.0\text{ days}$**
  - `demand_sentiment` (macroeconomic indicators, recession fears, driving season demand): **$t_{1/2} = 4.0\text{ days}$**
  - `overall_price_pressure` (executive social media posts, short-term news sentiment headlines): **$t_{1/2} = 2.5\text{ days}$** (retaining $1.42\times$ weekend open gap volatility multiplier)

---

## 3. Quantitative Forecasting Agent
* **Module:** `src/models.py`
* **Primary Role:** Fits regularized linear pipelines (`StandardScaler` + `Ridge(alpha=10.0)`), XGBoost regressors, and Multi-Model Stacking Ensemble Regressors on 80/20 chronological splits.
* **Stacking Ensemble & Quantile Uncertainty Bands (`build_stacking_ensemble_pipeline()`, `compute_quantile_uncertainty_bands()`) (Issue #170):** Combines Ridge ($\alpha=10.0$), ElasticNet ($\alpha=0.1$, $l_1=0.5$), RandomForest, and XGBoost with a `RidgeCV` meta-learner. Generates $P_{10}$ (downside risk), $P_{50}$ (median forecast), and $P_{90}$ (upside risk) quantile prediction bands.
* **Nixtla `NeuralForecast` Roadmap Specification (Issue #93 Pivot):** Issue #93 has been pivoted from unmaintained NeuralProphet (stagnant since v0.9.0 in June 2024) to **Nixtla `NeuralForecast`** (`N-BEATSx` / `NHITS` with `MQLoss`), providing PyTorch deep learning models with historical exogenous shock vector ingestion.
* **Benchmark Target:** National Wholesale RBOB Gasoline Futures (`RB=F`).
* **Naive Persistence & Benchmark Comparisons (`evaluate_baseline_comparisons()`) (Issue #43):** Evaluates out-of-time benchmarks for Naive Persistence ($\hat{y}_{t+5} = y_t$) and 5-Day Moving Average ($\hat{y}_{t+5} = \text{MA}_{5d}(y_t)$), calculating model MAE uplift percentage over trivial guesses ($\text{Uplift}_{\text{MAE}} = \frac{\text{MAE}_{\text{Persistence}} - \text{MAE}_{\text{Model}}}{\text{MAE}_{\text{Persistence}}} \times 100\%$).
* **Discrete Multi-Horizon Models & Inference Freshness (`train_multi_horizon_models()`, Issues #314 & #353):** Trains separate models across 1D to 5D horizons. Preserves unlabelled trailing rows in `labelled_df.attrs["unlabelled_inference_frame"]`, ensuring that all horizons evaluate contemporary $t=0$ features while training sets strictly enforce lookahead-safe label maturity ($t \le T-h$).
* **Directional Hit Rates (Model v1.4 "Dubbs" Finlight-LLM Out-of-Time Test):**
  - National Model: **60.79% Directional Accuracy** ($0.1069 MAE).
  - Tulsa Model: **58.15% Directional Accuracy** ($0.1331 MAE).
  - Cincinnati Model: **58.85% Directional Accuracy** ($0.1245 MAE).

---

## 4. Localized Metro Area Calibration Agents & GeoPandas Spatial Engine
* **Module Directory:** src/locations/ & src/spatial_refinery.py (Issue #95)
* **Primary Role:** Adjust base national wholesale RBOB forecasts to local retail pump pricing, regional rack margins, refinery dynamics, delivery hub logistics, state fuel tax differentials, and local weather/infrastructure alerts using GeoPandas spatial distance buffering.
* **GeoPandas Spatial Distance Buffering Engine (src/spatial_refinery.py):** Calculates spatial distance-decay factors (d) = \exp(-d / 150.0)$, multi-ring Web Mercator buffer polygons (25mi, 50mi, 100mi, 250mi, 500mi), capacity-scaled shock propagation factors, and spherical Haversine fallback.
* **Module Directory:** `src/locations/`
* **Primary Role:** Adjust base national wholesale RBOB forecasts to local retail pump pricing, regional rack margins, refinery dynamics, delivery hub logistics, state fuel tax differentials, and local weather/infrastructure alerts.
* **Locales Supported:**
  - `src/locations/tulsa/`: Tulsa, OK ($3.89/gal base) & Cushing WTI delivery hub.
  - `src/locations/newark/`: Newark, DE ($3.35/gal base), PBF Delaware City Refinery (180,000 bpd), C&D Canal Detour alerts (+$0.097/gal rack expansion), Big Stone Anchorage lightering.
  - `src/locations/cincinnati/`: Cincinnati, OH / Northern KY ($3.45/gal base), Ohio ($0.385) vs Kentucky ($0.260) tax gap ($0.125/gal gap), Marathon Catlettsburg Refinery (291,000 bpd), Mississippi River barge low-water bottlenecks.
  - `src/locations/greenville/`: Greenville, NC ($3.25/gal base), Colonial Pipeline Line 1/2 Selma/Apex breakout hubs, NC fuel tax ($0.404/gal), Tar River flooding alerts.
  - `src/locations/charlotte/`: Charlotte, NC ($3.28/gal base), Colonial Paw Creek Petroleum Hub, NC vs SC ($0.288) tax gap ($0.116/gal gap), Catawba River winter ice alerts.
  - `src/locations/port_st_lucie/`: Port St. Lucie, FL ($3.38/gal base), Port Everglades & Port Canaveral waterborne marine barge offloading (0 refineries / 0 pipelines in South FL), FL state/local tax ($0.384/gal), NOAA St. Lucie County hurricane & marine deluge alerts (FLZ147).
  - `src/locations/oakland/`: Oakland ($4.95/gal base) & SF Bay Area ($5.05/gal base), PADD 5 West Coast benchmark ($0.953/gal state tax/CARB burden), Chevron Richmond Refinery (245,000 bpd), Hayward Fault seismic risks, PG&E PSPS power shutoff blackout risks.

---

## 5. Synthesis, Seasonal Plausibility & Scenario Simulator Agent
* **Modules:** `src/scenario_engine.py`, `src/scenario_simulator.py`, `src/api_server.py`, `src/locations/<location>/main.py` (Issues #300 & #307)
* **Primary Role:** Evaluates counterfactual "What-If" market shocks across geopolitical, refining, weather, and executive social vectors with **dynamic seasonal, climatological, and regulatory plausibility gating**, and simulates cross-commodity equilibrium via a **4-persona deliberative market cohort** (`Agent_Refiner`, `Agent_Logistics`, `Agent_Consumer`, `Agent_Macro`).
* **MiroFish Multi-Agent Financial Simulation:** Single-round structured prompt consensus contract, Behavioral Divergence Index ($\sigma$) quantifying market sentiment dispersion, cross-commodity vectors (RBOB, ULSD HO, Regional Freight Basis), Tier 3 Deterministic Elasticity Matrix for 100% offline fallback ($0 cost), and automatic Mermaid decision graph exports.
* **Feature Toggle & Observability:** Configurable via `MIDGLEY_ENABLE_MULTI_AGENT_SIMULATION` (`0` default / `1` active) or `enable_cohort_simulation: bool` on API requests. Renders public dashboard status badge (`Multi-Agent Cohort: ON` vs `OFF`).
* **Plausibility Status Tiers:** `ACTIVE_THREAT` (1.0), `SEASONALLY_PLAUSIBLE` (0.70–0.90), `SEASONALLY_DORMANT` (0.10 with counterfactual warnings), `EVERGREEN` (0.80), and `PROSPECTIVE_FORWARD` (0.85).
* **Prospective Forward Precursor Synthesis:** Formulates predictive forward shock scenarios 1–14 days ahead of reality using leading precursor telemetry (NOAA NHC tropical wave tracks, NOAA SPC convective outlooks, USGS hydrological drought velocity $\frac{dQ}{dt}$, statutory CARB RVP countdowns).
* **API & MCP Surfaces:** Exposes `GET /api/v1/forecast/scenarios`, `POST /api/v1/forecast/simulate` (with plausibility and optional multi-agent deliberation metadata), and MCP tools `simulate_fuel_market_shock` and `list_market_shock_scenarios`.

---

## 6. MLOps Prediction Logging Agent
* **Module:** `src/prediction_logger.py`
* **Primary Role:** Maintains persistent 5-day out-of-time prediction history in `data/prediction_history.csv` with target dates calculated as `run_date + 5 days`. Automatically queries `yfinance` to backfill actual ground-truth market prices as target dates arrive.
* **Dynamic Model Version Resolution (Issue #303):** Dynamically binds model tag prefixes to `src.version.get_model_version()` (e.g., `resolve_model_tag(region, model_type)` -> `v1.6-Ipatieff-TulsaOK-Ridge`), eliminating brittle hardcoded version strings across regional runners and prediction logs.
* **Cloud Relational Sync & Edge Gateway (Issues #82, #301, #302):** Automatically synchronizes prediction history records to distributed cloud backends:
  - **Turso Edge SQLite:** HTTP REST `/v2/pipeline` with automated `turso://` / `libsql://` scheme normalization.
  - **Cloudflare D1:** Atomic batch execution via `POST /api/v1/sync/predictions` on `workers/cache_worker.ts`.
  - **Diagnostic Probing:** Active multi-tier reachability and latency health checks (`python3 -m src.lookup_cache --ping` / `GET /api/v1/system/cache-status?probe=true`).

---

## 7. Model Performance Review & Continuous Feedback Loop Agent
* **Modules:** `.github/workflows/weekly_model_review.yml`, `src/weekly_issue_reporter.py`, `src/scenario_engine.py`, `src/catalog_monitor.py`, `src/arxiv_monitor.py`
* **Primary Role:** Runs every Saturday morning at 08:00 AM Central / 13:00 UTC on GitHub Actions. Computes rolling MAE, RMSE, and Directional Hit Rates across 30-day, 60-day, and 90-day windows. Self-reviews open GitHub repository issues with Gemini 2.5 Flash, monitors 6 major developer catalog indexes, scrapes arXiv.org for quantitative preprints, and files diagnostic loss signals back into model recalibration.
* **Forward Plausibility Horizon Matrix & Stress Audit (Issue #300):** Evaluates upcoming 7–14 day seasonal inflection points, automatically executes synthetic stress tests on plausible and prospective scenarios across all 7 regional hubs + National RBOB, logs sensitivity metrics to W&B, and injects seasonal priority boosts into open GitHub issue rankings.

---

* **Healthchecks.io Pipeline Heartbeats (`src/healthcheck_monitor.py`, Issue #98):** Dispatches start, success, duration, and failure pings to dead-man's snitch endpoints across daily forecasting and Saturday review runs.
* **Open Source AI Radar Model Discovery (`src/data_ingestion.py`, Issue #187):** Ingests open-weights LLM/SLM releases, quantization benchmarks, and capability metrics via `GET /api/v1/system/radar`.
* **Sapient PRAXIST Research Harness (`src/praxist_engine.py`, Issue #188):** Programmatic research harness for formulating, backtesting, and statistically validating empirical feature hypotheses ($p < 0.05$).

---

## 8. Public Web Dashboard & Presentation Agent
* **Module:** `src/dashboard_generator.py`
* **Primary Role:** Builds responsive, multi-page web applications deployed to GitHub Pages (`docs/`). Renders the **Last Run Intelligence & Impact Audit Component**, historical interactive charts, scenario impact toggles, live retail pump price cards, the **Interactive Fill-Up Timing & Estimated Savings Advisor** (`docs/savings.html` & `docs/savings/index.html`) (Issue #91), and the **Model Iteration Comparison Table** capturing iterative model architecture lineage from v1.0 Baseline through v1.6 Ipatieff (Issue #304).


### CoSPOT Compositional Spectral & Wavelet Engine (Issue #215, arXiv:2609.02093)
- **Discrete Fourier Transform (DFT)**: Decomposes price series into orthogonal frequency bases with low-pass filtering and spectral entropy.
- **Discrete Wavelet Transform (DWT)**: Isolates micro-noise (D1) vs localized shock variations (D2) vs macro trend baselines (A2).
- **Prompt Context Enrichment**: Injects `[MARKET FREQUENCY & SPECTRAL REGIME]` blocks into Gemini 2.5 Flash event analysis prompts.
- **Online Projection Adapter**: Rapidly adapts projection weights with geometric loss decay ($\delta=0.90$) to eliminate concept drift.


### Agent 7: Weekly Review 2.0 & Episodic Agent Memory (Issues #230 & #421)
- **Retain-Recall-Reflect Triad**: Implements episodic memory (`src/agent_memory.py`) capturing resolved prediction experiences and residual outliers ($|error| \ge \$0.25/\text{gal}$).
- **Vectorize Hindsight-Hosted SaaS Gateway (Issue #421)**: Connects to managed Vectorize Hindsight cloud service (`https://api.hindsight.vectorize.io`, bank `Midgley`) with Bearer token authentication, zero cold starts, and token-efficient pricing (~$3.50/mo), migrating from self-managed Google Cloud Run scale-to-zero container to eliminate serverless compute overruns.
- **Zero-Data-Loss Pending Memory Reconciliation Ledger**: Dual-state SQLite tracking (`cloud_synced` column). Un-synced experiences buffered during offline runs or network blips are automatically drained to Hindsight Cloud via `sync_pending_memories()` once healthy.
- **Zero-Cost SQLite FTS5 Fallback**: 100% offline local memory store (`data/agent_memory.sqlite`) with BM25 keyword matching for $0 cost execution.
- **Qualitative Anomaly Post-Mortems**: Synthesizes root-cause diagnoses, historical shock analogies, and parameter calibration recommendations in Saturday review reports.

---

## 9. Real-Time Discord Webhook Notification Gateway (Issue #234)
* **Module:** `src/discord_notifier.py`
* **Primary Role:** Automatically triggers whenever breaking news headlines, refinery trips, or geopolitical shocks trip intraday anomaly thresholds ($|\Delta P| \ge 0.40$ or $S \ge 0.50$).
* **Environment Isolation:** Evaluates `MIDGLEY_ENV` and `GITHUB_ACTIONS` runtime state to badge alerts as `[PRODUCTION]` or `[DEVELOPMENT]`.
* **Telemetry Embed:** Attaches triggering news headline prose, ingestion source, target locales, quantitative shock vectors, original article links, and Internet Archive Wayback permanent snapshot URLs.
* **Severity Color Dynamics:** Red (`#E74C3C`) for severe supply shocks ($S \ge 0.50$) / price surges ($\Delta P \ge +0.40$), Green (`#2ECC71`) for downward price relief ($\Delta P \le -0.20$), and Orange (`#E67E22`) for general volatility.

---

## 10. Chronological 15-Section Mathematical Pipeline Specification (`docs/math.html`)
The mathematical framework is structured in strict chronological multi-agent execution pipeline order:
1. `01`: Quantitative Commodity Futures & 3-2-1 Crack Spread Modeling ($P_{\text{RBOB}}, P_{\text{WTI}}, P_{\text{ULSD}}, \text{Crack}_{321}$)
2. `02`: Alternative Physical Feeds, Macroeconomics & Market Positioning ($\text{OVX}, \text{Rigs}, Y_{10\text{y}}, \text{TIPS}, \text{COT}, \text{FERC}, \text{EIA}, \text{USDA}$)
3. `03`: Live News Streams, Web Scraping & Multi-Tiered LLM Extraction (Finlight, Firecrawl, RSS, Webhook, Tier 1–3 Failover)
4. `04`: Executive Social Media Stream & Weekday vs. Weekend Gap Dynamics ($\mathbf{V}_{\text{social}}$ with $1.42\times$ multiplier)
5. `05`: Multi-Tiered NOAA Weather Risk & Atmospheric Convective Dynamics
6. `06`: Global & Regional Maritime Chokepoints, Inland River Barging & Waterborne Terminals
7. `07`: USGS 3D Hypocentral Seismic Attenuation, Hydrological Telemetry & Industrial AQI Outage Risk
8. `08`: Microsoft Qlib Symbolic Alpha Factor Mining, Spectral CoSPOT & Dynamic Domain Adaptation
9. `09`: Econometric Exponential Memory Decay & Category-Specific Shock Fusion ($t_{1/2} \in [2.5, 14.0]\text{d}$, $\omega_{\text{fusion}}$)
10. `10`: Standardized Ridge Estimator & Purged Combinatorial Cross-Validation (CPCV)
11. `11`: CARB Regulatory Burden & PADD 5 Refining Island Isolation ($T_{\text{CARB}} = \$0.953/\text{gal}$)
12. `12`: Ultra-Low Sulfur Diesel (ULSD) & Distillate Crack Spread Modeling
13. `13`: Dynamic Volatility-Gated Persistence Blending (DV-GPB) & Empirical Residual CI
14. `14`: Local Metro Basis Differentials, Spatial Freight & Retail Rack Margins
15. `15`: End-to-End Master Prediction Synthesis & Mathematical Factor Composition

---

## 11. Public Telemetry & Data Sources Observability Portals (Issues #229, #237, #255)
* **Public Telemetry & System Observability (`docs/telemetry.html`):** Real-time dashboard rendering Model Learning & Longitudinal Tracking curves (rolling MAE vs naive baseline, LLM win rates, multi-window scoreboards), Vectorize Hindsight episodic memory metrics (Retain/Recall/Reflect counters, Cloud Run vs SQLite FTS5 routing), 7-day zero-cost connector health and latency audits (EIA, FRED, USDA, NOAA, AAA, Socrata, USGS), zero-cost LLM fallback accounting and cumulative dollar savings, real-time API quota safety valves (Firecrawl, Finlight, IPASIS), and dynamic out-of-metro Leaflet query heatmaps.
* **Model Learning & Longitudinal Evolution Journal (`MODEL_LEARNING.md`):** Automated persistent Markdown ledger documenting multi-window accuracy convergence (7d, 14d, 30d, 90d, All-Time), Sapient PRAXIST hypothesis testing history, categorized episodic memory post-mortems, and multi-agent learning diagrams.
* **Public Data Sources Catalog (`docs/sources.html`):** Standalone documentation portal cataloging all 26 quantitative commodity futures, NOAA weather sensors, USGS hydrology gages, state tax portals, and financial news feeds across 6 domain partitions with interactive client-side search and API governance tables.



---

## 📈 Quantitative Modeling & Temporal Leakage Elimination (Issue #354)

Midgley enforces rigorous point-in-time isolation to eliminate lookahead bias across feature extraction, splitting, and meta-ensembling:

1. **Forward Imputation Standard:** Lags and rolling statistical features use forward-filling (`ffill()`) followed by neutral initialization (`fillna(0.0)`), completely eliminating backward filling (`bfill()`).
2. **Chronological Boundary Purging:** The chronological dataset splitter (`prepare_chronological_splits()`) enforces an $h$-step boundary purge gap (`train_slice_end = max(1, split_idx - forecast_horizon)`), ensuring training target values ($y_t = P_{t+h}$) cannot leak future test set prices.
3. **Train-Slice Diagnostic Evaluation:** Context routing diagnostics (`compute_context_routing_diagnostic()`) compute autocorrelation and volatility dynamics strictly over the training slice rather than the entire timeline.
4. **Purged Group Time-Series Cross-Validation:** Stacking ensemble pipelines default to `PurgedGroupTimeSeriesSplit(n_splits=5, label_horizon_steps=5, embargo_steps=5)` with contiguous test partitions, eliminating out-of-fold leakage in meta-regressors.

---

## 12. Dynamic Dashboard Accuracy Metrics & Ground Truth Gating (Issue #393, #403)
* **Dynamic Ground Truth Backfill:** Regional retail metro forecasts are continuously verified against point-in-time EIA Weekly Retail Gasoline prices (`EIARetailFeed`), evaluating directional hit rate, MAE, RMSE, and MAPE.
* **Elimination of Static Literals:** Public web dashboards (`docs/*.html`) compute performance metrics dynamically directly from `data/prediction_history.csv`, completely eliminating hardcoded placeholder arrays.
* **Insufficient Data Gating ($N < 30$):** Hubs with fewer than 30 evaluated out-of-time predictions render explicit `Insufficient Data (N < 30)` state badges to guarantee statistical validity before publishing accuracy metrics.

## 13. Stationary Return Target Modeling & Purged Embargo Cross-Validation (Issues #396, #397, #401)
* **3-2-1 Crack Spread Margin Standardization (Issue #401):** Standardized mathematical calculation for physical refinery 3-2-1 crack spreads across both barrel-equivalent ($/bbl:  \cdot (P_{RBOB} \cdot 42) + 1 \cdot (P_{HO} \cdot 42) - 3 \cdot P_{WTI}$) and gallon ($/gal: \frac{2 \cdot P_{RBOB} + 1 \cdot P_{HO} - 3 \cdot (P_{WTI}/42)}{3}$) units alongside prompt 1:1 crack spread proxies in src/feature_engineering.py and docs/math.html.
* **Stationary Return Target Formulation & Price Level Reconstruction (Issue #397):** Regressors train on stationary forward price returns ($\hat{r}_{t+h} = \frac{P_{t+h} - P_t}{P_t}$) rather than non-stationary raw price levels, reconstructing calibrated dollar price levels out-of-sample via $\hat{P}_{t+h} = P_t \times (1 + \hat{r}_{t+h})$.
* **Purged Chronological Embargo Splits & RidgeCV Tuning (Issue #396):** Enforces explicit boundary gaps of $\text{forecast\_horizon} + \text{embargo\_steps}$ in chronological train/test partitioning (prepare_chronological_splits()) to eliminate overlapping multi-day target autocorrelation leakage, and routes time-series hyperparameter tuning (alpha penalties) through PurgedGroupTimeSeriesSplit(chronological_only=True) with RidgeCV.
