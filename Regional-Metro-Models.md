# 🗺️ Regional Metro Calibration Models & Geographic Sub-Packages

Midgley calibrates national wholesale RBOB futures (`RB=F`) to regional retail pump prices using modular subpackages located in `src/locations/`. Each regional calibration agent incorporates localized rack margins, delivery hub logistics, state tax burdens, refining infrastructure, and local weather/seismic alert vectors across **18 Canonical Regional Calibration Hubs** covering all Petroleum Administration for Defense Districts (PADDs 1 through 7).

---

## 🏗️ 18 Canonical Regional Metro Calibration Specifications

### 1. Tulsa Metro Model (`src/locations/tulsa/`)
* **PADD Region:** PADD 2 (Mid-Continent)
* **Key Delivery Hub:** Cushing, OK WTI Futures Delivery Hub
* **Refining Infrastructure:** West Tulsa HF Sinclair Refinery (125,000 bpd capacity)
* **Calibration Equation:**
  $$P_{\text{Tulsa Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin}_{\text{Tulsa}} + T_{\text{OK Tax}}$$
* **Local Shocks Modeled:** HF Sinclair refinery outages, Cushing pipeline spills, SPC convective tornado outlooks for Tulsa County (`OKZ060`).

---

### 2. Newark Metro Model (`src/locations/newark/`)
* **PADD Region:** PADD 1B (Central Atlantic)
* **Refining Infrastructure:** PBF Delaware City Refinery (190,000 bpd capacity)
* **Delivery & Logistics Corridors:** Delaware Bay deepwater lightering (Big Stone Anchorage), USGS Delaware River cooling water temperature thermal limits (`01477050`), estuarine salinity front tracking (`00095`), & Chesapeake & Delaware (C&D) Canal barge detour events.
* **Calibration Equation:**
  $$P_{\text{Newark Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin}_{\text{Newark}} + T_{\text{DE Tax}} + \Delta P_{\text{Canal Detour}}$$
* **Detour Premium Impact:** C&D Canal closure triggers a 300 nm marine detour around Delmarva Peninsula, causing a +$0.097/gal rack margin expansion ($p = 0.00191$).

---

### 3. Cincinnati Tri-State Metro Model (`src/locations/cincinnati/`)
* **PADD Region:** PADD 2 / Tri-State (OH / KY / IN)
* **Refining Infrastructure:** Marathon Catlettsburg, KY Refinery (290,000 bpd capacity)
* **Microstructure Cycles:** Asymmetric Edgeworth Price Cycling (quick sharp price jumps followed by slow undercutting decays).
* **Calibration Equations:**
  $$P_{\text{Cincinnati OH}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{OH Tax}} + \Delta P_{\text{River Draft}}$$
  $$P_{\text{Cincinnati KY}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{KY Tax}} + \Delta P_{\text{River Draft}}$$
* **Dual-State Tax Differential:** Ohio state fuel tax ($0.385/gal) vs Kentucky fuel tax ($0.315/gal), generating cross-river retail arbitrage.
* **USGS Ohio River Telemetry:** Gauging Cincinnati Ohio River stage (`03255000`) and Markland Locks low-water draft restrictions halting barge tows.

---

### 4. Charlotte Metro & Carolinas Hub Model (`src/locations/charlotte/`)
* **PADD Region:** PADD 1C (Lower Atlantic)
* **Refining Logistics:** 100% pipeline-dependent via Colonial Pipeline Lines 1 & 2 originating in Pasadena/Houston, TX.
* **Breakout Junctions:** Colonial Pipeline Paw Creek (Charlotte terminal farm) and Selma/Apex breakout hubs.
* **Consolidation Note:** Greenville, NC was consolidated into this unified Carolinas Calibration Hub (Issue #635).
* **Cross-Border Tax Differential:** North Carolina state fuel tax ($0.404/gal) vs South Carolina state tax ($0.288/gal).
* **Weather Alert Vectors:** Mecklenburg County (`NCZ071`) Catawba River flood stages and winter freezing rain/ice storms.

---

### 5. SF Bay Area 9-County Regional Model (`src/locations/bay_area/`)
* **PADD Region:** PADD 5 (West Coast)
* **Refining Infrastructure:** Chevron Richmond (245 kbpd), Valero Benicia (145 kbpd), Shell/PBF Martinez (157 kbpd), Phillips 66 Rodeo (140 kbpd renewable fuels).
* **Consolidation Note:** Oakland, CA was aliased and consolidated into this comprehensive 9-county regional model.
* **Regulatory Fuel Standard:** California CARB CaRFG reformulated gasoline mandate and Low Carbon Fuel Standard (LCFS) credit burdens ($0.953/gal combined state tax/regulatory wedge).
* **Physical Hazard Risk Matrix:** USGS Hayward Fault seismic pipeline trip valves, PG&E Public Safety Power Shutoffs (PSPS), and atmospheric river flood stages on the Carquinez Strait.

---

### 6. Port St. Lucie Metro Model (`src/locations/port_st_lucie/`)
* **PADD Region:** PADD 1C (Lower Atlantic - Florida Peninsula)
* **Refining Logistics:** Zero in-state refining capacity; >95% waterborne marine barge offloading dependency via Port Everglades (Fort Lauderdale) and Port Canaveral marine tanker terminals.
* **Calibration Equation:**
  $$P_{\text{PSL Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin} + T_{\text{FL Tax}} + \Delta P_{\text{Waterborne Detour}}$$
* **Weather & Marine Vulnerability:** Atlantic tropical cyclone tracks (hurricanes Ian, Nicole, Milton), St. Lucie County (`FLZ147`) evacuation demand surges, and Gulf-to-Atlantic Jones Act tanker transit delays.

---

### 7. Greater Chicago Metro Model (`src/locations/chicago/`)
* **PADD Region:** PADD 2 (Midwest)
* **Refining Infrastructure:** BP Whiting, IN (435,000 bpd capacity - largest inland refinery in the US) & CITGO Lemont, IL (177,000 bpd).
* **Pipelines & Corridors:** Wolverine, West Shore, Badger, and Explorer Pipelines connecting Lake Michigan terminals.
* **Microstructure Cycles:** Severe asymmetric Edgeworth price cycling across Cook County, DuPage County, and Northwest Indiana.
* **Tax Wedge:** Illinois combined state + Cook County + Chicago municipal fuel taxes ($0.550/gal baseline tax burden) vs Northwest Indiana tax relief ($0.380/gal differential).

---

### 8. Houston Metro & USGC Model (`src/locations/houston/`)
* **PADD Region:** PADD 3 (Gulf Coast)
* **Refining Infrastructure:** ExxonMobil Baytown (560 kbpd), Motiva Port Arthur (630 kbpd - largest refinery in North America), Marathon Galveston Bay (593 kbpd), Valero Houston (205 kbpd).
* **Pipeline Corridors:** Origin point for Colonial Pipeline Lines 1 & 2 (carrying 2.5 million bpd to East Coast) and Explorer Pipeline (to Midwest).
* **Market Characteristics:** Lowest statutory fuel excise taxes ($0.200/gal), zero pipeline transport markup, direct correlation with international export parity and USGC waterborne tanker loadings.

---

### 9. Los Angeles Basin Model (`src/locations/los_angeles/`)
* **PADD Region:** PADD 5 (West Coast - Southern California)
* **Refining Infrastructure:** Marathon Carson/Wilmington (363 kbpd), Chevron El Segundo (269 kbpd), PBF Torrance (166 kbpd), Valero Wilmington (135 kbpd).
* **Logistics:** Kinder Morgan SFPP pipeline system (North Line to Central Valley, East Line to Barstow/Vegas, West Line to San Diego) and San Pedro Bay marine tanker moorings.
* **Regulatory Compliance:** Strict South Coast Air Quality Management District (SCAQMD) and CARB CaRFG specifications with ultra-tight seasonal summer/winter blend transitions.

---

### 10. Denver Metro & Rocky Mountain Hub (`src/locations/denver/`)
* **PADD Region:** PADD 4 (Rocky Mountain)
* **Refining Infrastructure:** Suncor Commerce City Refinery (103,000 bpd capacity - sole refinery in Colorado).
* **High-Altitude Specifications:** Statutory 85-octane regular unleaded allowed due to high atmospheric altitude (>5,000 ft), lowering refining blending expense.
* **Winter Weather Risks:** Severe Front Range blizzard closures on I-70/I-25 corridors and sub-zero freeze-offs in the DJ Basin.

---

### 11. New York Harbor & NY State Hub (`src/locations/new_york/`)
* **PADD Region:** PADD 1B (Central Atlantic)
* **Refining Infrastructure:** Phillips 66 Bayway, NJ (258 kbpd), New York Harbor barge terminals, Buckeye Pipeline.
* **Logistics & Delivery:** Northern terminus of Colonial Pipeline; marine barge transfers to Long Island Sound and Hudson River terminals up to Albany.
* **Urban vs Rural Wedge:** Manhattan and Westchester congestion premiums vs Upstate Albany/Adirondack distribution markups.

---

### 12. Seattle-Tacoma & Puget Sound (`src/locations/seattle/`)
* **PADD Region:** PADD 5B (Pacific Northwest)
* **Refining Infrastructure:** bp Cherry Point (242 kbpd) & Phillips 66 Ferndale (105 kbpd) in Whatcom County.
* **Pipeline:** Olympic Pipeline System running north-south from Puget Sound refineries to Portland, OR.
* **CARB Decoupling (Issue #622):** Explicitly decoupled from California CARB rules; Washington Climate Commitment Act (CCA) carbon allowances modeled independently.

---

### 13. Phoenix Metro & Desert Southwest (`src/locations/phoenix/`)
* **PADD Region:** PADD 5C (Desert Southwest)
* **Refining Infrastructure:** Zero in-state refineries; 100% dependent on interstate pipeline shipments via Kinder Morgan SFPP West Line (from LA Basin) and East Line (from El Paso, TX).
* **Market Dynamics:** Dual-source arbitrage where prices swing dynamically based on LA vs Gulf Coast refining outages.

---

### 14. Anchorage & Southcentral Alaska Hub (`src/locations/anchorage/`)
* **PADD Region:** PADD 5D (Alaska)
* **Refining Infrastructure:** Marathon Kenai Refinery (68 kbpd) on the Cook Inlet.
* **Distribution Logistics:** Cook Inlet ice-class marine product tankers and Alaska Railroad tank car corridors to Fairbanks.
* **Lowest Fuel Tax:** State gasoline tax rate of $0.0895/gal (lowest in the United States).

---

### 15. Honolulu & Oahu Island Hub (`src/locations/honolulu/`)
* **PADD Region:** PADD 5D (Hawaii)
* **Refining Infrastructure:** Par Hawaii Kapolei Refinery (94 kbpd) on Oahu.
* **Logistics:** Young Brothers inter-island tug-and-barge transshipments to Maui, Kauai, and Hawaii Island.
* **Import Parity:** Dependent on foreign crude tankers (crude imports from South America and Asia-Pacific).

---

### 16. Hagåtña & Apra Harbor, Guam (`src/locations/guam/`)
* **PADD Region:** PADD 7 (Western Pacific Territories)
* **Logistics:** 100% ocean-tanker import dependence via Asia-Pacific refiners (Singapore and South Korea MOPS 92 RON gasoline benchmark).
* **Infrastructure:** Cabras Island Fuel Pier, Mobil and Shell marine storage headers at Apra Harbor.
* **Typhoon Vulnerability:** Super typhoon port closures, naval fuel replenishment competition, and long-lead maritime supply lines.

---

### 17. San Juan Metro & U.S. Caribbean Territories (`src/locations/san_juan/`)
* **PADD Region:** PADD 6 (Caribbean Territories)
* **Logistics:** Waterborne Jones Act product tankers from Houston and Corpus Christi, TX, plus USVI storage terminals.
* **Regulatory Oversight:** Puerto Rico Department of Consumer Affairs (DACO) statutory maximum gross profit margin caps on wholesale and retail fuel distributors.
* **Hurricane Tracking:** Comprehensive Caribbean tropical cyclone disruption tracking across San Juan Bay tanker moorings.

---

### 18. Boston Metro & New England Hub (`src/locations/boston/`)
* **PADD Region:** PADD 1A (New England)
* **Refining Infrastructure:** Irving Oil Saint John Refinery (320 kbpd, New Brunswick, Canada) and waterborne tanker imports into Boston Harbor.
* **Winter Distillate Competition:** Severe seasonal margin spikes when winter cold snaps trigger dual-fuel power generation switching from natural gas to fuel oil/ULSD.

---

## 🗺️ GeoPandas Spatial Distance-Decay & Refinery Buffering Engine (Issue #95)

Midgley integrates **GeoPandas** (`geopandas`) and **Shapely** (`shapely`) in `src/spatial_refinery.py` to calculate spatial distance-decay factors from oil refineries, pipeline corridors, and petroleum marine terminals to regional retail gas station clusters.

### Spatial Engine Features:
- **WGS84 Point Indexing & Web Mercator Projection (`EPSG:3857`):** Maps key refining assets and metro cluster centroids.
- **Multi-Ring Spatial Buffer Polygons:** Generates buffer polygon rings (`25mi`, `50mi`, `100mi`, `250mi`, `500mi`) around refining infrastructure.
- **Exponential Spatial Attenuation:** Computes exponential spatial decay weights:
  $$w(d) = \exp\left(-\frac{d}{150.0}\right)$$
- **Refinery Outage Shock Propagation Multiplier ($\Delta P_{\text{shock}}$):** Scales localized price shock impact by refinery capacity (bpd), outage severity, and spatial distance-decay weight $w(d)$.
- **Spherical Haversine Fallback Engine:** Automatically falls back to mathematical Haversine calculations when GeoPandas is uninstalled in lightweight container environments.
