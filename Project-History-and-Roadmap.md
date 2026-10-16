# 📜 Project History & Future Roadmap

This page details the evolution of the **Midgley** forecasting engine from its initial baseline release to the current multi-agent system, along with upcoming milestones and long-term product expansion lineages.

> [!NOTE]
> **Project & Model Naming Convention:**
> - **Midgley** (named after Thomas Midgley Jr., chemical engineer & fuel additive pioneer) is the overarching name for the project and multi-agent framework.
> - **Prediction Model Lineages** are split by refined fuel product (**Regular Model**, **Diesel Model**, **Jet Fuel Model**, **AVGAS Model**, **Heavy Fuel Oil Models**, **Alternative Alcohol Models**, and **Gaseous Fuel Models**), with iterations codenamed after pioneering geologists, chemists, geophysicists, and energy scientists.

---

## 🔬 Petroleum & Energy Scientist Model Codename Registry

### ⛽ Regular Gasoline Model Lineage

| Model Version | Scientist Codename | Field & Historical Contribution | Key Modeling Breakthrough |
| :--- | :--- | :--- | :--- |
| **Regular Model v1.0** | **"Silliman"** | **Benjamin Silliman Jr.** (1816–1885)<br>*Chemist & Petroleum Distillation Pioneer* | Core quantitative pipeline (StandardScaler + Ridge $\alpha=10.0$ & XGBoost) on National Wholesale RBOB Futures (`RB=F`). |
| **Regular Model v1.1 – v1.2** | **"Drake"** | **Edwin Drake** (1819–1880)<br>*Drilling Engineer (Titusville Well)* | Regional retail calibration agents for Tulsa, OK (Cushing hub) & Newark, DE (Delaware City refinery), plus NOAA weather integration. |
| **Regular Model v1.3** | **"Lucas"** | **Anthony F. Lucas** (1855–1921)<br>*Mining Engineer (Spindletop Gusher)* | Multi-locale expansion (Cincinnati, Greenville, Charlotte, Oakland/SF Bay Area) & HMAC-authenticated webhook gateway. |
| **Regular Model v1.4 (Current)** | **"Dubbs"** | **Carbon Petroleum Dubbs** (1881–1962)<br>*Chemical Engineer (Thermal Cracking)* | `finlight.me` real-time news integration, 150 call/mo quota safety valve, executive social media weekend gap analysis, catalog & arXiv monitors. |
| **Regular Model v1.5 (Future)** | **"Houdry"** | **Eugène Houdry** (1892–1962)<br>*Chemist (Catalytic Cracking)* | Intraday high-frequency 15-minute tick calibration during active commodity trading hours. |
| **Regular Model v1.6 (Future)** | **"Ipatieff"** | **Vladimir Ipatieff** (1867–1952)<br>*Chemist (High-Octane Alkylation)* | PADD 3 Gulf Coast marine export terminal dynamics, Houston/Galveston berth loadings, & Beaumont-Port Arthur refining capacity. |
| **Regular Model v2.0 (Future)** | **"Hubbert"** | **M. King Hubbert** (1903–1989)<br>*Geophysicist (Peak Oil Curve Modeling)* | Multi-LLM consensus voting engine (Gemini 3.8 Flash + Claude 3.5 Haiku + GPT-4o-mini). |

### 🚛 Commercial Diesel & Distillate Lineage

| Model Version | Scientist Codename | Field & Historical Contribution | Key Modeling Breakthrough |
| :--- | :--- | :--- | :--- |
| **Diesel Model v1.0 (Future)** | **"Diesel"** | **Rudolf Diesel** (1858–1913)<br>*Thermal Engineer & Compression Engine Inventor* | Ultra-Low Sulfur Diesel (ULSD) retail & wholesale price forecasting, distillate crack spread modeling, & commercial trucking fuel logistics. |

### ✈️ Aviation Fuel Lineages

