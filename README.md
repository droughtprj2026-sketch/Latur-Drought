# Near Real-Time Drought Monitoring System — Latur District, Marathwada

<p align="center">
  <a href="https://latur-drought.vercel.app/"><img src="https://img.shields.io/badge/Live%20Dashboard-latur--drought.vercel.app-0B6E6E?style=for-the-badge&labelColor=2C1810&logo=vercel&logoColor=white" alt="Live Dashboard"/></a>
  <a href="https://droughtprj2026-sketch.github.io/Latur-Drought/"><img src="https://img.shields.io/badge/Docs%20Portal-GitHub%20Pages%20%C2%B7%20MkDocs-526CFE?style=for-the-badge&labelColor=2C1810&logo=githubpages&logoColor=white" alt="GitHub Pages Documentation Portal"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/ci.yml?branch=main&label=CI%20Build%20%26%20Tests&style=for-the-badge&labelColor=2C1810&logo=githubactions&logoColor=white" alt="CI Build & Tests"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/realtime_drought_sync.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/realtime_drought_sync.yml?branch=main&label=Realtime%20Pipeline&style=for-the-badge&labelColor=2C1810&logo=googleearthengine&logoColor=white" alt="Realtime Pipeline"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/docs.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/docs.yml?branch=main&label=Docs%20Build&style=for-the-badge&labelColor=2C1810&logo=materialformkdocs&logoColor=white" alt="Docs Build"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/deploy.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/deploy.yml?branch=main&label=Vercel%20Deploy&style=for-the-badge&labelColor=2C1810&logo=vercel&logoColor=white" alt="Vercel Deploy"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/actions/workflows/supabase_keepalive.yml"><img src="https://img.shields.io/github/actions/workflow/status/droughtprj2026-sketch/Latur-Drought/supabase_keepalive.yml?branch=main&label=Supabase%20Keepalive&style=for-the-badge&labelColor=2C1810&logo=supabase&logoColor=white" alt="Supabase Keepalive"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Google%20Earth%20Engine-Active-4285F4?style=for-the-badge&labelColor=2C1810&logo=googleearthengine&logoColor=white" alt="Google Earth Engine"/>
  <img src="https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&labelColor=2C1810&logo=python&logoColor=white" alt="Python 3.11+"/>
  <img src="https://img.shields.io/badge/NumPy-1.26%2B-013243?style=for-the-badge&labelColor=2C1810&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/Pandas-2.2%2B-150458?style=for-the-badge&labelColor=2C1810&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/SciPy-Thom%20MLE-0B6E6E?style=for-the-badge&labelColor=2C1810&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/Rasterio%20%26%20GeoPandas-Spatial%20ETL-139C5A?style=for-the-badge&labelColor=2C1810&logo=gdal&logoColor=white" alt="Rasterio and GeoPandas"/>
  <img src="https://img.shields.io/badge/Next.js-14.2-111827?style=for-the-badge&labelColor=2C1810&logo=nextdotjs&logoColor=white" alt="Next.js 14.2"/>
  <img src="https://img.shields.io/badge/React-18.3-0284C7?style=for-the-badge&labelColor=2C1810&logo=react&logoColor=white" alt="React 18.3"/>
  <img src="https://img.shields.io/badge/TypeScript-5.4-3178C6?style=for-the-badge&labelColor=2C1810&logo=typescript&logoColor=white" alt="TypeScript 5.4"/>
  <img src="https://img.shields.io/badge/Tailwind%20CSS-3.4-0891B2?style=for-the-badge&labelColor=2C1810&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3.4"/>
  <img src="https://img.shields.io/badge/Leaflet-1.9%20WebGIS-199900?style=for-the-badge&labelColor=2C1810&logo=leaflet&logoColor=white" alt="Leaflet"/>
  <img src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Storage-3ECF8E?style=for-the-badge&labelColor=2C1810&logo=supabase&logoColor=white" alt="Supabase"/>
  <img src="https://img.shields.io/badge/PostgreSQL-PostGIS%20%2B%20RLS-336791?style=for-the-badge&labelColor=2C1810&logo=postgresql&logoColor=white" alt="PostgreSQL PostGIS"/>
</p>

