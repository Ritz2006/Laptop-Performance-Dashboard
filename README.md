# NexaPC — Laptop Performance Dashboard

A Streamlit dashboard for monitoring laptop performance, exploring system telemetry, and viewing ML-based slowdown and thermal-risk estimates.

## Features
- CPU, RAM, storage, temperature, battery, network, process-count and uptime metrics
- Live system monitoring with configurable refresh
- Interactive Plotly charts and performance statistics
- Top resource-using applications (where supported by the operating system)
- Battery, storage and device-health views
- ML-based slowdown-risk estimate and thermal-risk indicator
- SQLite telemetry history
- CSV export and demo-history generation

## Project files
- `app.py` — Streamlit user interface and dashboard logic
- `database.py` — SQLite database setup and telemetry operations
- `ml_model.py` — Random Forest model and risk prediction logic
- `requirements.txt` — Python dependencies

## Run locally (Windows)
1. Open this `dashboard` folder in VS Code.
2. Create a virtual environment: `python -m venv .venv`
3. Activate it: `.venv\Scripts\activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Start the dashboard: `streamlit run app.py`

The SQLite database file is created automatically when the app runs.

## Notes
- Hardware temperature sensors and application-level process information depend on operating-system and hardware support. Some systems may return limited telemetry.
- If system monitoring through `psutil` is unavailable, the app uses demo metrics.
- The ML labels are engineered from telemetry thresholds and weights. The model is intended as a dashboard demonstration, not as a certified hardware diagnostic.
- The app monitors the machine on which the Streamlit process is running. A cloud-hosted deployment will report the cloud server's metrics, not a visitor's personal laptop.