| Fuel Product | Model Version | Scientist Codename | Field & Contribution | Key Modeling Focus |
| :--- | :--- | :--- | :--- | :--- |
| **AVGAS (100LL)** | **AVGAS Model v1.0** | **"Wright"** | **Orville & Wilbur Wright** (1871–1948)<br>*Piston Flight Pioneers* | General aviation 100LL leaded TEL phasedown compliance, airport FBO retail pump margins, & flight training hour demand. |
| **Jet A / Jet A-1** | **Jet Fuel Model v1.0** | **"Whittle"** | **Sir Frank Whittle** (1907–1996)<br>*Turbojet Engine Inventor* | Commercial & military kerosene jet fuel crack spreads (Gulf Coast & US East Coast), airport pipeline delivery tariffs, & international flight schedules. |

### 🏠 Heating Oil & Heavy Residual Fuel Oil Lineages

| Fuel Product | Model Version | Scientist Codename | Field & Contribution | Key Modeling Focus |
| :--- | :--- | :--- | :--- | :--- |
| **No. 2 Fuel Oil** | **Heating Oil Model v1.0** | **"Koppelman"** | **Edward Koppelman** (1927–2004)<br>*Thermal Processing Engineer* | Residential home heating demand (PADD 1 New England & Central Atlantic), NOAA Heating Degree Days (HDD), & NYMEX Heating Oil (`HO=F`). |
| **No. 4 Fuel Oil** | **Bunker A Model v1.0** | **"Parsons"** | **Sir Charles Parsons** (1854–1931)<br>*Marine Steam Turbine Inventor* | Commercial building heating & medium marine vessel fuel oil, industrial boiler demand, & coastal barge shipping tariffs. |
| **No. 5 Fuel Oil** | **Bunker B Model v1.0** | **"Young"** | **James Young** (1811–1883)<br>*Heavy Industrial Oil Refining Pioneer* | Heavy industrial manufacturing power station consumption & utility peak-shaving fuel demand. |
| **No. 6 Fuel Oil** | **Bunker C Model v1.0** | **"Samuel"** | **Marcus Samuel** (1853–1927)<br>*Bulk Tanker & Maritime Fuel Pioneer* | Heavy residual fuel oil / IMO 2020 0.50% sulfur compliance spreads, Singapore & Rotterdam marine bunkering hubs, VLCC freight rates, & canal congestion. |

### 🌱 Alternative & Renewable Alcohol Fuel Lineages

| Fuel Product | Model Version | Scientist Codename | Field & Contribution | Key Modeling Focus |
| :--- | :--- | :--- | :--- | :--- |
| **E85 (Ethanol)** | **E85 Model v1.0** | **"Carver"** | **George Washington Carver** (1864–1943)<br>*Agricultural Chemist & Biofuel Pioneer* | 85% ethanol flex-fuel blend pricing, CBOT corn futures, Iowa/Illinois ethanol plant crush margins, EPA D6 RIN credit pricing, & Midwest pump margins. |
| **M85 (Methanol)** | **M85 Model v1.0** | **"Olah"** | **George A. Olah** (1927–2017)<br>*Nobel Laureate ("Methanol Economy")* | 85% methanol blend pricing, natural gas feedstock spot markets, methanol synthesis plant outages, & chemical spot benchmarks. |

### ⚡ Compressed & Liquefied Gaseous Fuel Lineages

| Fuel Product | Model Version | Scientist Codename | Field & Contribution | Key Modeling Focus |
| :--- | :--- | :--- | :--- | :--- |
| **CNG** | **CNG Model v1.0** | **"Pickens"** | **T. Boone Pickens** (1928–2019)<br>*Energy Tycoon & Natural Gas Advocate* | Compressed natural gas for municipal transit fleets & heavy trucking, Henry Hub futures (`NG=F`), & compressor station electricity rates. |
| **LPG** | **LPG Model v1.0** | **"Snelling"** | **Walter O. Snelling** (1880–1965)<br>*Chemist & LPG Inventor* | Liquefied petroleum gas (propane & butane), Mont Belvieu TX / Conway KS NGL storage levels, agricultural grain drying surges, & propane export berth loadings. |

