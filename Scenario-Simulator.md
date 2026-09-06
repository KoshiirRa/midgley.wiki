# 🧪 Counterfactual Scenario Simulator

The **Synthesis & Scenario Simulator Agent** (`src/locations/<location>/main.py`) evaluates counterfactual "What-If" market shocks across geopolitical, refining, weather, and executive social vectors.

---

## ⚡ Simulated Shock Impact Matrix

The table below details the calibrated price impact across modeled regions under specific shock scenarios:

| Scenario Description | Affected Region | Modeled Impact ($/gal) | Percentage Impact |
| :--- | :--- | :--- | :--- |
| **USGS Hayward Fault M ≥ 6.0 Seismic Quake & Pipeline Shutoff** | Oakland / SF Bay Area | +$0.420/gal | +8.48% |
| **PG&E PSPS Red Flag Wildfire Power Shutoff & Blackout** | Oakland / SF Bay Area | +$0.350/gal | +7.07% |
| **Chevron Richmond Refinery Unplanned Hydrocracker Outage** | Oakland / SF Bay Area | +$0.285/gal | +5.76% |
| **CARB CaRFG Summer-Blend Transition Compliance Surge** | Oakland / SF Bay Area | +$0.220/gal | +4.44% |
| **Red Sea / Suez Canal Maritime Rerouting Crisis** | National Wholesale RBOB | +$0.201/gal | +5.32% |
| **West Tulsa HF Sinclair Refinery EF-3 Tornado Shock** | Tulsa, OK | +$0.173/gal | +4.58% |
| **Cushing Keystone Pipeline Supply Spill** | Tulsa / National Wholesale | +$0.173/gal | +4.58% |
| **Port Everglades Terminal Deluge & Rack Halt** | Port St. Lucie | +$0.175/gal | +4.58% |
| **Category 3 Atlantic Hurricane Landfall & Port Closure** | Port St. Lucie | +$0.175/gal | +4.58% |
| **Marathon Catlettsburg KY Refinery Unplanned Outage** | Cincinnati Tri-State | +$0.165/gal | +4.78% |
| **NOAA PTWC Pacific Tsunami Berth Closure** | Oakland / West Coast | +$0.165/gal | +3.33% |
| **Lower Mississippi & Ohio River Low-Water Barge Bottleneck** | Cincinnati / Midwest | +$0.145/gal | +4.20% |
| **Straits of Florida Tanker Transit Bottleneck** | Port St. Lucie | +$0.110/gal | +2.88% |
| **Strait of Hormuz Tanker Blockade (21M bpd flow)** | National Wholesale RBOB | +$0.109/gal | +2.88% |
| **C&D Canal Detour Event (300 nm Marine Detour)** | Newark, DE | +$0.097/gal | +2.90% |
| **Houston Ship Channel Marine Fog & Storm Closure** | Port St. Lucie / National | +$0.180/gal | +5.33% |
| **Carquinez Strait Atmospheric River Deluge & Estuarine Runoff** | Oakland / SF Bay Area | +$0.155/gal | +3.13% |
| **Summer Refinery Cooling Water Thermal Cutback** | Newark / Midwest | +$0.085/gal | +2.54% |

---

## 📲 Executive Social Media Weekend Shock Simulations

When executive social media posts occur over the weekend while markets are closed, the simulator applies the **1.42× Monday Open Gap Multiplier**:

* **Weekend OPEC Talkdown Post:** Re-anchors Monday morning wholesale open to $3.780/gal (-$0.070/gal gap drop).
* **Weekend Energy Tariff Post:** Re-anchors Monday morning wholesale open to $3.780/gal (+$0.080/gal gap surge).

---

## 🔬 Executing Shock Simulations in Python

You can run scenario simulations programmatically using the CLI or location modules:

```python
from src.locations.oakland.main import run_oakland_scenario

# Run Hayward Fault Seismic Shock Simulation
result = run_oakland_scenario(scenario_name="hayward_fault_quake")
print(f"Base Price: ${result['base_price']:.3f}/gal")
print(f"Simulated Price: ${result['simulated_price']:.3f}/gal")
print(f"Delta: +${result['delta']:.3f}/gal ({result['pct_change']:.2f}%)")
```
