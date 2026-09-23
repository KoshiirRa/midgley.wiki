# ⛽ Midgley LLM Multi-Agent System Documentation

Welcome to the official **Midgley Framework Wiki**. 

Midgley is an **LLM Multi-Agent Time-Series Forecasting Engine** designed to predict wholesale national RBOB gasoline futures and localized metro pump prices across 7 major US regional metro markets by fusing unstructured financial news, NOAA weather alerts, maritime chokepoints & inland waterways, executive social media, alternative physical volatility indicators, and local refining dynamics into quantitative estimators.

---

## ⚡ Environment Operational Status

| Environment | Branch | Host / Platform | Deploy Target | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Production** | `main` | GitHub Actions Cloud (`ubuntu-latest`) | GitHub Pages (`docs/`) & `systemd` daemon | 🟢 Active (Daily 02:00 AM Central) |
| **Development** | `dev` | Dedicated Hypervisor VM `dev-vm` | Pre-releases (`dev-YYYY-MM-DD`), Port 8080 Dashboard & Port 8000 API | 🟡 Active (15-min Intraday Polling & Nightly 03:00 AM Central) |

*For complete details on environment differences, see [[Environment-State-and-Dev-vs-Prod]].*

---

## 🏗️ Multi-Agent Architecture Overview

```
               ┌─────────────────────────────────────────────────────────────┐
               │    UNSTRUCTURED NEWS, NOAA WEATHER & PHYSICAL DATA FEEDS    │
               │  • Geopolitical Headlines & OPEC Press Releases             │
               │  • NOAA NWS API (api.weather.gov via t.wxs.us)              │
               │  • Maritime & Waterway Chokepoints (Hormuz, Suez, Rivers)   │
               │  • Executive Social Feed (Trump Twitter / Truth Social)     │
               │  • Physical Alternative Feeds (Cboe OVX & Baker Hughes)     │
               └──────────────────────────────┬──────────────────────────────┘
                                              │
                                              ▼
               ┌─────────────────────────────────────────────────────────────┐
               │     1. EVENT, WEATHER & PHYSICAL EXTRACTION AGENT           │
               │        (Google Gemini 2.5 Flash / Domain NLP Lexicon)       │
               └──────────────────────────────┬──────────────────────────────┘
                                              │ Bounded Impact Vector
                                              ▼
               ┌─────────────────────────────────────────────────────────────┐
               │             2. EXPONENTIAL MEMORY FUSION AGENT              │
               │       (Decays Shocks with Half-Life t1/2 = 4.0 to 5.0 Days) │
               └──────────────────────────────┬──────────────────────────────┘
                                              │ Unified Feature Matrix
                                              ▼
               ┌─────────────────────────────────────────────────────────────┐
               │             3. QUANTITATIVE FORECASTING AGENT               │◄──────────────────┐
               │           (Standardized Ridge / XGBoost Estimator)          │                   │
               │           Main Model: National Wholesale RBOB Futures       │                   │
               └──────────────────────────────┬──────────────────────────────┘                   │
                                              │ Base Commodity Forecast                          │
                                              ▼                                                  │
               ┌─────────────────────────────────────────────────────────────┐                   │
               │         4. LOCALIZED METRO AREA CALIBRATION AGENTS          │                   │
               │  • Tulsa  • Newark  • Cincinnati  • Greenville              │                   │
               │  • Charlotte  • Port St. Lucie  • Oakland / SF Bay Area     │                   │
               └──────────────────────────────┬──────────────────────────────┘                   │
                                              │ Localized Metro Forecasts                        │
                                              ▼                                                  │
               ┌─────────────────────────────────────────────────────────────┐                   │
               │             5. SYNTHESIS & SHOCK SIMULATOR AGENT            │                   │
               │ Simulates Refinery Outages, Hormuz Blockades & Weekend Posts │                   │
               └──────────────────────────────┬──────────────────────────────┘                   │
                                              │ Real-Time Adjusted Forecast                      │
                                              ▼                                                  │
               ┌─────────────────────────────────────────────────────────────┐                   │
               │             6. MLOps PREDICTION LOGGING AGENT               │                   │
               │        (src/prediction_logger.py -> prediction_history.csv) │                   │
               └──────────────────────────────┬──────────────────────────────┘                   │
                                              │ Out-of-Time Predictions                          │
                                              ▼                                                  │
               ┌─────────────────────────────────────────────────────────────┐                   │
               │      7. MODEL PERFORMANCE REVIEW & FEEDBACK LOOP AGENT      │                   │
               │         (.github/workflows/weekly_model_review.yml)         │                   │
               │  Evaluates Rolling Error Metrics & Backfills Actual Prices  │                   │
               └──────────────────────────────┬──────────────────────────────┘                   │
                                              │ Empirical Loss Feedback Signal ──────────────────┘
                                              ▼
               ┌─────────────────────────────────────────────────────────────┐
               │     8. PUBLIC WEB DASHBOARD & PRESENTATION AGENT            │
               │     (src/dashboard_generator.py -> docs/ GitHub Pages)      │
               └──────────────────────────────┬──────────────────────────────┘
```

---

## 📚 Documentation Index

Explore the topic guides below:

1. [[Agent-Architecture]]: Technical specifications for all 8 system agents.
2. [[Regional-Metro-Models]]: Calibration specs for Tulsa, Newark, Cincinnati, Greenville, Charlotte, and Oakland/Bay Area, plus guidance for adding new regional models.
3. [[Data-Ingestion-and-APIs]]: `finlight.me` quota safety valve, `wxs.us` token-efficient NOAA ingestion, HMAC incoming webhook security, TokenTab LLM token accounting, and alternative data feeds.
4. [[Scenario-Simulator]]: Counterfactual shock matrix for refinery outages, seismic quakes, maritime blockades, and executive social posts.
5. [[MLOps-and-Continuous-Feedback]]: Out-of-time prediction logging, backfilling actuals, automated Saturday cloud review, issue evaluation, catalog & arXiv scrapers.
6. [[Project-History-and-Roadmap]]: Evolution from v1.0 to v1.4 Finlight-LLM, major milestones, and future development roadmap.
7. [[Environment-State-and-Dev-vs-Prod]]: Deep-dive operational matrix comparing Production (`main` / Actions / Pages) and Development (`dev` / `dev-vm` `10.42.42.54`).
8. [[Self-Hosting]]: Standalone server & VM deployment, 3-tier edge cache setup, LLM discovery prompts, and 9-step guide for adding new metro regions.
9. [[Incoming-Webhook-Formatting-Guide]]: Formatting incoming webhook HTTP POST payloads (`POST /api/v1/events/webhook`), HMAC-SHA256 headers, locale target routing matrix, and setup recipes for Zapier, IFTTT, Google Alerts, and TradingView.
10. [[ULSD-Distillate-Engine]]: Ultra-Low Sulfur Diesel (ULSD) & distillate crack spreads, heating oil futures (`HO=F`), and regional freight logistics.
11. [[Academic-Citations-and-Research-Foundations]]: Peer-reviewed academic research papers, foundational theorems, and mathematical algorithms implemented in Midgley.

