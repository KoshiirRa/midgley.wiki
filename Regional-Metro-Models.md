# 🗺️ Regional Metro Calibration Models

Midgley calibrates national wholesale RBOB futures (`RB=F`) to regional retail pump prices using modular subpackages located in `src/locations/`. Each regional calibration agent incorporates localized rack margins, delivery hub logistics, state tax burdens, refining infrastructure, and local weather/seismic alert vectors.

---

## Active Regional Metro Calibration Specifications

### 1. Tulsa Metro Model (`src/locations/tulsa/`)
* **PADD Region:** PADD 2 (Midwest)
* **Key Delivery Hub:** Cushing, OK WTI Futures Delivery Hub
* **Refining Infrastructure:** West Tulsa HF Sinclair Refinery (125,000 bpd capacity)
* **Calibration Equation:**

$$
P_{\text{Tulsa Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin}_{\text{Tulsa}}
$$

* **Local Shocks Modeled:** HF Sinclair refinery outages, Cushing pipeline spills, SPC convective tornado outlooks for Pitt/Tulsa counties.

---

### 2. Newark Metro Model (`src/locations/newark/`)
* **PADD Region:** PADD 1B (Central Atlantic)
* **Refining Infrastructure:** PBF Delaware City Refinery (180,000 bpd capacity)
* **Delivery & Logistics Corridors:** Delaware Bay deepwater lightering (Big Stone Anchorage), USGS Delaware River cooling water temperature thermal limits (`01477050`), estuarine salinity front tracking (`00095`), & Chesapeake & Delaware (C&D) Canal barge detour events.
* **Calibration Equation:**

$$
P_{\text{Newark Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin}_{\text{Newark}} + \Delta P_{\text{Canal Detour}}
$$

* **Detour Premium Impact:** C&D Canal closure triggers a 300 nm marine detour around Delmarva Peninsula, causing a +$0.097/gal rack margin expansion ($p = 0.00191$).

---

### 3. Cincinnati Tri-State Metro Model (`src/locations/cincinnati/`)
* **PADD Region:** PADD 2 / Tri-State (OH / KY / IN)
* **Refining Infrastructure:** Marathon Catlettsburg, KY Refinery (291,000 bpd capacity)
* **Calibration Equations:**

$$
P_{\text{Cincinnati OH}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{OH Tax}} + \Delta P_{\text{River Draft}}
$$

$$
P_{\text{Cincinnati KY}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{KY Tax}} + \Delta P_{\text{River Draft}}
$$

* **Dual-State Tax Differential:** 
  - Ohio State Motor Fuel Tax: $0.385/gal
  - Kentucky State Motor Fuel Tax: $0.260/gal
  - Persistent Cross-River Retail Price Differential: ~$0.125/gal
* **Marine Freight Bottleneck:** Lower Mississippi and Ohio River barge low-water draft restrictions monitored via real-time USGS telemetry at Cairo, IL (`03612500`), Memphis, TN (`07032000`), and Cincinnati (`03255000`).

---

### 4. Greenville Metro Model (`src/locations/greenville/`)
* **PADD Region:** PADD 1C (Lower Atlantic)
* **Pipeline Infrastructure:** Colonial Pipeline Line 1 & Line 2 breakout hubs at Selma, NC and Apex, NC.
* **Calibration Equation:**

$$
P_{\text{Greenville Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{NC Tax}} + \Delta P_{\text{Tar River Flood}}
$$

* **State Tax Rate:** North Carolina Motor Fuel Tax ($0.404/gal variable formula).
* **Local Shocks Modeled:** Tar River flooding alerts via NOAA NCZ081 & Atlantic hurricane landfall tracks.

---

### 5. Charlotte Metro Model (`src/locations/charlotte/`)
* **PADD Region:** PADD 1C (Lower Atlantic)
* **Distribution Logistics:** Colonial Pipeline Paw Creek Petroleum Distribution Terminal & Plantation Pipeline interconnects.
* **Calibration Equation:**

$$
P_{\text{Charlotte Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{NC Tax}} + \Delta P_{\text{Paw Creek Corridor}}
$$

* **Cross-Border Tax Gap:** North Carolina ($0.404/gal) vs South Carolina ($0.288/gal) creating a persistent ~$0.116/gal border price jump.
* **Local Weather Shocks:** Catawba River basin flooding & winter ice storm alerts (NOAA NCZ071).

---

### 6. Port St. Lucie Metro Model (`src/locations/port_st_lucie/`)
* **PADD Region:** PADD 1C (Lower Atlantic / Treasure Coast)
* **Supply Chain Infrastructure:** 100% reliant on waterborne marine tank barges offloading at Port Everglades (Fort Lauderdale) & Port Canaveral (Cape Canaveral) (0 crude oil refineries and 0 interstate refined product pipelines entering South Florida).
* **Tank-Truck Corridors:** I-95 & Florida's Turnpike tank-truck freight movements.
* **Hydrological Ingestion:** USGS Gulf Coast marine departure risk telemetry (Houston Ship Channel `08077637`, Belle Chasse `07374525`, Lake Charles `08017044`) and St. Johns River (`02246500`).
* **Calibration Equation:**

$$
P_{\text{Port St. Lucie Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{FL Tax}} + \Delta P_{\text{Marine Waterborne}}
$$

* **State & Local Option Tax Burden:** Florida State Motor Fuel Tax + St. Lucie County local option tax ($0.384/gal state/local; $0.568/gal total with $0.184/gal federal tax).
* **Local Hazard Shocks:** Port Everglades deluge/flooding rack halts, Category 3+ Atlantic hurricane landfalls & port closures, Straits of Florida marine tanker transit bottlenecks (NOAA FLZ147 / Zip 34952).

---

### 7. Oakland & SF Bay Area Model (`src/locations/oakland/`)
* **PADD Region:** PADD 5 (West Coast / High-Cost Benchmark)
* **Calibration Equation:**

$$
P_{\text{Oakland Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{CARB Burden}} + \Delta P_{\text{Local Hazard}}
$$

* **Statutory CARB & Tax Burden ($0.953/gal Total Overhead):**
  - CA State Excise Tax: $0.596/gal
  - Cap-and-Trade Carbon Overhead: ~$0.250/gal
  - LCFS (Low Carbon Fuel Standard) Credit Fee: ~$0.185/gal
  - UST & Local Sales Taxes: ~$0.150/gal
* **Refining Infrastructure:** Chevron Richmond (245,000 bpd), PBF Martinez, Valero Benicia.
* **Estuarine & Hydrological Risk:** USGS Carquinez Strait (`11455780`) specific conductance and Sacramento River runoff (`11447650`) tracking atmospheric river berthing and draft disruptions.
* **Severe Local Hazard Shocks:** USGS Hayward/San Andreas fault seismic quakes (M ≥ 6.0), CAL FIRE & PG&E Public Safety Power Shutoff (PSPS) refinery blackouts, NOAA PTWC tsunami berth closures.

---

## 🛠️ Protocol for Adding New Regional Models

Whenever a new regional metro model or locale subpackage is introduced to the codebase:

1. **Subpackage Creation:** Create `src/locations/<new_locale>/` with `__init__.py`, `regional.py`, and `main.py`.
2. **Metadata & Live Data Feeds:** Define the PADD region, primary rack delivery hub, and local fuel tax structure.
3. **Refinery & Logistic Factors:** Incorporate local refinery capacity, pipeline supply lines, or marine shipping bottlenecks.
4. **Local Hazard Alerts:** Map NOAA weather zipcodes (`wxs.us`) or regional risk vectors (flooding, seismic, ice, power grid).
5. **Wiki Documentation Update (Mandatory):** Immediately update this page (`Regional-Metro-Models.md`) with the new locale's complete calibration specifications, margin equation, and shock sensitivities.
6. **Webhook Locale Routing Registration:** Update `resolve_target_locales()` and `TRIGGER_KEYWORDS` in `src/intraday_event_monitor.py` to register the new region's name, primary refining hubs, pipelines, and logistics keywords so Strategy 4 incoming webhooks route relevant breaking news alerts directly to the new regional calibration agent (see [[Incoming-Webhook-Formatting-Guide]]).


---

## 🏗️ Decoupled Regional Driver Metadata Architecture (Issue #35)

As of **v0.3.3**, regional driver metadata, refining logistics, tax structures, delivery hub dynamics, and shock scenarios are decoupled from HTML template strings into structured JSON profiles maintained under `data/regional_metadata/<region_id>.json` (e.g. `tulsa_ok.json`, `newark_de.json`, `cincinnati_oh.json`, `greenville_nc.json`, `charlotte_nc.json`, `port_st_lucie_fl.json`, `oakland_ca.json`, `bayarea_ca.json`).

When adding a new regional metro calibration agent:
1. Create a JSON metadata profile in `data/regional_metadata/<new_region>.json` following the schema defined in `src/regional_metadata.py`.
2. Import `render_regional_driver_cards_html` from `src.regional_metadata` inside `src/dashboard_generator.py` and bind `{{REGIONAL_CARDS}}` in the locale template.
3. Register the region's keywords in `src/intraday_event_monitor.py` for Strategy 4 incoming webhook target locale resolution.


---

## 🗺️ GeoPandas Spatial Distance-Decay & Refinery Buffering Engine (Issue #95)

Midgley integrates **GeoPandas** (geopandas) and **Shapely** (shapely) in src/spatial_refinery.py to calculate spatial distance-decay factors from oil refineries, pipeline corridors, and petroleum marine terminals to regional retail gas station clusters.

### Spatial Engine Features:
- **WGS84 Point Indexing & Web Mercator Projection (EPSG:3857):** Maps 11 key refining assets (West Tulsa, PBF Delaware City, Marathon Catlettsburg, Chevron Richmond, Valero Benicia, Shell/PBF Martinez, Colonial Pipeline Selma/Paw Creek, Port Everglades, Port Canaveral, Wood River) and metro cluster centroids.
- **Multi-Ring Spatial Buffer Polygons:** Generates buffer polygon rings (25mi, 50mi, 100mi, 250mi, 500mi) around refining infrastructure.
- **Exponential Spatial Attenuation:** Computes exponential spatial decay weights:


w(d) = \exp\left(-\frac{d}{150.0}\right)


- **Refinery Outage Shock Propagation Multiplier ($\Delta P_{\text{shock}}$):** Scales localized price shock impact by refinery capacity ($	ext{bpd}$), outage severity, and spatial distance-decay weight (d)$.
- **Spherical Haversine Fallback Engine:** Automatically falls back to mathematical Haversine calculations when GeoPandas is uninstalled in lightweight container environments.


---

## 🚗 Metro Commuter Dependency & Demand Elasticity Calibration (Issue #75)

Each regional metro model profile (`data/regional_metadata/*.json`) is calibrated with localized Census ACS commuter demographics:
* **Tulsa, OK:** $91.7\%$ vehicle dependency ratio, $1.95$ vehicles/hh, $21.8$ min commute $\rightarrow$ Inelastic demand score $0.885$ (High pricing power).
* **Greenville, NC:** $91.9\%$ vehicle dependency ratio, $1.88$ vehicles/hh, $21.2$ min commute $\rightarrow$ Inelastic demand score $0.879$.
* **Cincinnati, OH:** $87.0\%$ vehicle dependency ratio, $1.86$ vehicles/hh, $25.1$ min commute $\rightarrow$ Inelastic demand score $0.814$.
* **Newark, DE:** $82.0\%$ vehicle dependency ratio, $1.74$ vehicles/hh, $26.4$ min commute $\rightarrow$ Inelastic demand score $0.732$.
* **Oakland / Bay Area, CA:** $67.0\%$ vehicle dependency ratio, $12.5\%$ public transit share, $18.5\%$ WFH $\rightarrow$ Inelastic demand score $0.548$ (Higher consumer substitution elasticity).

---

---

## 🚛 Ultra-Low Sulfur Diesel (ULSD) & Distillate Engine (Issue #41)
In addition to retail gasoline forecasting, Midgley includes the **ULSD Distillate Regional Calibration Engine** (`src/diesel_regional.py`), which models prompt heating oil crack futures (`HO=F`), 3-2-1 margins, federal/state diesel tax differentials ($0.244/gal federal excise), EPA D4 Biomass RINs, and regional freight bottlenecks. For full details, see [[ULSD-Distillate-Engine]].

---

## ⛽ Synchronized Dynamic Pricing & Elimination of Static Anchors (Issue #261)
All 13 regional models now operate on live multi-tier scraper ingestion with zero reliance on hardcoded static anchors during active market hours:
- **National Baseline Wholesale (RB=F):** $4.329/gal live US average.
- **Tulsa, OK Metro Retail:** $3.948/gal live AAA Tulsa.
- **Newark, DE Metro Retail:** $4.359/gal live AAA Wilmington.
- **Cincinnati, OH & KY Tri-State:** $4.071/gal (OH) / $4.158/gal (KY) live AAA.
- **Oakland & SF Bay Area:** $6.069/gal (Oakland) / $6.170/gal (SF) live AAA.
- **Greenville & Charlotte, NC:** $4.034/gal (State Avg) / $4.129/gal (Charlotte) live AAA.
- **Port St. Lucie, FL:** $4.120/gal live AAA.

