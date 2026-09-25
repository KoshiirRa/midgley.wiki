# 🚛 Ultra-Low Sulfur Diesel (ULSD) & Distillate Forecasting Engine

Midgley features a dedicated **Ultra-Low Sulfur Diesel (ULSD) & Distillate Regional Forecasting Engine** (`src/diesel_regional.py`, Issues #41, #461, #463) that models national wholesale distillate crack spreads, heating oil futures (`HO=F`), regional transportation logistics, state/CARB regulatory overheads, and extreme weather shock dynamics.

> [!NOTE]
> **Experimental Simulation Engine (Issue #463):** The regional diesel forecasting agent is currently operating as an **Experimental Simulation** (`status: "EXPERIMENTAL_SIMULATION"`, `is_simulation: True`) evaluated alongside weekly model reviews. Ground truth backfills are routed directly to official EIA weekly retail diesel series (`GASDESW`, `GASDESWMW`, `GASDESW01B`, `GASDESWCA`, Issue #461) within a 7-day survey window.


---

## 1. Overview & Architecture

While gasoline demand is dominated by light-duty passenger vehicle commuting and seasonal summer driving patterns, diesel and distillate fuels are driven by industrial freight transport, commercial rail, agricultural planting/harvest cycles, and winter space heating demand.

```
       ┌─────────────────────────────────────────────────────────────┐
       │     WHOLESALE COMMODITY & DISTILLATE FUTURES FEEDS          │
       │  • NYMEX Heating Oil / Distillate Futures (HO=F)             │
       │  • Brent & Cushing WTI Crude Benchmarks (CL=F, BZ=F)        │
       │  • 3-2-1 & 5-3-2 Distillate Crack Margins                   │
       └──────────────────────────────┬──────────────────────────────┘
                                      │
                                      ▼
       ┌─────────────────────────────────────────────────────────────┐
       │         ULSD 5-DAY RIDGE FORECASTING ESTIMATOR              │
       │  • Distillate Crack Spread Dynamics: (P_HO - P_WTI / 42)    │
       │  • EPA Renewable Fuel Standard (RFS2) D4 Biomass RINs       │
       │  • Industrial Freight Momentum (BTS Freight Index & FHWA)    │
       └──────────────────────────────┬──────────────────────────────┘
                                      │
                                      ▼
       ┌─────────────────────────────────────────────────────────────┐
       │         REGIONAL RETAIL CALIBRATION AGENTS                  │
       │  • Tulsa / PADD 2: Agricultural & pipeline baseline         │
       │  • Newark / PADD 1B: Heating oil & Delmarva marine lightering│
       │  • Cincinnati / Tri-State: Ohio River low-water barge draft │
       │  • Greenville & Charlotte / PADD 1C: Colonial Line 2 tariff │
       │  • Oakland / PADD 5: CARB Renewable Diesel mandate + LCFS   │
       │  • Port St. Lucie / PADD 1C: Waterborne terminal freight    │
       └─────────────────────────────────────────────────────────────┘
```

---

## 2. Mathematical Formulations & Distillate Crack Spreads

### Prompt Distillate Crack Spread Formulation ($/bbl & $/gal)
The fundamental economic margin driving diesel refining profitability is the prompt heating oil crack spread:

$$\text{Crack}_{\text{Distillate}} (\$/\text{bbl}) = P_{\text{HO=F}} \times 42 - P_{\text{WTI}}$$

$$\text{Crack}_{\text{Distillate}} (\$/\text{gal}) = P_{\text{HO=F}} - \frac{P_{\text{WTI}}}{42}$$

### Standardized 3-2-1 Refinery Margin
Refineries cracking 3 barrels of crude into 2 barrels of gasoline (RBOB) and 1 barrel of distillate (Heating Oil):

$$\text{Crack}_{3\text{-}2\text{-}1} (\$/\text{bbl}) = \frac{2 \cdot (P_{\text{RBOB}} \times 42) + 1 \cdot (P_{\text{HO}} \times 42) - 3 \cdot P_{\text{WTI}}}{3}$$

---

## 3. Statutory Tax & Regulatory Burdens

| Jurisdiction / Component | Gasoline Tax Rate | Diesel Tax Rate | Regulatory Standard |
| :--- | :--- | :--- | :--- |
| **Federal Excise Tax** | $\$0.184/\text{gal}$ | **$\$0.244/\text{gal}$** | 26 U.S.C. § 4081 |
| **PADD 2 (Tulsa, OK)** | $\$0.200/\text{gal}$ | $\$0.190/\text{gal}$ | Standard ULSD (15 ppm S) |
| **PADD 1B (Newark, DE)** | $\$0.230/\text{gal}$ | $\$0.220/\text{gal}$ | ASTM D975 S15 |
| **PADD 2 (Cincinnati, OH)**| $\$0.385/\text{gal}$ | $\$0.470/\text{gal}$ | Ohio Motor Fuel Excise |
| **PADD 1C (NC / SC)** | $\$0.404/\text{gal}$ | $\$0.404/\text{gal}$ | Variable Wholesale Component |
| **PADD 1C (Port St. Lucie)**| $\$0.384/\text{gal}$ | $\$0.384/\text{gal}$ | Florida State + Local Option |
| **PADD 5 (Oakland, CA CARB)**| $\$0.596/\text{gal}$ + Cap-Trade | **$\$1.120/\text{gal}$ Total** | CARB RD / LCFS / D4 RINs |

---

## 4. Counterfactual Distillate Shock Scenarios

The engine provides calibrated shock multipliers in `DIESEL_SHOCK_SCENARIOS`:

1. **Colonial Pipeline Line 2 Distillate Rupture (`colonial_line2_outage`):**
   - **Mechanism:** Unplanned halt on Colonial Line 2 (850,000 bpd distillate capacity from Gulf Coast to East Coast).
   - **Impact:** $+\$0.285/\text{gal}$ retail jump ($+7.2\%$) across PADD 1B/1C markets.
2. **Northeast Polar Vortex & Heating Oil Crunch (`northeast_polar_vortex`):**
   - **Mechanism:** Severe Arctic freeze across New England and Mid-Atlantic driving peak space-heating oil demand.
   - **Impact:** $+\$0.340/\text{gal}$ ($+8.8\%$) spike on New York Harbor rack pricing.
3. **Midwest Agricultural Planting Rush (`midwest_ag_planting_surge`):**
   - **Mechanism:** Spring field preparation surging off-road and on-road diesel consumption across Corn Belt states.
   - **Impact:** $+\$0.145/\text{gal}$ ($+3.9\%$) seasonal rack margin expansion.

---

## 5. Bitemporal Vintage Persistence (`data/diesel_vintages.json`)

To prevent lookahead bias in historical model backtests, all live and evaluated diesel price observations are stored with explicit bitemporal timestamps (`as_of` and `valid_date`) via `save_diesel_vintage_record()` and queryable point-in-time via `get_diesel_vintages_as_of()`.