---

## ⏳ Prediction Model Evolution & Timeline

```
  Regular v1.0 "Silliman" ──► Regular v1.1-1.2 "Drake" ──► Regular v1.3 "Lucas" ──► Regular v1.4 "Dubbs" (Current)
  National Wholesale RBOB     Tulsa & Newark Metro         Cincinnati, Greenville,  Finlight Real-Time News, Quota Valve,
  Futures Ridge & XGBoost     Calibration + NOAA          Charlotte, Oakland &     Executive Social Weekend Gap Engine,
  Baseline Estimators         Weather Alerts               Webhook HMAC Gateway     Catalog & arXiv Research Monitors
```

### Phase 1: Regular Model v1.0 "Silliman" (Baseline Architecture)
* *Named in honor of Benjamin Silliman Jr., whose 1855 petroleum distillation report launched the modern refining industry.*
* Established core quantitative pipeline fitting regularized Ridge regression ($\alpha=10.0$) and XGBoost regressors on 80/20 chronological splits.
* Benchmark target: National Wholesale RBOB Futures (`RB=F`).

### Phase 2: Regular Model v1.1 – v1.2 "Drake" (Regional Calibration & Weather Ingestion)
* *Named in honor of Edwin Drake, who drilled the first commercial oil well in Titusville, Pennsylvania in 1859.*
* Built localized regional calibration agents for **Tulsa, OK** (Cushing WTI hub & West Tulsa HF Sinclair refinery) and **Newark, DE** (PBF Delaware City refinery & C&D Canal detour events).
* Integrated NOAA Weather alerts and Storm Prediction Center (SPC) convective outlooks.

### Phase 3: Regular Model v1.3 "Lucas" (Multi-Locale Expansion & API Security)
* *Named in honor of Anthony F. Lucas, whose 1901 Spindletop gusher in Texas inaugurated the modern petroleum age.*
* Expanded regional coverage to 6 metropolitan areas: Cincinnati Tri-State, Greenville NC, Charlotte NC, and Oakland / SF Bay Area CA.
* Developed lightweight `wxs.us` NOAA terminal ingestion (90%–95% token savings and 0-token SPC risk mapping).
* Deployed incoming webhook gateway (`POST /api/v1/events/webhook`) with mandatory HMAC-SHA256 signature verification (`X-Midgley-Signature`).

### Phase 4: Regular Model v1.4 "Dubbs" (Finlight-LLM Engine & Automated Monitors)
* *Named in honor of Carbon Petroleum Dubbs, pioneer of industrial thermal petroleum cracking.*
* Ingested real-time financial energy headlines via `finlight.me` API during active US trading hours.
* Implemented hard quota safety valve ledger (`data/finlight_quota.json`) enforcing a 150 call/month safety cap.
* Econometrically validated Executive Social Media Weekend Market Gap Multiplier ($1.42\times$ Monday open volatility).
* Deployed automated Developer Catalog Monitor (`src/catalog_monitor.py`) across 6 public developer indexes and arXiv Research Paper Monitor (`src/arxiv_monitor.py`).

