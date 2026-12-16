# Near Real-Time Drought Monitoring System: Latur District, Marathwada

Developed by the **Department of Geoinformatics, Shivaji University**.

**Main developer and debugger:** Satwik K. Udupi.
**Project team (developers):** Rajnandini U. Kadam, Aishwarya B. Jagtap, Pavan S. Devkar, Shital B. Gurav,
Trupti U. Jadhav.
**Project guide:** Dr. Sachin S. Panhalkar, Head of Department, Department of Geography.

Village-level drought monitoring for the 954 revenue villages of Latur district (10 tehsils), 2016 to present.
Python ingests satellite data from Google Earth Engine, computes drought indices and a transparent composite
index (CDI), and publishes the results to Supabase. A Next.js dashboard reads them and shows maps, history,
baselines and an area-of-interest tool.

## Data and indices

| Quantity | Source | Resolution |
|---|---|---|
| NDVI, VCI | Copernicus Sentinel-2 L2A (monthly composite) | 10 m |
| Rainfall, SPI | UCSB CHIRPS (daily, summed per month) | ~5 km |
| LST, TCI | Landsat 8 + 9 Collection 2 L2 surface temperature (clear-sky) | 30 m |
| Soil moisture (relative), SMI | Sentinel-1 VV backscatter | 10 m |
| VHI | 0.5 VCI + 0.5 TCI (Kogan) | derived |
| CDI | weighted composite, `config/composite*.yaml` | derived |

Sentinel-2 has no thermal band, which is why LST comes from Landsat. CHIRPS is the rainfall reference.
Two composite formulas exist: `config/composite.yaml` (`cdi-v2026.12`, default: SPI 0.50, VCI 0.25, NDVI 0.15,
NSMI 0.10) and `config/composite_thermal.yaml` (`cdi-v2026.11-thermal`, opt-in). Missing inputs are dropped and the
rest re-weighted, so in monsoon cloud, when Sentinel-2 is unavailable, a month is classified from rainfall (SPI). See
[docs/THERMAL_AND_SOIL_MOISTURE.md](docs/THERMAL_AND_SOIL_MOISTURE.md).

## Architecture

```
Earth Engine (S2, S1, Landsat, CHIRPS)
        |  scripts/realtime/realtime_update.py   (weekly GitHub Action, incremental)
        v
history tables (CSV) --> SPI, VCI/TCI/SMI, CDI --> JSON/GeoJSON artifacts
        |  scripts/realtime/publish_supabase.py
        v
Supabase: Storage bucket `drought-data` (public) + Postgres `village_monthly`, `pipeline_runs`
        |
        v
Next.js dashboard (API routes + Leaflet + Recharts) on Vercel
```

```
scripts/
  common/       shared library: CDI scoring, classes, thermal/zonal tables, Earth Engine helpers
  realtime/     the weekly job: realtime_update.py, publish_supabase.py, check_outputs.py, backfill_thermal.py,
                diagnose_gee.py, run_scheduled.sh / .ps1
  historical/   one-off batch builds of the 2016-2026 record (need local rasters or Colab)
  analysis/     derived products and audits: rescore_history.py, build_baseline_drought.py, build_village_*.py,
                build_tehsil_analytics.py, dashboard_master.py, compare/validate/visualisation scripts
  tests/
```

Every village is keyed by its polygon `id`. Village names are not unique (three pairs collide).

## Quick start

```bash
# dashboard against the bundled data snapshot (no credentials needed)
cd frontend && npm install && npm run dev          # http://localhost:3000

# tests for the Python pipeline
pip install -r scripts/requirements-realtime.txt pytest
python -m pytest scripts/tests -q
```

To read from Supabase instead of the snapshot, copy `.env.example` to `frontend/.env.local` and set the
`NEXT_PUBLIC_SUPABASE_*` variables. Running the pipeline and deploying: [RUN.md](RUN.md),
[DEPLOYMENT.md](DEPLOYMENT.md).

## Documentation

| File | Contents |
|---|---|
| [RUN.md](RUN.md) | commands for the pipeline, backfill, rescoring, publishing |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Supabase, Earth Engine, GitHub Actions, Vercel setup |
| [DEVELOPER.md](DEVELOPER.md) | code layout, data model, how to change things |
| [PIPELINE.md](PIPELINE.md) | what each pipeline stage does and where results land |
| [docs/THERMAL_AND_SOIL_MOISTURE.md](docs/THERMAL_AND_SOIL_MOISTURE.md) | LST, soil moisture, TCI, VHI method |
| [docs/DATA_ACCURACY_AUDIT.md](docs/DATA_ACCURACY_AUDIT.md) | verified findings, known data defects, open issues |
| [baseline_drought_architecture.md](baseline_drought_architecture.md) | baseline / anomaly definitions |
| [AGENTS.md](AGENTS.md) | rules for coding agents |
| [CONTRIBUTING.md](CONTRIBUTING.md) | contributor setup, scientific rules, and PR checklist |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | community standards and reporting contacts |
| [SECURITY.md](SECURITY.md) | credential rules and vulnerability disclosure |
| [CHANGELOG.md](CHANGELOG.md) | what changed |
| [CITATION.cff](CITATION.cff) | academic citation metadata |

## Releases & Scientific Deliverables

Curated PG deliverables are published as separate GitHub Releases:

* [`v2026.12-plots`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-plots) — analytical plots, correlation/heatmap atlases, spatial maps, and statistical CSV/JSON tables
* [`v2026.12-shapefiles`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-shapefiles) — Latur district, tehsil, and 954-village ESRI Shapefiles (`.shp`) and GeoJSON boundaries
* [`v2026.12-data`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-data) — derived 2016–2026 village/tehsil/district index datasets, SPI tables, and YAML formulas
* [`v2026.12-gifs`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-gifs) — spatio-temporal drought evolution GIF animations
* [`v2026.12-docs`](https://github.com/droughtprj2026-sketch/Latur-Drought/releases/tag/v2026.12-docs) — methodology proofs, validation reports, and accuracy audit documentation

## Contributing

Contributions to both the operational pipeline/dashboard and the open scientific audit tasks (Issues `#15`–`#20`) are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening a pull request.

## Status and limits

Read [docs/DATA_ACCURACY_AUDIT.md](docs/DATA_ACCURACY_AUDIT.md) before using results. In short: the SPI/CDI
arithmetic is reproducible and live Earth Engine + Supabase ingestion is verified in CI (`cdi-v2026.12`),
but historical EVI is saturated at source, historical rainfall is sampled on a ~5 km grid, SPI is calibrated
on about 10 years, and the thermal/soil-moisture indices have not yet been validated against ground data.
