# 📜 Project History & Future Roadmap

This page details the evolution of the Midgley forecasting engine from its initial baseline release to the current multi-agent system, along with upcoming milestones.

> [!NOTE]
> **Versioning Specification:** Version numbers listed on this page (e.g. `v1.0`, `v1.4`, `v1.5`) refer specifically to iterations of the **Quantitative Prediction Model & Estimator Pipeline**, not release versions of the overarching Midgley framework codebase.

---

## ⏳ Prediction Model Evolution & Version History

```
  Model v1.0 (Baseline) ─► Model v1.1 - v1.2 ──► Model v1.3 (Multi-Locale) ─► Model v1.4 Finlight-LLM (Current)
  National Wholesale      Tulsa & Newark        Cincinnati, Greenville,       Finlight API Quota Valve,
  RBOB Futures Ridge      Metro Calibration     Charlotte, Oakland &          Executive Social Weekend Gap,
  & XGBoost Models        + NOAA Weather        Webhook HMAC Gateway          Catalog & arXiv Monitors
```

### Phase 1: Baseline Architecture (v1.0)
* Established core quantitative pipeline fitting regularized Ridge regression ($\alpha=10.0$) and XGBoost regressors on 80/20 chronological splits.
* Main benchmark target: National Wholesale RBOB Futures (`RB=F`).
* Integrated initial unstructured news sentiment extraction via Google Gemini Flash.

### Phase 2: Regional Calibration & Weather Ingestion (v1.1 – v1.2)
* Built localized regional calibration agents for **Tulsa, OK** (Cushing WTI hub & West Tulsa HF Sinclair refinery) and **Newark, DE** (PBF Delaware City refinery & C&D Canal detour events).
* Integrated NOAA Weather alerts and Storm Prediction Center (SPC) convective outlooks.
* Implemented persistent 5-day out-of-time prediction logging in `data/prediction_history.csv` with automated `yfinance` actual price backfilling.

### Phase 3: Multi-Locale Expansion & API Security (v1.3)
* Expanded regional coverage to 6 metropolitan areas: Cincinnati Tri-State, Greenville NC, Charlotte NC, and Oakland / SF Bay Area CA.
* Developed lightweight `wxs.us` NOAA terminal ingestion (achieving 90%–95% token savings and 0-token SPC risk mapping).
* Deployed incoming webhook gateway (`POST /api/v1/events/webhook`) with mandatory HMAC-SHA256 signature verification (`X-Midgley-Signature`).

### Phase 4: Finlight-LLM Engine & Automated Monitors (v1.4 - Current)
* Ingested real-time financial energy headlines via `finlight.me` API during active US trading hours.
* Implemented hard quota safety valve ledger (`data/finlight_quota.json`) enforcing a 150 call/month safety cap.
* Econometrically validated Executive Social Media Weekend Market Gap Multiplier ($1.42\times$ Monday open volatility).
* Deployed automated Developer Catalog Monitor (`src/catalog_monitor.py`) across 6 public developer indexes and arXiv Research Paper Monitor (`src/arxiv_monitor.py`).

---

## 🎯 Future Development Roadmap

### Milestone 1: Intraday High-Frequency Tick Calibration
* **Objective:** Expand time-series granularities from daily settlement prices to 15-minute intraday tick updates during market open hours.
* **Target Model Iteration:** Model v1.5

### Milestone 2: PADD 3 Gulf Coast Export Terminal Dynamics
* **Objective:** Incorporate Houston/Galveston marine export berth loadings, Beaumont-Port Arthur refining capacity, and PADD 3 waterborne export pricing.
* **Target Model Iteration:** Model v1.6

### Milestone 3: Multi-LLM Consensus Extraction Engine
* **Objective:** Enable multi-provider parallel voting (Google Gemini 2.5 Flash + Anthropic Claude 3.5 Haiku + OpenAI GPT-4o-mini) for high-impact geopolitical news events.
* **Target Model Iteration:** Model v2.0
