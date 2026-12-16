# DEVELOPER.md

**Project:** Real-Time Drought Monitoring — Latur District, Marathwada
**Study period:** 2016 – 2026
**Owner:** rajnandinikadam221@gmail.com

This document is for developers who will build, run, and extend the Latur
Drought Monitoring platform. It covers the full stack: Google Earth Engine
ingestion (Sentinel-2, CHIRPS, Landsat 8/9, Sentinel-1), index processing
(SPI, NDVI, VCI, NSMI, TCI, SMI -> CDI), Next.js App Router API routes &
Leaflet + Recharts frontend, Supabase Postgres/Storage, and automated GitHub
Actions workflows. (Note: the legacy `backend-node/` directory is unused.)

---

## 1. System Overview

```
                 ┌──────────────────────────────────────────┐
                 │  SOURCE DATA  (downloaded, 2016 – 2026)  │
                 │  • Sentinel-2 L2A rasters  (GEE / Drive) │
                 │  • CHIRPS monthly precipitation GeoTIFFs │
                 │  • Latur district / tehsil shapefile     │
                 └──────────────────────────────────────────┘
                                   │
                                   ▼
   ┌───────────────────────────────────────────────────────────┐
   │  PROCESSING LAYER  (Python, Colab / local)                │
   │  scripts/historical/latur_chirps_spi.py        → SPI-1/3/6/12        │
   │  scripts/historical/latur_sentinel_indices.py  → NDVI, EVI, VHI │
   │  scripts/common/village_cdi.py      → CDI composite        │
   │  Outputs: GeoTIFF + GeoJSON + CSV + JSON  → data/processed │
   └───────────────────────────────────────────────────────────┘
                                   │
                                   ▼
   ┌───────────────────────────────────────────────────────────┐
   │  STORAGE LAYER  (Supabase)                                │
   │  • Postgres (PostGIS)     — monthly index values, metadata│
   │  • Storage buckets        — raw GeoJSON / PNG map tiles   │
   │  • Row-level security     — public read, admin write      │
   └───────────────────────────────────────────────────────────┘
                                   │
                                   ▼
   ┌───────────────────────────────────────────────────────────┐
   │  SERVING & API LAYER  (Next.js 14 App Router + Vercel)    │
   │  • `frontend/app/api/v1/[...slug]` (Supabase / static fallback) │
   │  • Leaflet choropleth map (954 village / 10 tehsil polygons)    │
   │  • Recharts time-series, AOI geometry intersection & export     │
   └───────────────────────────────────────────────────────────┘
```

---

## 2. Tech Stack

| Layer                 | Technology                                   |
| --------------------- | -------------------------------------------- |
| Frontend              | Next.js 14 (App Router), React 18, TypeScript |
| Map rendering         | Leaflet 1.9 + react-leaflet                   |
| Charts                | Recharts (time-series), D3 (heatmaps)         |
| Styling               | Tailwind CSS 3.4                              |
| API Routes            | **Next.js 14 App Router** (`/api/v1/*`) — reads Supabase Storage & bundled JSON |
| Scripting / science   | **Python 3.11** — numpy, pandas, scipy, earthengine-api, rasterio, geopandas |
| Database              | **Supabase** (Postgres 15 + PostGIS 3.4, tables `villages`, `village_monthly`, `pipeline_runs`) |
| Object storage        | Supabase Storage (public bucket `drought-data`) |
| Automation & Docs     | GitHub Actions (`ci.yml`, `realtime_drought_sync.yml`, `supabase_keepalive.yml`, `docs.yml`, `deploy.yml`), MkDocs Material |
| Deployment            | Vercel (`https://latur-drought.vercel.app/`) · Supabase Cloud · GitHub Pages |

---

## 3. Repository Layout

