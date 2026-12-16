# FitTent — Technical & Project Documentation

> **A full-stack personal health, fitness, and medication tracking web application built with Flask, Vanilla JavaScript, Chart.js, and PostgreSQL (Neon), deployed on Render.**

---

## Table of Contents

1. [Project Overview & Live Access](#1-project-overview--live-access)
2. [System Architecture & Directory Structure](#2-system-architecture--directory-structure)
3. [Technology Stack](#3-technology-stack)
4. [Application Modules & Features](#4-application-modules--features)
5. [Database Schema (PostgreSQL / Neon)](#5-database-schema-postgresql--neon)
6. [REST API Reference](#6-rest-api-reference)
7. [Deployment Pipeline (Render + Neon + GitHub Actions)](#7-deployment-pipeline-render--neon--github-actions)
8. [Local Development & Utility Scripts](#8-local-development--utility-scripts)

---

## 1. Project Overview & Live Access

**FitTent** is a responsive, multi-page health and wellness web application designed to centralize daily fitness tracking, hydration and sleep monitoring, prescription management with audio/browser alarms, historical trend visualization, and achievement tracking.

- **Repository:** `https://github.com/Devngi/FitTent`
- **Live Production URL:** [https://fittent.onrender.com](https://fittent.onrender.com)

### Demo Account Credentials

On initial database initialization, FitTent automatically seeds a pre-populated demo user with 7 days of sample workout and wellness logs so evaluators can explore the platform immediately without registering:

| Field | Value |
| :--- | :--- |
| **Email** | `demo@fittent.app` |
| **Password** | `Demo@1234` |

Users can also register a new local account or sign in via Google OAuth 2.0.

---

## 2. System Architecture & Directory Structure

FitTent follows a lightweight client–server architecture in which a single **Flask** application serves both the static HTML/CSS/JS frontend and the JSON REST API, backed directly by **Neon PostgreSQL** via raw `psycopg2` queries (no ORM layer).

```mermaid
flowchart LR
    U["User Browser (HTML5 / Vanilla JS / Chart.js)"] -->|HTTPS + Session Cookie| R["Render Web Service (Gunicorn + Flask)"]
    R -->|Static Pages & Assets| U
    R -->|psycopg2 Raw SQL| N["Neon PostgreSQL Database"]
    R <-->|OAuth 2.0 / OIDC| G["Google Identity Provider"]
    GA["GitHub Actions Keep-Alive (Every 10m)"] -->|HTTP Ping| R
```

### Directory Structure

```text
FitTent/
├── .github/
│   └── workflows/
│       └── keepalive.yml           # Scheduled 10-minute Render keep-alive ping
├── backend/
│   ├── server.py                   # Flask app, static file serving, auth & REST API routes
│   ├── database.py                 # PostgreSQL data-access layer (psycopg2) & DB seeding
│   ├── schema.sql                  # PostgreSQL schema (users, logs, prescriptions)
│   └── export_data.py              # Utility to export 30-day SQLite logs to JSON
├── frontend/
│   ├── assets/
│   │   ├── favicon.png             # Application icon
│   │   └── logo.jpg                # Brand logo
│   ├── js/
│   │   ├── api.js                  # API bridge, auth guard, page bootstrap, global alarm checker
│   │   ├── app.js                  # Dashboard, History, Medication, Awards & Settings logic
│   │   ├── charts.js               # Chart.js goal doughnut ring & zoomable trend line charts
│   │   └── prescription_alarm.js   # Prescription CRUD, card rendering & Web Audio alarm loop
│   ├── index.html                  # Main daily activity dashboard
│   ├── login.html                  # Local authentication & Google OAuth entry page
│   ├── history.html                # Interactive trend charts & filterable activity log table
│   ├── medication.html             # Prescription manager, completion checklist & alarm settings
│   ├── awards.html                 # 12-badge achievement & streak tracker
│   ├── settings.html               # Multi-tab user profile, goals, theme, security & data tools
│   └── data.json                   # Optional static JSON dataset fallback for trend charts
├── migrate_db.py                   # Legacy SQLite-to-PostgreSQL data migration utility
├── requirements.txt                # Python package dependencies
├── start.sh                        # Local startup script
├── README.md                       # Repository overview
└── DOCUMENTATION.md                # Full technical documentation
```

---

## 3. Technology Stack

### Backend
- **Python 3.10+ & Flask (`>=3.0.0`)**: Serves static frontend pages and exposes JSON REST endpoints.
- **Flask-CORS (`>=4.0.0`)**: Cross-origin resource sharing with credential support (`supports_credentials=True`).
- **Authlib (`>=1.3.0`) & Requests (`>=2.31.0`)**: OpenID Connect integration for Google OAuth 2.0 login.
- **Werkzeug (`>=3.0.0`)**: Password hashing (`generate_password_hash` / `check_password_hash`) and `ProxyFix` middleware for HTTPS proxy headers on Render.
- **psycopg2-binary (`>=2.9.9`)**: Direct PostgreSQL driver using `RealDictCursor` for dictionary-mapped query results.
- **Gunicorn (`>=21.2.0`)**: Production WSGI HTTP server for Render deployment.

### Database
- **Neon PostgreSQL**: Serverless managed PostgreSQL database storing user accounts, preferences, daily activity logs, and prescriptions.

### Frontend
- **HTML5 & CSS3**: Custom glassmorphism-inspired UI with CSS custom properties supporting instant light/dark theme switching.
- **Vanilla JavaScript (ES6+)**: Modular client scripts (`api.js`, `app.js`, `charts.js`, `prescription_alarm.js`) with zero frontend framework overhead.
- **Bootstrap 5.3.3** (CDN): Responsive grid layout, form controls, alerts, and UI components.
- **Chart.js 4.4.4, Hammer.js 2.0.8 & chartjs-plugin-zoom 2.0.1** (CDN): Animated daily goal ring and zoomable/pannable multi-metric trend line charts.
- **Web Audio API & Browser Notification API**: Synthesized client-side medication alarm chimes and desktop/in-page alerts.

---

## 4. Application Modules & Features

### 4.1 Authentication & Session Security (`login.html`, `server.py`)
- **Local Sign-Up & Sign-In**: Email and password authentication with minimum 8-character validation, real-time client password strength meter, and salted password hashing via Werkzeug.
- **Google OAuth 2.0**: OpenID Connect flow (`/api/auth/google` and `/api/auth/google/callback`) that automatically creates or links a user account by email.
- **Session Management**: Server-side Flask session cookies configured with `HttpOnly`, `SameSite=Lax`, a 30-day permanent lifetime, and `Secure` enforced in production behind Render's HTTPS reverse proxy.
- **Route Protection**: Unauthenticated requests to HTML pages redirect to `/login.html`; unauthenticated API calls return HTTP `401 Unauthorized` via the `@login_required` decorator.

### 4.2 Daily Dashboard (`index.html`)
- **Dynamic Greeting & Motivational Slider**: Time-aware greeting personalized with the user's display name and an auto-rotating quote carousel.
- **Metric Summary Cards**: Real-time cards for **Steps**, **Water Intake**, **Sleep Hours**, **Workout**, and overall **Goal Score (%)** compared against user-configured daily targets.
- **Overall Daily Goal Ring (`renderGoalRing`)**: A 3-segment Chart.js doughnut ring visualizing daily goal completion across Steps, Water, and Sleep.
- **Smart Activity Log Form**: Automatically checks if a log exists for the current UTC date (`YYYY-MM-DD`). If present, pre-fills the form and switches to **Edit Mode** (`PUT /api/logs/<id>`); otherwise creates a new log (`POST /api/logs`). Captures workout type, duration (mins), intensity, notes, daily steps, water intake (L), sleep hours, mood (`1–5`), and energy level (`1–10`).

### 4.3 Activity History & Trend Analytics (`history.html`)
- **Interactive Trend Chart (`charts.js`)**: Plots historical trends across 5 selectable metrics:
  - Daily Steps
  - Sleep Hours
  - Water Intake
  - Workout Duration
  - Mood Score (1–5 scale with emoji ticks)
- **Zoom, Pan & Multi-Metric Tooltips**: Supports mouse-wheel and pinch-to-zoom on the X-axis, drag-to-pan, one-click zoom reset, and rich tooltips summarizing all recorded metrics for each date.
- **Filterable History Table**: Filter logs by start date, end date, and workout type, with inline log deletion (`DELETE /api/logs/<id>`).

### 4.4 Medication & Prescription Manager (`medication.html`)
- **Prescription Cards**: Create and delete prescriptions with medication name, type (`pill`, `liquid`, `injection`, `patch`, `inhaler`), dosage & unit (`mg`, `mcg`, `g`, `ml`, `units`, `IU`), start/end dates, workout timing (`none`, `pre`, `post`, `with_meal`), customizable pill color swatches, pill shapes (`round`, `oval`, `capsule`, `square`, `diamond`), and notes.
- **Multi-Time Alarms**: Assign multiple daily alarm slots (`08:00`, `12:00`, `15:00`, `18:00`, `21:00`) per prescription, checked every 30 seconds by `prescription_alarm.js` with Web Audio tone synthesis (`chime`, `beep`, `melody`) and floating toast notifications.
- **Global Daily Reminder**: A profile-level `reminder_time` checked every 30 seconds across all protected pages via `api.js` using browser notifications and audio chimes.
- **Completion Checklist**: Daily "To Take" / "Taken" tracking and a 7-day adherence summary view.

### 4.5 Awards & Achievements (`awards.html`)
- Evaluates 12 achievement badges client-side against the user's log history and profile state:
  - **7-Day Streak** (`streak7`): 7 consecutive logged days
  - **Hydration Hero** (`hydrationHero`): ≥ 3 L water for 5 consecutive days
  - **Step Master** (`stepMaster`): ≥ 10,000 steps in a day
  - **Sleep Champion** (`sleepChampion`): ≥ 8 hours sleep for 3 consecutive nights
  - **30-Day Warrior** (`warrior30`): 30 consecutive logged days
  - **Gym Rat** (`gymRat`): 20 strength-training workouts logged
  - **Med Compliant** (`medCompliant`): Medication state active with a 7-day logging streak
  - **Early Bird** (`earlyBird`): 5 workouts logged before 7:00 AM
  - **Cardio King** (`cardioKing`): 10 cardio sessions (`Running`, `Cycling`, `HIIT`, `Swimming`)
  - **Mind & Body** (`mindBody`): 10 days with mood rated `Good` (4) or `Amazing` (5)
  - **Calorie Cruncher** (`calorieCruncher`): 14 consecutive logged days
  - **Perfect Week** (`perfectWeek`): 7 consecutive days meeting step, water, and ≥ 7h sleep goals

### 4.6 Settings & Data Management (`settings.html`)
Organized into 7 navigation panels:
1. **Profile**: Display name, date of birth, gender, height (cm), weight (kg), bio.
2. **Goals**: Interactive sliders for daily steps (2,000–20,000), water (1–5 L), sleep (4–12 hrs), and workout days per week (1–7).
3. **Notifications**: Toggles for daily log, medication, hydration nudges, weekly summary, and award alerts.
4. **Appearance**: Instant Light/Dark theme switcher (cached in `sessionStorage` to eliminate page-load flicker and synced to PostgreSQL), language, date format, and measurement units.
5. **Data**: Live aggregate summary from `/api/stats`, full JSON export (`fittent-export-YYYY-MM-DD.json`), and JSON log import.
6. **Security**: Password update (`PATCH /api/auth/password`) with strength meter and session sign-out.
7. **Danger Zone**: Clear all activity logs, clear medication state, or reset all user data.

---

## 5. Database Schema (PostgreSQL / Neon)

The PostgreSQL schema is defined in [`backend/schema.sql`](backend/schema.sql) and initialized automatically on application startup via `db.init_db()` in [`backend/database.py`](backend/database.py).

### 5.1 `users` Table
Stores authentication data, personal profile attributes, daily goals, UI preferences, and notification flags.

| Column | Type | Default / Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY` | Unique user identifier |
| `name` | `TEXT` | `NOT NULL DEFAULT ''` | User display name |
| `email` | `TEXT` | `UNIQUE DEFAULT ''` | User email address (partial unique index `idx_users_email` where non-empty) |
| `age` | `INTEGER` | `NULL` | User age |
| `password_hash` | `TEXT` | `NULL` | Werkzeug-hashed password for local accounts |
| `auth_provider` | `TEXT` | `NOT NULL DEFAULT 'local'` | Auth provider (`local`, `google`, `apple`, `phone`) |
| `provider_id` | `TEXT` | `NULL` | External OAuth subject ID (`sub`) |
| `phone` | `TEXT` | `NULL` | Optional phone number |
| `is_active` | `INTEGER` | `NOT NULL DEFAULT 1` | Account active flag (`1` = active, `0` = deactivated) |
| `goal_steps` | `INTEGER` | `NOT NULL DEFAULT 10000` | Daily step target |
| `goal_water` | `REAL` | `NOT NULL DEFAULT 3.0` | Daily water target (litres) |
| `goal_sleep` | `REAL` | `NOT NULL DEFAULT 8.0` | Daily sleep target (hours) |
| `goal_workout_days` | `INTEGER` | `NOT NULL DEFAULT 4` | Weekly workout days target |
| `theme` | `TEXT` | `NOT NULL DEFAULT 'light'` | UI theme (`light` or `dark`) |
| `language` | `TEXT` | `NOT NULL DEFAULT 'en'` | Preferred language code |
| `date_format` | `TEXT` | `NOT NULL DEFAULT 'DD Mon YYYY'` | Display date format |
| `units` | `TEXT` | `NOT NULL DEFAULT 'metric'` | Measurement system (`metric` or `imperial`) |
| `medications_state` | `TEXT` | `NULL` | Serialized JSON medication checklist state |
| `reminder_time` | `TEXT` | `NULL` | Global daily medication reminder (`HH:MM`) |
| `dob`, `gender`, `height`, `weight`, `bio` | `TEXT` / `REAL` | `NULL` | Extended profile details |
| `n_daily_log`, `n_medication`, `n_hydration`, `n_weekly`, `n_awards` | `INTEGER` | `1` or `0` | Notification preference flags |
| `created_at`, `updated_at` | `TEXT` | UTC ISO timestamp | Audit timestamps |

### 5.2 `logs` Table
Stores daily workout, activity, hydration, sleep, and wellness entries scoped to a user.

| Column | Type | Default / Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY` | Unique log identifier |
| `user_id` | `INTEGER` | `NOT NULL DEFAULT 1`, `FK -> users(id)` | Owner user ID |
| `log_date` | `TEXT` | UTC `YYYY-MM-DD` | Log calendar date |
| `workout_type` | `TEXT` | `NULL` | Workout category/name |
| `workout_duration` | `INTEGER` | `NULL` | Duration in minutes |
| `workout_intensity` | `TEXT` | `NULL` | Intensity (`Low`, `Moderate`, `High`) |
| `workout_notes` | `TEXT` | `NULL` | Optional workout notes |
| `steps` | `INTEGER` | `NULL` | Daily step count |
| `water_intake` | `REAL` | `NULL` | Daily water intake in litres |
| `sleep_hours` | `REAL` | `NULL` | Sleep duration in hours |
| `mood` | `TEXT` | `NULL` | Mood score (`1`–`5`) |
| `energy_level` | `INTEGER` | `NULL` | Energy rating (`1`–`10`) |
| `medications_taken` | `TEXT` | `NULL` | Optional medication log note |
| `created_at` | `TEXT` | UTC ISO timestamp | Creation timestamp |

**Indexes:** `idx_logs_date (log_date)`, `idx_logs_workout (workout_type)`, `idx_logs_user (user_id)`.

### 5.3 `prescriptions` Table
Stores medication prescriptions, schedules, alarm times, and visual pill styling per user.

| Column | Type | Default / Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `SERIAL` | `PRIMARY KEY` | Unique prescription identifier |
| `user_id` | `INTEGER` | `NOT NULL DEFAULT 1`, `FK -> users(id)` | Owner user ID |
| `med_name` | `TEXT` | `NOT NULL` | Medication name |
| `med_type` | `TEXT` | `NOT NULL DEFAULT 'pill'` | Delivery form (`pill`, `liquid`, `injection`, `patch`, `inhaler`) |
| `dosage` | `TEXT` | `NOT NULL DEFAULT ''` | Dosage amount |
| `dosage_unit` | `TEXT` | `NOT NULL DEFAULT 'mg'` | Dosage unit (`mg`, `mcg`, `g`, `ml`, `units`, `IU`) |
| `start_date`, `end_date` | `TEXT` | `NULL` | Regimen date range |
| `workout_intake` | `TEXT` | `DEFAULT 'none'` | Timing relative to workouts (`none`, `pre`, `post`, `with_meal`) |
| `alarm_time` | `TEXT` | `NULL` | Comma-separated alarm times (e.g., `08:00,21:00`) |
| `pill_color` | `TEXT` | `DEFAULT '#0d9488'` | Hex color for card swatch |
| `pill_shape` | `TEXT` | `DEFAULT 'round'` | Shape identifier (`round`, `oval`, `capsule`, `square`, `diamond`) |
| `notes` | `TEXT` | `NULL` | Administration instructions/notes |
| `created_at` | `TEXT` | UTC ISO timestamp | Creation timestamp |

**Index:** `idx_rx_user (user_id)`.

---

## 6. REST API Reference

All `/api/*` endpoints (except `/api/auth/register`, `/api/auth/login`, `/api/auth/logout`, `/api/auth/google`, and `/api/auth/google/callback`) require a valid authenticated session cookie and return `401 Unauthorized` otherwise.

### 6.1 Health & Page Serving

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET`, `HEAD` | `/health` | Public | Lightweight health check returning `200 OK` |
| `GET` | `/` | Session | Redirects to `/login.html` if unauthenticated; otherwise serves `index.html` |
| `GET` | `/<filename>` | Session (HTML) | Serves `login.html` and static assets publicly; protects all other HTML pages |

### 6.2 Authentication

| Method | Endpoint | Auth | Request / Behavior | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | JSON: `email`, `password` (≥ 8 chars), optional `name`. Creates account & starts session. | `201`, `400`, `409` |
| `POST` | `/api/auth/login` | Public | JSON: `email`, `password`. Verifies hash, checks `is_active`, starts session. | `200`, `400`, `401`, `403` |
| `POST` | `/api/auth/logout` | Public | Clears server-side session. | `200` |
| `GET` | `/api/auth/me` | Required | Returns current user object (excluding `password_hash`). | `200`, `401` |
| `PATCH` | `/api/auth/password` | Required | JSON: `current_password`, `new_password` (≥ 8 chars), `confirm_password`. | `200`, `400`, `401` |
| `GET` | `/api/auth/google` | Public | Redirects to Google OAuth 2.0 consent screen. | `302`, `500`, `503` |
| `GET` | `/api/auth/google/callback` | Public | Handles OAuth callback, upserts user, sets session, redirects to `/`. | `302` |

### 6.3 User Profile

| Method | Endpoint | Auth | Description | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/profile` | Required | Returns the logged-in user's profile and preferences (without `password_hash`). | `200`, `401` |
| `POST` | `/api/profile` | Required | Updates allowed profile, goal, theme, notification, and reminder fields. | `200`, `401` |

### 6.4 Activity Logs

| Method | Endpoint | Auth | Query / Body Parameters | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/logs` | Required | Query params: `date_from`, `date_to`, `workout`, `limit` (default `200`), `offset` (default `0`). | `200`, `401` |
| `POST` | `/api/logs` | Required | JSON log payload (`log_date`, `workout_*`, `steps`, `water_intake`, `sleep_hours`, `mood`, `energy_level`, `medications_taken`). Rejects negative `steps`, `water_intake`, or `sleep_hours`. | `201`, `400`, `401`, `500` |
| `PUT` | `/api/logs/<log_id>` | Required | JSON partial/full log update scoped to `current_user_id()`. | `200`, `400`, `401`, `404`, `500` |
| `DELETE` | `/api/logs/<log_id>` | Required | Deletes a log entry owned by the authenticated user. | `200`, `401`, `404` |

### 6.5 Statistics

| Method | Endpoint | Auth | Description | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/stats` | Required | Returns `total_logs`, `avg_steps`, `avg_water`, `avg_sleep`, `top_workout`, and `today` (latest entry for `CURRENT_DATE`). | `200`, `401` |

### 6.6 Prescriptions

| Method | Endpoint | Auth | Description | Responses |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/prescriptions` | Required | Lists all prescriptions for the logged-in user ordered by `created_at DESC`. | `200`, `401` |
| `POST` | `/api/prescriptions` | Required | Creates a new prescription (`med_name` required). | `201`, `400`, `401`, `500` |
| `PUT` | `/api/prescriptions/<rx_id>` | Required | Updates an existing prescription owned by the user. | `200`, `401`, `404`, `500` |
| `DELETE` | `/api/prescriptions/<rx_id>` | Required | Deletes a prescription owned by the user. | `200`, `401`, `404` |

---

## 7. Deployment Pipeline (Render + Neon + GitHub Actions)

FitTent uses an automated **GitHub → Render → Neon PostgreSQL** continuous deployment pipeline paired with a scheduled keep-alive workflow.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub (main)
    participant Render as Render Web Service
    participant Neon as Neon PostgreSQL
    participant Cron as GitHub Actions (Keep-Alive)

    Dev->>GH: Push commits to main
    GH->>Render: Trigger automatic build & deploy
    Render->>Render: pip install -r requirements.txt
    Render->>Render: Start Gunicorn (server:app)
    Render->>Neon: Connect via configured Neon credentials
    Render->>Neon: Run db.init_db() (schema.sql + demo seed)
    loop Every 10 minutes
        Cron->>Render: HTTP ping (https://fittent.onrender.com)
        Render-->>Cron: 200 OK
    end
```

### Step 1: Neon PostgreSQL Setup & Credentials Management
1. Create a project and PostgreSQL database in the **Neon Console**.
2. Copy the PostgreSQL connection credentials (connection string with SSL enabled) provided by Neon for your branch/role.
3. Store the Neon database credentials strictly inside your deployment platform's secure secret/configuration settings — **never commit database credentials, passwords, or connection strings to Git**.
4. No manual table creation is required: on application boot, `backend/database.py` executes `backend/schema.sql`, runs idempotent column checks (`_add_column_if_missing`), synchronizes `SERIAL` sequences, and seeds the demo user (`demo@fittent.app` / `Demo@1234`) if it does not yet exist.

### Step 2: Render Web Service Configuration
1. Create a new **Web Service** on [Render](https://render.com) linked to `https://github.com/Devngi/FitTent` (`main` branch).
2. Configure the build and runtime commands:
   - **Build Command:** `pip install -r requirements.txt`
   - **Start Command:** `gunicorn server:app` (with working/root directory set to `backend/`, or `gunicorn --chdir backend server:app` from repository root)
3. Configure the required production service credentials directly in the **Render Dashboard**:
   - **Neon Database Connection Credentials** (copied from Step 1)
   - **Session Signing Secret** (a cryptographically random hex string for Flask session integrity)
   - **External Service URL & CORS Origin** (provided by Render for your service domain and OAuth callback routing)
   - **Google OAuth Client Credentials** *(optional — required only to enable "Continue with Google")*
4. **HTTPS & Cookie Security**: `server.py` wraps the Flask WSGI app in `ProxyFix(app.wsgi_app, x_proto=1, x_host=1)` so HTTPS requests terminated at Render's load balancer are recognized accurately and session cookies operate with `Secure`, `HttpOnly`, and `SameSite=Lax`.

### Step 3: Automated Keep-Alive Workflow
To prevent free-tier Render instances from spinning down due to inactivity, [`.github/workflows/keepalive.yml`](.github/workflows/keepalive.yml) runs on a 10-minute cron schedule (`*/10 * * * *`) as well as manual `workflow_dispatch`, issuing a `curl` request to `https://fittent.onrender.com`. The backend also exposes a dedicated lightweight `GET`/`HEAD /health` route returning `200 OK`.

---

## 8. Local Development & Utility Scripts

### Prerequisites
- Python 3.10+
- PostgreSQL server (local installation or a development Neon branch)
- Git

### Running Locally
1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/Devngi/FitTent.git
   cd FitTent
   pip install -r requirements.txt
   ```
2. Configure your local runtime credentials (database connection string, session secret, and optional Google OAuth client credentials) securely on your machine outside version control.
3. Start the server using the startup script or directly via Python:
   ```bash
   # Option A: Using startup script (installs requirements & starts backend)
   ./start.sh

   # Option B: Direct launch
   cd backend
   python3 server.py
   ```
4. Open `http://127.0.0.1:5002` in your browser and sign in with the demo account (`demo@fittent.app` / `Demo@1234`) or register a new account.

### Utility Scripts
- **`backend/export_data.py`**: Standalone script using Python's built-in `sqlite3` and `json` modules to export the last 30 days of logs from a local SQLite file (`backend/fittent.db`) into `frontend/data.json`.
  ```bash
  python3 backend/export_data.py
  ```
- **`migrate_db.py`**: One-time migration utility that copies `users`, `logs`, and `prescriptions` records from a legacy local SQLite database (`backend/fittrack.db`) into a target PostgreSQL instance and resets PostgreSQL auto-increment sequences (`users_id_seq`, `logs_id_seq`, `prescriptions_id_seq`). Always supply target connection credentials safely and remove any temporary credentials before committing changes.
