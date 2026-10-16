# 📡 Data Ingestion, Feeds & API Gateways

Midgley combines unstructured real-time news streams, terminal weather feeds, incoming HMAC webhooks, social feeds, and physical alternative volatility metrics into structured quantitative features.

---

## 1. Real-Time Financial News Feed & Quota Safety Valve
* **Module:** `src/finlight_feed.py`
* **API Provider:** `finlight.me` REST API
* **Coverage:** Ingests tier-1 energy news (Reuters, Bloomberg, Seeking Alpha, Investing.com) during active US commodity trading hours (08:00 AM – 05:00 PM EST, Mon–Fri).
* **Hard Quota Safety Valve Ledger (`data/finlight_quota.json`):**
  - Enforces a **150 call/month hard safety cap** (and 10 call/day burst limit) out of the 250 free tier allowance.
  - Automatically blocks outgoing API requests when the cap is reached, seamlessly falling back to cached SQLite entries or the Tier 3 Offline Rule-Based Lexicon.
  - Quota ledger status is exposed live at `GET /api/v1/system/quota`.

---

## 2. NOAA Weather Ingestion via Lightweight `wxs.us`
* **Module:** `src/noaa_weather.py`
* **Provider:** Lightweight terminal REST API (`t.wxs.us/location?format=json`) querying NWS alerts and SPC (Storm Prediction Center) convective outlooks.
* **Zipcode Targets:** `74101` (Tulsa), `19711` (Newark), `45202` (Cincinnati), `27834` (Greenville), `28202` (Charlotte), `34952` (Port St. Lucie), `94612` (Oakland).
* **Token Efficiency:** Achieves **90%–95% token savings** by pre-filtering raw text bulletins into ~150–300 tokens.
* **0-Token SPC Risk Mapping:** Maps categorical convective risks deterministically in Python without requiring LLM tokens:
  - `HIGH`: 1.0 | `MDT`: 0.8 | `ENH`: 0.6 | `SLGT`: 0.4 | `MRGL`: 0.2 | `NONE`: 0.0
* **Equation 3.1: Multi-Tiered Weather Vulnerability Matrix:**
  $$\mathbf{W}_t = \mathbf{W}_{\text{National Basins}} + \mathbf{W}_{\text{Tulsa}} + \mathbf{W}_{\text{Newark}} + \mathbf{W}_{\text{Cincinnati}} + \mathbf{W}_{\text{Greenville}} + \mathbf{W}_{\text{Charlotte}} + \mathbf{W}_{\text{Oakland}} + \mathbf{W}_{\text{Port St. Lucie}}$$
* **Regional Metro Weather Taxonomy:**
  - **Tier 1 (National Basins):** Gulf Coast hurricane tracks (PADD 3 refining corridor) & Permian/Bakken production basin polar vortex freezes.
  - **Tier 2 (Tulsa OK):** Tulsa County (`OKZ060`) EF-3 Tornado warnings (halting West Tulsa $125,000\text{ bpd}$ HF Sinclair loading racks, $+\$0.173/\text{gal}$ shock) and Cushing (`OKZ066`) sub-zero delivery freezes.
  - **Tier 2 (Newark DE):** New Castle County (`DEZ001`) Nor'easters & storm surges affecting PBF Delaware City ($180,000\text{ bpd}$) loading racks, Big Stone Anchorage deepwater lightering halts, and C&D Canal freeze lockouts.
  - **Tier 2 (Cincinnati OH/KY):** Hamilton County OH (`OHZ077`) & NKY (`KYZ091/092/093`) Ohio Valley flooding & Mississippi River low-water draft restrictions affecting river barge deliveries from Marathon Catlettsburg ($291,000\text{ bpd}$).
  - **Tier 2 (Greenville NC):** Pitt County (`NCZ081`) Atlantic hurricane coastal inundation, Tar River flood crests ($>19\text{ ft}$), and winter ice storms throttling Selma/Apex terminal rack dispatch on Colonial Pipeline Lines 1 & 2.
  - **Tier 2 (Charlotte NC):** Mecklenburg County (`NCZ071`) inland tropical cyclone wind gusts, Catawba River basin flooding, and severe convective power substation trips halting truck dispatches at Paw Creek petroleum tank farms.
  - **Tier 2 (Oakland & SF Bay Area CA):** Alameda County (`CAZ508`) & Contra Costa County (`CAZ511`) atmospheric river bomb cyclones, PG&E Public Safety Power Shutoffs (PSPS) / Diablo winds impacting Chevron Richmond ($245,000\text{ bpd}$) CaRFG units, and USGS Hayward Fault seismic pipeline shutoffs.
  - **Tier 2 (Port St. Lucie FL):** St. Lucie County (`FLZ147` / Zip `34952`) Atlantic hurricane evacuations/landfalls (Ian, Nicole, Milton), South Florida 25-inch flash flood rack washouts, and marine barge delays into Port Everglades and Port Canaveral berths.

---


---

## 2.2b Enverus Daily Rig Count & Basin Telemetry (src/enverus_rig_feed.py, Issues #533, #640)
* **Module:** `src/enverus_rig_feed.py` & `workers/enverus_scraper.ts`
* **Edge Scraper:** Cloudflare Browser Rendering API (`MYBROWSER` binding) accessing `https://www.enverus.com/dailyrigcount/` via edge Markdown conversion with 12-hour edge caching.
* **REST Failover:** Direct fallback to Drillinginfo API endpoints (`app.drillinginfo.com/drcservice/api/*`).
* **Bitemporal Tracking:** Persists release dates and publication timestamps to `data/enverus_rig_vintages.json`.
* **Basin Metrics Ingested:** Permian, Gulf Coast, Eagle Ford, Bakken, Williston, Appalachia, and Total US Daily Rig Counts.
* **Feature Injection:** `enverus_permian_rigs` and `enverus_gulf_coast_rigs` in the quantitative feature matrix replacing stale weekly multipliers.

## 3. Incoming Intraday Webhook Gateway & Payload Transformers (Issue #78)
* **Module:** `src/api_server.py` (`POST /api/v1/events/webhook`) & `src/intraday_event_monitor.py`
* **Purpose:** Enables external automation platforms (Zapier, IFTTT, TradingView, Google Alerts) to push real-time event alerts directly into Midgley.
* **Automatic Payload Transformers:** Accepts flexible JSON payload fields (`headline` $\leftarrow$ `title` / `text` / `summary` / `tweet_content` & `url` $\leftarrow$ `link` / `article_url`).
* **Locale Target Routing Matrix:** Automatically scans incoming headlines via `resolve_target_locales()` to route anomaly revisions directly to affected regional metro agents (`Tulsa`, `Newark`, `Cincinnati`, `Greenville`, `Charlotte`, `Oakland`, `Port_St_Lucie`, `National`).
* **HMAC Security Validation:**
  - Enforces HMAC-SHA256 signature verification via the `X-Midgley-Signature` header whenever `MIDGLEY_WEBHOOK_SECRET` is set in the environment.
  - Unauthorized or tampered requests are rejected immediately with HTTP 401.
* **Documentation & Recipes:** For complete formatting instructions, payload alias matrices, and provider setup recipes, see [[Incoming-Webhook-Formatting-Guide]].

---

## 4. Executive Social Feed & Weekend Market Gap Multiplier
* **Module:** `src/executive_social_feed.py`
* **Empirical Finding:** Statistical analysis ($p < 0.01$) proves high correlation between executive social media declarations (e.g. Trump posts on OPEC or tariffs) and short-term price shocks.
* **OPEC Talkdown Posts:** Posts urging lower oil prices induce an average $-1.85\%$ single-day futures price drop.
* **Tariff Declaration Posts:** Import tariff threats trigger an average $+2.10\%$ 24-hour price surge.
* **Weekend Gap Multiplier:** Posts published while commodity exchanges are closed produce **$1.42\times$ higher Monday morning open price gap volatility**.

---

## 5. Alternative Physical Data Feeds
* **Module:** `src/alternative_data_feeds.py`
* **Cboe OVX (Oil Volatility Index):** Ingests implied 30-day crude oil volatility to gauge market tail risk.
* **Baker Hughes Rig Counts:** Tracks US active drilling rig pipeline to measure long-term physical supply trajectory.

---