```
drought-monitoring/
├── README.md
├── DEVELOPER.md           # this file
├── AGENTS.md              # rules for coding agents
├── docker-compose.yml
├── .env.example
│
├── config/
│   ├── composite.yaml     # CDI weights, thresholds, formula_version
│   └── spi.yaml           # SPI reference climatology + QC rules
│
├── scripts/               # Python pipeline
│   ├── realtime/          # the weekly job (GitHub Action)
│   │   ├── realtime_update.py        # incremental ingest -> score -> rebuild -> publish
│   │   ├── publish_supabase.py       # Storage + Postgres publish
│   │   ├── check_outputs.py          # post-run output checks
│   │   ├── backfill_thermal.py       # LST / Sentinel-1 table helpers
│   │   └── run_scheduled.sh / .ps1   # local cron / Task Scheduler wrappers
│   ├── historical/        # one-off batch builds of the 2016-2026 record
│   │   ├── chirps_gee.py, spi_from_chirps_csv.py, latur_chirps_spi.py
│   │   ├── latur_sentinel_indices.py, build_village_indices.py
│   │   └── composite_cdi.py          # district-level composite
│   ├── analysis/          # derived products and audits
│   │   ├── rescore_history.py        # re-score the record after a formula change (--rebuild: all outputs)
│   │   ├── build_baseline_drought.py, build_village_registry.py, build_village_timeseries.py
│   │   ├── build_tehsil_analytics.py, dashboard_master.py
│   │   ├── compare_formulas.py, rescore_panel.py, validate_historical_analysis.py
│   │   ├── generate_scientific_visualizations.py   # thin CLI shim
│   │   └── scientific_suite/                       # the figure suite itself
│   │       ├── config.py data.py stats.py grids.py style.py report.py
│   │       ├── plots_availability.py plots_correlation.py plots_heatmaps.py
│   │       ├── plots_relationships.py plots_distributions.py
│   │       ├── plots_temporal.py plots_spatial.py
│   │       └── run.py                              # orchestration / table export
│   ├── common/
│   │   ├── village_cdi.py # CDI scoring (weights/thresholds from config/composite.yaml)
│   │   ├── raster.py      # file scanning, dedupe, read_stack
│   │   ├── classify.py    # SPI/CDI class thresholds
│   │   └── manifest.py    # incremental processing manifest
│   └── requirements.txt
│
├── data/
│   ├── raw/               # DO NOT COMMIT — large rasters
│   ├── vector/            # AOI boundaries
│   │   ├── latur_district.geojson
│   │   ├── latur_tehsils.geojson
│   │   └── latur_villages.geojson  (954 villages)
│   └── processed/         # pipeline outputs
│       ├── csv/           # village/district/tehsil time series
│       ├── geojson/       # per-period village GeoJSON
│       ├── json/          # manifest, district monthly, components
│       └── manifests/     # per-source processing state
│
├── outputs/Dashboard/     # Dashboard CSV/JSON + latest_status.json (mirrored to Supabase Storage)
│   ├── drought_monitoring_master.csv
│   ├── latest_status.json
│   ├── data_availability.json
│   └── processing_manifest.json
│
├── supabase/              # SQL schema and idempotent migrations (0002, 0003)
├── LICENSE / NOTICE       # Dual license (MIT code; Team IP methodology) & upstream attributions
├── backend-node/          # Legacy unused prototype (do not deploy)
└── frontend/              # Next.js 14 + App Router API routes + Leaflet + Recharts
```

---

## 4. Prerequisites

Install locally:

- **Node.js 20+** and **pnpm** (`corepack enable`)
- **Python 3.11+** with `pip` and `virtualenv`
- **GDAL 3.6+** (required by `rasterio` / `geopandas`)
- **Docker** (optional, for running Postgres locally)
- A **Supabase project** (free tier is fine); keep the project URL and both
  the `anon` and `service_role` keys ready
- **Google Earth Engine account** (only if you plan to re-download Sentinel-2)

Create a project-root `.env` (never commit it) with:

```env
# Supabase
SUPABASE_URL=https://<project>.supabase.co
SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...          # server-side only

# Postgres (direct connection for Supabase writes)
DATABASE_URL=postgres://postgres:<pwd>@db.<project>.supabase.co:5432/postgres?sslmode=require

# Backend
PORT=4000
NEXT_PUBLIC_API_BASE=http://localhost:4000

# Processing
DATA_DIR=./data/raw
OUTPUT_DIR=./data/processed
```

