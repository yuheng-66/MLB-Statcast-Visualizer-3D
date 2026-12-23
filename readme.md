# MLB Statcast Visualizer 3D

> **Interactive MLB Statcast analytics platform featuring a real-time 3D pitch trajectory renderer, pitcher-vs-batter matchup dashboards, and league-wide percentile radar charts.**

![CI](https://github.com/yuheng-66/MLB-Statcast-Visualizer-3D/actions/workflows/ci.yml/badge.svg)
![React](https://img.shields.io/badge/Frontend-React%20%2B%20Three.js%20%2B%20Tailwind-61DAFB?logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/Backend-Python%20%2B%20FastAPI%20%2B%20pybaseball-009688?logo=fastapi&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

<p align="center"><img src="assets/demo.gif" width="760" alt="MLB Statcast Visualizer 3D — 3D Pitch Trajectory, Strike Zone & Percentile Radar Demo"></p>

🌐 **[Open Live Demo (Vercel)](https://mlb-statcast-visualizer-3-d.vercel.app)** · **[▶ Watch 1280×720 Demo Video (MP4)](assets/demo.mp4)** · **[Live App Screenshot](assets/demo.png)**

---

## Overview

MLB Statcast Visualizer 3D transforms raw Baseball Savant and FanGraphs Statcast tracking data into an interactive scouting workspace:

- **Interactive 3D Pitch Trajectory (`React Three Fiber`)**: Full 3D flight-path rendering from release point to home plate with free orbit/zoom/pan camera controls (catcher, batter, and overhead views), pitch-type color legend (`FF`, `SL`, `CU`, `CH`, etc.), hover velocity tooltips, and a dynamically scaled 3D strike zone.
- **Head-to-Head Matchup Dashboard**: Enter any pitcher and batter to inspect historical matchups across three synchronized views:
  - **Player Percentile Radar Chart**: Compares advanced metrics (e.g., K/9, SLG, OPS) against league-average `PR50`.
  - **Pitch Arsenal & Movement Plot**: Usage rate, velocity, spin rate, and horizontal/vertical break scatter plot (`Recharts`).
  - **At-Bat Timeline**: Pitch-by-pitch reconstruction of past plate appearances with pitch type, velocity, and outcome.
- **League Leaderboards**: Live-cached hitting and pitching leaderboards powered by `pybaseball` with smooth transitions (`Framer Motion`).

---

## Architecture

```text
Baseball Savant / FanGraphs (Statcast Data)
 └── Python + FastAPI Backend (pybaseball · Pandas · @lru_cache)
      └── REST API (Matchups, Arsenals, Leaderboards, 3D Pitch Coordinates)
           └── React + Vite SPA (Tailwind CSS · shadcn/ui)
                ├── Three.js (@react-three/fiber + drei) → 3D Pitch Trajectory & Strike Zone
                └── Recharts + Framer Motion → Radar Charts, Movement Plots & At-Bat Timelines
```

---

## Quick Start

### 1. Backend (FastAPI)

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

The API server runs at `http://127.0.0.1:8000`.

### 2. Frontend (React + Vite)

```bash
cd frontend
npm install
npm run dev
```

Open the local Vite URL printed in your terminal to explore the dashboard.

---

## License

Released under the [MIT License](./LICENSE).
