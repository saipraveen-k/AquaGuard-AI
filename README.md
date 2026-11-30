# AquaGuard AI

![Demo](docs/demo.gif)

AquaGuard AI is a flood, ocean and maritime emergency intelligence system built for Imagine Cup 2026. It combines three things in one dashboard:

- flood risk prediction
- detection of ships in distress, even when they send no SOS
- oil and chemical spill detection

Alerts include AI explanations.

## Features

- **Flood risk prediction.** An ensemble model uses rainfall, tide level and drainage capacity to rate flood risk, and explains why it gave that rating.
- **Ship emergency monitoring.** AIS anomaly detection spots behaviour such as a signal loss, a sharp turn or a sudden speed change.
- **Oil and chemical spill detection.** Satellite and sensor based detection, with a confidence score for each detection.
- **Alert system.** Prioritised alerts with explanations, plus actions such as "Notify Coast Guard".
- **Web dashboard.** A Flask app with KPI cards, risk trend charts, a risk distribution chart and an emergency type chart. It also has an Azure Maps live map, which needs a key.
- **Digital twin.** A simulated coastal and maritime state that drives the dashboards and Power BI.

## Project structure

```
app/
  main.py          # runs the full pipeline (data generation, models, alerts)
  web_app.py       # Flask dashboard + JSON API (port 5000)
modules/           # flood_prediction, ship_emergency, oil_spill_detection, alert_system, digital_twin, data_generator
templates/         # dashboard HTML (/ and /enhanced)
data/outputs/      # generated CSV data used by the dashboard
models/            # trained models
scripts/           # Azure setup, model deployment, health check
tests/             # unit and integration tests
docs/              # full documentation
```

## Getting started

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Run the full pipeline (generates data, runs the models, writes data/outputs/)
python app/main.py

# Start the web dashboard
python app/web_app.py
```

Open http://localhost:5000/enhanced for the dashboard, or http://localhost:5000 for the classic view.

Azure services are optional. To turn on the AI-generated alert explanations and the live map, copy `.env.example` to `.env` and fill in your Azure OpenAI and Azure Maps credentials.

### API endpoints

| Endpoint | Description |
|---|---|
| `GET /api/health` | Service health |
| `GET /api/kpi-summary` | Headline KPIs |
| `GET /api/flood-data` | Flood predictions |
| `GET /api/ship-data` | Ship emergency detections |
| `GET /api/spill-data` | Spill detections |
| `GET /api/alerts` | Active alerts |
| `GET /api/map-data` | Map markers |
| `GET /api/digital-twin` | Digital twin state |
| `GET /api/performance-metrics` | Model performance |

### Tests

```bash
python -m pytest tests
```

## Documentation

See [docs/README.md](docs/README.md) for the architecture, the Azure setup guide and the demo scenarios.
