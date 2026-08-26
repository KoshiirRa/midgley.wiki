# 🗺️ Regional Metro Calibration Models

Midgley calibrates national wholesale RBOB futures (`RB=F`) to regional retail pump prices using modular subpackages located in `src/locations/`. Each regional calibration agent incorporates localized rack margins, delivery hub dynamics, state tax burdens, refining infrastructure, and local weather/seismic alert vectors.

---

## Active Regional Metro Calibration Specifications

### 1. Tulsa Metro Model (`src/locations/tulsa/`)
* **PADD Region:** PADD 2 (Midwest)
* **Base Retail Pump Price:** $3.890/gal
* **Key Delivery Hub:** Cushing, OK WTI Futures Delivery Hub
* **Refining Infrastructure:** West Tulsa HF Sinclair Refinery (125,000 bpd capacity)
* **Calibration Equation:** 
  \[
  P_{\text{Tulsa Retail}} = P_{\text{Wholesale RBOB}} + \text{Dynamic Rack Margin}_{\text{Tulsa}}
  \]
* **Local Shocks Modeled:** HF Sinclair refinery outages, Cushing pipeline spills, SPC convective tornado outlooks for Pitt/Tulsa counties.

---

### 2. Newark Metro Model (`src/locations/newark/`)
* **PADD Region:** PADD 1B (Central Atlantic)
* **Base Retail Pump Price:** $3.350/gal
* **Refining Infrastructure:** PBF Delaware City Refinery (180,000 bpd capacity)
* **Delivery & Logistics Corridors:** Delaware Bay deepwater lightering (Big Stone Anchorage) & Chesapeake & Delaware (C&D) Canal barge detour events.
* **Detour Premium Impact:** C&D Canal closure triggers a 300 nm marine detour around Delmarva Peninsula, causing a $+\$0.097/\text{gal}$ rack margin expansion ($p = 0.00191$).

---

### 3. Cincinnati Tri-State Metro Model (`src/locations/cincinnati/`)
* **PADD Region:** PADD 2 / Tri-State (OH / KY / IN)
* **Base Retail Pump Price:** $3.450/gal
* **Refining Infrastructure:** Marathon Catlettsburg, KY Refinery (291,000 bpd capacity)
* **Dual-State Tax Differential:** 
  - Ohio State Motor Fuel Tax: $\$0.385/\text{gal}$
  - Kentucky State Motor Fuel Tax: $\$0.260/\text{gal}$
  - Persistent Cross-River Retail Price Differential: $\approx \$0.125/\text{gal}$
* **Marine Freight Bottleneck:** Lower Mississippi and Ohio River barge low-water draft restrictions (Cairo, IL confluence & Memphis bottlenecks).

---

### 4. Greenville Metro Model (`src/locations/greenville/`)
* **PADD Region:** PADD 1C (Lower Atlantic)
* **Base Retail Pump Price:** $3.250/gal
* **Pipeline Infrastructure:** Colonial Pipeline Line 1 & Line 2 breakout hubs at Selma, NC and Apex, NC.
* **State Tax Rate:** North Carolina Motor Fuel Tax ($0.404/gal variable formula).
* **Local Shocks Modeled:** Tar River flooding alerts (NOAA NCZ081) & Atlantic hurricane landfall tracks.

---

### 5. Charlotte Metro Model (`src/locations/charlotte/`)
* **PADD Region:** PADD 1C (Lower Atlantic)
* **Base Retail Pump Price:** $3.280/gal
* **Distribution Logistics:** Colonial Pipeline Paw Creek Petroleum Distribution Terminal & Plantation Pipeline interconnects.
* **Cross-Border Tax Gap:** North Carolina ($0.404/gal) vs South Carolina ($0.288/gal) creating a persistent $\approx \$0.116/gal$ border price jump.
* **Local Weather Shocks:** Catawba River basin flooding & winter ice storm alerts (NOAA NCZ071).

---

### 6. Oakland & SF Bay Area Model (`src/locations/oakland/`)
* **PADD Region:** PADD 5 (West Coast / High-Cost Benchmark)
* **Base Retail Pump Price:** Oakland $4.950/gal | 9-County SF Bay Area $5.050/gal
* **Statutory CARB & Tax Burden ($0.953/gal Total):**
  - CA State Excise Tax: $0.634/gal
  - Cap-and-Trade Carbon Overhead: ~$0.250/gal
  - LCFS (Low Carbon Fuel Standard) Credit Fee: ~$0.185/gal
  - UST & Local Sales Taxes: ~$0.150/gal
* **Refining Infrastructure:** Chevron Richmond (245,000 bpd), PBF Martinez, Valero Benicia.
* **Severe Local Hazard Shocks:** USGS Hayward/San Andreas fault seismic quakes ($M \ge 6.0$), CAL FIRE & PG&E Public Safety Power Shutoff (PSPS) refinery blackouts, NOAA PTWC tsunami berth closures.

---

## 🛠️ Protocol for Adding New Regional Models

Whenever a new regional metro model or locale subpackage is introduced to the codebase:

1. **Subpackage Creation:** Create `src/locations/<new_locale>/` with `__init__.py`, `regional.py`, and `main.py`.
2. **Metadata & Base Pricing:** Define the PADD region, baseline pump price, primary rack delivery hub, and local fuel tax structure.
3. **Refinery & Logistic Factors:** Incorporate local refinery capacity, pipeline supply lines, or marine shipping bottlenecks.
4. **Local Hazard Alerts:** Map NOAA weather zipcodes (`wxs.us`) or regional risk vectors (flooding, seismic, ice, power grid).
5. **Wiki Documentation Update (Mandatory):** Immediately update this page (`Regional-Metro-Models.md`) with the new locale's complete calibration specifications, margin equation, and shock sensitivities.
