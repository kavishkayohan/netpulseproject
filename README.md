# NetPulse LTE — Enterprise 4G LTE RAN & Core Network Intelligence

An enterprise-grade **4G LTE Network Analysis, RF Optimization & NOC Monitoring System** built for Telecom Network Operations Centers (NOC) and RF Planning/Optimization teams.

## Key Capabilities

1. **NOC Executive Overview**
   - Composite **Network Health Index (0–100)** evaluated dynamically against configurable Company SLA policies.
   - Real-time 3GPP KPIs: **RRC Setup Success Rate**, **E-RAB Setup Success & Drop Rate**, **Handover Success Rate**, **DL/UL Throughput**, **PRB Utilization**, **Cell Availability**, **S1 Latency**, and **Traffic Volume**.
   - Multi-dimensional filtering by **Time Window (24h / 72h / 7d)**, **Region**, **Spectrum Band (B1, B3, B5, B7, B40)**, and **RAN Vendor (Ericsson, Huawei, Nokia)**.

2. **Interactive GIS & Drive Test Explorer**
   - Pan & zoom geospatial map plotting **18 eNodeBs** and **54 directional 120° sector wedges**.
   - **1,620+ geo-tagged Drive Test UE samples** colored by RSRP (dBm), SINR (dB), or RF Event Tags (Coverage Holes, Interference, Overshooting, HO Failures).
   - Live **Sector RF Inspector** with 48-hour KPI history and **Remote Electrical Tilt (RET)** tuning.

3. **AI Diagnostics, Capacity Forecasting & RF Link Budget**
   - Automated Root-Cause Detection: **Sleeping Cells**, **PRB Exhaustion**, **Pilot Pollution**, **Overshooting**, **Microwave Backhaul Bottlenecks**, and **Handover Failures**.
   - **30-Day PRB Saturation Forecast** using NumPy linear regression.
   - Interactive **COST-231 Hata 4G LTE Link Budget & Shannon Throughput Calculator**.

4. **PCI & Mod-3 Conflict Audit**
   - Scans all cells on identical EARFCN for **PCI Collisions** (0–503) and **Mod-3 CRS Interference**.
   - **One-Click Auto-Optimization** to assign a conflict-free PCI and resolve related alarms.

5. **CSV Data Ingestion & Cell Inventory**
   - Upload **3GPP PM Counter CSVs** or **Drive Test UE Logs** with downloadable sample templates and ingestion audit logs.
   - Searchable, sortable 54-sector KPI inventory.

6. **Alarms, SLA Policy Editor & PDF Audit Reports**
   - Acknowledge/Resolve NOC trouble tickets with engineer notes.
   - Customize Company SLA thresholds in real time.
   - Export multi-page **Executive PDF Audit Reports** (with embedded Matplotlib charts) and **CSV KPI dumps**.

---

## Tech Stack

- **Backend**: Python 3.14, `ThreadingHTTPServer`, `sqlite3`, `pandas`, `numpy`, `matplotlib`, `reportlab`
- **Frontend**: React 18, Vite 6, Tailwind CSS v4, Lucide Icons

---

## Quick Start

### 1. Run Backend + Production UI (Single Command)
```powershell
python backend/server.py
```
Open **http://127.0.0.1:8080** in your browser.

### 2. Optional: Frontend Development Mode
```powershell
cd frontend
npm install
npm run dev
```
Open **http://localhost:5173** (proxies `/api` to `http://127.0.0.1:8080`).

---

## Project Structure

```text
lte-network-analyzer/
├── backend/
│   ├── config.py             # 3GPP LTE bands & default SLA policies
│   ├── database.py           # SQLite schema & connection helpers
│   ├── seed_data.py          # 18 eNodeBs / 54 sectors / 7-day PM & Drive Test generator
│   ├── analytics.py          # KPI, PCI audit, root-cause, NumPy forecast & CSV ingestion
│   ├── report_generator.py   # Multi-page PDF Executive Audit generator
│   └── server.py             # Multi-threaded REST API & static file server
├── frontend/
│   ├── src/
│   │   ├── api.js
│   │   ├── App.jsx
│   │   └── components/
│   │       ├── Charts.jsx
│   │       ├── GisMap.jsx
│   │       └── Views.jsx
│   └── dist/                 # Pre-built production bundle
└── data/
    └── lte_network.db        # Auto-generated SQLite database
```