### Phase 5: System Release v0.3.3 (3-Tier Cache Gateway, Edge Deduplication & Decoupled Architecture)
* Exported downloadable run audit JSON payloads (docs/runs/*.json, docs/runs/latest.json, docs/runs/index.json) and integrated dynamic run payload switcher in Technical Breakdown reports.
* Implemented 3-Tier Multi-Tier Cache Gateway (`src/lookup_cache.py`, Issue #108) with Turso Edge SQLite, Cloudflare Worker KV, and Local SQLite fallback.
* Added `OilPriceAPIDataConnector` (`src/data_ingestion.py`, Issue #128) and `AlphaVantageDataConnector` (Issue #130) with 25 call/day safety valves and market hours gating.
* Built Universal 50-State Open Data Connector (`src/state_open_data.py`, Issue #141) covering Socrata, U.S. Census State Tax Collections API, and FTA motor fuel indices.
* Integrated 24-Hour Intraday Headline & URL Edge Cache Deduplication Engine (`src/intraday_event_monitor.py`, Issue #152) to eliminate redundant LLM calls and dashboard rebuilds.
* Decoupled regional driver metadata into structured JSON storage (`data/regional_metadata/*.json`, Issue #35) and auto-rendered dynamic visual cards across all locale dashboards.
* Reconciled automated Dependabot updates (PR #137 GitHub Actions v7 & PR #138 Python package requirements).

### Phase 6: System Release v0.3.4 — Sprint 1 Engineering & Security Hardening (#171–#176)
* **Trading Day Target Alignment (Issue #171):** Aligned prediction logging target dates (`src/prediction_logger.py`) with 5 business trading sessions (`pd.bdate_range`).
* **CARB Tax Component Reconciliation (Issue #172):** Reconciled Oakland CA tax breakdown components ($0.596 CA excise + $0.185 Cap-and-Trade + $0.084 LCFS + $0.088 Local/UST = $0.953/gal) in `src/locations/oakland/regional.py`.
* **Fail-Closed API Security (Issue #173):** Enforced fail-closed authentication in `src/api_server.py` for `verify_webhook_signature()` and added authentication dependency checks to `POST /api/v1/events/poll`.
* **Defensive Market Data Downloads (Issue #174):** Added empty download and column validation in `src/data_ingestion.py` and regional market loaders before `.iloc[-1]` indexing.
* **Point-in-Time Feature Matrix Integrity (Issue #175):** Added locale-specific weather hub routing and eliminated current-snapshot scalar broadcasting across historical training rows in `src/feature_engineering.py`.
* **CI Workflow Deployment Safeguards (Issue #176):** Removed `continue-on-error: true` from Cloudflare Worker deploy step in `.github/workflows/deploy_cloudflare_worker.yml`.

### Phase 7: System Release v0.3.5 — Sprint 2 Zero-Cost Physical Research Suite (#177–#181)
* **NOAA NHC Tropical Cyclone Advisories (Issue #177):** Built `NHCHurricaneConnector` (`src/nhc_hurricane.py`) for tropical cyclone advisories and Gulf Coast refinery threat scoring.
* **BSEE Offshore Gulf Production Shut-Ins (Issue #178):** Built `BSEEShutInConnector` (`src/bsee_shutins.py`) for offshore Gulf platform evacuation percentages.
* **EIA-930 Hourly Electric Grid Stress Monitor (Issue #179):** Built `EIA930GridMonitorConnector` (`src/data_ingestion.py`) for ERCOT, MISO, PJM, and CAISO grid stress near refining hubs.
* **Expanded EIA Weekly Petroleum Balance (Issue #180):** Expanded `EIADataConnector` (`src/data_ingestion.py`) for product supplied, net production, and inter-PADD pipeline movements.
* **USACE LPMS Ohio River Lock Delays (Issue #181):** Built `USACELockConnector` (`src/usace_locks.py`) for Markland & McAlpine lock queues and delay hours for Cincinnati regional logistics.

### Phase 8: System Release v0.4.0 — Visual Math, Prometheus Metrics & Zero-Cost Cloud Archiving (#52, #107, #197 - Current)
* **CodeCogs Visual LaTeX Math UI & Markdown Fallbacks (Issue #52):** Embedded `codecogs_url()` SVG image URLs (`https://latex.codecogs.com/svg.latex?...`) alongside raw LaTeX notation in `docs/technical_breakdown.md` for visual equation rendering across Markdown previews, RSS feeds, and mobile devices.
* **System Telemetry Prometheus Metrics Exporter (Issue #107):** Exposed `/metrics` and `/api/v1/metrics` in Prometheus text exposition format, tracking TokenTab token consumption, IPASIS security check/block metrics, 3-tier cache hit rates, request counters, and API quota remaining ratios for Grafana observability dashboards.
* **Zero-Cost Internet Archive Wayback Machine Cloud Archiving (Issue #197):** Built `src/wayback_archiver.py` submitting breaking energy news, OPEC bulletins, and refinery outage URLs to the Internet Archive Save API (`https://web.archive.org/save/{url}`), attaching permanent `archive_url` strings to event results in `data/intraday_events.json` and system logs.



### Phase 10: System Release v0.5.0 — Milestone 10: Weekly Review v1.0 "Audit" (#97, #98, #187, #188 - Current)
* **Healthchecks.io Pipeline Heartbeat Monitoring (Issue #98):** Built `HealthcheckMonitor` (`src/healthcheck_monitor.py`) with start, success, duration, and failure pings integrated into daily forecasting and Saturday weekly review workflows.
* **Open Source AI Radar Model Discovery (Issue #187):** Built `OpenSourceAIRadarConnector` (`src/data_ingestion.py`), `GET /api/v1/system/radar` (`src/api_server.py`), and automated model capability tracking in Saturday review reports.
* **Self-Hosted ArchiveBox Historical Article Preservation (Issue #97):** Built `ArchiveBoxClient` (`src/archive_service.py`) with asynchronous thread pool dispatch, local markdown snapshot ledger fallback (`data/archived_events_ledger.json` + `data/archives/`), and zero-latency event scoring hooks.
* **Sapient PRAXIST Autonomous Energy Research Engine (Issue #188):** Built `PraxistResearchHarness` (`src/praxist_engine.py`) with programmatic hypothesis testing, statistical $t$-test scoring, multi-parameter sweeps, and automated weekly review research sections.
* **Milestone 10 Completion:** 100% of all 21 component issues closed.


## 🎯 Future Development & Long-Term Roadmap

### Near-Term Milestones (Regular Gasoline Model Lineage)
* **Milestone 1: Regular Model v1.5 "Houdry"** — Intraday 15-minute tick calibration during active commodity trading hours (Issue #54 Multi-Feed AQI Flaring Ingestion, Issue #55 USGS Seismic, Issue #56 USGS Water Data).
* **Milestone 2: Regular Model v1.6 "Ipatieff"** — PADD 3 Gulf Coast marine export terminal dynamics & waterborne export pricing.
* **Milestone 3: Regular Model v2.0 "Hubbert"** — Multi-LLM consensus voting engine (Gemini 3.8 Flash + Claude 3.5 Haiku + GPT-4o-mini).

### Long-Term Product Lineage Expansion Milestones
* **Diesel Model v1.0 "Diesel":** Ultra-Low Sulfur Diesel (ULSD) retail & wholesale price forecasting, distillate crack spreads, and freight logistics.
* **Jet Fuel Model v1.0 "Whittle":** Jet A / Jet A-1 commercial & military aviation fuel crack spreads and airport pipeline tariffs.
* **AVGAS Model v1.0 "Wright":** General aviation 100LL leaded TEL phasedown compliance & airport FBO pricing.
* **Heating Oil Model v1.0 "Koppelman":** No. 2 fuel oil home heating demand, NOAA Heating Degree Days (HDD), & NYMEX `HO=F` futures.
* **Bunker C Model v1.0 "Samuel":** No. 6 heavy residual fuel oil, IMO 2020 sulfur compliance spreads, & marine bunkering hubs (Singapore/Rotterdam).
* **E85 Model v1.0 "Carver":** 85% ethanol flex-fuel blend pricing, CBOT corn futures, & EPA D6 RIN credit pricing.
* **M85 Model v1.0 "Olah":** 85% methanol blend pricing & natural gas feedstock spot markets.
* **CNG Model v1.0 "Pickens":** Compressed natural gas for municipal transit & heavy trucking fleets.
* **LPG Model v1.0 "Snelling":** Liquefied petroleum gas (propane & butane) NGL storage levels (Mont Belvieu/Conway) & grain drying demand.

### Phase 9: System Release v0.4.2 — EDGAR 8-K Refinery Monitor, AQI Flaring Detection & Seismic Suite (Issue #129, #54, #55, #56)
* **SEC EDGAR 8-K Refinery Operator Monitor (Issue #129):** Implemented EDGAR8KMonitor (src/edgar_8k_monitor.py) and pollEdgar8KFeeds() (workers/intraday_monitor_worker.ts) for edge-first 8-K filing polling from PBF, HF Sinclair, Marathon, Valero, and Phillips 66. 22-keyword operational gate filters ~85% noise. Routes relevant disclosures via process_incoming_headline(source= EDGAR_8K) into the event scoring pipeline.
* **Multi-Feed AQI & Refinery Flaring Outage Detection (Issue #54):** Built AQIFeedConnector (src/aqi_feed.py) monitoring fence-line PM2.5/SO2 Z-scores across Bay Area, Tulsa, Delaware Valley, and Catlettsburg refinery corridors with 12-24h lead time over commercial news.
* **USGS Seismic Fuel Risk Scoring (Issue #55):** Built USGSSeismicConnector (src/usgs_seismic.py) evaluating 3D hypocentral distance attenuation across 5 refining corridors (Bay Area, Cushing, SoCal, Mid-Atlantic, New Madrid).
* **USGS Water Data Telemetry (Issue #56):** Built USGSWaterFeedConnector (src/usgs_water_feed.py) ingesting streamflow, gage height, water temperature, and specific conductance across 13 stations in 6 hydrological clusters.

### Phase 11: System Release v0.5.2 — CoSPOT Spectral Prompting, Hindsight Memory, Discord Webhooks, Math Pipeline & Telemetry Expansion (#215, #224-#227, #229, #230, #234, #237)
* **CoSPOT Compositional Spectral & Wavelet Feature Prompting (Issue #215, arXiv:2609.02093):** Implemented `CoSPOTSpectralEngine` (`src/cospot_spectral_engine.py`) extracting DFT dominant periods, spectral entropy, and DWT multi-resolution wavelet shock components, enriched directly into Gemini 3.8 Flash prompts.
* **Vectorize Hindsight Episodic Agent Memory (Issue #230):** Implemented Retain-Recall-Reflect triad (`src/agent_memory.py`) connecting to Cloud Run + Supabase pgvector and offline SQLite FTS5 fallback for automated root-cause post-mortems during Saturday weekly model reviews.
* **Real-Time Discord Webhook Notification Gateway (Issue #234):** Built `src/discord_notifier.py` with multi-environment detection (`[PRODUCTION]` vs `[DEVELOPMENT]`), detailed catalyst telemetry embeds, Wayback archive links, and severity color-coding.
* **Mathematical Specification & Multi-Agent Pipeline Alignment (Issues #224, #225, #226, #227, #229):** Chronologically restructured `docs/math.html` and `src/dashboard_generator.py` into 15 pipeline sections, formalized executive social media weekend open volatility ($1.42\times$), alternative physical data feeds, live news tiered failovers, and category exponential memory half-lives ($t_{1/2} \in [2.5, 14.0]\text{d}$).
* **Public Telemetry Page Expansion & Observability Streams (Issue #237):** Surfaces real-time Vectorize Hindsight episodic memory statistics, 7-day zero-cost data connector health and latency audits (EIA, FRED, USDA, NOAA, AAA, Socrata, USGS), zero-cost LLM fallback accounting and cumulative dollar savings, real-time API quota safety valves (Firecrawl, Finlight, IPASIS), and dynamic out-of-metro Leaflet query heatmaps.