Frontend reads only `NEXT_PUBLIC_*` keys. Service-role keys must stay on
the server (Node) side.

---

## 5. Data Pipeline

### 5.1 Inputs

| Source       | Variable        | Resolution        | Years        | Where it lives            |
| ------------ | --------------- | ----------------- | ------------ | ------------------------- |
| Sentinel-2   | B2–B12 reflectance | 10 m           | 2016 – 2026  | `data/raw/sentinel/{YYYY}/` |
| CHIRPS       | Monthly rainfall (mm) | ~5 km       | 2016 – 2026  | `data/raw/chirps/{YYYY}/`   |
| Shapefile    | Latur district + tehsils | vector  | static       | `data/vector/`              |

CHIRPS GeoTIFFs follow one of two naming conventions
(both are handled by `scripts/historical/latur_chirps_spi.py`):

```
CHIRPS_Latur_YYYY_MM_mm.tif
Latur_precip_YYYY_MM.tif
```

### 5.2 Index computations

| Index  | Script                                      | Formula (summary)                                           |
| ------ | ------------------------------------------- | ----------------------------------------------------------- |
| SPI-k  | `latur_chirps_spi.py` (batch), `spi_from_chirps_csv.py` (real-time) | Gamma CDF fit per calendar month (McKee 1993). Zero-rain correction `H = q + (1 − q) · G`, with `H(0) = q/2` (Stagge 2015). SPI = Phi-inv(H). Computed for k = 1, 3, 6, 12. Batch: per-pixel from rasters. Real-time: district-mean from GEE CHIRPS CSV. |
| NDVI   | `latur_sentinel_indices.py`                 | `(NIR − RED) / (NIR + RED)` on Sentinel-2 B8, B4            |
| EVI    | `latur_sentinel_indices.py`                 | `2.5 · (NIR − RED) / (NIR + 6·RED − 7.5·BLUE + 1)`          |
| VHI    | `latur_sentinel_indices.py`                 | `α·VCI + (1 − α)·TCI`, α = 0.5                              |
| NSMI   | `export_ndmi_nsmi_rasters.py`               | `(SWIR1 − SWIR2) / (SWIR1 + SWIR2)` — Normalised Soil Moisture Index (Boles 2020) |
| NDMI   | `export_ndmi_nsmi_rasters.py`               | `(NIR − SWIR1) / (NIR + SWIR1)` — Normalised Difference Moisture Index (Gao 1996)  |
| **CDI** | `build_village_indices.py`                 | Transparent weighted multi-index composite (cdi-v2026.12). Weights from `config/composite.yaml`: `0.50·SPI + 0.25·VCI + 0.15·NDVI + 0.10·NSMI` (PCI was removed in cdi-v2026.12; its weight went to SPI). With `min_inputs: 1`, a month with only rainfall (monsoon cloud) is classified from SPI alone. Aligned with Marathwada PCA-CDI evidence (Pawar 2022) and NDMA 2016 framework. Missing inputs excluded; fewer than `min_inputs` → `pending`. References: WMO (2012), McKee (1993), Kogan (1995), NDMA (2016), Pawar (2022). **Replaces the retired Random Forest classifier.** |

### 5.3 Running the historical pipeline (local batch)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r scripts/requirements.txt

python scripts/historical/latur_chirps_spi.py          # writes SPI GeoTIFFs + GeoJSON + CSV
python scripts/historical/latur_sentinel_indices.py    # writes NDVI/EVI/VHI GeoJSON
python scripts/historical/build_village_indices.py     # village-level zonal stats + CDI composite
python scripts/analysis/build_baseline_drought.py      # baseline anomalies + GeoJSON export
python scripts/analysis/dashboard_master.py            # master table + availability / manifest files
```

### 5.4 Running the near-real-time pipeline (GEE)

The incremental pipeline fetches new Sentinel-2 and CHIRPS data from
Google Earth Engine using a service account. Set these env vars in `.env`:

```env
GEE_PROJECT=<your-gee-project-id>
GEE_SERVICE_ACCOUNT_KEY=<path-to-service-account-key.json>
PIPELINE_SINCE=2026-01          # start month for incremental runs
```

Run each step independently or use the scheduler:

```bash
# 1. Pull CHIRPS monthly (incremental — only missing months)
python scripts/historical/chirps_gee.py --from 2016-01 --to latest

