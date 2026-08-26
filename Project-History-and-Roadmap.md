# 📜 Project History & Future Roadmap

This page details the evolution of the **Midgley** forecasting engine from its initial baseline release to the current multi-agent system, along with upcoming milestones.

> [!NOTE]
> **Project & Model Naming Convention:**
> - **Midgley** (named after Thomas Midgley Jr., chemical engineer & fuel additive pioneer) is the overarching name for the project and multi-agent framework.
> - **Prediction Model Lineages** are split by refined fuel product (**Regular Model** for 87 octane unleaded gasoline and **Diesel Model** for Ultra-Low Sulfur Diesel), with iterations codenamed after pioneering geologists, chemists, geophysicists, and petroleum scientists.

---

## 🔬 Petroleum Scientist Model Codename Registry

### ⛽ Regular Gasoline Model Lineage

| Model Version | Scientist Codename | Field & Historical Contribution | Key Modeling Breakthrough |
| :--- | :--- | :--- | :--- |
| **Regular Model v1.0** | **"Silliman"** | **Benjamin Silliman Jr.** (1816–1885)<br>*Chemist & Petroleum Distillation Pioneer* | Core quantitative pipeline (StandardScaler + Ridge $\alpha=10.0$ & XGBoost) on National Wholesale RBOB Futures (`RB=F`). |
| **Regular Model v1.1 – v1.2** | **"Drake"** | **Edwin Drake** (1819–1880)<br>*Drilling Engineer (Titusville Well)* | Regional retail calibration agents for Tulsa, OK (Cushing hub) & Newark, DE (Delaware City refinery), plus NOAA weather integration. |
| **Regular Model v1.3** | **"Lucas"** | **Anthony F. Lucas** (1855–1921)<br>*Mining Engineer (Spindletop Gusher)* | Multi-locale expansion (Cincinnati, Greenville, Charlotte, Oakland/SF Bay Area) & HMAC-authenticated webhook gateway. |
| **Regular Model v1.4 (Current)** | **"Dubbs"** | **Carbon Petroleum Dubbs** (1881–1962)<br>*Chemical Engineer (Thermal Cracking)* | `finlight.me` real-time news integration, 150 call/mo quota safety valve, executive social media weekend gap analysis, catalog & arXiv monitors. |
| **Regular Model v1.5 (Future)** | **"Houdry"** | **Eugène Houdry** (1892–1962)<br>*Chemist (Catalytic Cracking)* | Intraday high-frequency 15-minute tick calibration during active commodity trading hours. |
| **Regular Model v1.6 (Future)** | **"Ipatieff"** | **Vladimir Ipatieff** (1867–1952)<br>*Chemist (High-Octane Alkylation)* | PADD 3 Gulf Coast marine export terminal dynamics, Houston/Galveston berth loadings, & Beaumont-Port Arthur refining capacity. |
| **Regular Model v2.0 (Future)** | **"Hubbert"** | **M. King Hubbert** (1903–1989)<br>*Geophysicist (Peak Oil Curve Modeling)* | Multi-LLM consensus voting engine (Gemini 2.5 Flash + Claude 3.5 Haiku + GPT-4o-mini). |

### 🚛 Diesel & Distillate Model Lineage

| Model Version | Scientist Codename | Field & Historical Contribution | Key Modeling Breakthrough |
| :--- | :--- | :--- | :--- |
| **Diesel Model v1.0 (Future)** | **"Diesel"** | **Rudolf Diesel** (1858–1913)<br>*Thermal Engineer & Compression Engine Inventor* | Ultra-Low Sulfur Diesel (ULSD) retail & wholesale price forecasting, distillate crack spread modeling, & commercial trucking fuel logistics. |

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

### Phase 4: Regular Model v1.4 "Dubbs" (Finlight-LLM Engine & Automated Monitors - Current)
* *Named in honor of Carbon Petroleum Dubbs, pioneer of industrial thermal petroleum cracking.*
* Ingested real-time financial energy headlines via `finlight.me` API during active US trading hours.
* Implemented hard quota safety valve ledger (`data/finlight_quota.json`) enforcing a 150 call/month safety cap.
* Econometrically validated Executive Social Media Weekend Market Gap Multiplier ($1.42\times$ Monday open volatility).
* Deployed automated Developer Catalog Monitor (`src/catalog_monitor.py`) across 6 public developer indexes and arXiv Research Paper Monitor (`src/arxiv_monitor.py`).

---

## 🎯 Future Development Roadmap

### Milestone 1: Regular Model v1.5 "Houdry" (Intraday High-Frequency Tick Calibration)
* *Named in honor of Eugène Houdry, inventor of catalytic cracking.*
* **Objective:** Expand time-series granularities from daily settlement prices to 15-minute intraday tick updates during market open hours.
* **Target Model Iteration:** Regular Model v1.5 "Houdry"

### Milestone 2: Regular Model v1.6 "Ipatieff" (PADD 3 Gulf Coast Export Terminal Dynamics)
* *Named in honor of Vladimir Ipatieff, pioneer of catalytic alkylation and high-octane fuel synthesis.*
* **Objective:** Incorporate Houston/Galveston marine export berth loadings, Beaumont-Port Arthur refining capacity, and PADD 3 waterborne export pricing.
* **Target Model Iteration:** Regular Model v1.6 "Ipatieff"

### Milestone 3: Diesel Model v1.0 "Diesel" (ULSD Price Forecasting & Distillate Crack Spread Modeling)
* *Named in honor of Rudolf Diesel, thermal engineer and inventor of the compression-ignition engine.*
* **Objective:** Expand Midgley beyond unleaded gasoline to launch a dedicated Ultra-Low Sulfur Diesel (ULSD) forecasting lineage, modeling distillate crack spreads, heating oil futures, and commercial freight logistics telemetry.
* **Target Model Lineage:** Diesel Model v1.0 "Diesel"

### Milestone 4: Regular Model v2.0 "Hubbert" (Multi-LLM Consensus Extraction Engine)
* *Named in honor of M. King Hubbert, geophysicist and pioneer of peak oil curve modeling.*
* **Objective:** Enable multi-provider parallel voting (Google Gemini 2.5 Flash + Anthropic Claude 3.5 Haiku + OpenAI GPT-4o-mini) for high-impact geopolitical news events.
* **Target Model Iteration:** Regular Model v2.0 "Hubbert"
