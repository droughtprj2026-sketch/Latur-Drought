# Near Real-Time Drought Monitoring System — Latur District, Marathwada

<p align="center">
  <a href="https://latur-drought.vercel.app/"><img src="https://img.shields.io/badge/Live%20Dashboard-latur--drought.vercel.app-0b6e6e?style=for-the-badge" alt="Live Dashboard"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/realtime_drought_sync.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/realtime_drought_sync.yml?branch=main&label=Realtime%20Pipeline&style=for-the-badge" alt="Realtime Pipeline"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/ci.yml?branch=main&label=CI%20Tests&style=for-the-badge" alt="CI Tests"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/releases"><img src="https://img.shields.io/badge/Scientific%20Releases-v2026.12-b4532a?style=for-the-badge" alt="Releases"/></a>
</p>

<p align="center">
  <img src="docs/assets/latur_drought_map.svg" alt="Near Real-Time Drought Monitoring Atlas of Latur District showing 954 villages from 2016 to 2026" width="100%"/>
</p>

Village-level meteorological and agricultural drought monitoring across all **954 revenue villages** (10 tehsils) of **Latur District, Marathwada, Maharashtra** from **January 2016 to present**. Developed by the **Department of Geoinformatics, Shivaji University**.

Python ingests multi-sensor satellite and precipitation products from **Google Earth Engine**, computes standardized drought indices and a transparent weighted **Composite Drought Index (CDI)**, publishes derived tables and GeoJSON/JSON layers to **Supabase**, and serves an interactive **Next.js + Leaflet + Recharts** dashboard on **Vercel**.

---

## Project Team & Contributors

