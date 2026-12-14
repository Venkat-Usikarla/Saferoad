# 🛣️ SafeRoad — Hyderabad Civic Road Safety & Transit Backend

## About this project

SafeRoad is a Flask and SQLAlchemy civic road safety and public-transport platform built for Hyderabad commuters. Citizens can submit geo-tagged road hazard reports (potholes, waterlogging, unsafe intersections), evaluate a **0–100 Route Safety Score** along any travel corridor, find multi-modal public transport routes (Hyderabad Metro, TSRTC buses, hybrid feeder + Metro, and MMTS rail) with nearby hazard warnings, and launch community petitions.

I built this as a solo project, designing the REST/web backend in `app.py`, the 5-table relational schema in `models.py` (`Report`, `StatusHistory`, `Confirmation`, `Petition`, `PetitionSignature`), GHMC municipal zone auto-detection (`zones.py`), polyline corridor hazard matching (`route_safety.py`), multi-modal transit routing (`transit_routing.py`), salted `scrypt` zonal admin auth (`admin_auth.py`), and the mobile-responsive Leaflet frontend. The hardest problem I solved was mapping active road hazards onto route trajectories within a distance buffer (`350m`–`400m`) and stitching TSRTC feeder buses with Metro transfers into a single ranked response. What is currently missing—and what I would improve next—is adding an automated `pytest` unit/API test suite (so far verified via Flask `test_client()` smoke checks), replacing static curated transit station data with live GTFS feeds, and migrating SQLite to PostgreSQL/PostGIS.

---

## 🤖 AI Tools Used

- **Antigravity (Google Gemini):** Used as an AI coding assistant during development to help implement the hybrid bus + Metro routing logic in `transit_routing.py`, refactor credential handling in `admin_auth.py` to use salted `scrypt` hashes via `.env`, polish mobile-responsive CSS/PWA layout, and structure this README.

---

## 📁 Project Structure & Data Model

```text
Saferoad/
├── app.py               # Flask app factory, web views, 9 JSON API endpoints & zonal admin routes
├── models.py            # SQLAlchemy ORM schema & priority scoring helper
├── route_safety.py      # Polyline point-to-segment distance & 0–100 corridor safety engine
├── transit_routing.py   # Hyderabad Metro, TSRTC Bus, Hybrid & MMTS routing + hazard checks
├── zones.py             # 6 GHMC municipal circles, keyword + nearest-centroid zone detection
├── admin_auth.py        # Tiered Super Admin & Zonal Admin accounts (salted scrypt hashes)
├── profanity_filter.py  # Multi-language text validation for reports, comments & petitions
├── mailer.py            # SMTP confirmation & status-update email helper
├── config.py            # Environment loader (.env) & Flask configuration
├── init_db.py           # Database initializer & Hyderabad sample data seeder
├── templates/           # Jinja2 HTML views (map, route check, transit, report, track, admin)
└── static/              # CSS, PWA manifest, service worker & uploaded hazard images
```

**Database Schema (`models.py`):**
- `Report` (`reports`): unique `report_id` (e.g. `SR-2026-001`), category, severity (`1–5`), computed `priority_score` / `priority_level`, `lat`/`lng`, GHMC `zone_id`, status lifecycle, and submitter details.
- `StatusHistory` (`status_history`): chronological audit log of municipal admin status transitions.
- `Confirmation` (`confirmations`): citizen corroborations linked to `Report` (prevents duplicate emails and self-confirmation).
- `Petition` & `PetitionSignature` (`petitions`, `petition_signatures`): civic campaigns and verified signatures with per-email uniqueness.

---

## 📡 API Reference (All Endpoints)

### 1. `GET /api/zones`
Returns all 6 GHMC municipal zones with center coordinates and assigned officer contact details.

```bash
curl http://127.0.0.1:5000/api/zones
```
```json
[
  {
    "id": "serilingampally",
    "center_lat": 17.4485,
    "center_lng": 78.375,
    "contact_email": "serilingampally.circle@ghmc.gov.in",
    "keywords": ["hitec", "cyber", "gachibowli", "madhapur", "kondapur"]
  }
]
```

### 2. `GET /api/detect-zone`
Detects the nearest GHMC zone from `lat`/`lng` coordinates or `location` keywords.

```bash
curl "http://127.0.0.1:5000/api/detect-zone?lat=17.4488&lng=78.3831"
```
```json
{
  "id": "serilingampally",
  "center_lat": 17.4485,
  "center_lng": 78.375,
  "contact_email": "serilingampally.circle@ghmc.gov.in"
}
```

### 3. `GET /api/reports`
Returns geo-tagged hazard reports for map rendering. Supports optional `?category=`, `?status=`, and `?priority=` filters.