# 2. Compute SPI from the GEE CHIRPS CSV (district-level, gamma CDF)
python scripts/historical/spi_from_chirps_csv.py

# 3. Village-level zonal stats (builds the CSV composite_cdi reads)
python scripts/historical/build_village_indices.py --stage zonal

# 4. Compute the transparent multi-index composite
python scripts/historical/composite_cdi.py

# 5. Build dashboard master + availability / manifest files
python scripts/analysis/dashboard_master.py

# The weekly job (Sentinel-2 + CHIRPS + thermal, incremental) is scripts/realtime/realtime_update.py.
# After changing config/composite.yaml: python scripts/analysis/rescore_history.py --rebuild
```

### 5.5 Changing composite weights without touching code

Edit `config/composite.yaml`, then re-run:

```bash
python scripts/analysis/rescore_history.py --rebuild
```

`composite_formula_version` is stamped on every row so classifications
remain traceable to the config that produced them.

### 5.6 Testing matrix

| Scenario                                     | Expected behavior                                      |
| -------------------------------------------- | ------------------------------------------------------ |
| New CHIRPS monthly observation               | Affected month + its SPI windows recomputed            |
| New Sentinel-2 scene                         | Only that period's NDVI/EVI/VCI/VHI recomputed         |
| CHIRPS updates, Sentinel-2 does not          | SPI refreshes; vegetation indices unchanged            |
| Sentinel-2 updates, CHIRPS does not          | Vegetation indices refresh; SPI stays as last valid    |
| SPI cannot be calculated (insufficient data) | Row written with empty `SPI_*`; composite re-weights   |
| < `min_inputs` composite components available| Row written; class = `pending`; CDI empty              |
| Processing fails mid-run                     | Last validated master stays published                  |
| Composite weights changed in YAML            | Next run produces rows stamped with new formula_version |

### 5.7 Running the pipeline (Colab)

The CHIRPS → SPI script is also designed for Colab. See its docstring
header: zip the raw folder, upload or point `ZIP_PATH` at Drive, then
`%run latur_chirps_spi.py`. Outputs are copied back to Drive at
`/content/drive/MyDrive/Droughtprj2026/SPI_output`.

### 5.5 Processed outputs — the frontend contract

Everything the frontend reads is written under `data/processed/`:

```
data/processed/
├── spi/
│   ├── SPI_Latur_2016.geojson         # 1 polygon per pixel; columns SPI1_01..SPI12_12
│   └── SPI_Latur_2017.geojson ...
├── ndvi/NDVI_Latur_YYYY.geojson
├── cdi/CDI_Latur_YYYY.geojson
├── csv/
│   ├── SPI_Latur_district_monthly.csv
│   └── CDI_Latur_district_monthly.csv
└── json/
    ├── district_monthly.json          # time-series feed for charts
    └── manifest.json                  # years + indices currently available
