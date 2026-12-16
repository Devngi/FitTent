<div align="center">
  <img src="frontend/assets/favicon.png" alt="FitTent Logo" width="110" />

  <h1>FitTent</h1>

  <p>
    <strong>A full-stack personal health, fitness, and medication tracking web application.</strong>
  </p>

  <p>
    <a href="https://fittent.onrender.com"><strong>Live Demo</strong></a>
    ·
    <a href="DOCUMENTATION.md"><strong>Full Documentation</strong></a>
    ·
    <a href="#features">Features</a>
    ·
    <a href="#tech-stack">Tech Stack</a>
    ·
    <a href="#deployment-pipeline">Deployment Pipeline</a>
  </p>
</div>

---

## Overview

**FitTent** provides an all-in-one personal health dashboard to log daily workouts, track steps, hydration, sleep, and mood, manage prescriptions with scheduled browser/audio alarms, visualize long-term trends, and unlock achievement badges.

- **Live Website:** [https://fittent.onrender.com](https://fittent.onrender.com)
- **Full Technical Documentation:** [DOCUMENTATION.md](DOCUMENTATION.md)

### Demo Account

Explore the app immediately with the pre-seeded demo account (or create your own / sign in with Google):

- **Email:** `demo@fittent.app`
- **Password:** `Demo@1234`

---

## Features

- **Daily Dashboard:** Real-time metric cards, a 3-goal progress doughnut ring, and smart daily log creation/editing.
- **Activity History & Trends:** Zoomable, pannable Chart.js trend lines across 5 metrics plus a filterable activity table.
- **Medication & Alarm Manager:** Custom prescription cards (type, dosage, pill color/shape, workout timing) with multi-time Web Audio alarms and completion history.
- **Awards & Streaks:** 12 achievement badges tracking consistency, hydration, sleep, steps, and workouts.
- **Settings & Data Tools:** Light/Dark mode, customizable goals, password management, JSON export/import, and account reset controls.
- **Authentication:** Salted password hashing, HttpOnly `SameSite=Lax` sessions, and Google OAuth 2.0 integration.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Bootstrap 5.3, Chart.js 4, Hammer.js, `chartjs-plugin-zoom`
- **Backend:** Python 3.10+, Flask, Flask-CORS, Authlib, Werkzeug (`ProxyFix`), Gunicorn
- **Database:** Neon PostgreSQL (`psycopg2-binary`, raw SQL schema)
- **Deployment & Automation:** Render Web Service + Neon Serverless PostgreSQL + GitHub Actions keep-alive workflow

---

## Deployment Pipeline

FitTent is deployed with an automated **GitHub → Render → Neon PostgreSQL** pipeline:

1. **Database (Neon):** Managed Neon PostgreSQL hosts the `users`, `logs`, and `prescriptions` tables; `backend/database.py` automatically runs `backend/schema.sql`, syncs sequences, and seeds the demo account on startup.
2. **Application Hosting (Render):** Pushes to `main` build dependencies from `requirements.txt` and launch `gunicorn server:app` using database and auth credentials configured securely in the Render dashboard.
3. **Keep-Alive Automation:** [`.github/workflows/keepalive.yml`](.github/workflows/keepalive.yml) pings `https://fittent.onrender.com` every 10 minutes alongside the `/health` endpoint to prevent cold starts.

---

## Quick Start (Local)

```bash
git clone https://github.com/Devngi/FitTent.git
cd FitTent
pip install -r requirements.txt
./start.sh
```

Then open `http://127.0.0.1:5002` in your browser.

For complete architecture diagrams, database schema tables, REST API reference, and deployment pipeline setup, see **[DOCUMENTATION.md](DOCUMENTATION.md)**.