```bash
curl "http://127.0.0.1:5000/api/reports?category=pothole&priority=High"
```
```json
{
  "total": 3,
  "reports": [
    {
      "id": 13,
      "report_id": "SR-2026-013",
      "category": "pothole",
      "category_label": "Pothole",
      "severity": 5,
      "priority_level": "High",
      "lat": 17.3497,
      "lng": 78.4902,
      "location_name": "Yakutpura Station Road, Old City, Hyderabad",
      "confirmation_count": 2
    }
  ]
}
```

### 4. `GET /api/reports/<report_id>`
Returns full JSON details for a single hazard report (`404` if not found).

```bash
curl http://127.0.0.1:5000/api/reports/SR-2026-001
```
```json
{
  "report": {
    "report_id": "SR-2026-001",
    "category_label": "Pothole",
    "assigned_officer": "Er. K. V. Rao (Superintending Circle Engineer (West))",
    "confirmation_count": 2
  }
}
```

### 5. `GET /api/track/<report_id>`
Returns full report details plus its `status_history` timeline (supports case-insensitive ID, numeric suffix, or email).

```bash
curl http://127.0.0.1:5000/api/track/SR-2026-001
```
```json
{
  "total": 1,
  "report": {
    "report_id": "SR-2026-001",
    "status": "Action in Progress",
    "status_history": [
      { "new_status": "Pending Review", "note": "Report submitted" }
    ]
  },
  "reports": ["..."]
}
```
**Error (`404 Not Found`):**
```json
{
  "error": "Report \"INVALID-ID\" not found."
}
```

### 6. `GET /api/track-by-email` *(alias: `/api/my_reports`)*
Looks up all hazard reports submitted by a citizen's email address.

```bash
curl "http://127.0.0.1:5000/api/track-by-email?email=citizen@example.com"
```
```json
{
  "total": 0,
  "reports": [],
  "report": null
}
```
**Bad Input (`400 Bad Request` when `email` is missing):**
```json
{
  "error": "email parameter is required."
}
```

### 7. `POST /api/confirm/<report_id>`
Adds a community confirmation ("Me Too"), enforces profanity checks and duplicate/self-confirmation rules, and recalculates priority (`201 Created`).

```bash
curl -X POST http://127.0.0.1:5000/api/confirm/SR-2026-001 \
  -H "Content-Type: application/json" \
  -d '{"confirmer_name": "Ananya", "confirmer_email": "ananya@example.com", "comment": "Still flooded near the ramp."}'
```
```json
{
  "success": true,
  "confirmation_count": 3,
  "total_confirmations": 3,
  "priority_level": "High"
}
```
**Bad Input (`400 Bad Request` on missing fields, duplicate email, or profanity) / `404` on unknown ID:**
```json
{
  "error": "Name and email are required."
}
```

### 8. `POST /api/route-safety`
Evaluates active road hazards within `corridor_buffer_m` meters of a route polyline and returns a `0–100` safety score.

```bash
curl -X POST http://127.0.0.1:5000/api/route-safety \
  -H "Content-Type: application/json" \
  -d '{"polyline": [[17.4504, 78.3808], [17.4401, 78.3982], [17.4126, 78.4398]], "corridor_buffer_m": 400}'
```
```json
{
  "safety_score": 10,
  "rating": "High Risk",
  "rating_badge": "High Risk Route Alert",
  "advisory": "Critical road damage and severe hazards detected (5 total)...",
  "hazard_count": 5,
  "route_distance_km": 7.5,
  "corridor_buffer_m": 400.0,
  "hazards": [
    {
      "id": 1,
      "report_id": "SR-2026-001",
      "category": "pothole",
      "category_label": "Pothole",
      "location_name": "Cyber Towers Junction, Hitec City, Hyderabad",
      "distance_from_start_km": 0.0,
      "distance_to_route_m": 0
    }
  ]
}
```

### 9. `POST /api/public-transport`
Computes direct Metro, TSRTC Bus, Hybrid Bus + Metro, and MMTS routes between origin and destination with 500m station-area hazard checks.

```bash
curl -X POST http://127.0.0.1:5000/api/public-transport \
  -H "Content-Type: application/json" \
  -d '{"start_lat": 17.4488, "start_lng": 78.3831, "end_lat": 17.4368, "end_lng": 78.5008}'
```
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
      "stops_count": 14,
      "transfers": 1,
      "polyline": [[17.4488, 78.3831], [17.4429, 78.3895], "..."],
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
**Bad Input (`400 Bad Request` on missing/non-numeric coordinates):**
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

- **No automated test suite yet:** Verification was performed using Flask `test_client()` smoke checks and manual browser/mobile testing; adding a dedicated `pytest` suite is the next priority.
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