| Role | Name | GitHub / Affiliation |
|---|---|---|
| **Main Developer & Debugger** | **Satwik K. Udupi** | [`@Satwik-1234`](https://github.com/Satwik-1234) · Dept. of Geoinformatics, Shivaji University |
| **Project Owner & Team** | **Rajnandini U. Kadam** | `rajnandinikadam221@gmail.com` · Dept. of Geoinformatics, Shivaji University |
| **Project Team (Developers)** | **Aishwarya B. Jagtap** | Dept. of Geoinformatics, Shivaji University |
| **Project Team (Developers)** | **Pavan S. Devkar** | Dept. of Geoinformatics, Shivaji University |
| **Project Team (Developers)** | **Shital B. Gurav** | Dept. of Geoinformatics, Shivaji University |
| **Project Team (Developers)** | **Trupti U. Jadhav** | Dept. of Geoinformatics, Shivaji University |
| **Project Guide** | **Dr. Sachin S. Panhalkar** | Head of Department, Department of Geography, Shivaji University |

---

## Data Sources & Drought Indices

| Quantity | Source | Resolution | Role in System |
|---|---|---|---|
| **NDVI, VCI, NSMI** | Copernicus Sentinel-2 L2A (`S2_SR_HARMONIZED`, monthly median) | 10 m | Vegetation greenness, condition envelope, and canopy/soil moisture proxy |
| **Rainfall, SPI-1/3/6/12** | UCSB CHIRPS Daily (`UCSB-CHG/CHIRPS/DAILY`, monthly sum) | ~5.5 km | Thom MLE gamma precipitation anomalies per village & calendar month |
| **LST, TCI** | Landsat 8 + 9 Collection 2 L2 (`ST_B10`, clear-sky) | 30 m | Surface thermal stress (feeds Kogan `VHI = 0.5 VCI + 0.5 TCI`) |
| **Soil Moisture (SMI)** | Copernicus Sentinel-1 GRD (`IW` `VV` backscatter) | 10 m | Incidence-angle normalised radar soil moisture signal |
| **CDI** | Transparent YAML composite ([`config/composite.yaml`](config/composite.yaml)) | Village polygon (`954`) | Weighted multi-index score (`0..1`) mapped to US-DM / IMD `None` and `D0`–`D4` |

### Active Composite Formulas
* **Default (`cdi-v2026.12`, [`config/composite.yaml`](config/composite.yaml))**: `SPI-3 (0.50) + VCI (0.25) + NDVI (0.15) + NSMI (0.10)`, `min_inputs: 1`. Missing inputs are dropped from both numerator and denominator—never filled—so monsoon cloud-masked months are scored from CHIRPS SPI alone and re-scored when optical scenes arrive.
* **Opt-in Thermal (`cdi-v2026.11-thermal`, [`config/composite_thermal.yaml`](config/composite_thermal.yaml))**: `SPI-3 (0.35) + VHI (0.30) + SMI (0.20) + NDVI (0.15)` (see [docs/THERMAL_AND_SOIL_MOISTURE.md](docs/THERMAL_AND_SOIL_MOISTURE.md)).

> Every village is keyed strictly by its unique integer polygon `id`. Village names are not unique (three within-tehsil pairs collide: `Anandwadi`, `Hatkarwadi`, `Kamshetwadi`).

---

## System Architecture

<p align="center">
  <img src="docs/assets/system_architecture.svg" alt="System Architecture: Google Earth Engine, Python Incremental Engine, Supabase Storage & Postgres, and Vercel Next.js Dashboard" width="100%"/>
</p>

## Full-Stack Pipeline & Request Flowchart

<p align="center">
  <img src="docs/assets/fullstack_flowchart.svg" alt="Full-Stack Flowchart: Automated Ingestion Pipeline and Live Dashboard Data Flow" width="100%"/>
</p>

## GIS & Remote Sensing Methodology

<p align="center">
  <img src="docs/assets/gis_methodology.svg" alt="GIS & Remote Sensing Drought Index Methodology: CHIRPS SPI, Sentinel-2 NDVI/VCI/NSMI, Landsat/S1 Thermal & Radar, and Missing-Safe CDI Fusion" width="100%"/>
</p>

### Repository Layout

```text
config/             Composite weights, normalisation rules, and class thresholds (YAML)
scripts/
  common/           Shared scoring, classification, thermal/zonal archives, GEE & manifest helpers
  realtime/         Scheduled job: realtime_update.py, publish_supabase.py, check_outputs.py,
                    backfill_thermal.py, diagnose_gee.py, run_scheduled.ps1 / .sh
  historical/       Batch builds of the 2016-2026 archive
  analysis/         Derived baselines, time series, tehsil analytics & scientific visualization suite
  tests/            Pytest regression suite (threshold parity, SPI/CDI reproducibility, publisher)
frontend/           Next.js 14 dashboard (App Router, Leaflet maps, Recharts, AOI geometry tool)
supabase/           SQL schema and idempotent migrations (0002, 0003)
docs/               Methodology proof, data accuracy audit, validation & runbooks
```

---

## Quick Start

### 1. Run the Dashboard Locally

Works immediately against the bundled snapshot in `frontend/public/data/` (no credentials required):

```bash
cd frontend
npm install
npm run dev        # http://localhost:3000
```

To read live data from Supabase Storage instead of the bundled snapshot, copy `.env.example` to `frontend/.env.local` and set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_BUCKET=drought-data`.

### 2. Run the Pipeline Regression Tests

```bash
pip install -r scripts/requirements-realtime.txt pytest
python -m pytest scripts/tests -q
```

Full operational commands and environment setup: [RUN.md](RUN.md) and [DEPLOYMENT.md](DEPLOYMENT.md).

---

## Scientific Releases (`v2026.12`)

Curated PG deliverables are published as separate GitHub Releases (excluding temporary test files, build caches, logs, credentials, and raw `.tif` rasters):

| Release | Contents |
|---|---|
| [`v2026.12-plots`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-plots) | 50 analytical plots (availability, Pearson/Spearman/lag correlations, heatmaps, regressions, distributions, temporal trajectories), 97 spatial maps (2016–2026), and 32 statistical tables |
| [`v2026.12-shapefiles`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-shapefiles) | Latur district, 10 tehsils, and 954-village ESRI Shapefiles (`.shp`/`.dbf`/`.prj` in `EPSG:4326`) and GeoJSON boundaries |
| [`v2026.12-data`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-data) | Derived 2016–2026 village panel, baseline anomalies, SPI-1/3/6/12 tables, CHIRPS rainfall wide CSV, zonal/thermal archives, and YAML configs |
| [`v2026.12-gifs`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-gifs) | 7 spatio-temporal drought evolution `.gif` animations (2016–2026 CDI, 2018 drought, 2020 recovery, NDVI phenology, SPI-3 timelapse) |
| [`v2026.12-docs`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-docs) | Scientific methodology proof, accuracy audit, historical validation, thermal guide, `CHANGELOG.md`, and `CITATION.cff` |

---

## Documentation & Community

| Document | Contents |
|---|---|
| [PIPELINE.md](PIPELINE.md) | End-to-end ingestion, scoring, and publishing stages |
| [RUN.md](RUN.md) | CLI commands for updates, backfill, rescoring, and figure generation |
| [DEVELOPER.md](DEVELOPER.md) | Code architecture, data model, and change guidelines |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Supabase, Earth Engine, GitHub Actions, and Vercel configuration |
| [docs/DATA_ACCURACY_AUDIT.md](docs/DATA_ACCURACY_AUDIT.md) | Verified findings, known data defects, and open research items |
| [docs/THERMAL_AND_SOIL_MOISTURE.md](docs/THERMAL_AND_SOIL_MOISTURE.md) | Landsat LST, Sentinel-1 VV, TCI, SMI, and VHI specification |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Setup, scientific data-integrity rules, branching, and PR checklist |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Community standards and maintainer contacts |
| [SECURITY.md](SECURITY.md) | Credential handling rules and vulnerability reporting |
| [CHANGELOG.md](CHANGELOG.md) | Release history and resolved issues |
| [CITATION.cff](CITATION.cff) | Academic citation metadata |

---

## Status, Limits & Open Research

Read [docs/DATA_ACCURACY_AUDIT.md](docs/DATA_ACCURACY_AUDIT.md) before citing or interpreting outputs. The SPI/CDI arithmetic and live Earth Engine + Supabase ingestion are verified in CI (`cdi-v2026.12`), while open scientific improvements are tracked in GitHub Issues `#15`–`#20` (rebuilding unscaled historical EVI, harmonizing CHIRPS polygon zonal sampling, extending SPI calibration to 1991–2020, completing the 2016–2026 thermal/VV backfill, cross-sensor Sentinel-2 bias verification, and adding ground-truth declaration validation).
