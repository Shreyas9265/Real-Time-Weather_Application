# Real-Time Weather App

I built this project as a full-stack weather application with a React/Vite frontend and a FastAPI backend. The app lets me search for live weather by location, view current conditions, see a 5-day forecast, save weather records, and export saved data as JSON or CSV.

## Project Overview

This project connects a browser-based weather interface to a Python API service. The backend handles geocoding, weather lookups, validation, SQLite persistence, CRUD operations, and export routes. The frontend provides the user interface for searching weather data and displaying the results in a clean, responsive layout.

I completed this as a full-stack submission, covering both Tech Assessment #1 and Tech Assessment #2.

## Features

- Search weather by city, town, ZIP code, landmark, or coordinates
- Use browser geolocation to fetch local weather
- View current temperature, weather condition, humidity, wind speed, and timestamp
- View a 5-day weather forecast
- Validate location input through the Open-Meteo Geocoding API
- Save weather records in SQLite
- Create, read, update, and delete saved weather records through the backend API and frontend CRUD panel
- Enter a location and date range before saving forecast records
- Validate date ranges before create/update operations
- Export saved records as JSON or CSV
- Open a Google Maps link for the resolved location
- Open Maps, Alerts, News, and Travel resources in separate tabs
- Includes PM Accelerator information and my name in the app
- Handle empty searches, invalid locations, API failures, and denied geolocation access

## Tech Stack

- Frontend: React, Vite, JavaScript, CSS
- Backend: FastAPI, SQLAlchemy, SQLite, Pydantic, httpx, Uvicorn
- APIs: Open-Meteo Geocoding API and Open-Meteo Forecast API

## Project Structure

```text
weather-app/
  backend/
    app/
      __init__.py
      main.py
      database.py
      models.py
      schemas.py
      crud.py
      weather_service.py
      export_service.py
    requirements.txt
    .env.example
  frontend/
    src/
      components/
      services/
      App.jsx
      main.jsx
      styles.css
    index.html
    package.json
    package-lock.json
    vite.config.js
    .env.example
  README.md
  .gitignore
```

## Backend Setup

From the project root:

```bash
cd backend
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --host 127.0.0.1 --port 8001
```

The backend runs at:

```text
http://127.0.0.1:8001
```

If port `8001` is blocked on Windows, I can use:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8010
```

Useful backend URLs:

- API home: `http://127.0.0.1:8001/`
- Health check: `http://127.0.0.1:8001/health`
- API console: `http://127.0.0.1:8001/docs`

## Frontend Setup

Open a second terminal from the project root:

```bash
cd frontend
npm install
copy .env.example .env
npm run dev -- --host 127.0.0.1 --port 5173
```

The frontend runs at:

```text
http://127.0.0.1:5173
```

## Environment Variables

Backend `.env`:

```env
DATABASE_URL=sqlite:///./weather.db
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
WEATHER_API_KEY=
```

Frontend `.env`:

```env
VITE_API_BASE_URL=http://127.0.0.1:8001
VITE_WEATHER_API_KEY=
```

If the backend is running on `8010`, I use:

```env
VITE_API_BASE_URL=http://127.0.0.1:8010
VITE_WEATHER_API_KEY=
```

The weather data comes from Open-Meteo, so no API key is required for the current implementation.

## API Endpoints

- `GET /health`
- `GET /api/weather/current?location=`
- `GET /api/weather/forecast?location=`
- `POST /api/weather-records`
- `GET /api/weather-records`
- `GET /api/weather-records/{id}`
- `PUT /api/weather-records/{id}`
- `DELETE /api/weather-records/{id}`
- `GET /api/export/json`
- `GET /api/export/csv`

## Assessment Coverage

- Frontend: React/Vite weather search, current location lookup, 5-day forecast, responsive design, images, animations, hover states, graceful errors, and new-tab external navigation.
- Backend: FastAPI REST API, Open-Meteo geocoding and weather API integration, SQLite persistence, SQLAlchemy models, CRUD routes, location validation, date range validation, and JSON/CSV export.
- Additional API integration: Google Maps, weather alerts, weather news, travel-weather search, and Open-Meteo source links.
- PM Accelerator: I included my name and an informational PM Accelerator section in the application.

## Quick API Test Commands

Run these after starting the backend:

```bash
curl http://127.0.0.1:8001/health
curl "http://127.0.0.1:8001/api/weather/current?location=buffalo"
curl "http://127.0.0.1:8001/api/weather/forecast?location=buffalo"
```

Create a saved weather record:

```bash
curl -X POST http://127.0.0.1:8001/api/weather-records ^
  -H "Content-Type: application/json" ^
  -d "{\"location\":\"buffalo\",\"start_date\":\"2026-06-10\",\"end_date\":\"2026-06-14\"}"
```

Read, update, delete, and export records:

```bash
curl http://127.0.0.1:8001/api/weather-records
curl http://127.0.0.1:8001/api/weather-records/1
curl -X PUT http://127.0.0.1:8001/api/weather-records/1 ^
  -H "Content-Type: application/json" ^
  -d "{\"location\":\"new york\",\"start_date\":\"2026-06-10\",\"end_date\":\"2026-06-14\"}"
curl -X DELETE http://127.0.0.1:8001/api/weather-records/1
curl http://127.0.0.1:8001/api/export/json
curl http://127.0.0.1:8001/api/export/csv
```

## Build Check

To verify the frontend production build:

```bash
cd frontend
npm run build
```

## Push to GitHub

After creating a new empty repository on GitHub, run these commands from the project root:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY-NAME.git
git push -u origin main
```

If the repository already exists locally and has a remote configured:

```bash
git status
git add .
git commit -m "Update weather app"
git push
```

## Create a GitHub Release

After pushing the project to GitHub:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Then open the GitHub repository, go to **Releases**, choose **Draft a new release**, select the `v1.0.0` tag, upload the release zip file, and publish the release.
