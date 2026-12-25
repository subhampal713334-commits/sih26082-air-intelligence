<div align="center">

# VayuGuard–NCR

### Weather-coupled air-quality forecasting and early-warning dashboard for Delhi NCR

**SIH26082 · Smart India Hackathon 2026 · Team AeroForge**

[Live demo](https://vayuguard-ncr.vercel.app/) · [API health endpoint](https://sih26082-air-intelligence-api.onrender.com/api/health)

</div>

---

## Project overview

VayuGuard–NCR combines CPCB station-level air-quality observations with ERA5 meteorological information to present multi-pollutant forecasts and station-level air-quality intelligence for Delhi NCR. The application turns pollutant concentration forecasts into CPCB-methodology AQI values, risk categories, dominant-pollutant summaries, trend context, and alerts.

The repository contains a FastAPI backend, a React + TypeScript dashboard, deployment configuration, backend tests, and a compact set of precomputed output data. The data currently included is historical/precomputed; this repository does not describe a live CPCB/ERA5 ingestion pipeline.

## What it covers

- **Pollutants:** PM2.5, PM10, NO₂, SO₂, CO, O₃, and NH₃
- **Forecast horizons:** +1, +6, +12, +24, +48, and +72 hours
- **AQI and alerts:** CPCB-style AQI calculation, risk categorization, dominant pollutant, trends, and station alerts
- **Context:** Weather and fire/stubble-burning context
- **Dashboard:** Station, forecast, validation, weather, and alert views

Fire/stubble-burning context is not described by the project as a direct input to the forecasting models. Forecasting is a regression task; this project does not use a single generic “accuracy” percentage.

## Architecture

```text
CPCB observations + ERA5 context
                ↓
    Precomputed forecast artifacts
                ↓
       FastAPI JSON API
                ↓
     React + TypeScript dashboard
```

The repository's deployment data includes station coordinates, forecast outputs, validation results, alert data, and a model manifest. **Artifact note:** the manifest reports 42 trained XGBoost models, but this repository snapshot does not contain the model JSON files that the backend's model inventory scans for. Reconcile the manifest and packaged files before presenting the 42-model inventory as verified runtime availability.

## Technology

- **Backend:** Python, FastAPI, Pandas, NumPy, Pydantic
- **Frontend:** React, TypeScript, Vite, React Router, Recharts, Leaflet
- **Forecasting/data context:** XGBoost model artifacts are described by the project manifest; CPCB AQI methodology and ERA5 context
- **Testing:** pytest and FastAPI TestClient
- **Deployment configuration:** Render (`render.yaml`) and Vercel (`vercel.json`)

## Run locally

### Prerequisites

- Python 3.10 or newer
- Node.js 18 or newer with npm

### 1. Start the API

From the repository root:

```bash
cd application
python -m venv .venv
```

Activate the virtual environment, then install the backend requirements and start the API:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell: use .venv\Scripts\Activate.ps1 instead

pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

The backend reads its data from the committed `application/deployment_data/` directory. Check the API health endpoint at <http://127.0.0.1:8000/api/health>.

### 2. Start the dashboard

In a second terminal, from the repository root:

```bash
cd frontend
npm install
```

Point the Vite app at the local API and start the development server:

```bash
# macOS / Linux
VITE_API_BASE=http://127.0.0.1:8000 npm run dev

# Windows PowerShell
$env:VITE_API_BASE = "http://127.0.0.1:8000"; npm run dev
```

Open the local URL printed by Vite. The frontend otherwise uses the API URL configured in `frontend/src/api.ts`.

### Run backend tests

From the repository root, with the backend virtual environment active:

```bash
cd application
python -m pytest
```

## Repository layout

```text
application/       FastAPI API, services, tests, and deployment data
frontend/          React + TypeScript dashboard
api/               Vercel API entry point
metadata/          Data-package manifest and notes
scripts/           Data preparation utility
render.yaml        Render backend configuration
vercel.json        Vercel frontend/API configuration
```

## Deployment

The repository includes a Render service definition in `render.yaml` and a Vercel build/function configuration in `vercel.json`. The configured frontend API base URL is in `frontend/src/api.ts`; `VITE_API_BASE` can override it at build/dev time. Confirm deployment URLs, API availability, and required data artifacts in the target hosting accounts before relying on the public demo links above.

## Data and limitations

- The checked-in application data is precomputed and historical; it is not evidence of a continuously updating forecast service.
- The data-package manifest reports a 42-model XGBoost inventory, while model JSON files are absent from the current repository tree. The API may therefore report a different runtime inventory.
- Forecasts have uncertainty, particularly at longer horizons; source data can be missing or inconsistent.
- Weather resolution and sudden episodic events limit forecast quality.
- Fire/stubble-burning information is contextual rather than a direct model input.
- WRF-Chem is not part of the current implementation; it is mentioned as a possible future extension.

## Research and evaluation

The project describes evaluation using **MAE**, **RMSE**, and **R²** across pollutants, forecast horizons, and stations. No numeric metric values are claimed here; consult the committed validation artifacts and methodology before citing results.

## Screenshots

No dashboard screenshots are currently included in this repository. Add screenshots here after confirming they accurately represent the deployed or locally running application.

## References

- Central Pollution Control Board (CPCB), National Air Quality Index methodology
- ERA5 atmospheric reanalysis, ECMWF / Copernicus
- Chen & Guestrin, *XGBoost: A Scalable Tree Boosting System*

---

*Project description and capabilities are based on the source, configuration, and data artifacts in this repository. Forecasting, data freshness, and hosted demo availability should be independently verified before use.*
