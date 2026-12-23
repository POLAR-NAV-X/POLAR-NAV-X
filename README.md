# POLAR-NAV-X

AI-enabled Antarctic sea-ice, iceberg trajectory, and navigation decision support system — SIH Problem Statement ID: SIH26059.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Data](#data)
- [Testing](#testing)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Development Status / Roadmap](#development-status--roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Team](#team)

## Overview

Vessels operating in Antarctic waters face hazards from icebergs, sea ice, and rapidly changing conditions. POLAR-NAV-X is a prototype decision-support system that combines:

- **Live iceberg observations** fetched from official sources (U.S. National Ice Center, with a NASA SCP/BYU fallback),
- **ML-based trajectory forecasting** — XGBoost models trained on ~500k historical Antarctic iceberg observations predict positions up to a configurable horizon,
- **A map-based dashboard** for visualizing icebergs, predicted drift, routes, and risk overlays.

It is intended for research and competition use (Smart India Hackathon 2026, problem statement SIH26059). It is **not** an operational navigation service — see the [limitations](#limitations-and-caveats) below.

## Key Features

Implemented and verified:

- **FastAPI backend** serving the trained XGBoost models (`ml/models/`, committed to the repo).
- **`POST /predict`** — raw 16-feature inference endpoint returning a predicted latitude/longitude.
- **`GET /api/icebergs`** — latest Antarctic iceberg observations from USNIC (CSV product), falling back to the NASA SCP/BYU table; parsed in memory, cached for 1 hour, never written to disk.
- **`POST /api/icebergs/{id}/predict`** — builds a 24-hour forecast for a live iceberg by combining its latest position with its most recent historical observation, then running the XGBoost models. Returns `prediction_available: false` with a reason when history is insufficient rather than fabricating data.
- **React + Leaflet dashboard** — landing page plus a three-panel map console: live iceberg markers (refreshed every 5 min), selectable layers, route planning between user-entered coordinates, and an iceberg detail panel that triggers the 24h prediction.
- **XGBoost training pipeline** (`ml/train_xgboost.py`) with a leakage-safe chronological forecast-cutoff split and circular (sin/cos) longitude modelling for dateline safety.

Not yet implemented (planned, not shipped):

- `routing/` is an empty placeholder — there is **no** A* or other path-planning algorithm in the codebase. Route "planning" in the UI is a straight-line interpolation between two coordinates.
- Sea-ice extent, ocean currents, weather, and risk-heatmap layers render **mock data** from `frontend/src/data/mock*.ts`.
- No authentication, no deployment config, no CI/CD pipelines.

## Architecture

<p align="center">
  <img src="./polarnavx-architecture.gif"
       alt="POLAR-NAV-X System Architecture"
       width="900"/>
</p>





```mermaid
flowchart LR
    subgraph Browser
        FE[React + Vite + Leaflet dashboard]
    end

    subgraph Backend["FastAPI backend (uvicorn :8000)"]
        API["GET /api/icebergs<br/>POST /api/icebergs/id/predict<br/>POST /predict · GET /health"]
        IS[iceberg_service<br/>USNIC CSV → BYU HTML fallback<br/>in-memory 1h cache]
        PS[prediction_service<br/>historical ZIP → 16-feature vector]
        MS[model_service<br/>3 × XGBoost JSON models]
    end

    subgraph ML["ml/ — training pipeline"]
        TR[train_xgboost.py<br/>chronological cutoff split]
        FT[features.py<br/>shared feature defs + lon wrap helpers]
    end

    subgraph Data["data/"]
        ZIP[(PolarNavX_XGBoost_Training.zip<br/>515k rows, committed)]
        RAW[(raw/ source files)]
    end

    USNIC[(USNIC Antarctic Icebergs)]
    BYU[(NASA SCP / BYU)]

    FE -- "/api/* (vite proxy)" --> API
    API --> IS
    API --> PS --> MS
    PS --> ZIP
    MS -. loads .-> TR
    TR --> FT
    IS --> USNIC
    IS --> BYU
    RAW --> TR
```

Data flow for a live prediction: `GET /api/icebergs` fetches and normalizes the latest upstream observations → `POST /api/icebergs/{id}/predict` finds the iceberg's most recent *historical* observation strictly before the live observation date → derives the 16 training features (deltas, velocities, haversine speed, calendar fields, `target_time_difference = 1.0`) → the three XGBoost models predict latitude and sin/cos longitude → `atan2` decodes longitude back to (−180, 180].

The frontend talks only to `/api/*` paths; in development, Vite proxies them to `http://localhost:8000` (`frontend/vite.config.ts`).

## Tech Stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, TypeScript, Vite 8, react-leaflet 5, Leaflet + leaflet.heat, oxlint |
| Backend | Python 3.13, FastAPI 0.141, Uvicorn, Pydantic 2, httpx |
| ML | XGBoost 3.2, pandas, numpy, scikit-learn (training/eval only) |
| Data | USNIC Antarctic Icebergs CSV, NASA SCP/BYU HTML table, committed ZIP training set |

## Prerequisites

- Python 3.11+ (developed on 3.13)
- Node.js 20+ and npm (developed on Node 24)
- ~15 MB for the committed training ZIP; model JSONs are ~1.8 MB total

No API keys, accounts, or environment secrets are required for the default setup.

## Installation

### Backend

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r backend/requirements-dev.txt
pip install "scikit-learn==1.6.1"   # needed for training/tests; see note below
```

The trained models are already committed at `ml/models/` (`latitude_model.json`, `longitude_sin_model.json`, `longitude_cos_model.json`), so the API works immediately. To retrain them, unzip `data/processed/PolarNavX_XGBoost_Training.zip` next to it as `PolarNavX_XGBoost_Training.csv` and run `python ml/train_xgboost.py` — see `ml/README.md`.

> **Note:** `scikit-learn` is required by `ml/train_xgboost.py` and by XGBoost's sklearn interface, but is not listed in `backend/requirements.txt` (reported as a bug — install it separately as shown). On some Windows machines the newest scikit-learn wheels fail to load (`DLL load failed ... _argkmin`); `scikit-learn==1.6.1` was verified working.

### Frontend

```bash
npm --prefix frontend install
```

## Configuration

| Variable | Purpose | Required | Safe example |
| --- | --- | --- | --- |
| `VITE_API_BASE_URL` | Base URL the frontend uses for API calls | No (defaults to `/api`, proxied to `localhost:8000` in dev) | `http://localhost:8000/api` |

There are no backend environment variables: upstream URLs and the 1-hour cache TTL are constants in `backend/app/iceberg_service.py`.

## Usage

### Run the backend

```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

Expected:

```text
INFO:     Uvicorn running on http://127.0.0.1:8000
```

Interactive docs: <http://localhost:8000/docs>

### Run the frontend

```bash
npm --prefix frontend run dev
```

Open <http://localhost:5173>. Click **Launch Console**, select an iceberg marker, and use the predict action in the detail panel to request a 24-hour forecast.

### Verify

```bash
curl http://localhost:8000/health
# {"status":"ok","model_loaded":true}

curl -X POST http://localhost:8000/api/icebergs/A76C/predict
# {"iceberg_id":"A76C","prediction_available":true,"current_latitude":-56.58,
#  "current_longitude":-21.55,"predicted_latitude":-57.13,"predicted_longitude":-24.42,
#  "prediction_horizon_days":1.0,"model":"XGBoost","reason":null}
```

(Observed output on 2026-12-23; live positions change as upstream data refreshes.)

## API Reference

Base URL: `http://localhost:8000`. Interactive OpenAPI docs at `/docs`.

### `GET /health`

Liveness + model status.

```json
{ "status": "ok", "model_loaded": true }
```

### `POST /predict`

Raw model inference. Body = the 16 training features in order (`latitude`, `longitude`, `previous_latitude`, `previous_longitude`, `delta_latitude`, `delta_longitude_wrapped`, `time_difference`, `speed`, `lat_velocity`, `lon_velocity`, `movement_distance_deg`, `movement_rate_deg_per_day`, `year`, `month`, `day_of_year`, `target_time_difference`).

```bash
curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d '{
  "latitude": -75.42, "longitude": -39.83,
  "previous_latitude": -75.40, "previous_longitude": -39.80,
  "delta_latitude": -0.02, "delta_longitude_wrapped": -0.03,
  "time_difference": 1.0, "speed": 0.42,
  "lat_velocity": -0.02, "lon_velocity": -0.03,
  "movement_distance_deg": 0.036, "movement_rate_deg_per_day": 0.036,
  "year": 2026, "month": 9, "day_of_year": 248,
  "target_time_difference": 1.0
}'
# {"predicted_latitude":-75.32,"predicted_longitude":-40.14}
```

Errors: `422` for missing/out-of-range/unknown fields, `503` if models failed to load, `500` on inference failure.

### `GET /api/icebergs`

Latest normalized iceberg observations (USNIC primary, BYU fallback). Each record: `id`, `latitude`, `longitude`, `length_nm` (nullable), `width_nm` (nullable), `last_updated` (nullable date), `source` (`USNIC` or `NASA SCP/BYU`).

Errors: `503` when both upstream sources fail and no cached data exists.

### `POST /api/icebergs/{iceberg_id}/predict`

24-hour trajectory forecast for a live iceberg. Returns `prediction_available: true` with `predicted_latitude`/`predicted_longitude`/`prediction_horizon_days`/`model`, or `prediction_available: false` with a `reason` (e.g. unknown iceberg, no historical movement data, missing observation date).

## Project Structure

```text
POLAR-NAV-X/
├── frontend/            # React + Vite + Leaflet dashboard
│   └── src/
│       ├── api/         # fetch wrappers for /api/icebergs endpoints
│       ├── components/  # map, panels, landing page
│       ├── data/        # mock datasets (routes, sea ice, currents, weather)
│       └── config.ts    # VITE_API_BASE_URL
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app + endpoints
│   │   ├── iceberg_service.py   # USNIC/BYU fetch, parse, 1h cache
│   │   ├── prediction_service.py# live→historical feature builder + forecast
│   │   ├── model_service.py     # XGBoost loading + inference
│   │   └── schemas.py           # Pydantic models
│   ├── requirements.txt / requirements-dev.txt
│   └── tests/
├── ml/
│   ├── train_xgboost.py   # training pipeline
│   ├── features.py        # shared feature list + longitude helpers
│   ├── models/            # committed trained model JSONs
│   └── tests/
├── routing/              # placeholder (.gitkeep) — no implementation yet
├── data/
│   ├── raw/              # source datasets
│   ├── processed/        # PolarNavX_XGBoost_Training.zip
│   └── standardized/     # standardized trajectory CSV + docs
├── docs/dataset.md       # dataset documentation
├── package.json          # root dev/build shortcuts for the frontend
└── LICENSE               # MIT
```

## Data

- **Training set**: `data/processed/PolarNavX_XGBoost_Training.zip` — 515,160 rows × 22 columns of historical Antarctic iceberg observations (~15 MB compressed; ~89 MB uncompressed). Schema and caveats: `docs/dataset.md`.
- **Standardized intermediate**: `data/standardized/Iceberg Trajectory Standardized.csv.gz` (516,439 rows, 1976-02-01 → 2026-04-30, 647 icebergs) with provenance notes in `data/standardized/README_PolarNavX_Standardization.md`.
- **Live observations**: fetched at request time from USNIC (`https://usicecenter.gov/File/DownloadCurrent?pId=134`) with fallback to `https://www.scp.byu.edu/current_icebergs.html`; nothing is persisted.

## Testing

```bash
pytest backend/tests ml/tests
```

28 tests, all passing at time of writing. Backend iceberg tests mock upstream HTTP, so they need no network. The ML tests require `scikit-learn` (see install note).

## Deployment

There is no deployment configuration, containerization, or CI/CD in the repository. The supported way to run is local: Uvicorn for the API and `vite dev`/`vite preview` for the frontend. For production, serve the `frontend/dist` build with `VITE_API_BASE_URL` pointed at your API host and run the FastAPI app behind a proper ASGI server.

## Troubleshooting

- **`/predict` returns 503 / `model_loaded: false`** — the three JSON files must exist in `ml/models/`; regenerate with `python ml/train_xgboost.py` (requires the unzipped CSV in `data/processed/`).
- **`/api/icebergs` returns 503** — both upstream sources (USNIC, BYU) are unreachable; the endpoint retries upstream on each request once the 1-hour cache expires and serves the last cached dataset if one exists.
- **Frontend shows "Failed to fetch icebergs"** — backend not running on `:8000`, or `VITE_API_BASE_URL` misconfigured.
- **`ImportError: sklearn needs to be installed`** — install `scikit-learn` (XGBoost's sklearn interface requires it at runtime). If the newest wheel fails with a DLL error on Windows, pin `scikit-learn==1.6.1`.
- **`python ml/train_xgboost.py` exits "dataset not found"** — unzip `data/processed/PolarNavX_XGBoost_Training.zip` to `data/processed/PolarNavX_XGBoost_Training.csv` or pass `--data /path/to/file.csv`.

## Limitations and caveats

- **Not for navigation.** Both upstream sources state their iceberg lists are incomplete; smaller fragments are untracked. Do not use this system for real navigation decisions.
- Iceberg positions are the *latest available* observations (typically days old), not a real-time feed.
- Predictions are a first-prototype XGBoost forecast (documented holdout metrics in `docs/dataset.md`: ~0.063° latitude MAE, ~0.44° mean distance error) — not operational accuracy.
- Several dashboard layers (sea ice, ocean currents, weather, risk heatmap, preset routes) display mock data.
- `POST /api/icebergs/{id}/predict` only works for icebergs that have historical observations in the training set strictly before the live observation date; otherwise it returns `prediction_available: false`.

## Development Status / Roadmap

Status per the repository's own docs and code:

- [x] Data collection and standardization (`data/`, `docs/dataset.md`)
- [x] ML model development and committed trained artifacts (`ml/`)
- [x] Backend API (`/health`, `/predict`, `/api/icebergs`, iceberg prediction)
- [x] Frontend dashboard with live iceberg layer and prediction panel
- [ ] Routing algorithm implementation (`routing/` is empty — no A*)
- [ ] Real sea-ice / ocean-current / weather data feeds (currently mock)
- [ ] Integration testing beyond unit tests; deployment/CI

## Contributing

Issues and pull requests are welcome. Please keep changes scoped, add tests for new behavior (`pytest backend/tests ml/tests`, `npm --prefix frontend run lint`), and do not commit secrets or large uncompressed datasets.

## License

[MIT](LICENSE) © 2026 Rugved_018. Note: the *training dataset* derives from upstream sources whose licenses are not documented in this repo — see `docs/dataset.md` before redistributing data.

## Team

- Asim Malik — Frontend
- Rugved Narkar — Backend
- Sarthak Wawre — AI/ML
- Maithili Patil
- Siddhant Khedekar
- Sakib Shaikh