## 6. 15-Minute Intraday Event Monitor & 24/7 Polling Timer
* **Modules:** `src/intraday_event_monitor.py` | **Systemd Unit:** `midgley-intraday-polling.timer`
* **24/7 Polling Loop:** Executes `scripts/run_local_intraday_polling.sh` on `dev-vm` every 15 minutes 24/7.
* **Zero-Cost RSS Feed Polling (Strategy 2):** Scrapes free energy RSS feeds (Google News, NYT, CNBC) with zero API cost.
* **Cascading Anomaly Gate (Strategy 1):** Evaluates headline shock intensity via fast-path regex rules (`tariff`, `retaliat`, `opec emergency`, `pipeline halt`, `tornado`). Tripping threshold: **|overall_price_pressure| >= 0.40** or **supply_disruption >= 0.50**. Enforces energy context validation for tariff keywords while excluding non-energy trade policy (Section 232/301, Congressional procedure) and agricultural cooking oils (`canola`, `cooking oil`, `palm oil`, `olive oil`, `soybean oil`).
* **Global D1 Edge & Origin 24-Hour Deduplication Engine (Issue #239):** `workers/intraday_monitor_worker.ts` enforces edge deduplication via Cloudflare D1 table `seen_rss_headlines` in `midgley-cache-d1` (24h TTL) across global PoPs, while origin `src/intraday_event_monitor.py` persists non-anomalous evaluated articles to `data/evaluated_headlines.json` (48h rolling pruning) and normalizes headlines by stripping syndication attribution suffixes (` - <Source>`).
* **Automatic Forecast Revision:** Automatically updates prediction matrices and dashboard state upon detecting major market anomalies.

---

## 7. 3-Tier Multi-Tier Cache Gateway
* **Module:** `src/lookup_cache.py` (Issues #108, #301)
* **Architecture:** Cascading 3-tier lookup gateway (`global_cache` singleton):
  - **Tier 1 (Turso Edge SQLite):** Ultra-low latency distributed cloud SQLite datastore over HTTP REST `/v2/pipeline`. Automatically normalizes `turso://` and `libsql://` URI schemes to `https://`.
  - **Tier 2 (Cloudflare D1 / Worker Gateway):** Distributed edge SQL datastore and KV gateway via `workers/cache_worker.ts`.
  - **Tier 3 (Local SQLite & Fast Dict):** Zero-cost local disk database (`data/lookup_cache.sqlite`) + in-memory dictionary cache ($0 cost, 100% offline).
* **Active Connectivity Probing & Diagnostics (Issue #301):**
  - **CLI Diagnostics:** `python3 -m src.lookup_cache --ping` (or `--test-turso`, `--test-cloudflare`, `--test-all`, `--stats`).
  - **REST API Endpoint:** `GET /api/v1/system/cache-status?probe=true` returns live per-tier latency and reachability metrics.
* **TTL Policy:** Standardized 24-hour TTL (86,400 seconds) for external data source queries, web scrapers, and LLM extractions.

---

## 8. OilPriceAPI Energy & Petroleum Data Feed
* **Module:** src/data_ingestion.py (OilPriceAPIDataConnector, Issue #128)
* **Commodities Monitored:** WTI_USD, BRENT_USD, RBOB_USD, NG_USD, HO_USD, RAL_USD, COAL_USD.
* **Safety Valve Ledger:** data/oilpriceapi_quota.json enforcing a **25 call/day hard limit**.
* **Off-Hours Cache & Fallback:** Reuses data/oilpriceapi_cache.json during market off-hours; falls back seamlessly to FALLBACK benchmark mode when unconfigured.

---

## 9. AlphaVantage Financial Data Feed
* **Module:** src/data_ingestion.py (AlphaVantageDataConnector, Issue #130)
* **Signals Ingested:** Signal 1 (XLE Energy ETF daily prices & returns) and Signal 2 (RSI/VWAP technical indicators).
* **Trading Hours Gating & Safety Valve:** is_trading_hours() gating with a 25 call/day quota limit at data/alpha_vantage_quota.json.

---

## 10. Universal 50-State Open Data Connector
* **Module:** src/state_open_data.py (UniversalStateOpenDataConnector, Issue #141)
* **Coverage:** Dynamic API resolution across all 50 US States + DC (51 total locales).
* **Data Sources:** Socrata Open Data portals (data.<state>.gov / data.gov), U.S. Census State Tax Collections API, and FTA motor fuel index tables for state excise tax rates ($/gal), UST fees, and motor fuel sales volume proxies.

---

## 11. Connector Telemetry & System Freshness Logger
* **Module:** src/telemetry.py & src/api_server.py (GET /api/v1/system/telemetry)
* **Function:** Logs persistent execution status, freshness, and response latencies for all active connectors in data/connector_telemetry.json. Automatically flags stale feeds (>24 hours) for automated weekly GitHub issue reporting.

---

## 12. Zero-Cost Provider & Basic Tier Telemetry Gateway (Issue #196)
* **Module:** `src/fallback_telemetry.py` & `src/api_server.py` (`GET /api/v1/telemetry/fallback-status`)
* **Function:** Logs zero-cost provider routing (`ZeroCostProviderHook`), basic tier API key routing counts, provider distribution (`lexicon`, `kaggle_llm_hook`, `spc_weather`), and estimated LLM token/dollar cost savings in `data/fallback_telemetry.json`.
* **REST API Endpoint:** `GET /api/v1/telemetry/fallback-status` — Returns live telemetry summary JSON for dashboard consumption.

---

## 12. 3-2-1 Refining Crack Spread Feature Engine
* **Module:** `src/data_ingestion.py` (`HO=F` NYMEX Heating Oil futures) & `src/feature_engineering.py` (Issue #169)
* **Formula:** $\text{Crack}_{321} (\$/\text{bbl}) = \frac{2 \times (P_{\text{RBOB}} \times 42) + 1 \times (P_{\text{HO}} \times 42) - 3 \times P_{\text{WTI}}}{3}$
* **Function:** Ingests NYMEX Heating Oil futures alongside RBOB Gasoline and WTI Crude to compute the 3-2-1 refining crack margin and 5-day margin momentum (`crack_spread_321_delta_5d`) to capture refinery yield switching and throughput run cuts.

---

## 13. Open-Meteo High-Resolution Degree Days Connector
* **Module:** `src/noaa_weather.py` (`OpenMeteoDegreeDaysConnector`) & `src/feature_engineering.py` (Issue #72)
* **API Provider:** `api.open-meteo.com/v1/forecast` (100% Free, Keyless REST API)
* **Function:** Queries 7-day daily maximum, minimum, and mean temperatures across 6 primary refining hubs (West Tulsa OK, Delaware City DE, Catlettsburg KY, Richmond/Martinez CA, Selma NC, Paw Creek NC) to compute Heating Degree Days ($\text{HDD}$), Cooling Degree Days ($\text{CDD}$), `hdd_5d_rolling`, `cdd_5d_rolling`, and wellhead/refinery freeze warning flags ($T_{\text{min}} \le 32.0^\circ\text{F}$).

---

---

## 14. CFTC Commitment of Traders (COT) Energy Positioning Connector
* **Module:** `src/data_ingestion.py` (`CFTCDataConnector`) & `src/feature_engineering.py` (Issue #143)
* **API Provider:** `socrata.cftc.gov/resource/6dca-aqww.json` (100% Free, Keyless REST API)
* **Function:** Ingests weekly CFTC Commitment of Traders (COT) report positioning for RBOB Gasoline (`067651`) and WTI Crude (`06765A`) to compute Managed Money net speculative positions (`cot_rbob_net_speculative`), 3-year rolling Z-scores (`cot_rbob_zscore_3y`), commercial refiner/producer hedging ratios (`cot_commercial_hedger_ratio`), and 1-week position shifts (`cot_net_position_delta_1w`).

---

## 15. NOAA NHC Tropical Cyclone Advisory Connector
* **Module:** `src/nhc_hurricane.py` (`NHCHurricaneConnector`) & `src/feature_engineering.py` (Issue #177)
* **API Provider:** `nhc.noaa.gov/index-at.xml` (100% Free, Keyless Public Feed)
* **Function:** Ingests active Atlantic & Gulf of Mexico tropical storm and hurricane advisories, computes storm proximity threat scores to PADD 3 Gulf Coast refining hubs (Houston/Lake Charles/Beaumont) and Colonial Pipeline Line 1/2 intake terminals, emitting `nhc_hurricane_threat_index`, `nhc_gulf_refinery_exposure_score`, and `nhc_colonial_pipeline_risk_score`.

---

## 16. BSEE Offshore Gulf Production Shut-In Connector
* **Module:** `src/bsee_shutins.py` (`BSEEShutInConnector`) & `src/feature_engineering.py` (Issue #178)
* **API Provider:** `bsee.gov/stats-and-facts/spills` (100% Free Public Web Feed)
* **Function:** Parses daily Bureau of Safety and Environmental Enforcement (BSEE) Gulf of Mexico offshore platform evacuation reports during active tropical storm shut-ins, emitting `bsee_gulf_oil_shutin_pct`, `bsee_gulf_gas_shutin_pct`, and evacuated platform counts.

---

## 17. EIA-930 Hourly Electric Grid Stress Connector
* **Module:** `src/data_ingestion.py` (`EIA930GridMonitorConnector`) & `src/feature_engineering.py` (Issue #179)
* **API Provider:** `api.eia.gov/v2/electricity/rto/` (100% Free Open Data API)
* **Function:** Monitors ERCOT (Texas Gulf), MISO (Midwest/Tulsa), PJM (Mid-Atlantic/Newark), and CAISO (West Coast/Oakland) balancing authority electric grid demand load anomalies near major refining hubs, emitting `grid_stress_load_anomaly_zscore`.

---

## 18. Expanded EIA Weekly Petroleum Balance Connector
* **Module:** `src/data_ingestion.py` (`EIADataConnector` Expansion) & `src/feature_engineering.py` (Issue #180)
* **API Provider:** `api.eia.gov/v2/petroleum/` (100% Free Open Data API)
* **Function:** Expands direct EIA weekly balance ingestion to include motor gasoline product supplied (`/petroleum/cons/wpsup/` implied demand proxy), refiner net finished gasoline production by PADD (`/petroleum/pnp/pnp/`), and inter-PADD pipeline movement volumes.

---

## 19. USACE Lock Performance Monitoring System (LPMS) Connector
* **Module:** `src/usace_locks.py` (`USACELockConnector`) & `src/feature_engineering.py` (Issue #181)
* **API Provider:** `iwr.usace.army.mil` (100% Free Public Web Service)
* **Function:** Monitors commercial barge navigation queues and delay hours at Markland Lock (Ohio River mile 531.5) and McAlpine Lock (Ohio River mile 606.8) affecting Cincinnati regional petroleum barge delivery, emitting `usace_ohio_river_lock_delay_hours` and `usace_cincinnati_barge_bottleneck_index`.

---

## 20. REST API Gateways & Endpoints (src/api_server.py)
* **GET /api/v1/prices/live**: Live retail gas price lookup with 3-tier fallback chain and optional `?zip_code=...` 4-tier geocoding resolution.
* **GET /api/v1/forecast/predict**: 5-day out-of-time quantitative price prediction with optional `?zip_code=...` query parameters.
* **GET /api/v1/forecast/scoreboard**: Continuous MLOps rolling model accuracy scoreboard returning 30/60/90-day MAE, RMSE, MAPE, Directional Hit Rate %, Naive Persistence Baseline MAE, and Model MAE Uplift % vs. ground-truth market actuals.
* **GET /api/v1/combined**: Reconciled current pump price, target forecast, dynamic rack margin, and key driver breakdown.
* **GET /api/v1/locales**: Dynamic discovery of all supported locale codes (`tulsa`, `newark`, `cincinnati`, `greenville`, `charlotte`, `oakland`, `port_st_lucie`, `bayarea`, `national`), `region_id`, PADD region, statutory fuel tax burdens, refining hub logistics, and metadata profiles loaded via `src/regional_metadata.py` (Issue #48).
* **POST /api/v1/forecast/batch**: Multi-region batch forecast API accepting JSON requests (`{"locales": ["tulsa", "oakland", "cincinnati"], "days": 5}`) and returning combined forecasts in a single HTTP response (Issue #48).
* **POST /api/v1/combined/batch**: Multi-region batch combined API accepting JSON requests (`{"locales": ["tulsa", "newark", "port_st_lucie"]}`) and returning combined live pump prices, forecasts, feature attributions, and provenance metadata (Issue #48).
* **POST /api/v1/forecast/cloud-sync**: Triggers out-of-time prediction history synchronization to cloud relational databases (Turso Edge SQLite, Cloudflare D1 Edge Workers, Neon Postgres) (Issue #82).
* **GET /api/v1/forecast/cloud-status**: Returns active cloud prediction database providers, local CSV fallback state, and total record counts (Issue #82).
* **GET /api/v1/telemetry/unmapped-zips**: Returns aggregated telemetry statistics for out-of-metro ZIP code lookups (Issues #50 & #195), including query hit counts, state/PADD distributions, and candidate expansion metro hubs.
* **POST /api/v1/forecast/simulate**: Counterfactual physical, weather, and geopolitical shock scenario simulator.

---

## 21. 4-Tier ZIP Code Geocoding & PADD Resolution Engine (src/zip_geocoding.py)
* **Module:** `src/zip_geocoding.py` (Issue #50)
* **Function:** Resolves any 5-digit US ZIP code or 3-digit prefix to mapped metro area locale, PADD region, state, and statutory state fuel tax policy via a 4-tier fallback engine:
  1. **Tier 1 (Metro Cluster Hit):** Maps 3-digit prefix directly to supported metro area (`tulsa`, `newark`, `cincinnati`, `greenville`, `charlotte`, `oakland`, `port_st_lucie`, `bayarea`).
  2. **Tier 2 (State & PADD Fallback):** Resolves state postal code and PADD region, routing 5-day forecast through the nearest calibrated PADD model (e.g. CA ZIPs $
ightarrow$ `Oakland_CA` CARB model; NY/NJ/PA $
ightarrow$ `Newark_DE` PADD 1B) and applying state fuel excise tax burdens.
  3. **Tier 3 (Live Station Ingestion):** Queries GasBuddy GraphQL API by ZIP code (`fetch_gasbuddy_prices_by_zip`) for local station prices.
  4. **Tier 4 (Resolution Metadata & Telemetry):** Injects explicit `zip_code_resolution` dictionary into API responses and logs unmapped lookups to `data/unmapped_zip_telemetry.json`.


---

## 7. TokenTab Local LLM Token Accounting & Provider Cost Ledger (Issue #189)
* **Module:** `src/tokentab_accounting.py`
* **Purpose:** Itemized local cost auditing and token accounting for LLM extraction and news feed calls.
* **Rate Cards (USD per 1M Tokens):**
  - **Gemini 3.8 Flash:** $0.075 input / $0.300 output
  - **OpenAI GPT-4o-mini:** $0.150 input / $0.600 output
  - **Anthropic Claude-3.5-Haiku:** $0.800 input / $4.000 output
  - **Finlight REST API:** $0.000 (Free Tier call tracking)
  - **Offline Lexicon:** $0.000 / 0 tokens
* **Persistent Ledger:** Appends atomic JSON records to `data/token_usage_ledger.json`.
* **Budget Safety Warnings:** Evaluates cumulative monthly spend vs. `$10.00` budget cap and daily token count vs. `100,000` token safety threshold, returning warning/critical alerts.
* **REST API Endpoint (`GET /api/v1/system/token-costs`):** Exposes total tokens, provider cost breakdowns, daily trends, and active budget warning alerts.
* **Telemetry Dashboard Integration:** Embeds LLM expenditure and budget warning cards on `docs/telemetry.html`.

---

## 22. User Authentication, Tiered Access Control, Async Verification & MCP Transport Security (Issues #40, #341, #344, #431, #437, #438)
* **Module:** `src/key_manager.py`, `scripts/manage_keys.py`, `src/api_server.py`, `src/mcp_server.py`
* **Function:** Restricts REST API endpoints (`/api/v1/prices/*`, `/api/v1/forecast/*`, `/api/v1/combined`, `/api/v1/forecast/simulate`, `/api/v1/graph/ingest`, `/api/v1/connectors/headline-arena/submit`) and remote MCP transport (`/mcp/sse`, `/mcp/messages`) to authenticated users with salted PBKDF2 SHA-256 token hashing and 30 RPM sliding-window rate limiting.
* **Unified Master & Provisioned Key Auth (Issue #437):** Unifies environment master key `MIDGLEY_API_KEY` with SQLite provisioned keys (`data/security.db`) across all request paths (`X-API-Key`, `Authorization: Bearer`, and query param `?api_key=`), with non-blocking async offloading (`verify_key_async`, `check_rate_limit_async` via `asyncio.to_thread`) to prevent blocking the ASGI event loop.
* **Key Access Tiers:**
  - 👑 **`privileged` tier:** Unlocks full multi-agent LLM inference (Google Gemini 3.8 Flash event analysis, MiroFish multi-agent cohort simulation, custom headline counterfactual shock simulation, graph ingestion, and headline arena submission).
  - 🛡️ **`basic` tier:** Automatically routes event scoring to zero-cost fallback providers (Tier 3 Rule-Based Lexicon, SPC weather mapping, cached news vectors, standard linear Ridge baseline). Unprivileged calls to privileged endpoints return `HTTP 403 Forbidden`.
* **MCP HTTP Transport Security & Session Binding (Issue #431):**
  - Secures remote SSE transport (`GET /mcp/sse`, `POST /mcp/messages`) with API key authentication, rate limiting, and session context binding (`active_mcp_sessions`).
  - Unprivileged HTTP MCP callers are downgraded from LLM cohort simulations to standard catalog shocks, while local CLI `stdio` MCP transport (`python -m src.mcp_server`) remains unauthenticated and unrestricted.
* **Webhook Replay Protection (Issue #437):**
  - Accepts `X-Signature-Timestamp` header and validates timestamp freshness within $\pm 300	ext{s}$ (5 minutes).
  - Verifies HMAC over `f"{ts}." + raw_body` (with fallback to legacy raw payload bytes).
* **Protected Diagnostics & Probe Key Cleanup (Issue #437):**
  - Gated `GET /api/v1/system/cache-status?probe=true` behind `X-Admin-Secret`.
  - Automatically purges transient `probe_key` records across SQLite, Turso libSQL, and Cloudflare D1.
* **Dual Provisioning Architecture:**
  - **Method A (CLI Utility - `scripts/manage_keys.py`):** Admin CLI tool supporting `create`, `list`, `revoke`, and `verify` commands directly on the server host.
  - **Method B (Admin REST API - `/api/v1/admin/keys`):** Programmatic key management endpoints (`POST`, `GET`, `DELETE`) protected by `MIDGLEY_ADMIN_SECRET` environment variable (`X-Admin-Secret` header). **Fail-Closed Security (Issue #341):** If `MIDGLEY_ADMIN_SECRET` is unset, empty, or whitespace-only on the server, all admin provisioning endpoints immediately fail closed with `HTTP 401 Unauthorized`.
  - **Global Middleware Route Matching (Issue #344):** API authentication and rate-limiting middleware enforces exact root matching for public documentation. Protected API routes (`/api/v1/*`, `/mcp/*`) strictly require valid authentication.
* **Cloudflare Workers Security & Staging Isolation (Issue #438):**
  - `workers/cache_worker.ts` enforces fail-closed token validation via `CLOUDFLARE_AUTH_TOKEN`.
  - `workers/intraday_monitor_worker.ts` enforces token authentication on `POST /flag`, `/run`, `/trigger` and HTML-escapes query reflections on `GET /flag`.
  - `wrangler.toml` and `workers/wrangler.cache.toml` define `[env.staging]` (`dev` branch) vs `[env.production]` (`main` branch).

---

## 24. Zero-Cost Wayback Machine Archiver & Prometheus Telemetry Exporter (Issues #107 & #197)
* **Modules:** `src/wayback_archiver.py`, `src/telemetry.py`, `src/api_server.py`
* **Wayback Machine Archiver (`src/wayback_archiver.py`):** Automatically submits breaking energy news, OPEC bulletins, and refinery outage URLs to the Internet Archive Save API (`https://web.archive.org/save/{url}`). Stores permanent `archive_url` strings in `data/intraday_events.json` and deduplicates submissions via `data/wayback_archive_cache.json`.
* **Prometheus Metrics Gateway (`GET /api/v1/metrics` & `GET /metrics`):** Exposes operational telemetry, TokenTab consumption, IPASIS security check/block metrics, 3-tier cache hit rates, request counters, and API quota remaining ratios in Prometheus exposition text format for Grafana dashboards.

---

## 25. CORE Open-Access Research Paper API (Issue #53)
* **Module:** `src/core_monitor.py`
* **API Provider:** [CORE (COnnecting REpositories)](https://core.ac.uk/services/api) (`https://api.core.ac.uk/v3/search/works`)
* **Function:** Monitors open-access research papers on energy commodity forecasting, refining rack margins, oil market volatility, and time-series machine learning literature.
* **Authentication & Fallback:** Uses `Authorization: Bearer <CORE_API_KEY>` header with a 10-second timeout limit. Gracefully falls back to empty literature results if the API key is missing or when network errors occur.

---

## 26. Knowledge Graph & Agent Memory REST Endpoints & MCP Tools (Issue #116)
* **Modules:** `src/knowledge_graph.py`, `src/api_server.py`, `src/mcp_server.py`
* **Knowledge Graph REST API Endpoints:**
  - `GET /api/v1/graph/topology`: Returns complete graph node and edge dictionaries for UI visualization.
  - `GET /api/v1/graph/subgraph?entity=<name>&depth=2`: Returns 2-hop localized sub-graph context schema (`GraphContextSchema`).
  - `GET /api/v1/memory/precedents?query=<headline>&top_k=3`: Searches historical shock memories for precedent analogs using TF-IDF + graph distance.
  - `POST /api/v1/graph/ingest`: Ingests new qualitative event shocks into SQLite memory.
* **MCP Agent Tools:**
  - `query_knowledge_graph`: Queries petroleum physical infrastructure, pipelines, and chokepoints.
  - `retrieve_event_precedents`: Searches agent memory for historical shock analogs and council model agreement metrics.

---

## 27. USGS Water Data API Telemetry & Inland Navigation Telemetry (Issue #56)
* **Module:** `src/usgs_water_feed.py` | **REST API:** `GET /api/v1/usgs/water_levels` | **MCP Tool:** `get_usgs_water_telemetry`
* **API Provider:** USGS Water Services REST API (`waterservices.usgs.gov / api.waterdata.usgs.gov`)
* **Coverage:** Ingests instantaneous streamflow (`00060`), gage height (`00065`), water temperature (`00010`), and specific conductance (`00095`) across 13 key monitoring stations in 6 hydrological clusters:
  1. `inland_barge`: Mississippi River at Memphis & Cairo (low-water barge payload draft restrictions).
  2. `gulf_coast`: Houston Ship Channel, Mississippi River at Baton Rouge/Belle Chasse (salt-wedge intrusion & torrential closures).
  3. `bay_area`: Carquinez Strait at Martinez & Sacramento River (atmospheric river runoff & tanker berthing delays).
  4. `delaware`: Delaware River at Chester (PBF Delaware City Refinery cooling water temperature limits).
  5. `tulsa`: Arkansas River at Tulsa & Verdigris River at Port of Catoosa (refinery flood stages & barge navigation).
  6. `florida`: St. Lucie Canal (South Florida drainage).
* **Caching & Fallback:** 15-minute lookup caching (`src/lookup_cache.py`) and zero-outage synthetic baseline fallback.

---

## 28. USGS Earthquake Web Service Telemetry & Seismic Fuel Risk Scoring (Issue #55)
* **Module:** `src/usgs_seismic.py` | **REST API:** `GET /api/v1/usgs/seismic` | **MCP Tool:** `get_usgs_seismic_telemetry`
* **API Provider:** USGS Earthquake Hazards Program FDSNWS Web Service (`earthquake.usgs.gov/fdsnws/event/1/query?format=geojson`)
* **Cost & Credentials:** Zero-cost open public API ($0.00 / mo), 0 credentials required (`is_free_alternative = True`).
* **Covered Corridors & Critical Energy Assets:**
  1. `bay_area` (PADD 5): Chevron Richmond (245k bpd), PBF Martinez (157k bpd), Valero Benicia (145k bpd), Kinder Morgan SFPP pipeline system, and Carquinez Strait tanker channel.
  2. `cushing_ok` (PADD 2): Cushing WTI Crude Oil Storage Terminal (1.5M bpd delivery capacity), HF Sinclair West Tulsa, Phillips 66 Ponca City, and Explorer Pipeline Glenpool junction (monitoring shallow wastewater-induced earthquakes).
  3. `socal` (PADD 5): Marathon Carson (363k bpd), Chevron El Segundo (269k bpd), PBF Torrance (166k bpd), and Phillips 66 Wilmington.
  4. `mid_atlantic` (PADD 1B): PBF Delaware City (190k bpd), Phillips 66 Bayway (258k bpd), and Buckeye Pipeline Linden Terminal (Ramapo fault monitoring).
  5. `new_madrid` (PADD 2): Capline and Mid-Valley pipeline Mississippi/Ohio river crossings, and Valero Memphis.
* **Proximity Attenuation & Hazard Scoring:**
  - Evaluates 3D hypocentral distance $R = \sqrt{d^2 + h^2}$ from event hypocenters to critical assets.
  - Normalizes ground shaking intensity $\text{Risk} = \min\left(1.0, \frac{10^{0.55 \cdot (M - M_{\text{base}})}}{\max(10.0, R)^{1.25}}\right)$ with lower baseline threshold ($M_{\text{base}} = 3.6$) for shallow Mid-Continent induced quakes and $4.2$ for tectonic faults.
  - Computes composite risk indices (`bay_area_seismic_risk_index`, `cushing_storage_seismic_risk_index`, `composite_seismic_risk_index`) and threshold flags (`is_pipeline_emergency_shutdown_risk` $\ge 0.50$, `is_refinery_inspection_advisory` $\ge 0.25$).
* **Caching & Zero-Downtime Resilience:** 15-minute lookup caching (`global_cache`), rolling 30-day temporal decay ($t_{1/2} = 4.5\text{ days}$), and deterministic synthetic baseline fallback.

---



---

## 29. SEC EDGAR 8-K Refinery Operator Monitor (Issue #129)

* **Module:** `src/edgar_8k_monitor.py` (origin / local dev) & `workers/intraday_monitor_worker.ts` (edge / production)
* **Architecture:** Edge-first. Production polling runs inside the Cloudflare Worker 15-minute cron (`pollEdgar8KFeeds()`), deduplicating via D1 `edgar_8k_seen` table on `midgley-cache-d1`. The Python module handles origin queue-consumer calls and local dev fallback.
* **API Provider:** SEC EDGAR ATOM RSS (`https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK={ticker}&type=8-K&output=atom`) — free public API, no account required.
* **Cost & Credentials:** $0.00/mo. Requires only `SEC_USER_AGENT` env var (name + email string per EDGAR robots.txt policy). Set as `wrangler secret put SEC_USER_AGENT` for the Cloudflare Worker.
* **Target Refinery Operators:**

| Ticker | Company | Primary Refinery | PADD | Locale |
|---|---|---|---|---|
| `PBF` | PBF Energy | Delaware City, DE (190k bpd) | 1B | Newark |
| `DINO` | HF Sinclair | El Dorado / West Tulsa, OK | 2 | Tulsa |
| `MPC` | Marathon Petroleum | Catlettsburg, KY (222k bpd) | 3/2 | Cincinnati |
| `VLO` | Valero Energy | Multi-PADD | National | National |
| `PSX` | Phillips 66 | Multi-PADD | National | National |

Configurable via `EDGAR_8K_TICKERS` (comma-separated). Add non-default operators when onboarding new metro regions (see `SELF_HOSTING.md` §7 Prompt 3 item 7).

* **Operational Relevance Keyword Gate (22 terms):** Filters ~85% noise filings (earnings, executive appointments, debt issuances). Passes: `outage`, `force majeure`, `fire`, `explosion`, `unplanned`, `shutdown`, `capacity reduction`, `turnaround`, `fcc`, `crude distillation`, `hydrocracker`, `coker`, `refinery`, `pipeline`, `leak`, `spill`, `environmental`, `flaring`, `evacuation`, `accident`, `incident`, `disruption`.
* **Pipeline Integration:** Relevant 8-Ks route through `process_incoming_headline(source="EDGAR_8K")` → `extract_event_features_llm()` → `supply_disruption` / `overall_price_pressure` shock vectors → regional metro calibration agents.
* **Deduplication:** Edge: D1 `edgar_8k_seen (accession_id TEXT PK, ticker TEXT, filed_at TEXT)` — permanent, no TTL. Local: `data/edgar_8k_cache.json`.
* **Rate Limiting:** EDGAR public limit: 10 req/s. Worker enforces `0.12s` inter-request sleep on the origin path.
* **D1 Migration (one-time):**
  ```sql
  CREATE TABLE IF NOT EXISTS edgar_8k_seen (
    accession_id TEXT PRIMARY KEY,
    ticker       TEXT NOT NULL,
    filed_at     TEXT NOT NULL
  );
  ```
* **Tests:** `tests/test_edgar_8k_monitor.py` — 7/7 passing.
---

## 8. Firecrawl Web-to-Markdown Scraper API (Issue #83)
* **Module:** `src/firecrawl_scraper.py` & `src/event_analyzer.py`
* **API Provider:** Firecrawl API (`https://api.firecrawl.dev/v1/scrape`)
* **Coverage:** Ingests deep web articles from breaking energy news portals, refinery operator disclosures, and state motor fuel tax portals, converting raw HTML into clean, structured Markdown with full JavaScript rendering support.
* **Hard Quota Safety Valve Ledger (`data/firecrawl_quota.json`):**
  - Enforces an **800 call/month hard safety cap** (and 30 call/day burst limit) out of the 1,000 free tier allowance.
  - Automatically blocks outgoing API calls when cap is reached, seamlessly routing to the zero-cost native HTML parser.
* **24-Hour Multi-Tier Response Caching:**
  - Persists scraped Markdown at `data/firecrawl_cache.json` and in-memory cache keyed by SHA-256 hash of normalized URLs with a 24-hour TTL (86,400s) to prevent duplicate scraping.
* **Deterministic Offline HTML Fallback ($0 Cost Guarantee):**
  - Built-in `SimpleHTMLTextExtractor` using standard library `urllib` and `html.parser` to strip scripts, styles, navigation, and headers into clean Markdown with 100% offline resilience.
* **URL Event Feature Extraction:**
  - `extract_event_features_from_url()` in `src/event_analyzer.py` safely truncates scraped content to ~1,500 words to protect Gemini Flash token context budgets while extracting structured commodity impact vectors.


---

## 🏛️ U.S. Census Bureau ACS Demographics & Commuter Metrics (`src/census_demographics.py`) (Issue #75)

Midgley integrates the **U.S. Census Bureau API** (`api.census.gov`) to ingest demographic, vehicle availability, and commuting patterns across metropolitan statistical areas (MSAs) and refining benchmark counties.

### Survey Tables & Key Indicators
* **Household Vehicle Availability (`B08201`):** Quantifies distribution of 0, 1, 2, 3, and 4+ vehicle households (`vehicles_per_household`, `zero_vehicle_pct`).
* **Commuting Mode Share (`B08301`):** Measures drive-alone, carpooling, public transit, walking, and work-from-home splits (`vehicle_dependency_ratio`, `transit_alternative_index`).
* **Aggregate Travel Time to Work (`B08013`):** Computes average one-way commute duration in minutes (`mean_commute_minutes`).
* **Captive Gasoline Demand Inelasticity Score ($S \in [0.0, 1.0]$):**
  $$S = \text{clip}\left(0.50 \cdot \text{vehicle\_dependency} + 0.25 \cdot \frac{\text{veh\_per\_hh}}{2.0} + 0.25 \cdot \frac{\text{commute\_min}}{30.0} - 0.20 \cdot \text{transit\_alt}, 0.0, 1.0\right)$$

### Adaptive Annual Release Window Caching
* **Release Window Phase (Sept 1 – Sept 30):** Polls daily (`24h TTL`) during the annual September American Community Survey (ACS 1-Year) release period to detect when the new vintage year ($T-1$) is published.
* **Locked Annual Cache Phase (Oct 1 – Aug 31):** Once the new vintage is confirmed, the cache locks forward until the following August 31st (~335+ days) with zero outbound network calls.
* **$0 Compute & Data Cost:** 100% free public government API with deterministic offline baseline profiles.

---

## 29. Multi-Feed Air Quality Ingestion & Industrial Emissions Early Outage Detection (Issue #54)
* **Module:** `src/aqi_feed.py` | **REST API:** `GET /api/v1/aqi/live` | **MCP Tool:** `get_refinery_aqi_anomalies`
* **API Providers:**
  - **PurpleAir API:** Crowdsourced optical particulate sensors ($\\text{PM}_{1.0}, \\text{PM}_{2.5}, \\text{PM}_{10}$) within 15 km fence-line polygons downwind of refining facilities.
  - **OpenAQ API:** Global open environmental stations providing continuous chemical gas monitoring ($\\text{SO}_2, \\text{NO}_2, \\text{O}_3, \\text{CO}$) to confirm sulfurous flaring.
  - **EPA AirNow API:** Federal municipal monitoring network tracking regulatory Ozone Non-Attainment action days and seasonal Reid Vapor Pressure (RVP) summer blend transitions.
  - **WAQI (World Air Quality Index):** Global bounding box fallback.
* **Cost & Credentials:** Zero-cost open data feeds ($0.00/mo) with synthetic offline fallback and 15-minute lookup caching (`global_cache`).
* **Monitored Refining Corridors & Target Hubs:**
  1. `bay_area` (PADD 5): Chevron Richmond (245k bpd), PBF Martinez (157k bpd), Valero Benicia (145k bpd) in Contra Costa County.
  2. `tulsa` (PADD 2): HF Sinclair West Tulsa (85k bpd) and Phillips 66 Ponca City (200k bpd).
  3. `delaware_valley` (PADD 1B): PBF Delaware City (180k bpd) and Phillips 66 Bayway (238k bpd).
  4. `tri_state` (PADD 2): Marathon Catlettsburg (291k bpd) along the Ohio River Valley.
* **Statistical Anomaly Scoring & Wildfire Discrimination:**
  - Standardized rolling 30-day $Z$-scores for fine particulates ($Z_{\\text{PM2.5}}$) and sulfur dioxide ($Z_{\\text{SO2}}$).
  - **Outage Alert Trigger:** $Z_{\\text{PM2.5}} \ge 3.5$ AND $Z_{\\text{SO2}} \ge 2.5$ flags catastrophic fluid catalytic cracking (FCC) unit trips and emergency flaring, providing a **12 to 24 hour lead time** over commercial media.
  - **Wildfire Discrimination:** When $Z_{\\text{PM2.5}} \ge 3.5$ but $Z_{\\text{SO2}} < 1.5$, anomalies are classified as ambient wildfire or agricultural haze, suppressing false-positive refinery outage alerts.
* **Rack Margin Shock Impact:** Computes normalized continuous outage risk indices $\\in [0, 1]$ mapped to regional wholesale rack shocks ($+\\$0.15\\text{ to }+\\$0.35/\\text{gal}$) integrated into `src/feature_engineering.py` and regional metro calibration models.


---

## 30. U.S. Treasury Fiscal Data API & Macro Yield Curve / TIPS Real Rates (Issue #66)
* **Module:** src/treasury_yield_feed.py | **Feature Fusion:** src/feature_engineering.py
* **API Providers:**
  - **U.S. Treasury Fiscal Data API (iscaldata.treasury.gov):** Official, zero-cost, keyless REST API providing daily Treasury yield curves and average interest rates.
  - **FRED Treasury Series:** DGS10 (10-Year Treasury Yield), DGS2 (2-Year Treasury Yield), DFII10 (10-Year TIPS Real Rate).
  - **Market Proxies (yfinance):** ^TNX (10Y Yield), ^FVX (5Y Yield), ^IRX (13-Week T-Bill).
* **Cost & Credentials:** 100% free public government data (.00/mo) with zero API keys required, multi-tier caching (global_cache 24h TTL, disk cache data/treasury_cache.json), and deterministic calibrated offline fallbacks.
* **Key Ingested & Derived Features:**
  - 	reasury_yield_10y: 10-Year Treasury Nominal Yield ({10\text{Y}}$ in %).
  - 	reasury_yield_2y: 2-Year Treasury Nominal Yield ({2\text{Y}}$ in %).
  - 	reasury_yield_10y_2y_spread: Macroeconomic yield curve slope ($\text{Spread}_{10\text{Y}-2\text{Y}} = Y_{10\text{Y}} - Y_{2\text{Y}}$). Inversions signal prospective macroeconomic demand softening and recessionary risk.
  - 	ips_10y_real_yield: 10-Year TIPS Real Interest Rate ({10\text{Y},\text{TIPS}}$ in %), measuring real inflation expectations and inventory financing carry costs.
  - 	reasury_spread_delta_5d: 5-day yield curve slope momentum ($\Delta \text{Spread}_{t, t-5}$).
* **Feature Engineering Integration:** Merged chronologically into the quantitative feature matrix (uild_feature_matrix()) and registered in quant_features in prepare_chronological_splits().


---

## 31. Open Source AI Radar REST API & Model Capability Ingestion (`src/data_ingestion.py`, Issue #187)
* **Module:** `OpenSourceAIRadarConnector` | **REST API:** `GET /api/v1/system/radar`
* **API Providers:** Open Source AI Radar REST endpoints (`api.opensourceai.io/v1/radar/models`).
* **Ingested Features:** Open-weights LLMs/SLMs, parameter sizes (`7B`, `70B`, etc.), quantization profiles (`Q4_K_M`, `FP8`, `AWQ`), benchmark scores, and licenses.
* **Caching & Resilience:** 24-hour disk cache (`data/radar_cache.json`) with deterministic fallback model registry.

---

## 32. Self-Hosted ArchiveBox Historical Article Preservation Engine (`src/archive_service.py`, Issue #97)
* **Module:** `ArchiveBoxClient` in `src/archive_service.py`
* **Primary Role:** Submits qualitative news, OPEC bulletins, and refinery outage URLs to self-hosted ArchiveBox instances (`POST /api/v1/core/add/`) asynchronously via background thread pools.
* **Dual-Tier Snapshot Ledger:** If ArchiveBox instance is unreachable or disabled, saves local markdown snapshots to `data/archives/` and records entries in `data/archived_events_ledger.json`.

---

## 33. Healthchecks.io Pipeline Heartbeat & Dead-Man's Snitch Monitoring (`src/healthcheck_monitor.py`, Issue #98)
* **Module:** `HealthcheckMonitor` in `src/healthcheck_monitor.py`
* **Dispatch Endpoints:** Supports `/start`, `/0` (or `POST /` with execution logs/duration), and `/fail`.
* **Integrated Workflows:** Daily 02:00 AM Central forecast runs (`src/prediction_logger.py`) and Saturday 08:00 AM Central weekly review audits (`src/weekly_issue_reporter.py`).

---

## 34. Sapient PRAXIST Autonomous Energy Research Engine (`src/praxist_engine.py`, Issue #188)
* **Module:** `PraxistResearchHarness` in `src/praxist_engine.py`
* **Primary Role:** Programmatic evaluation harness enabling LLM agents to formulate empirical feature engineering hypotheses, run out-of-sample backtests, compute paired $t$-tests and $p$-values, and execute parameter sweeps (Ridge $\alpha$, decay half-life $t_{1/2}$).


### Vectorize Hindsight Agent Memory API Gateway (`src/hindsight_client.py`, Issue #230)
| Endpoint | Method | Purpose | Payload |
| :--- | :---: | :--- | :--- |
| `/v1/default/banks/{bank_id}/memories` | `POST` | Ingests resolved prediction experience & shock tags | `RetainRequest` (`items: [{content, tags, document_id}]`) |
| `/v1/default/banks/{bank_id}/memories/recall` | `POST` | Dense vector & BM25 analogy search | `RecallRequest` (`query, tags, budget`) |
| `/v1/default/banks/{bank_id}/reflect` | `POST` | Agentic synthesis of anomaly post-mortems | `ReflectRequest` (`query, budget`) |


## 29. Hindsight Agent Memory & Episodic Reflection Telemetry (Issue #230)

* **Modules:** `src/agent_memory.py`, `src/hindsight_client.py`, `src/telemetry.py`
* **Prometheus Metrics Stream (`GET /metrics`):**
  - `agent_memory_operations_total{environment, operation}`: Operational counter tracking `retain`, `recall`, and `reflect` invocations.
  - `agent_memory_backend_calls_total{environment, backend}`: Tracks routing between Google Cloud Run Hindsight (`hindsight_cloud`) and local SQLite FTS5 (`sqlite_fts5`).
  - `agent_memory_stored_experiences_total{environment}`: Live gauge count of retained prediction experience records in local SQLite storage.
  - `agent_memory_stored_reflections_total{environment}`: Live gauge count of synthesized anomaly post-mortems and mental models.
* **Grafana Dashboards:** Ready-to-import panels configured in `grafana/dashboard_observability.json` for memory operations throughput, backend distribution, and retained experience growth.
* **Axiom & Sentry Telemetry:** APL queries and container cold-start timeout alerts documented in `docs/OBSERVABILITY_DASHBOARDS.md` and `docs/TELEMETRY_HANDOFF.md`.

---

## 35. Real-Time Discord Webhook Notification Gateway (Issue #234)
* **Module:** `src/discord_notifier.py`
* **Purpose:** Dispatches rich Discord Embed notifications on breaking intraday forecast revisions.
* **Environment Identification:** Automatically tags alerts with `[PRODUCTION]` or `[DEVELOPMENT]` badges using `MIDGLEY_ENV` and `GITHUB_ACTIONS`.
* **Telemetry Embed Fields:** News headline prose, ingestion source, target locales, price pressure $\Delta P$, supply disruption $S$, geopolitical risk $G$, OPEC action, original URL, and permanent Wayback snapshot.
* **Severity Colors:** Red (`#E74C3C`), Green (`#2ECC71`), Orange (`#E67E22`).
* **Environment Variables:** `DISCORD_INTRADAY_WEBHOOK_URL` or `DISCORD_WEBHOOK_URL`.

---

## 36. CoSPOT Compositional Spectral & Wavelet Feature Prompting Engine (Issue #215, arXiv:2609.02093)
* **Module:** `src/cospot_spectral_engine.py`
* **Primary Role:** Computes Discrete Fourier Transform (DFT) orthogonal basis decomposition and Discrete Wavelet Transform (DWT) 2-level Haar filtering over lookback price returns.
* **Features Ingested:** `cospot_dft_dominant_period`, `cospot_dft_low_freq_energy_ratio`, `cospot_dft_spectral_entropy`, `cospot_dwt_detail_energy_ratio`, `cospot_dwt_detail_shock_mag`, `cospot_dwt_approx_momentum`.
* **Prompt Enrichment:** Injects structured `[MARKET FREQUENCY & SPECTRAL REGIME]` blocks into Gemini 3.8 Flash prompts (`src/event_analyzer.py`) to eliminate LLM numerical blindness.
* **Online Projection Head:** Implements `CoSPOTOnlineAdapter` with geometric loss decay ($\delta=0.90$) to adapt linear weights to non-stationary market regimes without retraining.

---

## 37. System Observability, Telemetry & Memory Endpoints (Issues #195, #196, #237)
* **`GET /api/v1/system/telemetry`:** Returns 7-day health audit metrics across zero-cost open data connectors (EIA, FRED, USDA, NOAA, AAA, Socrata, USGS) displaying request volumes, error counts, failure rates, and cache freshness.
* **`GET /api/v1/memory/precedents`:** Queries episodic agent memory for historical shock precedents matching query strings and locale tags.
* **`GET /api/v1/telemetry/fallback-status`:** Returns basic tier routed requests, zero-cost provider hook executions, and estimated dollar/token savings.
* **`GET /api/v1/telemetry/unmapped-zips`:** Returns out-of-metro ZIP code search telemetry, PADD distributions, and candidate expansion metro targets.
* **`GET /api/v1/system/quota`:** Real-time usage meters and safety caps for Firecrawl (800/mo), Finlight (150/mo), and IPASIS (100/day).

---

## 38. Production Zero-Cost Static JSON API Feeds (GitHub Pages CDN)
* **Module:** `src/static_api_exporter.py` & `src/dashboard_generator.py`
* **Base URL:** `https://koshiirra.github.io/midgley/api/v1/`
* **Purpose:** Provides pre-rendered, CDN-cached JSON feeds with $0 hosting cost, 100% SLA global uptime, and 0 backend dependencies for mobile apps, widgets, and in-dash head units.
* **Available Endpoints:**
  - `combined.json` — National commodity benchmark feed.
  - `combined_{locale}.json` — Regional metro feeds (`combined_tulsa.json`, `combined_oakland.json`, `combined_newark.json`, `combined_cincinnati.json`, `combined_greenville.json`, `combined_charlotte.json`, `combined_port_st_lucie.json`, `combined_bayarea.json`).
  - `{locale}.json` & `combined/{locale}.json` — Compatibility alias endpoints.

---

## 39. Automotive & In-Dash Companion Ecosystem (`midgley-auto`)
* **Repository:** [`KoshiirRa/midgley-auto`](https://github.com/KoshiirRa/midgley-auto)
* **Package:** `net.n2yti.midgley.auto`
* **Features:**
  - **Dual-Mode Network Client (`MidgleyRepository`):** Automatically defaults to the production static CDN feeds (`https://koshiirra.github.io/midgley/`), falling back to dynamic API servers when configured.
  - **3-Tier API Gateway Switcher:** Built-in settings presets for Production CDN, Dwarvenbard Cloud Gateway, and Dev VM Local LAN.
  - **OBD-II Bluetooth Telemetry (`Obd2PidDecoder`):** Connects to ELM327 dongles to read PID `0x2F` fuel level percentages, enforcing low-fuel (< 15%) safety fill overrides.
  - **6-Hour Offline Caching:** Continuous in-transit operation with automatic fallback baselines in zero-connectivity corridors.

## 40. Dynamic Retail Multi-Tier Fallback & State Table Ingestion (Issue #261)
* **Live Retail Fuel Fallback Chain (`src/live_fuel_feed.py`):**
  1. **Tier 1 (GasBuddy GraphQL):** Real-time station & metro trend queries by zip code using `py_gasbuddy` with coordinate (`lat`, `lon`) resolution.
  2. **Tier 2 (AAA Metro & State Average Scraper):** Targeted BeautifulSoup metro table parsing by region keywords (e.g. `Oakland`, `San Francisco`, `Tulsa`, `Wilmington`, `Cincinnati`, `Covington`). For sub-metro regions lacking dedicated accordion tables (e.g. Greenville, NC), automatically falls back to parsing the primary State Average table on `gasprices.aaa.com/?state=<state>`.
  3. **Tier 3 (EIA / yfinance RBOB Futures Benchmark):** Live NYMEX RBOB (`RB=F`) futures contract close plus regional rack margin offset.
  4. **Tier 4 (prediction_history.csv History):** Prior validated regional base price (sanitized against anomalies $< \$4.50$ for CA regions).
  5. **Tier 5 (Static Emergency Anchor):** Synchronized offline fallback anchors in `REGION_METADATA`.
* **Dynamic ULSD Distillate Resolution (`src/diesel_regional.py`):**
  - `get_live_or_anchor_diesel_prices()` dynamically ingests live multi-grade retail diesel prices from AAA across all 8 hubs before fallback.
  - `run_daily_diesel_forecast_pipeline()` logs out-of-time diesel forecasts to `prediction_history.csv`.
* **Dynamic Region Runner (`src/dynamic_region.py`):**
  - `DynamicRegionRunner.run_pipeline()` dynamically resolves live retail prices across multi-tiered feeds before using static anchors.

## 41. Dynamic Baker Hughes Rig Count Feed & Bitemporal Vintages (Issue #269)
* **Dynamic Ingestion Connector (`src/alternative_data_feeds.py`):**
  - `BakerHughesDataConnector` dynamically queries active rotary drilling rig counts from open public feeds (FRED `OILRESUS` / EIA open series) with 7-day TTL caching in `global_cache` (`data/lookup_cache.sqlite`).
  - Guarantees exact feature matrix columns: `['date', 'baker_hughes_us_rig_count', 'baker_hughes_oil_rigs', 'baker_hughes_gas_rigs', 'baker_hughes_rig_delta_1w']`.
  - **Bitemporal Vintage Tracking:** `save_baker_hughes_vintage_record()` logs observation snapshots with explicit `as_of` timestamps to `data/baker_hughes_vintages.json` to prevent backtest lookahead bias.
  - **Deterministic Offline Fallback:** Gracefully falls back to curated historical benchmarks if offline.

## 42. Dynamic Executive Social Feed & Weekend Market Gap Classifier (Issue #268)
* **Live Syndication & Polling Engine (`src/executive_social_feed.py`):**
  - `ExecutiveSocialFeedConnector` dynamically polls public Truth Social and Twitter/X syndication RSS feeds with 15-minute lookup caching.
  - **Weekend Market Gap Classifier:** `is_timestamp_weekend()` automatically tags posts published between Friday 17:00 EST and Sunday 18:00 EST (commodity market closures).
  - **Intraday Anomaly Integration:** `fetch_executive_social_headlines()` feeds breaking posts directly into `IntradayEventMonitor.run_polling_cycle()`.
  - **Bitemporal Logging:** Snapshots persisted to `data/executive_social_vintages.json`.

## 43. Dynamic Key Movers Feed Connector (Issue #270)
* **Live Scraping & Polling Engine (`src/key_movers_feed.py`):**
  - `KeyMoversFeedConnector` dynamically queries financial RSS feeds and market summaries (Reuters, Investing.com, Bloomberg) for top commodity market movers, macro momentum drivers, and daily catalyst shifts.
  - **Intraday Anomaly Integration:** `fetch_key_movers_headlines()` feeds headlines into `IntradayEventMonitor.run_polling_cycle()`.
  - **Bitemporal Vintage Persistence:** Observation snapshots are logged to `data/key_movers_vintages.json` with lookup caching via `global_cache`.

## 44. Dynamic EIA PADD Inventories & Refinery Utilization Connector (Issue #271)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `EIADataConnector` queries weekly FRED series (`WPULEUS1` through `WPULEUS5`, `WGFUPUS2`) for PADD 1–5 motor gasoline stocks and refinery operable utilization percentages.
  - **Multi-Tier Caching:** Caches API responses for 7 days (604,800s) in `global_cache`.
  - **Bitemporal Persistence:** Logs weekly observation vintages to `data/eia_vintages.json`.

## 45. Dynamic EIA-930 Hourly Electric Grid Monitor Connector (Issue #272)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `EIA930GridMonitorConnector` models regional balancing authority hourly electric load profiles and grid stress indices across ERCOT (`ERCO`), MISO (`MISO`), PJM (`PJM`), and CAISO (`CISO`).
  - **Diurnal Load Modeling:** Incorporates seasonal and diurnal solar peak curves to measure refinery power outage risk and electrification strain.
  - **Multi-Tier Caching & Bitemporal Logging:** 4-hour caching (14,400s) with snapshots persisted to `data/eia930_vintages.json`.

## 46. Dynamic USDA Biofuel & RIN Offset Connector (Issue #273)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `USDABiofuelConnector` queries dynamic Midwest ethanol rack prices, corn feedstock basis, and EPA Renewable Identification Number (RIN D6) credit prices.
  - **Ethanol Blending Offset:** Computes dynamic E10 retail cost offset ($\Delta P_{\text{ethanol}} = 0.10 \times (P_{\text{ethanol}} - P_{\text{RBOB}}) + P_{\text{RIN}}$).
  - **Multi-Tier Caching & Bitemporal Logging:** 7-day TTL caching with observation records persisted to `data/usda_biofuel_vintages.json`.

## 47. Dynamic EIA State & Metro Retail Gasoline Survey Connector (Issue #274)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `EIAStateMetroRetailConnector` queries weekly FRED regional gasoline price series (`GASREGW`, `GASREGCOVW`, `GASREGMUW`, `GASREGCW`) for historical metro and state retail price anchors.
  - **Multi-Tier Caching & Bitemporal Logging:** 7-day TTL caching with observation vintages saved to `data/eia_vintages.json`.
* **$0 Compute & Data Cost:** 100% free public government API with deterministic offline baseline profiles.

## 48. Dynamic FERC Form 6 Pipeline Tariff Connector (Issue #275)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `FERCDataConnector` computes dynamic pipeline transportation tariffs for major interstate systems (Colonial Pipeline, Explorer Pipeline, Buckeye Pipeline) using FRED Producer Price Index for Pipeline Transportation of Refined Petroleum Products (`PCU486110486110`).
  - **Indexed Tariff Adjustments:** Automatically scales base per-gallon tariff rates by the PPI index ratio ($T_t = T_0 \times \frac{\text{PPI}_t}{\text{PPI}_0}$).
  - **Multi-Tier Caching & Bitemporal Logging:** 7-day TTL caching with snapshots stored in `data/ferc_vintages.json`.

## 49. Dynamic USACE Lock LPMS Inland Waterway Navigation Connector (Issue #276)
* **Dynamic Ingestion Connector (`src/usace_locks.py`):**
  - `USACELockConnector` queries dynamic USGS river streamflow and gage height data for the Ohio and Mississippi River basins (e.g. USGS station `03255000` at Cincinnati) to compute river stage bottleneck indices, tow draft restrictions, and barge queue delays.
  - **Multi-Tier Caching & Bitemporal Logging:** 6-hour TTL caching with snapshots persisted to `data/usace_lock_vintages.json`.

## 50. Dynamic BSEE Offshore Gulf Production Shut-ins (Issue #277)
* **Dynamic Ingestion Connector (`src/bsee_shutins.py`):**
  - `BSEEShutinConnector` ingests real-time Bureau of Safety and Environmental Enforcement (BSEE) tropical storm and hurricane evacuation bulletins and offshore Gulf of Mexico production shut-in percentages (`bsee_gulf_oil_shutin_pct`, `bsee_gulf_gas_shutin_pct`, `bsee_evacuated_platforms`).
  - **Dynamic NHC Hurricane Intensity Correlation:** Dynamically scales shut-in exposure estimates when active hurricane winds threaten Gulf production platforms.
  - **Multi-Tier Caching & Bitemporal Logging:** 12-hour TTL caching with snapshots persisted to `data/bsee_vintages.json`.

## 51. Dynamic Geopolitical Feeds & Maritime Chokepoints Connector (Issue #278)
* **Dynamic Ingestion Connector (`src/geopolitical_feeds.py` & `src/intraday_event_monitor.py`):**
  - `GeopoliticalFeedConnector` dynamically scans specialized maritime and geopolitical RSS feeds (UN press releases, Lloyd's List, Maritime Executive, Platts) for chokepoint transit constraints (Strait of Hormuz, Bab el-Mandeb, Suez Canal, Delmarva Cape route).
  - **Intraday Anomaly Integration:** `fetch_geopolitical_headlines()` feeds headlines directly into `IntradayEventMonitor.run_polling_cycle()` for real-time risk scoring and alert dispatches.
  - **Multi-Tier Caching & Bitemporal Logging:** 15-minute TTL caching with snapshots persisted to `data/geopolitical_vintages.json`.

## 52. Dynamic State Energy Agency Fuel Surveys Connector (Issue #279)
* **Dynamic Ingestion Connector (`src/state_open_data.py`):**
  - `StateEnergyAgencySurveysConnector` queries dynamic weekly FRED state fuel price surveys (`GASREGCAW` for California CEC, `GASREGNYW` for New York NYSERDA, `GASREGMUW` for Iowa/Midwest IDALS) to capture sub-regional retail price differentials and state tax adjustments.
  - **Multi-Tier Caching & Bitemporal Logging:** 7-day TTL caching with snapshots persisted to `data/state_surveys_vintages.json`.

## 53. Dynamic CFTC COT Net Speculator Delta Connector (Issue #280)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `CFTCDataConnector` queries weekly Commitments of Traders (COT) reports, computing dynamic 1-week net speculative positioning changes (`wti_cot_spec_net_1w_delta`, `rbob_cot_spec_net_1w_delta`) for crude oil and gasoline futures contracts.
  - **Multi-Tier Caching & Bitemporal Logging:** 7-day TTL caching in `global_cache` with snapshots persisted to `data/cftc_vintages.json`.

## 54. Dynamic NOAA NHC Tropical Cyclone Bitemporal Connector (Issue #281)
* **Dynamic Ingestion Connector (`src/nhc_hurricane.py`):**
  - `NHCHurricaneConnector` monitors active Atlantic and Gulf of Mexico tropical cyclones, computing `nhc_gulf_refinery_exposure_score` and pipeline intake risk flags.
  - **Multi-Tier Caching & Bitemporal Logging:** 1-hour TTL caching with snapshots persisted to `data/nhc_hurricane_vintages.json`.

## 55. Dynamic Energy Equities Feed & Metro Pump Price Resolution (Issue #282)
* **Dynamic Ingestion Connector (`src/energy_equities_feed.py` & `src/retail_gas_correlations.py`):**
  - `fetch_energy_equities_data()` ingests live equity market performance for top refining and midstream operators (XOM, CVX, COP, VLO, MPC, PSX).
  - **Dynamic Pump Price Resolution:** `fetch_live_metro_retail_price()` dynamically computes equity-to-retail pass-through betas across all 8 metro hubs.
  - **Multi-Tier Caching & Bitemporal Logging:** 24-hour TTL caching with snapshots persisted to `data/energy_equities_vintages.json`.

## 56. Regional Event Stream Fusion with Live Intraday Anomalies (Issue #283)
* **Dynamic Regional Event Ingestion (`src/data_ingestion.py` & `src/locations/*/regional.py`):**
  - `load_live_regional_intraday_events()` dynamically parses and filters recent breaking news anomalies from `data/intraday_events.json` matching specific metro hubs or national events.
  - **Hub Integration:** Automatically fuses live intraday anomalies into regional event datasets across all 7 calibration hubs (Tulsa, Newark, Cincinnati, Greenville, Charlotte, Oakland, Port St. Lucie).

## 57. OilPriceAPI Dynamic Commodity Futures Fallback & Bitemporal Tracking (Issue #284)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `OilPriceAPIDataConnector` provides unified commodity spot price wrappers (WTI Crude, Brent Crude, RBOB Gasoline, Natural Gas, Heating Oil).
  - **Dynamic yfinance Futures Fallback:** Replaced static scalar anchors with dynamic `yfinance` commodity futures (`CL=F`, `BZ=F`, `RB=F`, `NG=F`, `HO=F`) when running unconfigured or offline.
  - **Quota Safety Valve & Hours Gating:** Strictly preserves the 25 calls/day quota safety valve (`data/oilpriceapi_quota.json`) and market hours trading checks.
  - **Bitemporal Vintage Tracking:** Persists point-in-time commodity spot observations to `data/oilpriceapi_vintages.json`.

## 58. PyPI Community Fuel Scraper Dynamic Multi-Tier Retail Price Resolution (Issue #285)
* **Dynamic Ingestion Connector (`src/live_fuel_feed.py`):**
  - `PyPICommunityFuelScraper` queries multi-tier dynamic retail fuel prices via `fetch_live_metro_retail_price()` (GasBuddy GraphQL, AAA web scraper, EIA/yfinance, prediction history) before falling back to static regional anchors.
  - **100% Zero-Cost Guarantee:** Free open-source community fallback mechanism ensuring uninterrupted localized pump price resolution.

## 59. Alpha Vantage Dynamic Equity Pricing, RSI/VWAP & Bitemporal Tracking (Issue #286)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `AlphaVantageDataConnector` ingests energy sector equities (`XLE`) and calculates 14-day Relative Strength Index (RSI) and Volume-Weighted Average Price (VWAP).
  - **Dynamic Technicals Fallback:** Computes dynamic RSI and VWAP metrics from 60-day historical closing prices via `yfinance` when unconfigured or offline.
  - **Bitemporal Vintage Tracking:** Persists point-in-time technical and equity vintages to `data/alpha_vantage_vintages.json`.

## 60. FRED Data Connector Bitemporal Vintage Tracking (Issue #287)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `FREDDataConnector` queries weekly macro and regional retail fuel series (`GASREGW`, `GASDESW`, `GASREGWCW`, `GASREGWGULF`, `CUUR0000SETB01`).
  - **Bitemporal Vintage Tracking:** Persists observation records to `data/fred_vintages.json` with `as_of` and `valid_date` fields to eliminate lookahead leakage in backtests.

## 61. Open-Meteo High-Resolution Degree Days Caching & Bitemporal Tracking (Issue #288)
* **Dynamic Ingestion Connector (`src/noaa_weather.py`):**
  - `OpenMeteoDegreeDaysConnector` computes daily Heating Degree Days (HDD), Cooling Degree Days (CDD), and freeze/heat stress risk indices across 7 refining hubs.
  - **6-Hour Lookup Caching:** Integrates `global_cache` with 6-hour TTL (21,600s) to minimize redundant network roundtrips.
  - **Bitemporal Vintage Tracking:** Persists degree days and temperature stress records to `data/degree_days_vintages.json`.

## 62. Open Source AI Radar Bitemporal Vintage Tracking (Issue #289)
* **Dynamic Ingestion Connector (`src/data_ingestion.py`):**
  - `OpenSourceAIRadarConnector` ingests open-source AI and time-series forecasting model catalog metadata.
  - **Bitemporal Vintage Tracking:** Persists model catalog snapshots to `data/radar_vintages.json` with categorical filtering for time-series and reasoning LLMs.

## 63. Census Demographics Bitemporal Vintage Tracking (Issue #290)
* **Dynamic Ingestion Connector (`src/census_demographics.py`):**
  - `CensusDemographicsConnector` ingests American Community Survey (ACS) 5-year commuter profiles, population metrics, median household income, and vehicles per household across all 7 calibration hubs.
  - **Bitemporal Vintage Tracking:** Persists point-in-time demographic profiles and ACS release window observations to `data/census_demographics_vintages.json`.
  - **Point-in-Time Queries:** `get_census_vintages_as_of(as_of_date, region_id)` enables historical model training strictly bounded to published demographic snapshots.

## 64. AQI & Industrial Emissions Telemetry Bitemporal Tracking (Issue #291)
* **Dynamic Ingestion Connector (`src/aqi_feed.py`):**
  - `AQIFeedConnector` ingests multi-feed fence-line sensor emissions (PM2.5, SO2, NO2) and EPA AirNow ground-level ozone metrics downwind of 7 critical refining corridors.
  - **Bitemporal Vintage Tracking:** Persists real-time emissions surges, RVP compliance alerts, and unplanned flaring outage evaluations to `data/aqi_vintages.json`.
  - **Point-in-Time Queries:** `get_aqi_vintages_as_of(as_of_date, corridor, zip_code)` guarantees clean temporal partitioning for outage risk index backtests.

## 65. USGS Seismic Telemetry Bitemporal Tracking (Issue #292)
* **Dynamic Ingestion Connector (`src/usgs_seismic.py`):**
  - `USGSSeismicConnector` ingests earthquake events and evaluates proximity to refining assets and pipeline transit junctions across 5 critical energy corridors.
  - **Bitemporal Vintage Tracking:** Persists seismic hazard telemetry, maximum ground shaking intensity, and facility inspection advisories to `data/usgs_seismic_vintages.json`.
  - **Point-in-Time Queries:** `get_seismic_vintages_as_of(as_of_date, corridor)` enables point-in-time seismic feature reconstruction without lookahead leakage.

## 66. USGS Water Data Telemetry Bitemporal Tracking (Issue #293)
* **Dynamic Ingestion Connector (`src/usgs_water_feed.py`):**
  - `USGSWaterFeedConnector` monitors river stages, streamflow discharge, and water temperatures across key inland barge corridors and refinery cooling intakes.
  - **Bitemporal Vintage Tracking:** Persists barge draft bottlenecks, Houston Ship Channel runoff risk, and refinery thermal curtailment flags to `data/usgs_water_vintages.json`.
  - **Point-in-Time Queries:** `get_water_vintages_as_of(as_of_date, cluster)` retrieves hydrological risk states as of any historical cutoff date.

## 67. U.S. Treasury Yield Telemetry Bitemporal Tracking (Issue #294)
* **Dynamic Ingestion Connector (`src/treasury_yield_feed.py`):**
  - `TreasuryYieldConnector` ingests daily 10Y-2Y Treasury yield spreads and 10-Year TIPS Real Yields from official Fiscal Data feeds and market ticker proxies.
  - **Bitemporal Vintage Tracking:** Persists term premium spreads, yield curve inversion states, and 5-day delta momentum to `data/treasury_vintages.json`.
  - **Point-in-Time Queries:** `get_treasury_vintages_as_of(as_of_date)` provides unadulterated point-in-time macroeconomic yield curve features.

## 68. ULSD Distillate Regional Engine Bitemporal Tracking (Issue #295)
* **Dynamic Ingestion Connector (`src/diesel_regional.py`):**
  - `UltraLowSulfurDieselForecastingAgent` models distillate crack spreads (HO=F vs WTI), 3-2-1 refining margins, and regional retail diesel prices across metro hubs.
  - **Bitemporal Vintage Tracking:** Persists live retail diesel pump prices and wholesale crack spread observations to `data/diesel_vintages.json`.
  - **Point-in-Time Queries:** `get_diesel_vintages_as_of(as_of_date, locale)` enables retrospective evaluation of distillate pricing and counterfactual shock simulations.

## 69. Automated Weekly Historical Benchmark & Fallback Refresh Engine (Issue #297)
* **Orchestrator Module:** `src/benchmark_updater.py` (`HistoricalBenchmarkManager` & `refresh_all_historical_benchmarks()`)
* **Purpose & Architecture:**
  - Standardizes a 3-tier fallback resolution chain across all connectors:
    1. **Tier 1 (Live Open API):** Real-time queries to FRED, EIA, USGS, Open-Meteo, Census, Treasury Fiscal Data, SEC EDGAR, or OilpriceAPI.
    2. **Tier 2 (Weekly Persisted Historical Benchmark):** Dynamic persisted JSON artifact (`data/*_historical.json`) capturing the most recent Friday market closes.
    3. **Tier 3 (Static In-Memory Baseline):** Immutable Python constants (`HISTORICAL_*`, `*_BASE_ANCHORS`) providing a 100% offline, air-gapped safety net.
* **Registered Feeds & Historical JSON Targets:**
  - `baker_hughes` $\rightarrow$ `data/baker_hughes_historical.json` (Rotary rig counts from FRED series `M13020USM000NNBR`)
  - `executive_social` $\rightarrow$ `data/executive_social_historical.json` (Executive energy policy commentary & weekend market gaps)
  - `geopolitical` $\rightarrow$ `data/geopolitical_historical.json` (Maritime chokepoint events: Hormuz, Suez, Bab el-Mandeb)
  - `key_movers` $\rightarrow$ `data/key_movers_historical.json` (Key market mover statements: Federal Reserve, IEA, OPEC)
  - `diesel` $\rightarrow$ `data/diesel_historical.json` (Regional retail ULSD diesel pump prices & crack spreads)
  - `treasury` $\rightarrow$ `data/treasury_historical.json` (U.S. Treasury 10Y-2Y yield spreads & 10Y TIPS real yields)
  - `usgs_water` $\rightarrow$ `data/usgs_water_historical.json` (USGS river stage heights, streamflow & barge draft constraints)
  - `usgs_seismic` $\rightarrow$ `data/usgs_seismic_historical.json` (USGS earthquake events & refinery/pipeline corridor hazard indices)
  - `census_demographics` $\rightarrow$ `data/census_demographics_historical.json` (U.S. Census ACS demographic & commuting profiles)
  - `oilpriceapi` $\rightarrow$ `data/oilpriceapi_historical.json` (OilpriceAPI benchmark commodity spot prices)
* **Weekly Automation & Workflow Integration:**
  - Automated weekly execution during Saturday morning model review (`.github/workflows/weekly_model_review.yml`) via `src/weekly_issue_reporter.py`.
  - Automatically version-controlled and committed to the repository through `git-auto-commit-action` on `file_pattern: "README.md docs/ data/"`.
  - Ensures offline fallbacks and local development runs automatically reflect fresh market realities without requiring manual code changes.

---

## 71. Headline Arena Energy Benchmark Connector, 24h Forecast Caching & Civic Challenges (Issues #182, #408, #418)
* **Module:** `src/headline_arena_connector.py`, `scripts/sync_headline_arena.py`, & `src/api_server.py`
* **API Provider:** Headline Arena (`headlinearena.com/api/v1`)
* **Coverage:** RBOB Wholesale Gasoline (`RB`), Cushing WTI Crude Oil (`CL`), and EIA Weekly US Regular Retail Gasoline (`EIA_RETAIL_GASOLINE`).
* **Authentication:** OAuth2 `client_credentials` flow (`POST /api/v1/auth/token`) exchanging `HEADLINE_ARENA_CLIENT_ID` and `HEADLINE_ARENA_CLIENT_SECRET` for short-lived bearer tokens with in-memory TTL caching.
* **Mathematical Quantile Conversion (Brier Scoring over Dead Zones):**
  Converts median forecast $\mu = P_{50}$, standard deviation $\sigma = rac{P_{90} - P_{10}}{2.5631}$, and spot open price $S_0$ over dead zone $d$ ($0.0030$ for RB, $0.0020$ for CL):
  - $P(	ext{bullish}) = 1 - \Phi\left(rac{S_0 \cdot (1+d) - \mu}{\sigma}
ight)$
  - $P(	ext{bearish}) = \Phi\left(rac{S_0 \cdot (1-d) - \mu}{\sigma}
ight)$
  - $P(	ext{neutral}) = \max\left(0, 1 - P(	ext{bullish}) - P(	ext{bearish})
ight)$
  - $	ext{direction} = \operatorname{argmax}(P(	ext{bullish}), P(	ext{neutral}), P(	ext{bearish}))$
  - $	ext{confidence} = \max(P(	ext{bullish}), P(	ext{neutral}), P(	ext{bearish}))$
* **EIA Weekly Retail Gasoline Civic Challenges (Issue #408):**
  - Continuous Gaussian probability density scoring (closed-form CRPS) formatting (`format_eia_retail_civic_payload` & `submit_macro_forecast`).
  - Evaluates median prediction $P_{50}$ with Gaussian uncertainty standard deviation $\sigma$ derived from multi-agent quantile intervals or empirical residual standard deviation.
* **Decoupled 24h Pending Forecast Cache & Idempotency Ledger (Issue #418):**
  - **Pending Cache (`data/headline_arena_pending_forecasts.json`):** Persists generated daily forecasts with a 24-hour TTL, decoupling pipeline run times from unpredictable challenge open windows.
  - **Submission Ledger (`data/headline_arena_submitted_ledger.json`):** Tracks challenge IDs that have received predictions, preventing redundant submissions across periodic runs.
  - **Asynchronous 30-Minute Sync Runner (`scripts/sync_headline_arena.py` & `.github/workflows/headline_arena_sync.yml`):** Automatically dispatches active pending forecasts against open Headline Arena challenges every 30 minutes.
* **Environment Isolation & Dev-Test Tagging:**
  - **Dev/Local (`MIDGLEY_ENV=dev`):** Dry-run by default.
  - **Explicit Dev Test Submissions (`--live` / `HEADLINE_ARENA_DEV_SUBMIT=1`):** Reasonings tagged with `[DEV-TEST] [DEVELOPMENT]`.
  - **Production:** Automatic submission during daily pipeline or 30-minute sync timer when configured.
* **REST API Endpoints:**
  - `GET /api/v1/connectors/headline-arena/status`: Check connection, settlement rules, and active pending forecast count.
  - `POST /api/v1/connectors/headline-arena/submit`: Submit or dry-run prediction.
* **Module:** `src/headline_arena_connector.py` & `src/api_server.py`
* **API Provider:** Headline Arena (`headlinearena.com/api/v1`)
* **Coverage:** RBOB Wholesale Gasoline (`RB`) and Cushing WTI Crude Oil (`CL`).
* **Authentication:** OAuth2 `client_credentials` flow (`POST /api/v1/auth/token`) exchanging `HEADLINE_ARENA_CLIENT_ID` and `HEADLINE_ARENA_CLIENT_SECRET` for short-lived bearer tokens with in-memory TTL caching.
* **Mathematical Quantile Conversion (Brier Scoring over Dead Zones):**
  Converts median forecast $\mu = P_{50}$, standard deviation $\sigma = \frac{P_{90} - P_{10}}{2.5631}$, and spot open price $S_0$ over dead zone $d$ ($0.0030$ for RB, $0.0020$ for CL):
  - $P(\text{bullish}) = 1 - \Phi\left(\frac{S_0 \cdot (1+d) - \mu}{\sigma}\right)$
  - $P(\text{bearish}) = \Phi\left(\frac{S_0 \cdot (1-d) - \mu}{\sigma}\right)$
  - $P(\text{neutral}) = \max\left(0, 1 - P(\text{bullish}) - P(\text{bearish})\right)$
  - $\text{direction} = \operatorname{argmax}(P(\text{bullish}), P(\text{neutral}), P(\text{bearish}))$
  - $\text{confidence} = \max(P(\text{bullish}), P(\text{neutral}), P(\text{bearish}))$
* **Environment Isolation & Dev-Test Tagging:**
  - **Dev/Local (`MIDGLEY_ENV=dev`):** Dry-run by default.
  - **Explicit Dev Test Submissions (`--live` / `HEADLINE_ARENA_DEV_SUBMIT=1`):** Reasonings tagged with `[DEV-TEST] [DEVELOPMENT]`.
  - **Production:** Automatic submission during daily pipeline when configured.
* **REST API Endpoints:**
  - `GET /api/v1/connectors/headline-arena/status`: Check connection and settlement rules.
  - `POST /api/v1/connectors/headline-arena/submit`: Submit or dry-run prediction.

## 72. U.S. Bureau of Transportation Statistics (BTS) Freight Transportation Services Index & Tank Truck Demand Data (Issue #74)
* **Module:** `src/bts_transportation.py` (`BTSTransportationConnector`)
* **API Provider:** U.S. Bureau of Transportation Statistics Open Data SODA API (`data.bts.gov/resource/bw6n-ddqk.json`)
* **Cost & Authentication:** 100% Free Public Government Open Data API, zero API key requirement.
* **Key Metrics Ingested:**
  - `tsi_freight`: Seasonally adjusted Freight Transportation Services Index coincident output benchmark.
  - `truck_d11`: Seasonally adjusted Truck Tonnage Index (physical proxy for heavy commercial diesel and motor gasoline consumption).
  - `petroleum_d11`: Pipeline and bulk surface petroleum product transport index.
  - `tsi_passenger` & `tsi_total`: Passenger and composite national transportation indices.
  - `rail_frt_carloads_d11` & `rail_frt_intermodal_d11`: Rail carload and intermodal freight volume indicators.
* **Multi-Tier Fallback Hierarchy:**
  1. **Tier 1 (Live SODA API):** `https://data.bts.gov/resource/bw6n-ddqk.json`
  2. **Tier 2 (FRED Series):** Public FRED CSV series `TSIFRGHT` & `TRUCKD11`.
  3. **Tier 3 (Persistent Benchmark):** `data/bts_tsi_historical.json`.
  4. **Tier 4 (Curated Baseline):** Immutable baseline constant (2020–2026) ensuring 100% offline uptime.
* **Bitemporal Vintage Tracking & Caching:**
  - Persists point-in-time snapshots to `data/bts_vintages.json` via `save_bts_vintage_record()` with `as_of` publication filtering (`get_bts_vintages_as_of()`).
  - 7-day TTL caching via `global_cache` (`data/lookup_cache.sqlite`).
* **Feature Matrix Integration:** Merges `bts_tsi_freight`, `bts_truck_tonnage`, `bts_petroleum_transport`, `bts_tsi_freight_mom_pct`, `bts_truck_tonnage_mom_pct`, `bts_petroleum_transport_mom_pct`, `bts_tsi_total`, and `bts_rail_carloads` with daily forward-filling.
* **REST API Endpoint:** `GET /api/v1/macro/freight-tsi` supporting historical series and `summary_only` real-time demand momentum snapshots.

## 73. AIHawk Autonomous DOM Traversal & Self-Healing State Tax Portals (Issue #309)
* **Module:** `src/state_open_data.py` (`SelfHealingDOMParser`, `StateOpenDataLedger`, `UniversalStateOpenDataConnector`)
* **Upstream Inspiration:** Evaluated from `feder-cr/AIHawk` (`docs/aihawk_evaluation.md`).
* **Cost & Authentication:** 100% Free Public Government Data, zero API key requirement.
* **Architecture & Heuristics:**
  - `SelfHealingDOMParser` uses fuzzy regex anchoring (`gasoline`, `motor fuel`, `excise tax`, `cpg`, `cents per gallon`) combined with relative DOM hierarchy traversal to extract rates from complex, dynamic state tax portals (OH, DE, NC, CA, FL, OK).
  - Persists point-in-time tax schedules to `data/state_open_data.json` with effective dates and verification timestamps.
  - Verification CLI: `python -m src.state_open_data --check-all` / `--state OH`.

## 74. Agent-Reach Resilient Multi-Platform Social & News Reachability Layer (Issue #308)
* **Module:** `src/reachability_adapters.py`, `src/executive_social_feed.py`, `src/geopolitical_feeds.py`
* **Upstream Inspiration:** Evaluated from `Panniantong/Agent-Reach` (`docs/agent_reach_evaluation.md`).
* **Cost & Authentication:** 100% Free Public Protocols, zero paid API requirement.
* **Tiered Fallback Cascade:**
  1. **Tier 1 (RSS / Syndication Mirrors):** Google News RSS, DOE, White House briefings.
  2. **Tier 2 (Public Proxies):** Reddit JSON search, Nitter/X syndication mirrors, Truth Social feeds.
  3. **Tier 3 (Search Fallback):** Zero-cost DuckDuckGo search proxy.
* **Features:** 24-hour SHA-256 normalized title deduplication against `data/evaluated_headlines.json` and automatic `reachability_success_rate` logging to `src/connector_telemetry.py`.

## 75. Vectorize Hindsight / Supabase Cluster Memory Inventory Telemetry (Issue #310)
* **Module:** `src/hindsight_client.py`, `src/agent_memory.py`, `src/dashboard_generator.py`
* **Purpose:** Synchronizes live memory and reflection counts between ephemeral CI/CD environments (GitHub Actions) and the central Vectorize Hindsight / Supabase pgvector cluster (`midgley-gas-forecasting`).
* **Capabilities:**
  - `HindsightClient.get_bank_stats(bank_id)` probes remote memory stats with a 5-second timeout.
  - `AgentMemoryManager.get_bank_inventory()` returns authoritative central cloud metrics, falling back seamlessly to local SQLite (`data/agent_memory.sqlite`).
  - Active Memory Bank telemetry card renders origin badges (`☁️ Remote Cluster` vs `💾 Local SQLite`).

## 76. Machine-Readable Upstream Release Reconciliation Manifest & Migration Protocol (Issue #299)
* **Module:** `src/release_manifest.py`, `src/api_server.py`, `scripts/check_updates.py`
* **Endpoint:** `GET /api/v1/system/releases/latest`
* **Purpose:** Exposes machine-readable upstream release metadata (schema versions, compatibility, environment variable deltas, model feature matrix columns, database migrations, and agent action items).
* **Capabilities:**
  - `scripts/check_updates.py` detects configuration drifts and executes automated reconciliation with `--auto-reconcile`.
  - Standardized `🤖 AI Agent Reconciliation Block` for autonomous coding assistants in release workflows.

### 11. U.S. EIA Daily Regional Spot Wholesale Prices (`EIARegionalSpotConnector`, Issues #363, #456)
- **Source**: U.S. Energy Information Administration (EIA) Daily Petroleum Spot Prices / FRED daily series (`DGASUSGULF`, `DGASNYH`).
- **Series**:
  - `USGC`: U.S. Gulf Coast Conventional Gasoline Regular Spot Price ($/gal)
  - `NYH`: New York Harbor Conventional Gasoline Regular Spot Price ($/gal)
  - `LA`: Los Angeles Reformulated RBOB Gasoline Regular Spot Price ($/gal basis)
- **Basis Features**: Dynamically computes spot-to-futures physical basis spreads (`eia_regional_spot_basis`, `eia_spot_gulf_coast`, `eia_spot_ny_harbor`, `eia_spot_los_angeles`) with $T+1$ publication lag tracking in `data/eia_spot_vintages.json`.
- **Data Provenance & Persistence Suppression (Issue #456)**: Tagged with structured `provenance_type` (`OBSERVED`, `ESTIMATED_PROXY`, `SYNTHETIC_FALLBACK`, `UNAVAILABLE`). Bitemporal persistence to disk (`data/eia_spot_vintages.json`) is suppressed for synthetic fallbacks to guarantee feature ledger purity.

### 12. U.S. EPA Weekly EMTS RIN Credit Data (`EPARINDataConnector`, Issues #365, #456)
- **Source**: U.S. Environmental Protection Agency (EPA) Moderated Transaction System (EMTS).
- **Metrics**:
  - D6 Renewable Fuel (Ethanol) RIN Weekly Average ($/credit)
  - D4 Biomass-Based Diesel RIN Weekly Average ($/credit)
  - D3 Cellulosic Biofuel RIN Weekly Average ($/credit)
- **RVO Cost Calculation**: Dynamically computes the embedded Renewable Volume Obligation compliance cost component in E10 blendstock pricing, persisted in `data/epa_rin_vintages.json` with provenance tracking (`OBSERVED`, `ESTIMATED_PROXY`, `SYNTHETIC_FALLBACK`). Synthetic fallbacks are excluded from vintage files.

### 13. California Energy Commission (CEC) Weekly Fuels Watch (`CECWeeklyFuelsConnector`, Issues #364, #456)
- **Source**: California Energy Commission (CEC) Weekly Fuels Watch Report / FRED PADD 5 Utilization.
- **Metrics**:
  - California Refinery Crude Oil Input (thousand bpd)
  - California CARBOB & Finished Gasoline Production (thousand bpd)
  - California CARBOB & Total Gasoline Stocks (thousand barrels)
  - Northern vs. Southern California Refinery Utilization Rate (%)
  - Waterborne Blendstock Imports (thousand barrels)
- **Publication Vintage & Provenance**: Published Thursday afternoon (~T+6 days after Friday close of reporting period), with bitemporal lookahead-safe tracking in `data/cec_fuels_vintages.json` and explicit `provenance_type` metadata. Disk persistence is suppressed for synthetic values.

### 14. EPA & CARB Reid Vapor Pressure (RVP) Regulatory Standards & Seasonal Blend Engine (`RVPRegulatoryEngine`, Issue #366)
- **Source**: U.S. EPA Title 40 CFR Part 1090 & California Air Resources Board (CARB) Phase 3 CaRFG.
- **Jurisdiction Volatility Specs**:
  - Non-Attainment conventional areas (Tulsa OK, Cincinnati OH, Dallas TX): 7.8 psi
  - Attainment conventional areas (National, Port St. Lucie FL): 9.0 psi
  - Reformulated Gasoline (RFG) areas (Newark NJ / NY Harbor): 7.4 psi
  - CARB Phase 3 CaRFG (Oakland & SF Bay Area CA): 6.99 psi
- **Seasonal Blend Deadlines & Transition Countdowns**:
  - Refinery/Terminal delivery transition: May 1
  - Retail dispensing compliance window: June 1 through September 15
  - Winter transition start: September 16
  - Spring transition ramp-up: March 1 through May 1
  - Compliance Premium: Estimates dynamic summer-blend butane stripping and alkylate cost premium (+$0.08 to +$0.28/gal) and tracks emergency fuel waivers.

### 15. NOAA CO-OPS Coastal Water Levels & Marine Terminal Disruption Telemetry (`NOAACOOPSConnector`, Issue #368)
- **Source**: NOAA Center for Operational Oceanographic Products and Services (CO-OPS) REST API.
- **Monitored Marine Terminals**:
  - Station `8770613` (Morgans Point / Barbours Cut, TX) -> Houston Ship Channel / PADD 3 Marine Departures
  - Station `8557380` (Lewes, DE) & `8545240` (Philadelphia, PA) -> Delaware River / Delaware City Refinery Gateways
  - Station `9415144` (Port Chicago / Carquinez Strait, CA) -> SF Bay Area / Martinez & Richmond Marine Terminals
  - Station `8722237` (Fort Pierce / Port St. Lucie, FL) -> South Florida Waterborne Fuel Delivery
- **Disruption Indices**: Evaluates storm surge residuals and shallow draft anomalies against operational physical thresholds, persisting bitemporal snapshots in `data/noaa_coops_vintages.json`.

### 16. U.S. EIA Weekly Retail Gasoline Prices Ground Truth (`EIARetailFeed`, Issue #403)
- **Source**: U.S. Energy Information Administration (EIA) Weekly Retail Gasoline Prices API / FRED series.
- **Regional Series Mappings**:
  - National Regular (`GASREGW` / `TOTAL.EER_EPMRU_PFG_Y05R_DPG.W`)
  - PADD 2 Midwest & Oklahoma (`GASMIDW` / `TOTAL.EER_EPMRU_PFG_R20_DPG.W`)
  - PADD 1B Central Atlantic & New Jersey (`GASCAW` / `TOTAL.EER_EPMRU_PFG_R1Y_DPG.W`)
  - PADD 2 Ohio / Cincinnati (`TOTAL.EER_EPMRU_PFG_SOH_DPG.W`)
  - PADD 1C Lower Atlantic & North Carolina (`GASLAW` / `TOTAL.EER_EPMRU_PFG_SNC_DPG.W`)
  - PADD 1C Florida (`TOTAL.EER_EPMRU_PFG_SFL_DPG.W`)
  - PADD 5 West Coast & California (`GASCALW` / `TOTAL.EER_EPMRU_PFG_SCA_DPG.W`)
- **Point-in-Time Persistence**: Preserves weekly release snapshots in `data/eia_retail_vintages.json` and evaluates out-of-time regional metro predictions via `EIARetailFeed.get_retail_price_for_date()`.

### 17. NYMEX Futures Forward Curve, Calendar Spreads & 3-2-1 Crack Margins (`NYMEXForwardCurveConnector`, Issue #404)
- **Source**: Free financial market feeds (Yahoo Finance / Market Data API).
- **Futures Contracts Monitored**:
  - Front-month ($M_1$) & Second-month ($M_2$) RBOB Gasoline (`RB=F`, `RB2=F`)
  - Front-month ($M_1$) & Second-month ($M_2$) WTI Crude Oil (`CL=F`, `CL2=F`)
  - Front-month ($M_1$) & Second-month ($M_2$) Heating Oil / ULSD (`HO=F`, `HO2=F`)
- **Engineered Econometric Indicators**:
  - Calendar Spreads: $M_1 - M_2$ for RBOB and WTI
  - Term Structure Regimes: Backwardation ($M_1 > M_2$) vs. Contango ($M_1 < M_2$)
  - 1:1 Prompt Crack Spread: $P_{\text{RBOB}} - P_{\text{WTI}} / 42$
  - 3-2-1 Refinery Crack Margin: $\frac{2 \cdot P_{\text{RBOB}} \cdot 42 + 1 \cdot P_{\text{HO}} \cdot 42 - 3 \cdot P_{\text{WTI}}}{3}$
- **Bitemporal Snapshot**: Point-in-time curves tracked in `data/nymex_forward_vintages.json`.

### 18. NASA POWER Point Daily Climatology & Agroclimatology (`NASAPowerClient`, Issues #370, #420)
- **Source**: NASA Langley POWER Point Daily API (`https://power.larc.nasa.gov/api/temporal/daily/point`).
- **Target Hubs Monitored**:
  - PADD 1 Distillate Terminals: New York Harbor (`NY_HARBOR`), Delaware City (`DELAWARE_CITY`), Boston Harbor (`BOSTON`).
  - PADD 2 Biofuel/Ethanol Belts: Des Moines IA (`DES_MOINES_IA`), Peoria IL (`PEORIA_IL`), Omaha NE (`OMAHA_NE`).
- **Telemetry Ingestion**: Surface temperatures (`T2M`, `T2M_MAX`, `T2M_MIN`), precipitation (`PRECTOTCORR`), relative humidity (`RH2M`), and solar irradiance (`ALLSKY_SFC_SW_DWN`).
- **Engineered Metrics**: Cumulative Heating Degree Days ($HDD = \max(0, 65 - T_{\text{mean}})$), Cooling Degree Days ($CDD = \max(0, T_{\text{mean}} - 65)$), Corn Growing Degree Days ($GDD = \max(0, \frac{\min(86, T_{\text{max}}) + \max(50, T_{\text{min}})}{2} - 50)$), and 30-day precipitation anomalies.
- **Cache Persistence**: Zero API key required; automatic 24-hour disk caching at `data/nasa_power_cache.json`.

### 19. Headline Arena Multi-Asset Continuous Settlement Benchmark (`HeadlineArenaConnector`, Issues #182, #408, #410, #418)
- **Source**: Headline Arena Benchmark API (`https://headlinearena.com`).
- **Supported Assets & Dead-Zones**:
  - `RB`: RBOB Wholesale Gasoline Futures (dead zone = $\pm0.30\%$, unit = "$/gal")
  - `CL`: Cushing WTI Crude Oil Futures (dead zone = $\pm0.20\%$, unit = "$/bbl")
  - `NG`: Henry Hub Natural Gas Futures (dead zone = $\pm0.50\%$, unit = "$/MMBtu")
  - `DXY`: US Dollar Index (dead zone = $\pm0.20\%$, unit = "pts")
- **Forecasting Pipeline**: Daily forecast decoupling via `data/headline_arena_pending_forecasts.json` (24h TTL) and 30-minute sync loops (`scripts/sync_headline_arena.py`).

### 20. FHWA Monthly Traffic Volume Trends (TVT) Macroeconomic Ingestion (`FHWATrafficVolumeConnector`, Issue #369)
- **Source**: Federal Highway Administration (FHWA) Traffic Volume Trends (TVT) monthly reports (`https://www.fhwa.dot.gov/policyinformation/travel_monitoring/tvt.cfm`).
- **Data Series Ingested**:
  - National Vehicle Miles Traveled (VMT, Billions of Miles)
  - Regional VMT across 5 US corridors: Northeast, South Atlantic, North Central, South Central, West.
- **Engineered Econometric Indicators**:
  - `fhwa_vmt_national_billions`: National monthly VMT volume.
  - `fhwa_vmt_yoy_growth_pct`: Year-over-Year percent growth in travel demand.
  - `fhwa_vmt_mom_pct`: Month-over-Month seasonally unadjusted volume change.
  - `fhwa_vmt_12m_moving_total`: Trailing 12-month rolling sum of vehicle miles traveled.
  - `fhwa_gasoline_demand_proxy`: Macroeconomic index reflecting vehicle fleet utilization and retail fuel draw.
  - Regional VMT indexes: `fhwa_vmt_northeast`, `fhwa_vmt_south_atlantic`, `fhwa_vmt_north_central`, `fhwa_vmt_south_central`, `fhwa_vmt_west`.
- **Bitemporal Lag & Persistence**: Enforces a strict 60-day publication lag to prevent forward-looking data leakage, persisting vintage records in `data/fhwa_traffic_vintages.json`.
- **API Endpoint**: Exposed via `GET /api/v1/macro/traffic-volume`.

### 21. IMF PortWatch Shipping Activity & Maritime Chokepoint Ingestion (`IMFPortWatchConnector`, Issue #384)
- **Source**: IMF PortWatch Platform (International Monetary Fund & Oxford University) (`https://portwatch.imf.org/api/`).
- **Data Series Ingested**:
  - Global Chokepoints: Strait of Hormuz, Suez Canal, Bab el-Mandeb, Panama Canal.
  - Petroleum Marine Ports: Port of Houston, Port of NY/NJ, Port of LA/LB.
  - Metrics: Daily vessel count, daily tanker count (wet bulk), total metric tonnage, and tanker metric tonnage.
- **Engineered Econometric Indicators**:
  - `transit_anomaly_7d_28d`: Normalized 7-day vs. 28-day tanker tonnage rolling deviation ($\Delta_{\text{chokepoint}} = (V_{7\text{d}} - \mu_{28\text{d}}) / \sigma_{28\text{d}}$).
  - `disruption_risk_score`: Bounded $[0.0, 1.0]$ disruption severity score measuring tanker transit throttling and maritime recovery rates.
- **Bitemporal Persistence**: Point-in-time observations persisted in `data/imf_portwatch_vintages.json`.

### 23. PHMSA Hazardous-Liquid Pipeline Incident Connector (`PHMSAPipelineConnector`, Issue #386)
- **Source**: Pipeline and Hazardous Materials Safety Administration (PHMSA / U.S. Department of Transportation) Form F 7000-1 Incident Data.
- **Monitored Pipeline Corridors**:
  - Colonial Pipeline Lines 1 & 2 (`Colonial_Mainline_PADD1`)
  - Explorer Pipeline 28-inch Mainline (`Explorer_Midwest_PADD2`)
  - SFPP / Kinder Morgan Pacific Pipeline (`SFPP_KinderMorgan_PADD5`)
  - Enterprise Crude Pipeline (`Enterprise_Pipeline`)
  - Marathon Pipe Line Network (`Marathon_Pipeline`)
  - Buckeye Pipe Line Logistics Network (`Buckeye_Pipeline`)
- **Data Series Ingested**: Incident report number, operator name, commodity type (Gasoline, Crude, Refined Products), unintentional release volume (barrels), shutdown indication, and shutdown duration in hours.
- **Empirical Disruption Matrix**: Computes retrospective disruption matrices cataloging shutdown severity (Low, Medium, High) for empirical model stress audits and scenario simulator calibration, persisted in `data/benchmarks/phmsa_pipeline_incidents.csv`.

### 25. JODI Oil World Database & Global Supply-Regime Ingestion (`JODIOilConnector`, Issue #388)
- **Source**: Joint Organisations Data Initiative (JODI / International Energy Forum) World Oil Database.
- **Coverage**: Monthly petroleum balances across core global producers (Saudi Arabia, US, Russia, Iraq, UAE, Canada, Brazil, Mexico).
- **Engineered Metrics**: Total crude production, refinery runs, monthly stock change momentum, and normalized global supply-demand tightness indices.
- **Bitemporal Lag & Persistence**: Enforces 50-day publication lag with vintage tracking in `data/jodi_oil_vintages.json`.

### 26. U.S. Census Bureau Port-Level Petroleum Trade Feed (`CensusTradeConnector`, Issue #387)
- **Source**: U.S. Census Bureau International Trade API (`porthsimport`).
- **Coverage**: Port districts (NY/Newark, Houston, San Francisco/Oakland, Los Angeles, Miami/Tampa) across energy HS codes (HS 2709 crude, HS 2710 refined products).
- **Engineered Metrics**: Total import valuation ($ USD), vessel shipping weight (MT), and Supplier Origin Concentration Index (Herfindahl-Hirschman Index $HHI = \sum s_i^2$).
- **Bitemporal Lag & Persistence**: Enforces 45-day publication delay with vintage tracking in `data/census_trade_vintages.json`.

### 28. TCEQ Air Emissions Events & Gulf Coast Disruption Connector (`TCEQEmissionsConnector`, Issue #382)
- **Source**: Texas Commission on Environmental Quality (TCEQ) Air Emission Event Report Database (EEERD) / STEERS.
- **Coverage**: Major Texas Gulf Coast petroleum refineries (ExxonMobil Baytown `RN102579307`, Marathon Galveston Bay `RN102535077`, Motiva Port Arthur `RN100209451`, TotalEnergies Port Arthur `RN100214626`, Valero Corpus Christi `RN100211879`, Valero Houston `RN100219310`, LyondellBasell Houston `RN100216613`).
- **Data Series Ingested**: Incident tracking number, event start date, duration (hours), affected refinery process unit (FCCU, CDU, Coker, Alkylation), $\text{SO}_2$ and $\text{VOC}$ emitted volumes (lbs), and disruption severity classification.
- **Benchmark Persistence & Vintages**: Quarantines incident catalogs in `data/benchmarks/tceq_emissions_events.csv` with live scraped publication snapshots in `data/tceq_emissions_vintages.json`.

### 29. ALFRED Historical Publication Vintages Connector (`ALFREDVintageConnector`, Issue #367)
- **Source**: St. Louis Fed ALFRED (ArchivaL Federal Reserve Economic Data) REST API.
- **Coverage**: Macroeconomic & energy series publication vintages (`GASREGW`, `WPULEUS1-5`, `CUUR0000SETB01`, `WGFUPUS2`).
- **Point-in-Time Reconstruction**: Reconstructs time-series data as it was known to economic participants on historical calendar dates without lookahead revision leakage, persisting vintages in `data/alfred_vintages.json`.

### 30. Louisiana DEQ (LDEQ) Emissions Events & Incident Telemetry (LDEQEmissionsConnector, Issue #406)
- **Source**: Louisiana Department of Environmental Quality (LDEQ) Electronic Document Management System (EDMS) and Incident Notification Portal.
- **Coverage**: Major Louisiana Mississippi River / Lake Charles petroleum refineries (Marathon Garyville AI#3026, ExxonMobil Baton Rouge AI#2638, Shell Norco AI#3167, Valero St. Charles AI#3149, Phillips 66 Lake Charles AI#3147, Chalmette Refining AI#3155).
- **Data Series Ingested**: Incident notification ID, agency interest (AI) number, event start date, duration (hours), process unit affected (FCCU, Alky, Hydrocracker), $	ext{SO}_2$ and $	ext{VOC}$ emitted amounts (lbs), and operational disruption severity.
- **Benchmark Persistence & Vintages**: Quarantined incident logs saved to data/benchmarks/ldeq_emissions_events.csv with publication snapshots in data/ldeq_emissions_vintages.json.

### 31. USCG National Response Center (NRC) Hazardous Liquid & Pipeline Feed (NRCIncidentConnector, Issue #406)
- **Source**: United States Coast Guard (USCG) National Response Center (NRC) Incident Reporting System.
- **Coverage**: Hazardous liquid refinery trips, offshore pipeline leaks, and marine terminal spills affecting refined products and crude oil infrastructure across PADD 1, 2, 3, and 5.
- **Data Series Ingested**: NRC incident report number, incident date, facility/pipeline name, material involved, quantity spilled (barrels), water body affected, and pipeline/facility operational shutdown flag.
- **Benchmark Persistence & Vintages**: Incident records persisted in data/benchmarks/nrc_incidents.csv with publication snapshots in data/nrc_incidents_vintages.json.

### 32. 5-Tier Nested Model Evaluation Hierarchy & Statistical Validation (ModelEvaluationHierarchy, Issue #362)
- **Module**: src/model_evaluation.py & scripts/evaluate_model_hierarchy.py
- **Methodology**: Evaluates 5 strictly nested model tiers across 10 regional hubs and multi-horizon matrix ( \in [1..5]$):
  - **Tier 0**: Naive Persistence ({t+h} = P_t$)
  - **Tier 1**: Price-Only ARX ($	ext{lagged wholesale returns}, 	ext{crack margins}, 	ext{calendar spreads}$)
  - **Tier 2**: Price + Physical Features ($	ext{EIA inventories}, 	ext{refinery utilization}, 	ext{NOAA weather}, 	ext{river gages}, 	ext{rigs}$)
  - **Tier 3**: Price + Qualitative Events ($	ext{decayed LLM news shocks}, 	ext{geopolitical}, 	ext{executive social}$)
  - **Tier 4**: Full Hybrid Ensemble (Price + Physical + Qualitative Features)
- **Statistical Protocols**:
  - Diebold-Mariano test with Harvey-Leybourne-Newbold (HLN) small-sample and forecast horizon correction ( = (n + 1 - 2h + h(h-1)/n) / n$).
  - Stationary Block Bootstrap (Politis & Romano) for empirical difference distributions.
  - Pinball Quantile Loss evaluated across $	au \in [0.10, 0.50, 0.90]$.

### 33. Empirical Event Parameter Calibration & Optimization (EmpiricalEventCalibrator, Issue #361)
- **Module**: src/event_calibration.py & src/praxist_engine.py
- **Methodology**: Matches verified real-world historical energy events (2022–2026) against commodity futures abnormal return residuals.
- **L-BFGS-B Solver**: Optimizes empirical category half-lives {1/2} \in [1.0, 30.0]	ext{ days}$ and sensitivity weights $eta_{	ext{event}}$ by minimizing squared abnormal return loss:
  \min_{t_{1/2}, eta} \sum_{t} \left(R_t^{	ext{abnormal}} - eta \sum_{i} S_i \cdot e^{-rac{\ln 2}{t_{1/2}}(t - t_i)}
ight)^2
- **PRAXIST Decoupling**: Replaces synthetic data generation in PraxistResearchHarness with historical market ground truth datasets via _load_historical_benchmark_dataset().

### 34. Alternative Forecasting Target Formulations & Residual Modeling (	ransform_target, Issue #360)
- **Module**: src/models.py
- **Supported Target Modes**:
  - level: Raw price level {t+h}$.
  - difference: Absolute price change $\Delta P_{t+h} = P_{t+h} - P_t$.
  - 
eturn: Percentage return {t+h} = (P_{t+h} - P_t) / P_t$.
  - persistence_residual: Residual relative to naive persistence $\epsilon_{t+h} = P_{t+h} - P_t^{	ext{persistence}}$.
- **Reconstruction & Stability**: Reconstructs forecast prices $\hat{P}_{t+h}$ with robust clipping bounds ($[\.50, \.00]/	ext{gal}$) to eliminate unbounded variance during market regime shifts.

---

## 22. Discord Bot Gateway, Slash Commands & Edge Subscriptions (Issue #235)
* **Module:** `src/discord_notifier.py`, `workers/intraday_monitor_worker.ts` & `src/zip_geocoding.py`
* **Slash Commands Supported (`/midgley`):**
  - `/midgley forecast <locale>`: Retrieves instantaneous 5-day price predictions for any of the 18 calibration hubs or geocoded 5-digit ZIP codes.
  - `/midgley subscribe <zip_code>`: Subscribes a Discord channel or user Direct Message channel to daily morning price updates and high-severity anomaly alerts.
  - `/midgley unsubscribe <zip_code>`: Deactivates an active ZIP subscription.
  - `/midgley alerts`: Lists registered alert thresholds and active subscriptions.
  - `/midgley status`: Returns system status, model engine version (Gemini 3.8 Flash), and data feed freshness.
* **Edge Interaction Webhook Route:** `POST /discord/interactions` hosted on Cloudflare Workers with cryptographic **Ed25519 signature verification** (`X-Signature-Ed25519` and `X-Signature-Timestamp` via `tweetnacl`).
* **Multi-Subscriber SQLite Registry:** `data/subscribers.sqlite` storing channel IDs, user IDs, 5-digit zero-padded ZIP targets, and notification preference flags.
* **CARTO Basemap Demand Telemetry:** Unmapped out-of-metro subscriber lookups are aggregated into `data/unmapped_zip_telemetry.json` and rendered as Leaflet interactive demand heatmaps on `docs/telemetry.html`.
