# SAR Drone DSS

A Decision Support System for selecting the optimal drone in Search and Rescue (SAR) operations.

🔗 **Live demo:** [sar-drone-dss.streamlit.app](https://sar-drone-dss.streamlit.app)

---

## Screenshots

![Home](img/home.png)
*Main interface — interactive map with mission pin, HQ base, search area circle, and live weather*

![Mission Input](img/mission-input.png)
*Simulation step 1 — mission parameters received and loaded into the DSS*

![Rule Filtering](img/rule-filtering.png)
*Simulation step 2 — rule-based filtering eliminates unsuitable drones*

![Scoring](img/scoring.png)
*Simulation step 3 — remaining drones scored using weighted decision matrix*

![Recommendation](img/recommendation.png)
*Simulation step 4 — mission-optimal drone selected with full spec breakdown*

---

## How it works

Given a mission scenario, the system runs a two-stage decision process:

1. **Rule-based filtering** — 8 expert IF-THEN rules eliminate drones that cannot meet mission requirements (availability, wind resistance, altitude, battery life, range, payload, camera type, budget)
2. **Weighted scoring** — Surviving drones are scored across mission capability (75%), swarm capability (15%), and cost efficiency (10%), with dynamic weights that shift based on conditions. The highest-scoring drone is recommended with a full score breakdown and estimated deployment cost

## Features

- 📍 Interactive map — click to place mission pin and HQ base
- 🌤️ Live weather — auto-fetches real conditions from Open-Meteo API
- 🔵 Search area circle — visualises coverage radius on the map
- 📐 Flight distance — auto-calculated from HQ to mission coordinates
- ⚡ Step-by-step simulation with animated decision trace

## Setup

**Requirements:** Python 3.9+

```bash
git clone https://github.com/vector94/drone-dss.git
cd drone-dss
pip install -r requirements.txt
cd src
python3 -m streamlit run app.py
```

Open your browser at `http://localhost:8501`

## Project structure

```
drone-dss/
├── src/
│   ├── app.py                  # Streamlit UI + sidebar controls
│   ├── engine.py               # Rule filtering + weighted scoring
│   ├── drones.py               # Drone database
│   ├── weather.py              # Open-Meteo weather API client
│   └── map_component/
│       ├── component.py        # st_folium render function
│       ├── layers.py           # Folium layer builders (pins, circle, path)
│       └── utils.py            # Haversine, geolocation helpers
├── img/                        # Screenshots
└── requirements.txt
```