```

`manifest.json` is the discovery file. The frontend hits it first on
load, then requests only the GeoJSON it needs.

**Important:** the processed files are the _only_ bridge between
Python and the Node.js backend. The API does not re-read rasters.

### 5.9 Scientific visualization suite

`scripts/analysis/generate_scientific_visualizations.py` is a thin shim over
the `scripts/analysis/scientific_suite/` package. It reads
`data/processed/csv/village_with_baseline.csv` and writes a structured figure
tree, never a flat directory:

```
output/figures/scientific_suite/
├── 01_image_availability/      sampling completeness per source, tehsil, month
├── 02_correlation/             Pearson and Spearman, pooled / annual / seasonal / per tehsil
├── 03_heatmaps/                every index as month x year and tehsil x year
├── 04_index_relationships/     scatter regressions, multi-scale lag-response (SPI-1/3/6/12 with 95% CI)
├── 05_distributions/           distributions, phenological climatology envelopes with benchmark overlays (2018, 2020, 2024)
├── 06_temporal_analysis/       true West-to-East Hovmöller transect (10 tehsils x 129 months), DAP stacked area chart (D0-D4)
├── 07_spatial_analysis/        cartographic atlases (Times New Roman, single North arrow, hairline 0.05pt village borders):
│   ├── yearly_mean_atlases/    3x4 annual mean spatial matrices (2016–2026 + 11-yr reference climatology)
│   ├── monthly_climatologies/  4x3 seasonal progression matrices (Jan–Dec long-term mean)
│   ├── 2016/ ... 2026/         annual 12-month spatial progression atlases strictly grouped by year
│   └── overview_and_vulnerability/ village choropleths, Sen's slope trends, and tehsil rankings
├── 08_statistics_tables/       the CSV backing every figure
├── INDEX.md                    generated catalogue with annual summary table, 3-part structured cards, and data sources
└── index.html                  interactive gallery with year/category filtering, instant search, and full modal viewer
```

Rules the suite enforces:

- The drought palette comes from `scripts/common/classify.py` and the CDI
  thresholds are read at runtime from `config/composite.yaml` via
  `classify.composite_thresholds()`. Nothing is duplicated in the plotting code.
- Tehsils, villages, months and the study window are derived from the data.
  A month with no rows is drawn grey and never zero-filled.
- `village_with_baseline.csv` leaves `composite_drought_class` empty for any
  score below the first threshold. `scientific_suite/data.py` derives the class
  from `composite_drought_score` with the same YAML thresholds, which reproduces
  every stored class exactly (verified) and recovers the 72,622 "not in drought"
  rows.
- Every `plots_*.build()` returns `dict[str, DataFrame]` so the numbers behind
  the figure are exported next to it.

Run it:

```bash
python scripts/analysis/generate_scientific_visualizations.py            # all sections
python scripts/analysis/generate_scientific_visualizations.py --list     # section names
python scripts/analysis/generate_scientific_visualizations.py --only distribution correlation
```

Optional extras beyond Matplotlib/Seaborn: `geopandas` for section 07. If it is
missing, the rest of the suite still runs.

---

## 6. Database (Supabase)

Enable the `postgis` extension once:

```sql
create extension if not exists postgis;
```

### 6.1 Core tables

```sql
-- Tehsil polygons for Latur (loaded once from shapefile).
create table tehsils (
  id          serial primary key,
  name        text not null,
  geom        geometry(MultiPolygon, 4326) not null
);
create index on tehsils using gist (geom);

-- District-mean monthly index time series (feeds charts).
create table monthly_index (
  id          bigserial primary key,
  index_name  text not null,            -- 'SPI1','SPI3','NDVI','EVI','VCI','VHI','NSMI','CDI'
  year        int  not null,
  month       int  not null check (month between 1 and 12),
  value       double precision,
  class_label text,
  pct_area_dry double precision,
  unique (index_name, year, month)
);

-- Village-level monthly index values (real-time GEE zonal stats).
-- 954 villages x indices x months. Pushed by scripts/realtime/publish_supabase.py.
create table village_monthly_index (
  id          bigserial primary key,
  index_name  text not null,            -- 'ndvi','evi','ndmi','nsmi','rain_mm'
  year        int  not null,
  month       int  not null check (month between 1 and 12),
  village     text not null default '',
  tehsil      text not null default '',
  value       double precision,
  class_label text,
  unique (index_name, year, month, village)
);
create index on village_monthly_index (tehsil, year, month);

-- Per-pixel index values (loaded from processed GeoJSON).
create table pixel_index (
  id          bigserial primary key,
  index_name  text not null,
  year        int  not null,
  month       int  not null,
  pixel_id    int  not null,
  lon         double precision,
  lat         double precision,
  value       double precision,
  geom        geometry(Polygon, 4326)
);
create index on pixel_index (index_name, year, month);
create index on pixel_index using gist (geom);
```

### 6.2 Row-level security

```sql
alter table tehsils                enable row level security;
alter table monthly_index          enable row level security;
alter table village_monthly_index  enable row level security;
alter table pixel_index            enable row level security;

