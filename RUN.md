# Running the pipeline

All commands run from the repository root. Python 3.11+.

```bash
pip install -r scripts/requirements-realtime.txt pytest
python -m pytest scripts/tests -q          # must pass before and after any change
```

## Credentials (environment variables, never committed)

| Variable | Use |
|---|---|
| `GEE_PROJECT` | Earth Engine Cloud project id |
| `GEE_SERVICE_ACCOUNT_KEY` | JSON text (or path) of a service-account key registered for Earth Engine |
| `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` | publishing (service role is server-side only) |
| `COMPOSITE_CONFIG` | optional, e.g. `config/composite_thermal.yaml` |

Locally, `GEE_PROJECT` plus a prior `earthengine authenticate` is enough.

## Monthly update (what the weekly Action runs)

```bash
python scripts/realtime/realtime_update.py                 # every month that is due
python scripts/realtime/realtime_update.py --period 2026-09   # force one month
```

Per month it fetches Sentinel-2 and CHIRPS (and Landsat + Sentinel-1 when the thermal formula is active),
recomputes SPI, scores the month, rebuilds the history files, writes `latest_status.json` and publishes to
Supabase when the Supabase variables are set. It exits non-zero if a due month produced nothing.
**Run forward only.** By default the job back-fills every month after the last stored one (active through `2026-12`
in Supabase; re-run `--period YYYY-MM` to refresh provisional Sentinel-2 composites). To start from a chosen month instead, set `PIPELINE_SINCE=YYYY-MM` (or `--since YYYY-MM`). Months before
it are not ingested; they stay "no data", and SPI-3/6/12 windows that include them are empty until enough later
months exist. SPI-1 and everything else for later months are unaffected.

A month is used only when its sources fully cover it; otherwise it is skipped and shows as "no data".

## Switching on the thermal / soil-moisture formula

```bash
python scripts/realtime/backfill_thermal.py                                   # Earth Engine, resumable
COMPOSITE_CONFIG=config/composite_thermal.yaml python scripts/analysis/rescore_panel.py   # offline
```

then set `COMPOSITE_CONFIG` for the scheduled job. Details: `docs/THERMAL_AND_SOIL_MOISTURE.md`.

## Publishing to Supabase

```bash
python scripts/realtime/diagnose_gee.py                 # verify Earth Engine auth, AOI, and RPC queries
python scripts/realtime/publish_supabase.py --full      # first load / repair: all files + all rows
python scripts/realtime/publish_supabase.py             # files only
python scripts/realtime/publish_supabase.py --period 2026-11 --period 2026-12
```

## Documentation Portal (MkDocs)

```bash
pip install -r requirements-docs.txt
mkdocs serve                                            # preview docs site locally on http://127.0.0.1:8000
mkdocs build --strict                                   # verify strict links and math rendering
```

## Rebuilding derived files offline

```bash
python scripts/analysis/build_baseline_drought.py       # village_with_baseline.csv
python scripts/analysis/build_village_timeseries.py     # frontend/public/data/village_timeseries.json
python scripts/analysis/build_village_registry.py       # villages_by_tehsil.json, village_baselines.json
```

## Publication figures

The scientific figure suite reads the village panel and writes a structured tree under
`output/figures/scientific_suite/` (numbered theme folders, `INDEX.md`, `index.html`).

```bash
python scripts/analysis/generate_scientific_visualizations.py             # everything
python scripts/analysis/generate_scientific_visualizations.py --list      # section names
python scripts/analysis/generate_scientific_visualizations.py --only distribution correlation
```

Sections: `availability`, `correlation`, `heatmap`, `relationships`, `distribution`, `temporal`,
`spatial`. Every figure has its numbers exported to `08_statistics_tables/`. Section 07 needs
`geopandas`; the rest only needs pandas/numpy/scipy/matplotlib/seaborn.

## Scheduling and runbook

`scripts/realtime/run_scheduled.sh` / `run_scheduled.ps1` run the tests, the update and `scripts/realtime/check_outputs.py` for cron or
Task Scheduler. Step-by-step for a local agent: `docs/RUNBOOK_ANTIGRAVITY.md`.

## Frontend

```bash
cd frontend && npm install
npm run dev        # development
npm run build      # production build (also type-checks)
```

## Tests

`scripts/tests/` covers: palette/threshold parity between Python, TypeScript and YAML, one history per polygon,
exact reproduction of stored CDI and SPI, rain-table gap protection, TCI/SMI/VHI maths, the publisher against a
fake Supabase server, the SQL migration's security rules, and the refusal to run synthetic fixtures.

## Testing the plumbing without Earth Engine

`--fixture file.json` feeds invented numbers. It is refused unless `ALLOW_SYNTHETIC_FIXTURE=1` and must only be
used on a scratch copy of the repository: the run rewrites data files and marks the status as synthetic.

## Raw-raster batch scripts (local, need rasters under `output/`)

`scripts/historical/build_village_indices.py` builds the village panel from Sentinel-2 composites and CHIRPS rasters;
`scripts/historical/latur_chirps_spi.py` computes SPI from rasters. These produced the historical record and are not part of
the weekly job.
