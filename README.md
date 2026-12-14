# 🛣️ SafeRoad — Hyderabad Civic Road Safety & Transit Backend

## About this project

SafeRoad is a Flask and SQLAlchemy civic road safety and public-transport platform built for Hyderabad commuters. Citizens can submit geo-tagged road hazard reports (potholes, waterlogging, unsafe intersections), evaluate a **0–100 Route Safety Score** along any travel corridor, find multi-modal public transport routes (Hyderabad Metro, TSRTC buses, hybrid feeder + Metro, and MMTS rail) with nearby hazard warnings, and launch community petitions.

I built this as a solo project, designing the REST/web backend in `app.py`, the 5-table relational schema in `models.py` (`Report`, `StatusHistory`, `Confirmation`, `Petition`, `PetitionSignature`), GHMC municipal zone auto-detection (`zones.py`), polyline corridor hazard matching (`route_safety.py`), multi-modal transit routing (`transit_routing.py`), salted `scrypt` zonal admin auth (`admin_auth.py`), and the mobile-responsive Leaflet frontend. The hardest problem I solved was mapping active road hazards onto route trajectories within a distance buffer (`350m`–`400m`) and stitching TSRTC feeder buses with Metro transfers into a single ranked response. What is currently missing—and what I would improve next—is adding an automated `pytest` unit/API test suite (so far verified via Flask `test_client()` smoke checks), replacing static curated transit station data with live GTFS feeds, and migrating SQLite to PostgreSQL/PostGIS.

---

## 🤖 AI Tools Used

- **Antigravity (Google Gemini):** Used as an AI coding assistant during development to help implement the hybrid bus + Metro routing logic in `transit_routing.py`, refactor credential handling in `admin_auth.py` to use salted `scrypt` hashes via `.env`, polish mobile-responsive CSS/PWA layout, and structure this README.

---

## 🌟 Core Backend Capabilities

1. **Data Modelling (`models.py`, SQLite + SQLAlchemy):**
   - `Report`: geo-tagged hazards, GHMC zone mapping, severity (`1–5`), priority level, and status lifecycle.
   - `StatusHistory`: audit trail of municipal engineer status updates.
   - `Confirmation`: citizen "Me Too" corroborations with duplicate-prevention rules.
   - `Petition` & `PetitionSignature`: Change.org-style campaigns linked to unresolved hazards with per-email uniqueness enforcement.
2. **Input Validation & Bad-Input Handling:**
   - JSON type/coordinate validation (`400 Bad Request` on missing or non-numeric `lat`/`lng` inputs in `/api/public-transport` and `/api/reports`).
   - Multi-language profanity filtering (`profanity_filter.py`).
   - 500m radius duplicate-report detection and Pillow image format/size verification on photo uploads.
   - Zone-scoped admin authentication using `werkzeug.security` salted `scrypt` password hashes (`admin_auth.py`).
3. **Spatial & Transit Engines:**
   - **SafeRoute (`route_safety.py`):** Computes point-to-segment distance from active hazards to an OSRM route polyline and produces a weighted 0–100 safety score.
   - **Public Transport Router (`transit_routing.py`):** Evaluates direct Metro, TSRTC bus corridors, hybrid feeder + Metro connections, and MMTS rail, enriched with 500m station-area hazard alerts.

---

## 📡 Example API Request & Response

### `POST /api/public-transport` (Valid Request → `200 OK`)

**Request:**
```bash
curl -X POST http://127.0.0.1:5000/api/public-transport \
  -H "Content-Type: application/json" \
  -d '{"start_lat": 17.4488, "start_lng": 78.3831, "end_lat": 17.4368, "end_lng": 78.5008}'
```

**Response (`200 OK`):**
```json
{
  "direct_distance_km": 12.6,
  "options": [
    {
      "id": "metro",
      "mode": "Hyderabad Metro Rail",
      "badge": "Fastest & Traffic-Free",
      "boarding_point": "Hitec City",
      "alighting_point": "Secunderabad West",
      "duration_min": 40,
      "fare_inr": 45,
      "frequency": "Every 4–6 mins",
      "polyline": [[17.4488, 78.3831], [17.4429, 78.3895], "..."],
      "stops_count": 14,
      "transfers": 1,
      "station_hazards": [
        {
          "category_label": "Pothole",
          "distance_m": 302,
          "location_name": "Cyber Towers Junction, Hitec City, Hyderabad",
          "report_id": "SR-2026-001",
          "severity": 5
        }
      ]
    }
  ]
}
```

### Bad Input Handling (`400 Bad Request`)

**Request:**
```bash
curl -X POST http://127.0.0.1:5000/api/public-transport \
  -H "Content-Type: application/json" \
  -d '{"start_lat": "invalid"}'
```

**Response (`400 Bad Request`):**
```json
{
  "error": "Valid start_lat, start_lng, end_lat, end_lng are required."
}
```

---

## 🚀 Quick Start (Local Setup)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Venkat-Usikarla/Saferoad.git
   cd Saferoad
   ```

2. **Create virtual environment & install dependencies:**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS/Linux:
   source venv/bin/activate

   pip install -r requirements.txt
   ```

3. **Set up environment variables:**
   Copy `.env.example` to `.env` (no secrets are committed to this repository):
   ```bash
   cp .env.example .env
   ```

4. **Initialize database & seed sample Hyderabad hazards & petitions:**
   ```bash
   python init_db.py
   ```

5. **Run the server:**
   ```bash
   python app.py
   ```
   Visit `http://127.0.0.1:5000` in your browser.

---

## ⚠️ What Is Missing / Known Limitations

- **No automated test suite yet:** Verification so far was performed using Flask `test_client()` endpoint checks and manual browser/mobile testing; adding a dedicated `pytest` suite is the next priority.
- **Static transit graph:** Metro/TSRTC/MMTS station coordinates and frequencies are curated static data rather than live real-time GTFS feeds.
- **Local SQLite database:** Suitable for demo and single-instance deployment; production concurrency would benefit from PostgreSQL + PostGIS.

---

## 🔐 Admin Accounts & Authentication

Administrative access is managed through one-way salted cryptographic password hashes (`scrypt`) in `admin_auth.py`. Credentials can be configured or overridden via your local `.env` file (`ADMIN_PASSWORD`, `ADMIN_SERILINGAMPALLY_PASSWORD`, etc.):

* **Chief Commissioner (Super Admin):** `admin`
* **Serilingampally Zone (West):** `admin_serilingampally`
* **Khairatabad Zone (Central):** `admin_khairatabad`
* **Secunderabad Zone (North):** `admin_secunderabad`
* **Charminar Zone (South):** `admin_charminar`
* **Kukatpally Zone (North-West):** `admin_kukatpally`
* **LB Nagar Zone (East):** `admin_lbnagar`
