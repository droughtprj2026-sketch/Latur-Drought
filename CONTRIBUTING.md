# Contributing to Latur Drought Monitoring

Thank you for your interest in contributing to the **Near Real-Time Drought Monitoring System — Latur District, Marathwada** (Department of Geoinformatics, Shivaji University).

This guide explains how to set up the repository, follow our scientific data-integrity rules, run tests, and submit pull requests.

---

## 1. Where to Start

* Read [README.md](README.md) and [PIPELINE.md](PIPELINE.md) for the overall architecture.
* Read [docs/DATA_ACCURACY_AUDIT.md](docs/DATA_ACCURACY_AUDIT.md) to understand verified data behaviors and open scientific tasks (tracked in GitHub Issues `#15`–`#20`).
* Read [DEVELOPER.md](DEVELOPER.md) and [AGENTS.md](AGENTS.md) for module boundaries and invariants.
* All contributors are expected to follow [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

---

## 2. Local Development Setup

### Prerequisites
* **Python 3.11+**
* **Node.js 20+** and `npm`

### Dashboard (Next.js)

Runs out of the box against the bundled snapshot in `frontend/public/data/` (no credentials required):

```bash
cd frontend
npm install
npm run dev        # http://localhost:3000
```

To read live data from Supabase Storage locally, copy `.env.example` to `frontend/.env.local` and set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_BUCKET=drought-data`.

### Python Pipeline & Tests

```bash
pip install -r scripts/requirements-realtime.txt pytest
python -m pytest scripts/tests -q
```

For Earth Engine and Supabase publishing runs, copy `.env.example` to `.env` (never commit `.env`) and see [RUN.md](RUN.md) and [DEPLOYMENT.md](DEPLOYMENT.md).

---

## 3. Non-Negotiable Scientific & Engineering Rules

Because this is an academic remote-sensing and operational drought-monitoring project, every contribution must uphold strict scientific reproducibility:

1. **No fabricated or hard-coded data**: Never hard-code months, tehsil lists, village counts, fallback index numbers, or accuracy percentages.
2. **Never fill missing observations**: If a sensor (e.g., Sentinel-2 during monsoon cloud cover) or month has no valid observations, leave it empty (`NaN`/`null`). `config/composite.yaml` drops missing components and re-weights the remaining ones automatically.
3. **Edit weights and thresholds in YAML, not code**: Composite weights, normalisation rules, and drought class cut-offs live in `config/composite.yaml` and `config/composite_thermal.yaml`. If you change any threshold, weight, or palette, update YAML, `scripts/common/classify.py`, `frontend/lib/classify.ts`, `frontend/lib/metrics.ts`, and docs together (`pytest` enforces parity).
4. **Key villages by unique polygon `id`**: Latur has **954** revenue villages, and three pairs share names inside a tehsil (`Anandwadi`, `Hatkarwadi`, `Kamshetwadi`). Never key histories or UI state by village name.
5. **Never run `--fixture` on the main repository**: Synthetic fixtures exist strictly for isolated tests in scratch copies with `ALLOW_SYNTHETIC_FIXTURE=1`.
6. **Never commit secrets or raw rasters**: `.env`, `igneous-*.json`, service-account keys, `data/raw/**`, and `.tif`/`.tiff` files must stay out of git.
7. **Honest status reporting**: Never report `"operational"` when source latency exceeds thresholds or a pipeline stage failed.

---

## 4. Branching, Commits, and Pull Requests

### Branch Naming
* `feat/<topic>` — new features or scientific analyses
* `fix/<topic>` — bug fixes
* `docs/<topic>` — documentation updates
* `chore/<topic>` — CI, dependencies, or maintenance

### Commit Messages
Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat(analysis): add overlapping-month S2 radiometric bias check
fix(realtime): handle missing Landsat scenes during monsoon
docs(audit): document 1991-2020 SPI calibration plan
```

### Pull Request Checklist

Before opening a PR, run **both** verification suites locally and confirm all checks pass:

```bash
python -m pytest scripts/tests -q
cd frontend && npx tsc --noEmit && npm run build
```

Keep diffs focused (ideally under ~400 lines per PR), reference the related GitHub issue (`Closes #...` or `Refs #...`), and update [CHANGELOG.md](CHANGELOG.md), [RUN.md](RUN.md), or [DEVELOPER.md](DEVELOPER.md) if behaviour or CLI flags change.

---

## 5. Citing This Project

If you build upon the datasets, methodology, or codebase for academic work, please cite using [CITATION.cff](CITATION.cff).

---

## 6. Licensing & Third-Party Attributions

* **Code (`scripts/`, `frontend/`, `supabase/`, `.github/`):** Contributed under the MIT License ([LICENSE](LICENSE), Part B).
* **Methodology, Composite Weights, Derived Deliverables, Visuals & Docs:** Strictly **All Rights Reserved** to the Latur Drought Monitoring Project Team, Department of Geoinformatics, Shivaji University ([LICENSE](LICENSE), Part A).
* **Third-Party Data, Basemaps & Software:** All Copernicus Sentinel, USGS/NASA Landsat, UCSB CHIRPS, Google Earth Engine, OpenStreetMap, OpenTopoMap, Esri, Google Maps, and third-party software dependencies belong strictly to their respective original owners as documented in [NOTICE](NOTICE). Do not strip upstream attribution headers or tile credits.
