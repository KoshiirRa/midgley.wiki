# 🧪 Seasonal Plausibility Gating & Counterfactual Scenario Simulator

The **Synthesis & Scenario Simulator Agent** (`src/scenario_engine.py` & `src/api_server.py`, Issue #300) evaluates counterfactual "What-If" market shocks across geopolitical, refining, weather, and executive social vectors with **dynamic seasonal, climatological, and regulatory plausibility gating**.

In addition to static presets, the engine formulates **prospective forward shock scenarios 1–14 days before they materialize in reality** using leading precursor telemetry.

```
                  ┌─────────────────────────────────────────────────────────────┐
                  │                 SCENARIO INVOCATION REQUEST                 │
                  │              (REST API, MCP Tool, or Weekly Audit)          │
                  └──────────────────────────────┬──────────────────────────────┘
                                                 │
                                                 ▼
                  ┌─────────────────────────────────────────────────────────────┐
                  │         1. REGISTRY LOOKUP & DATE-WINDOW EVALUATION         │
                  │       (SCENARIO_CLIMATOLOGY_REGISTRY & Date-Math Logic)     │
                  └──────────────────────────────┬──────────────────────────────┘
                                                 │
                     ┌───────────────────────────┴───────────────────────────┐
                     ▼                                                       ▼
      ┌──────────────────────────────┐                       ┌──────────────────────────────┐
      │   DATE OUTSIDE SEASON WINDOW │                       │    DATE WITHIN SEASON WINDOW │
      │   • Status: SEASONALLY_DORMANT                       │    • Status: SEASONALLY_PLAUSIBLE│
      │   • Counterfactual Warning   │                       │    • Plausibility Score: 0.70    │
      └──────────────┬───────────────┘                       └──────────────┬───────────────┘
                     │                                                       │
                     │                 ┌─────────────────────────────────────┘
                     │                 │ Live Physical Telemetry Triggered?
                     │                 ▼
                     │       ┌──────────────────────────────────────┐
                     │       │ ACTIVE PHYSICAL THREAT IDENTIFIED   │
                     │       │ • Status: ACTIVE_THREAT (Score 1.00) │
                     │       │ • NOAA SPC Risk, USGS Stage/Flow/Temp│
                     │       └──────────────────┬───────────────────┘
                     │                          │
                     ▼                          ▼
      ┌─────────────────────────────────────────────────────────────────────┐
      │                2. PROSPECTIVE PRECURSOR SYNTHESIS                   │
      │    (1–14 Days Lead Time for RVP Transition, Storms, Runoff)        │
      └──────────────────────────────────┬──────────────────────────────────┘
                                         │
                                         ▼
      ┌─────────────────────────────────────────────────────────────────────┐
      │            3. MULTI-HUB WEEKLY STRESS AUDIT & REPORTING             │
      │    (Plausibility Matrix & Seasonal Issue Ranking in Saturday Review)│
      └─────────────────────────────────────────────────────────────────────┘
```

---

## 🏛️ 1. Scenario Climatology & Seasonality Matrix

| Scenario ID | Category | Active Window | Peak Window | Live Telemetry Trigger |
| :--- | :--- | :--- | :--- | :--- |
| `greenville_hurricane` | Meteorological | **Jun 01 – Nov 30** | Aug 15 – Oct 15 | NOAA NHC Atlantic Storm Feeds |
| `port_st_lucie_hurricane`| Meteorological | **Jun 01 – Nov 30** | Aug 15 – Oct 15 | NOAA NHC Atlantic Storm Feeds |
| `polar_vortex_freeze` | Meteorological | **Dec 01 – Feb 28** | Jan 01 – Feb 15 | NOAA NWS Wind Chill / Hard Freeze Warnings |
| `summer_refinery_thermal_cutback` | Hydrological | **Jun 15 – Sep 15** | Jul 01 – Aug 31 | USGS River Water Temp $> 28^\circ\text{C}$ |
| `carb_transition` | Regulatory/Spec | **Feb 15 – May 01** | Mar 01 – Apr 15 | Statutory CARB CaRFG RVP Transition Schedule |
| `pge_psps_shutoff` | Meteorological/Fire | **Jul 01 – Nov 15** | Sep 01 – Oct 31 | NOAA SPC Fire Weather / Red Flag Warnings |
| `carquinez_atmospheric_river` | Hydrological | **Nov 01 – Apr 01** | Dec 15 – Feb 28 | USGS Sacramento River Flow Surge |
| `tulsa_tornado` | Convective Severe | **Mar 15 – Jun 30** | Apr 15 – May 31 | NOAA SPC Convective Risk $\ge \text{ENH}$ |
| `selma_outage` (microburst)| Convective Severe | **Apr 01 – Aug 31** | May 15 – Jul 15 | NOAA SPC Convective Risk $\ge \text{SLGT}$ |
| `mississippi_low_water` | Hydrological | **Aug 15 – Dec 15** | Sep 15 – Nov 15 | USGS Streamflow Gage Stage Deficit |
| `houston_ship_channel_closure`| Hydrological | **May 01 – Oct 31** | Jun 01 – Sep 30 | USGS San Jacinto Flow Runoff Surge |
| `cushing_spill` | Infrastructure | **Evergreen (Year-Round)** | N/A | Pipeline Pressure Disclosures |
| `hormuz_blockade` | Geopolitical | **Evergreen (Year-Round)** | N/A | Real-Time Maritime AIS Feeds |
| `suez_rerouting` | Geopolitical | **Evergreen (Year-Round)** | N/A | Real-Time Maritime AIS Feeds |
| `colonial_outage` | Infrastructure | **Evergreen (Year-Round)** | N/A | Pipeline Operator Disclosures |
| `marathon_outage` | Infrastructure | **Evergreen (Year-Round)** | N/A | Refinery Flaring / AQI Outage Feeds |
| `chevron_hydrocracker` | Infrastructure | **Evergreen (Year-Round)** | N/A | Refinery Flaring / AQI Outage Feeds |
| `hayward_quake` | Geophysical | **Evergreen (Year-Round)** | N/A | USGS Seismic Event Telemetry ($M \ge 6.0$) |
| `weekend_opec_post` | Executive Social | **Evergreen (Year-Round)** | N/A | Weekend Post Gap Ingestion |
| `weekend_tariff_declaration`| Executive Social | **Evergreen (Year-Round)** | N/A | Weekend Post Gap Ingestion |

---

## 🎯 2. Dynamic Plausibility Status Tiers (`PlausibilityStatus`)

* **`ACTIVE_THREAT` (Score: `1.0`):** Live telemetry indicates an active emergency watch, warning, or hazard in progress (e.g., active NHC named tropical cyclone, SPC Tornado Watch $\ge \text{ENH}$, USGS river water temp $> 28^\circ\text{C}$).
* **`SEASONALLY_PLAUSIBLE` (Score: `0.70`–`0.90`):** Target date falls within the climatological active/peak window.
* **`SEASONALLY_DORMANT` (Score: `0.10`):** Target date is outside active window; simulation executed as theoretical off-season counterfactual with transparent `plausibility_warning`.
* **`EVERGREEN` (Score: `0.80`):** Year-round infrastructure, pipeline, geopolitical, or trade policy event.
* **`PROSPECTIVE_FORWARD` (Score: `0.85`):** Forward scenario synthesized 1–14 days ahead of reality based on developing precursor indicators.

---

## 🔮 3. Prospective Forward Scenario Precursor Synthesis (1–14d Lead Time)

The Forward Outlook formulates prospective shock scenarios **before they occur in reality**:

1. **NOAA NHC 7-Day Tropical Outlooks:** Active tropical waves with $\ge 60\%$ formation probability synthesize forward tropical landfall scenarios along Florida / Carolinas terminal corridors.
2. **NOAA SPC Multi-Day Convective Outlooks:** Day 4–8 convective severe weather risks synthesize forward microburst/tornado scenarios for vulnerable rack hubs (West Tulsa, Selma NC).
3. **USGS Hydrological Drought Trends:** Rate-of-change ($\frac{dQ}{dt}$) in Mississippi/Ohio gage heights approaching critical draft thresholds synthesizes prospective shallow draft barge freight restrictions.
4. **Statutory Spec Transition Countdowns:** 14–21 days prior to statutory EPA/CARB summer-blend Reid Vapor Pressure (RVP) milestones, forward switchover squeeze scenarios are automatically primed.

---

## 🤖 4. MiroFish Multi-Agent Market Deliberation Cohort (`src/scenario_simulator.py`) (Issue #307)

Inspired by [666ghj/MiroFish](https://github.com/666ghj/MiroFish), Midgley incorporates a **4-persona deliberative market cohort** to model cross-commodity equilibrium, market disagreement, and causal decision propagation:

```mermaid
flowchart TD
    Catalyst["⚡ Shock Event / Headline"] --> Refiner["🏭 Agent_Refiner\n[Yields, Cracks, Slates]"]
    Catalyst --> Logistics["🚚 Agent_Logistics\n[Pipelines, River Drafts, Rack Basis]"]
    Catalyst --> Consumer["🚗 Agent_Consumer\n[Elasticity, Commute Volume]"]
    Catalyst --> Macro["📊 Agent_Macro\n[OVX Risk, OPEC+ Quotas]"]
    
    Refiner --> Consensus["🎯 Equilibrium Consensus\n(Disagreement Index σ)"]
    Logistics --> Consensus
    Consumer --> Consensus
    Macro --> Consensus
    
    Consensus --> RBOB["⛽ RBOB Gasoline ΔP"]
    Consensus --> HO["🚛 ULSD / Heating Oil ΔP"]
    Consensus --> Basis["📍 Regional Freight Basis ΔB"]
```

### Market Persona Taxonomy:
1. **`Agent_Refiner` (Refinery Operations & 3-2-1 Crack Spread Analyst):** Focuses on crude slates, FCCU/Hydrocracker status, refining yield loss, and product substitution.
2. **`Agent_Logistics` (Pipeline, River Barge & Waterborne Arbitrageur):** Focuses on Colonial Pipeline allocations, Ohio/Mississippi River barge tow drafts, terminal rack inventories, and freight basis.
3. **`Agent_Consumer` (Commercial Fleet & Retail Fuel Purchaser):** Focuses on demand destruction, commuter driving sensitivity, and retail margin resistance.
4. **`Agent_Macro` (Macro Strategist & Geopolitical Energy Analyst):** Focuses on Cboe OVX tail volatility, OPEC+ quotas, trade tariffs, and broader macroeconomic sentiment.

### Zero-Cost & Token-Efficiency Directives:
* **Single-Round Structured Prompt Consensus:** Prompts all 4 personas in a single JSON payload from Gemini 3.8 Flash (`COHORT_SIMULATION_PROMPT`) to prevent chat token loops.
* **Tier 3 Deterministic Elasticity Matrix Fallback:** 100% offline rule-based matrix covering 6 shock archetypes (refinery outage, pipeline disruption, meteorological, hydrological, geopolitical, regulatory spec) ensuring zero downtime and $0 API spend.
* **Behavioral Divergence Index ($\sigma$):** Quantifies market sentiment dispersion and uncertainty across personas.
* **Decision Graph Generation:** Automatically exports clean Mermaid flowchart markup (`flowchart TD`) and JSON causal graphs.
* **Feature Flag Toggle:** Configurable via `MIDGLEY_ENABLE_MULTI_AGENT_SIMULATION` (`0` default / `1` active) or `enable_cohort_simulation: bool` on API requests. Renders public dashboard status badge (`Multi-Agent Cohort: ON` vs `OFF`).

---

## ⚡ 5. REST API & MCP Interfaces

### `GET /api/v1/forecast/scenarios` (Scenario Discovery)
```bash
curl -X GET "http://localhost:8000/api/v1/forecast/scenarios?active_only=true&locale=oakland" \
     -H "X-API-Key: <your_api_key>"
```

### `POST /api/v1/forecast/simulate` (Shock Simulation)
```bash
curl -X POST "http://localhost:8000/api/v1/forecast/simulate" \
     -H "Content-Type: application/json" \
     -H "X-API-Key: <your_api_key>" \
     -d '{"scenario_id": "port_st_lucie_hurricane", "locale": "port_st_lucie", "target_date": "2026-09-18", "enable_cohort_simulation": true}'
```

### Model Context Protocol (MCP) Tools
* **`list_market_shock_scenarios(active_only, locale, target_date)`**: Lists scenarios augmented with seasonal plausibility tiers and precursor triggers.
* **`simulate_fuel_market_shock(locale, scenario_id, custom_shock_pct, target_date, enable_cohort_simulation, custom_headline)`**: Simulates shock impact with plausibility evaluation, 4-persona market deliberation, and Mermaid decision graphs.

---

## 🔄 6. Weekly Model Review Closed-Loop Integration

Every Saturday during the automated weekly review runner (`src/weekly_issue_reporter.py`):
1. **Forward Plausibility Horizon Matrix:** Evaluates the next 7–14 days and generates a structured markdown summary of active, transitioning, and dormant shock scenarios.
2. **Weekly Plausible Shock Multi-Hub Stress Audit:** Automatically executes synthetic shock simulations on all currently plausible and prospective scenarios across all 7 regional hubs + National wholesale RBOB.
3. **Seasonal Issue Prioritization:** Dynamically boosts modeling priority scores for open GitHub issues touching active or imminent seasonal dynamics.