create policy "public read" on monthly_index          for select using (true);
create policy "public read" on village_monthly_index   for select using (true);
create policy "public read" on tehsils                 for select using (true);
create policy "public read" on pixel_index             for select using (true);
-- writes are limited to the service_role key (used only by the ingest job).
```

### 6.3 Loading processed outputs

Use the Node.js API's `/api/v1/admin/ingest` endpoint (service-role JWT
required). The endpoint re-reads `data/processed/` and loads into SQLite.

---

## 7. Backend — Node.js API server

The Node.js API server (Express) exposes the versioned REST API that
the frontend uses. It is intentionally thin: all heavy computation
already happened in Python; the API reads from SQLite (`data/drought.db`)
and `outputs/Dashboard/` JSON files.

### 7.1 Run locally

```bash
cd backend-node
pnpm install
pnpm dev     # → listening on :4000
```

### 7.2 Endpoints

| Method | Path                                             | Returns                                    |
| ------ | ------------------------------------------------ | ------------------------------------------ |
| GET    | `/api/v1/health`                                 | `{"status":"ok"}`                          |
| GET    | `/api/v1/manifest`                               | years + indices available                  |
| GET    | `/api/v1/tehsils`                                | Tehsil polygons (static)                   |
| GET    | `/api/v1/villages`                               | Village list with centroids                |
| GET    | `/api/v1/indices/:name/:year/:month`             | GeoJSON FeatureCollection (choropleth)     |
| GET    | `/api/v1/village-indices/:name/:year/:month`     | Village-level index values                 |
| GET    | `/api/v1/timeseries/:name?from=YYYY-MM&to=YYYY-MM` | `[{date, value, class}]` district mean   |
| GET    | `/api/v1/cdi/:year/:month`                       | CDI GeoJSON + per-tehsil summary           |
| GET    | `/api/v1/status`                                 | `latest_status.json` (header chip)         |
| GET    | `/api/v1/availability`                           | `data_availability.json` (per-source periods) |
| GET    | `/api/v1/master?tehsil=&from=&to=`               | rows from `drought_monitoring_master.csv`  |
| GET    | `/api/v1/latest?tehsil=Latur`                    | most recent validated row for a tehsil     |
| GET    | `/api/v1/compare?index=&a=YYYY-MM&b=YYYY-MM`     | two periods side by side                   |
| GET    | `/api/v1/animation?index=&from=&to=`             | ordered frame list for the player          |
| POST   | `/api/v1/admin/ingest` (service-role JWT)        | triggers re-ingest of `data/processed`     |
| POST   | `/api/v1/admin/aoi`    (service-role JWT)        | upload shapefile/GeoJSON AOI               |

`:name` in {`spi1`, `spi3`, `spi6`, `spi12`, `ndvi`, `evi`, `pci`, `vci`, `vhi`, `nsmi`, `cdi`, `cdi_class`}

### Dashboard data contract

Every endpoint above that is not raster-derived reads directly from
`outputs/Dashboard/`:

```
outputs/Dashboard/
├── drought_monitoring_master.csv   (one row per tehsil per period; 29 columns)
├── latest_status.json              (status chip + latest Sentinel-2 / CHIRPS dates)
├── data_availability.json          (per-source list of successful period_ids)
├── processing_manifest.json        (consolidated view of per-source manifests)
└── scheduler_last_run.json         (log of the last scheduler tick)
```

The per-source authoritative manifests live under
`data/processed/manifests/{sentinel.json, chirps.json}`. Everything in
`outputs/Dashboard/` is regenerated by `scripts/analysis/dashboard_master.py`.

### 7.3 Example response — `/api/v1/timeseries/spi3?from=2024-01&to=2026-10`

```json
[
  { "date": "2024-01", "value": -0.42, "class": "Near normal",    "pct_area_dry": 12.3 },
  { "date": "2024-02", "value": -1.11, "class": "Moderately dry", "pct_area_dry": 54.7 },
  ...
]
```

### 7.4 Project conventions

- Route handlers in `src/routes/api.ts` are **thin**: parse → query DB → serialize.
- Error envelope: `{"error":{"code":"NOT_FOUND","message":"..."}}`.
- Auth routes in `src/routes/auth.ts`, upload routes in `src/routes/upload.ts`.
- Tests: `pnpm test` (vitest). CI must stay green.

### 7.5 Additional routes

```
POST  /auth/login       → Supabase email + password
POST  /auth/logout
POST  /upload/geojson   (admin) → Supabase Storage bucket `processed/`
```

---

## 8. Frontend — Next.js + Leaflet

```bash
cd frontend
pnpm install
pnpm dev     # → http://localhost:3000
```

### 8.1 Pages

- `/` — **dashboard**. Title bar at the top; controls strip with an
  **index dropdown** (NDVI / SPI / VCI / VHI / EVI / NSMI / CDI) + **year
  slider** + month selector; map on the left, drought-condition info
  panel on the right; time-series chart below.
- `/map` — full-screen Leaflet view with the same controls and the
  **basemap switcher** (OSM, Carto Light/Dark, Esri Satellite, Esri
  Topographic, OpenTopoMap) and the layers control for district / tehsil
  / villages overlays.
- `/timeseries` — Recharts bar chart for the chosen index plus the CDI
  year × month heatmap.
- `/about` — who built the dashboard, under which organization, why
  Latur, limitations, roadmap.
- `/sources` — every satellite, rainfall and vector dataset the
  dashboard draws on, with full citations and the index formulas.

### 8.2 Map component (`components/map/LaturMap.tsx`)

- Loads `latur_tehsils.geojson` from `/public/data/` for the base boundary.
- Pulls the active index as GeoJSON from
  `GET /api/v1/indices/:name/:year/:month`.
- Colors each pixel polygon via the standard SPI/NDVI/CDI scale
  (see `components/map/LegendBar.tsx`):

| Class            | Color     |
| ---------------- | --------- |
| Extremely dry    | `#7f0000` |
| Severely dry     | `#d7301f` |
| Moderately dry   | `#fdae61` |
| Near normal      | `#f7f7f7` |
| Moderately wet   | `#a6d96a` |
| Very wet         | `#1a9850` |
| Extremely wet    | `#00441b` |

