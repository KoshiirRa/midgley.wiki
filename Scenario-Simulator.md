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

## ⚡ 4. REST API & MCP Interfaces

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
     -d '{"scenario_id": "port_st_lucie_hurricane", "locale": "port_st_lucie", "target_date": "2026-09-18"}'
```

### Model Context Protocol (MCP) Tools
* **`list_market_shock_scenarios(active_only, locale, target_date)`**: Lists scenarios augmented with seasonal plausibility tiers and precursor triggers.
* **`simulate_fuel_market_shock(locale, scenario_id, custom_shock_pct, target_date)`**: Simulates shock impact with plausibility evaluation and counterfactual warnings.

---

## 🔄 5. Weekly Model Review Closed-Loop Integration

Every Saturday during the automated weekly review runner (`src/weekly_issue_reporter.py`):
1. **Forward Plausibility Horizon Matrix:** Evaluates the next 7–14 days and generates a structured markdown summary of active, transitioning, and dormant shock scenarios.
2. **Weekly Plausible Shock Multi-Hub Stress Audit:** Automatically executes synthetic shock simulations on all currently plausible and prospective scenarios across all 7 regional hubs + National wholesale RBOB.
3. **Seasonal Issue Prioritization:** Dynamically boosts modeling priority scores for open GitHub issues touching active or imminent seasonal dynamics.
