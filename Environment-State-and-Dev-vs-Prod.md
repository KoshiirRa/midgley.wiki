# 🖥️ Environment Operational State & Dev vs. Prod Comparison

This page provides a detailed breakdown of the operational environments for the Midgley project, contrasting the **Production Environment** with the **Dedicated Development VM (`dev-vm`)**.

---

## 📊 Environment Comparison Matrix

| Operational Dimension | Production Environment | Development Environment (`dev-vm`) |
| :--- | :--- | :--- |
| **Git Branch** | `main` | `dev` |
| **Host System & OS** | GitHub Actions Cloud Runners (`ubuntu-latest`) | Dedicated Hypervisor VM `dev-vm` (`10.42.42.54`), Ubuntu 26.04 LTS on `LAB-HOST` (`10.42.42.26`) |
| **SSH Access** | N/A (Cloud Automated Workflow) | `marty@10.42.42.54` |
| **Directory Root** | GitHub Workspace | `/home/marty/projects/midgley` |
| **Path Conventions** | Cross-platform relative paths | Native Linux POSIX paths (`/home/marty/projects/...`) |
| **Line Endings** | LF (`\n`) | LF (`\n`) |
| **Execution Schedules** | • **Daily Forecast:** 02:00 AM Central / 07:00 UTC (`gas_price_forecast.yml`)<br>• **Weekly Review:** Saturday 08:00 AM Central / 13:00 UTC (`weekly_model_review.yml`) | • **Nightly Release:** 03:00 AM Central / 08:00 UTC (`nightly_dev_release.yml` tag `dev-YYYY-MM-DD`) |
| **Deploy Target** | GitHub Pages (`docs/`) & Production Webhooks | Pre-releases (`dev-YYYY-MM-DD`) & Local API Port 8000 |
| **API Keys & Quotas** | Live `finlight.me` API (enforcing 150/mo cap ledger at `data/finlight_quota.json`) & live `GEMINI_API_KEY` | Cached SQLite database (`data/lookup_cache.sqlite`) & Tier 3 Offline Rule-Based Lexicon testing |
| **API Service Daemon** | `midgley-api.service` with live HMAC signature verification (`X-Midgley-Signature`) | Local integration test daemon on `dev-vm` port 8000 |
| **CLI & Tools** | Standard Python 3.11, `pip`, `gh` CLI | Antigravity CLI (`~/.local/bin/agy`), `aider`, `codex`, Python 3.11 |

---

## ⚙️ Key Operational Differences

### 1. Execution Offloading
* **Production:** Executes exclusively in isolated GitHub Actions cloud containers (`ubuntu-latest`). All pipeline outputs are automatically committed to `main` (`README.md`, `docs/`, `data/prediction_history.csv`) and deployed directly to GitHub Pages.
* **Development (`dev-vm`):** Heavy build chains, full backtesting runs, test suite evaluations, experimental model tuning, systemd daemon testing, and script evaluations are offloaded to `dev-vm` (`10.42.42.54`).

### 2. Data & API Quota Handling
* **Production:** Ingests live financial headlines via `finlight.me` and executes Gemini 2.5 Flash calls via `GEMINI_API_KEY`. API quota consumption is strictly monitored by the hard quota safety valve ledger at `data/finlight_quota.json`.
* **Development:** Uses cached news entries in `data/lookup_cache.sqlite` or offline Tier 3 Lexicon processing to preserve API quota allowances during rapid iteration.

### 3. Release & Deployment Pipeline
* **Production:** Direct deployment to GitHub Pages (`docs/`) triggered by the daily schedule or manual workflow dispatch on `main`.
* **Development:** Nightly automated build (`nightly_dev_release.yml`) generates tag releases formatted as `dev-YYYY-MM-DD` from the `dev` branch.