<p align="center">
  <a href=".github/workflows/ci.yml"><img src="https://img.shields.io/badge/Pytest-45%20Passed-2EA44F?style=for-the-badge&labelColor=2C1810&logo=pytest&logoColor=white" alt="Pytest 45 Passed"/></a>
  <a href=".github/workflows/ci.yml"><img src="https://img.shields.io/badge/Next.js%20Build-Passing-2EA44F?style=for-the-badge&labelColor=2C1810&logo=nextdotjs&logoColor=white" alt="Next.js Build Passing"/></a>
  <a href="config/composite.yaml"><img src="https://img.shields.io/badge/CDI%20Formula-cdi--v2026.12-D97706?style=for-the-badge&labelColor=2C1810&logo=yaml&logoColor=white" alt="CDI Formula"/></a>
  <a href="data/vector/latur_villages.geojson"><img src="https://img.shields.io/badge/Coverage-954%20Villages%20%C2%B7%202016--2026-8B5E34?style=for-the-badge&labelColor=2C1810&logo=openstreetmap&logoColor=white" alt="Coverage 954 Villages"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/releases"><img src="https://img.shields.io/badge/Releases-v2026.12%20(5%20Bundles)-B4532A?style=for-the-badge&labelColor=2C1810&logo=github&logoColor=white" alt="Scientific Releases"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/issues?q=is%3Aissue+is%3Aopen"><img src="https://img.shields.io/github/issues/droughtprj2026-sketch/Latur-Drought?style=for-the-badge&labelColor=2C1810&color=D97706&logo=github&logoColor=white&label=Open%20Issues" alt="Open Issues"/></a>
  <a href="https://github.com/droughtprj2026-sketch/Latur-Drought/issues?q=is%3Aissue+is%3Aclosed"><img src="https://img.shields.io/github/issues-closed/droughtprj2026-sketch/Latur-Drought?style=for-the-badge&labelColor=2C1810&color=0B6E6E&logo=github&logoColor=white&label=Resolved%20Issues" alt="Resolved Issues"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT%20Code%20%7C%20Team%20IP%20Methodology-6B3114?style=for-the-badge&labelColor=2C1810&logo=creativecommons&logoColor=white" alt="License"/></a>
  <a href="CODE_OF_CONDUCT.md"><img src="https://img.shields.io/badge/Code%20of%20Conduct-Contributor%20Covenant%202.1-6B3114?style=for-the-badge&labelColor=2C1810&logo=contributorcovenant&logoColor=white" alt="Code of Conduct"/></a>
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
| [Docs Portal (GitHub Pages)](https://droughtprj2026-sketch.github.io/Latur-Drought/) | Published MkDocs Material scientific documentation portal |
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
| [LICENSE](LICENSE) | Dual license (MIT code; All Rights Reserved methodology, data & visuals) |
| [NOTICE](NOTICE) | Third-party satellite, basemap, literature & technology attributions |
| [CITATION.cff](CITATION.cff) | Academic citation metadata |

---

## License, Data Citations & Attributions

This project follows a **dual intellectual property and clear third-party attribution model** detailed in [LICENSE](LICENSE) and [NOTICE](NOTICE):

1. **Scientific Methodology, Composite Configs, Derived Outputs, Visuals & Docs — Strictly All Rights Reserved (Project Team)**:
   The Composite Drought Index architecture (`config/composite.yaml`, `config/composite_thermal.yaml`), multi-sensor fusion rules, derived village-level analytical tables/plots/animations (`outputs/`, releases `v2026.12-*`), SVG diagrams (`docs/assets/*.svg`), and scientific documentation (`docs/`) strictly belong to the **Latur Drought Monitoring Project Team** (Department of Geoinformatics, Shivaji University). Academic viewing and scholarly citation via [CITATION.cff](CITATION.cff) are welcomed; reuse, modification, redistribution, or commercial exploitation of the methodology or derived scientific outputs requires written permission from `rajnandinikadam221@gmail.com`.
2. **Original Software Implementation — MIT License**:
   The original pipeline and web application code authored by the team in `scripts/`, `frontend/`, `supabase/`, and `.github/` is licensed under the MIT License ([LICENSE](LICENSE), Part B).
3. **Satellite Products, Basemaps, Frameworks & Technologies — Belong to Original Owners**:
   All external inputs remain the sole property and under the respective licenses and terms of their original providers (see [NOTICE](NOTICE)):
   * **Satellite & Rainfall Products:** Copernicus Sentinel-2 L2A & Sentinel-1 GRD (ESA / EU Copernicus), Landsat 8/9 Collection 2 L2 (USGS / NASA), CHIRPS Daily v2.0 (UCSB Climate Hazards Center — Funk et al., 2015), SRTM (NASA / USGS).
   * **Web Map Basemaps:** OpenStreetMap (`ODbL`), OpenTopoMap (`CC BY-SA 3.0`), Esri World Imagery & World Topographic (`Tiles © Esri — Maxar, Earthstar Geographics`), and Google Terrain / Roadmap / Satellite Hybrid (`© Google Maps`).
   * **Frameworks & Platforms:** McKee et al. (1993), WMO-No. 1090, Kogan (1995), Government of India *Manual for Drought Management* (2016), IMD / USDM thresholds, Google Earth Engine, Supabase, Vercel, Next.js, Leaflet, Recharts, Turf.js, Python/SciPy/GeoPandas/Rasterio.

---

## Status, Limits & Open Research

* **Current Operational Status (December 2026):** Live Google Earth Engine ingestion (`S2_SR_HARMONIZED` + `CHIRPS/DAILY`), provisional mid-month Sentinel-2 tracking (`is_s2_provisional`), `features_bounds` + `httplib2` Windows transport resilience, Supabase Postgres + `drought-data` Storage publishing (`954` villages, active through `2026-12`), 4-day Postgres keepalive (`supabase_keepalive.yml`), and Vercel production hosting (`https://latur-drought.vercel.app/`) are active and verified (`#4`–`#14` closed). Local verification passes `45` pytest checks (`scripts/tests`) and clean `Next.js 14.2.5` TypeScript + production builds.
* **Scientific Caveats & Open Research:** Read [docs/DATA_ACCURACY_AUDIT.md](docs/DATA_ACCURACY_AUDIT.md) before citing or interpreting outputs. Open scientific improvements are tracked in GitHub Issues `#15`–`#20` (rebuilding unscaled historical EVI, harmonizing CHIRPS polygon zonal sampling, extending SPI calibration to 1991–2020, completing the 2016–2026 thermal/VV backfill, cross-sensor Sentinel-2 bias verification, and adding ground-truth declaration validation).
