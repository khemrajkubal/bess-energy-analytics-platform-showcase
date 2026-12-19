# C&I BESS & Energy Analytics Platform Showcase — Real-Time Telemetry, Tariff Reconciliation & Savings Intelligence

> **Showcase / Case Study Repository** — Architected and built by **Khemraj Kubal** using AI-assisted product engineering, physics-validated telemetry pipelines, and commercial utility tariff modeling.  
> *Note: Application source code, simulation models, and site datasets are kept in a private repository to protect proprietary architecture and intellectual property.*

---

## Project Overview
An end-to-end **Commercial & Industrial (C&I) Battery Energy Storage System (BESS) & Energy Analytics Platform** designed for behind-the-meter C&I sites operating under **Time-of-Day (ToD) utility tariffs**, **solar-plus-storage hybrid microgrids**, and **diesel genset (DG) backup environments**.

The platform bridges the gap between raw 15-minute BMS/PCS device telemetry and board-ready commercial transparency—combining a **line-by-line utility bill reconciliation engine**, **Ohm's-law payload validation**, **non-double-counting savings counterfactuals**, and a **zero-build real-time web interface**.

---

## Key Capabilities & Engineering Highlights

- **Line-by-Line Utility Tariff & Bill Reconciliation Engine:**
  - Models commercial LT and HT Time-of-Day (ToD) utility billing sequentially—energy charges, wheeling charges, fuel adjustment charges (FAC), ToD rebates/surcharges, demand charges, electricity duty, and statutory taxes—reconciling against actual historical utility bills to within ₹0.30.
  - Quantifies **kVAh-based billing & power factor (PF) penalties** as actionable monetary savings opportunities rather than burying PF metrics in engineering logs.
  - Enforces **minimum-billing demand floor logic** (`max(recorded MD, contractual floor)`), explicitly flagging when peak shaving yields zero incremental demand savings and utilizing contractual demand headroom for off-peak / solar-hour battery charging.

- **Dual, Non-Double-Counting Savings Counterfactuals:**
  - Separates **Electricity Bill Savings** (ToD arbitrage, solar self-consumption, and demand reduction measured against the active utility tariff) from **Diesel Genset (DG) Cost Avoidance** (displaced genset kWh priced against levelised storage energy cost, broken down by islanded outage hours vs. grid-connected operation) so energy savings are never double-counted.

- **Physics-Validated Device Payload Normalization:**
  - Normalizes raw 15-minute BMS/PCS telemetry through automated **Ohm's-law and power-triangle cross-checks** ($S \approx \sqrt{3} \cdot V \cdot I$, $P = S \cdot \text{PF}$) to catch and correct upstream unit-scaling errors (e.g., 1000× kW/W mismatches, scaled power factor values, and apparent-vs-active power swaps) before they distort customer savings.

- **Real-Time Telemetry & Deterministic Multi-Site Simulation:**
  - FastAPI + WebSocket engine streaming **3-second live snapshots** alongside **15-minute interval persistence** and **120-day historical backfills** derived deterministically from billed ToD zone consumption profiles.
  - Multi-site portfolio support with conditional UI rendering (automatically adapting flow diagrams, KPI cards, consumption mix charts, and export controls when solar PV is present or absent).

- **8-Screen Zero-Build Operational & Executive Interface:**
  - **Overview:** Backup autonomy estimator (full, essential, and critical load scenarios) with State-of-Charge (SoC) ring, animated live energy-flow diagram, dual savings counterfactuals, ToD clock, and interval charts.
  - **Energy & Time-of-Day:** Daily stacked energy balance, consumption source mix, SoC vs. ToD tariff overlay, weekday × hour load heatmap, and zone-level charge/discharge ledgers.
  - **Savings:** Bill-saving levers with transparent arithmetic, live utility bill reconciliation table, and day-by-day financial ledger.
  - **Battery & BMS:** 12 live BMS tiles, cell voltage spread, pack thermal telemetry, state of power (SoP), DC bus metrics, three-phase balance, capacity retention, and outage history.
  - **Control, Alerts & Portfolio Rollup:** Severity-coded filterable alerts, ToD dispatch scheduling, backup reserve and demand ceiling controls, outage self-test, and multi-site portfolio aggregation—all synchronized to a global **Day / 7D / 30D / 1Y / Custom Date Range** selector.

---

## Architecture & Tech Stack
| Layer | Implementation |
|---|---|
| **Backend API & Streaming** | Python, FastAPI, Uvicorn, Pydantic v2, WebSockets (3 s live tick + 15-min interval store) |
| **Domain & Tariff Engine** | Custom C&I ToD tariff engine, Ohm's-law payload validator, deterministic load & BMS simulator |
| **Database & Auth** | SQLite (WAL mode, cloud-sync-safe local storage), PBKDF2-SHA256 + JWT row-level site access |
| **Frontend UI** | Zero-build Vanilla HTML5, CSS3, ES6+ JavaScript SPA, Chart.js, custom SVG live energy-flow diagram |
| **Quality & Documentation** | Automated 24-check `jsdom` end-to-end frontend smoke suite; programmatic `.docx` benchmarking study generator |

---

## Intellectual Property & Access Notice
This repository is published strictly as a **portfolio showcase** for technical review by hiring managers, collaborators, and engineering teams.  
**All Rights Reserved** — see [`LICENSE`](./LICENSE). No application source code, proprietary logic, or site datasets are included here, and no part of this repository's content or architecture may be copied, reused, or distributed without explicit written permission.