- Leaflet must be dynamically imported — it touches `window`:
  ```tsx
  const LaturMap = dynamic(() => import('@/components/map/LaturMap'), { ssr: false });
  ```

### 8.3 Charts

- `SPIChart.tsx` — multi-scale bar chart (SPI-1/3/6/12) on one shared
  x-axis; colors come from the same class scale as the map.
- `CDIHeatmap.tsx` — year × month heatmap, D3 color scale.

### 8.4 API wrapper (`lib/api.ts`)

```ts
export async function getManifest()                      { ... }
export async function getIndexGeoJSON(name, year, month) { ... }
export async function getTimeseries(name, from, to)      { ... }
```

All calls go through `NEXT_PUBLIC_API_BASE` so you can point the frontend
at the local Node API or production without rebuild.

---

## 9. Development Workflow

### 9.1 Branching

- `main` — protected, always deployable.
- `feat/<topic>` — feature branches, squash-merged.
- `fix/<topic>` — bug fixes.
- Open a PR early; keep it under ~400 lines of diff where possible.

### 9.2 Commits

Conventional Commits:

```
feat(map): add CDI layer toggle
fix(api): clamp SPI value when gamma fit fails
chore(deps): bump next to 14.2.5
```

### 9.3 Local verification before pushing

```bash
# Frontend & API Verification
cd frontend && npm ci && npx tsc --noEmit && npm run build

# Python Pipeline Verification
pip install -r scripts/requirements-realtime.txt pytest
python -m pytest scripts/tests -q

# Documentation Site Verification
pip install -r requirements-docs.txt
mkdocs build --strict
```

### 9.4 CI & Scheduled Automation

GitHub Actions enforces builds and regression checks across `ci.yml` (push/PR validation), `realtime_drought_sync.yml` (weekly GEE + CDI sync + Supabase publish), `supabase_keepalive.yml` (4-day Postgres REST ping preventing Free Tier 7-day pauses), `docs.yml` (MkDocs Pages build), and `deploy.yml` (Vercel production deploy).

---

