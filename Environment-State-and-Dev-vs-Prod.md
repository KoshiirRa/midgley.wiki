# 🖥️ Environment Operational State & Dev vs. Prod Comparison

This page provides a detailed breakdown of the operational environments for the Midgley project, contrasting the **Production Environment** with the **Dedicated Development VM (`dev-vm`)**.

---

## 📊 Environment Comparison Matrix

| Operational Dimension | Production Environment | Development Environment (`dev-vm`) |
| :--- | :--- | :--- |
| **Git Branch** | `main` | `dev` |
| **Host System & OS** | GitHub Actions Cloud Runners (`ubuntu-latest`) | Dedicated Dev VM `dev-vm`, Ubuntu 26.04 LTS |
| **SSH Access** | N/A (Cloud Automated Workflow) | Internal Local SSH Access |
| **Directory Root** | GitHub Workspace | Dedicated Dev Project Directory |
| **Path Conventions** | Cross-platform relative paths | Native Linux POSIX paths |
| **Line Endings** | LF (`\n`) | LF (`\n`) |
| **Execution Schedules** | • **Daily Forecast:** 02:00 AM Central / 07:00 UTC (`gas_price_forecast.yml`)<br>• **Weekly Review:** Saturday 08:00 AM Central / 13:00 UTC (`weekly_model_review.yml`) | • **15-Minute Intraday Checker:** Every 15 mins 24/7 (`midgley-intraday-polling.timer`)<br>• **Daily Forecast:** 02:00 AM Central (`midgley-daily-forecast.timer`)<br>• **Weekly Review:** Saturday 08:00 AM Central (`midgley-weekly-review.timer`)<br>• **Nightly Release:** 03:00 AM Central (`nightly_dev_release.yml`) |
| **Deploy Target** | GitHub Pages (`docs/`) & Production Webhooks | Pre-releases (`dev-YYYY-MM-DD`), Local Web Server (Port 8080) & Local API (Port 8000) |
| **API Keys & Quotas** | Live `finlight.me` API (enforcing 150/mo cap ledger at `data/finlight_quota.json`) & live `GEMINI_API_KEY` | Cached SQLite database (`data/lookup_cache.sqlite`) & Tier 3 Offline Rule-Based Lexicon testing |
| **API Service Daemon** | `midgley-api.service` with live HMAC signature verification (`X-Midgley-Signature`) | Local integration test daemon on `dev-vm` port 8000 |
| **CLI & Tools** | Standard Python 3.11, `pip`, `gh` CLI | Antigravity CLI (`agy`), `aider`, `codex`, Python 3.11 |

---

## ⚙️ Key Operational Differences

### 1. Execution Offloading
* **Production:** Executes exclusively in isolated GitHub Actions cloud containers (`ubuntu-latest`). All pipeline outputs are automatically committed to `main` (`README.md`, `docs/`, `data/prediction_history.csv`) and deployed directly to GitHub Pages.
* **Development (`dev-vm`):** Heavy build chains, full backtesting runs, test suite evaluations, experimental model tuning, systemd daemon testing, and script evaluations are offloaded to `dev-vm`.

### 2. 24/7 Intraday Polling & Systemd Timers (`dev-vm`)
* **15-Minute Intraday Checker (`midgley-intraday-polling.timer`):** Runs `scripts/run_local_intraday_polling.sh` every 15 minutes 24/7. Executes zero-cost RSS energy news polling (Google News, NYT, CNBC), evaluates shock thresholds (**|overall_price_pressure| ≥ 0.40** or **supply_disruption ≥ 0.50**), and automatically revises local forecasts and dashboard state on market anomalies.
* **Daily Forecast Timer (`midgley-daily-forecast.timer`):** Runs `scripts/run_local_daily_forecast.sh` daily at 02:00 AM Central.
* **Weekly Review Timer (`midgley-weekly-review.timer`):** Runs `scripts/run_local_weekly_review.sh` every Saturday at 08:00 AM Central.
* **Web Dashboard Server (`midgley-dev.service`):** Serves the live web dashboard on port 8080 from the `dev` branch.

### 3. Data & API Quota Handling
* **Production:** Ingests live financial headlines via `finlight.me` and executes Gemini 2.5 Flash calls via `GEMINI_API_KEY`. API quota consumption is strictly monitored by the hard quota safety valve ledger at `data/finlight_quota.json`.
* **Development:** Uses cached news entries in `data/lookup_cache.sqlite` or offline Tier 3 Lexicon processing to preserve API quota allowances during rapid iteration.

### 4. Release & Deployment Pipeline
* **Production:** Direct deployment to GitHub Pages (`docs/`) triggered by the daily schedule or manual workflow dispatch on `main`.
* **Development:** Nightly automated build (`nightly_dev_release.yml`) generates tag releases formatted as `dev-YYYY-MM-DD` from the `dev` branch.

### 5. System Telemetry & Environment Isolation (`MIDGLEY_ENV`)
* **Production:** `MIDGLEY_ENV="prod"` automatically attached to all telemetry metrics (`GET /metrics`) and Prometheus counters.
* **Development:** `MIDGLEY_ENV="dev"` attached to dev telemetry events. Call duplication optimizer (`is_api_call_suppressed_for_environment()`) suppresses non-essential external API calls when cached payloads exist, protecting production quota allowances.



### 6. Real-Time Discord Webhook Anomaly Alerts (Issue #234)
* **Production:** Alerts dispatched to the configured Discord channel webhook carry an explicit **`[PRODUCTION]`** title badge (`Production (GitHub Actions / Cloud)`) with live commodity shock metrics.
* **Development (`dev-vm`):** Local dev testing and 15-minute systemd timer dispatches carry a **`[DEVELOPMENT]`** badge (`Development (Local / dev-vm)`), completely isolating testing notifications from live production signals.

### 7. Dynamic Versioning & Single Source of Truth Engine (`src/version.py`) (Issue #298)
* **Self-Healing Version Discovery:** Multi-tier dynamic version discovery (`get_version()`) resolving versions across environment variables (`MIDGLEY_VERSION`), git describe tags (`git describe --tags --abbrev=0`), root release notes (`RELEASE_NOTES_v*.md`), and `pyproject.toml`.
* **Dynamic Model Engine Badging:** `get_model_badge()` renders the active model engine (`Model v1.6 Ipatieff`) dynamically in blue pill badges across all navbar headers, eliminating stale hardcoded model strings.
* **Release vs Dev Badge Styling:**
  - **Production / Release Builds (`main` / `release/*`):** `Release v0.5.5` in orange pill badge (`bg-orange-500/20 text-orange-400`).
  - **Development Builds (`dev` / feature branches):** `Dev Branch v0.5.5-dev` in amber pill badge (`bg-amber-500/20 text-amber-400`).
* **REST API Server Synchronization:** `FastAPI(version=get_version())` and `GET /health` return synchronized dynamic package and model versions (`version`, `model_version`).