## 10. Deployment

| Component           | Host                     | Notes                                       |
| ------------------- | ------------------------ | ------------------------------------------- |
| Frontend & API      | Vercel                   | Project root `frontend/`, live at `https://latur-drought.vercel.app/` |
| Pipeline & Keepalive | GitHub Actions          | `realtime_drought_sync.yml`, `supabase_keepalive.yml`, `ci.yml`, `docs.yml` |
| Supabase            | Supabase cloud           | Postgres schema in `supabase/migrations/*.sql` |
| Processed GeoJSON   | Supabase Storage         | Bucket `drought-data`, public read          |

Secrets live in each host's env panel. Never commit `.env`.

### 10.1 Supabase setup

1. Create a Supabase project (ap-south-1 Mumbai for low latency).
2. Enable PostGIS: `create extension if not exists postgis;`
3. Run the schema migration from the SQL Editor (tables above in §6.1).
4. Copy `Project URL`, `anon key`, and `service_role key` into `.env`.

### 10.2 Vercel frontend

1. Import the GitHub repository in Vercel.
2. Set Root Directory to `frontend/`.
3. Add env vars: `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`,
   `NEXT_PUBLIC_API_BASE`.
4. Deploy — Vercel runs `pnpm build` automatically.

---

## 11. Troubleshooting

| Symptom                                                       | Likely cause / fix                                                  |
| ------------------------------------------------------------- | ------------------------------------------------------------------- |
| `rasterio.errors.RasterioIOError` on CHIRPS .tif              | GDAL missing or wrong version. Install GDAL 3.6+ before `rasterio`. |
| Map tiles blank, console: `window is not defined`             | Leaflet component imported without `ssr: false`.                    |
| SPI values clamp at ±3.72                                     | Expected — `Hx` is clipped to `[0.0001, 0.9999]`. See script.       |
| Supabase insert fails with `permission denied`                | You're using the `anon` key for writes. Use `service_role`.         |
| Frontend shows 2026 months with no data                       | Pipeline hasn't been re-run for the current month; re-ingest.       |
| CORS error from Next → API                                    | Set `ALLOWED_ORIGINS=http://localhost:3000` on the Node API.        |
| Record-length warning in SPI output                           | Only ~10 years of CHIRPS used. WMO recommends ≥ 30 years; extend `CALIB_START` once older rasters are added (CHIRPS goes back to 1981). |

---

## 12. Known Limitations

- **SPI uses ~10-year record** (2016-2026), not the WMO-recommended 30 years.
  Extend `CALIB_START` in `config/spi.yaml` once older CHIRPS data is loaded
  (CHIRPS goes back to 1981).
- **NSMI-NDVI collinearity** (r=0.858) — both derive from Sentinel-2 spectral
  bands. The vegetation-only CDI (no rain data) is not fully independent.
  Months with only vegetation inputs are marked `degraded`.
- **VHI = VCI placeholder** — no real LST (Land Surface Temperature) data yet.
  Replace with Landsat/MODIS LST when available.
- **PCI removed** — it duplicated SPI and was built as a Precipitation Condition Index instead of the intended Plant Chlorophyll Index; a real chlorophyll index needs Sentinel-2 red-edge ingest and a backfill
  for min-max normalization. Will improve as years accumulate.
- **Map uses centroid points**, not full village polygons, for performance.
  Polygon boundaries exist in `frontend/public/data/latur_villages.geojson`.
- **Missing Sentinel years**: 2019 and 2025 have no rasters. The pipeline
  leaves those months as `NaN` and the frontend renders grey "no data" cells.

---

## 13. Roadmap (short)

- [ ] Replace static GeoJSON fetch with Mapbox Vector Tiles for pixel layer
- [x] Scheduled ingest (GitHub Actions → `scripts/realtime/realtime_update.py`, Mon and Thu)
- [ ] User alerts: email when CDI < −1.5 for any tehsil
- [ ] Switch SPI calibration to 1981 – 2010 once older CHIRPS is loaded
- [ ] Mobile layout for the map + chart dashboard

---

## 14. Contact

Project owner: **rajnandinikadam221@gmail.com**
