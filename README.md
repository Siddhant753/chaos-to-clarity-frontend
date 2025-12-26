# Chaos to Clarity – Frontend

Chaos to Clarity is a lightweight, API-driven web interface designed to convert unstructured operational inputs into structured, actionable insights.
This frontend consumes a Django REST backend and provides a clean, single-page experience for submitting data, exploring processed entries, and visualizing analytics.

## Overview
Browser (HTML + JS) -> REST API (Django + DRF) -> Classification Engine + Database

### Tech Stack
- Vanilla HTML
- CSS
- JavaScript

### Hosting
Frontend: https://siddhant753.github.io/chaos-to-clarity-frontend/
Backend API: https://chaos-to-clarity-backend.onrender.com/api


## Features
1. Submit Unstructured Input

Paste logs, issues, or operational notes
Data is classified by the backend into:
    Category
    Severity
    Confidence / tags (if available)

2. Data Explorer

View all previously processed entries
Filter entries by category
Chronological listing with severity indicators

3. Analytics Dashboard

Category-wise distribution of issues
Time-based trend analysis
Designed for quick operational insights

## API Endpoints
| Endpoint      | Method | Purpose                       |
| ------------- | ------ | ----------------------------- |
| /api/input/   | POST   | Submit raw unstructured input |
| /api/entries/ | GET    | Retrieve processed entries    |
| /api/stats/   | GET    | Category-wise counts          |
| /api/trends/  | GET    | Date-wise volume trends       |

## Project Structure
chaos_frontend/
│
├── index.html      # Single-page application
└── README.md       # Documentation

## Local Development

If you want to run the frontend locally for development or testing:

cd chaos_frontend
python -m http.server 5500

Then open: http://localhost:5500

## Future Enhancements
Authentication & user-specific data
Visual charts (Chart.js / D3)
Export data as CSV
Search and severity-based filtering
Frontend deployment with CI/CD

## Important Note (Backend Cold Start)
The backend is deployed on Render (Free Tier). Due to this:
The first request may take 30–60 seconds to respond.
This is expected behavior caused by server cold starts.
Subsequent requests will work normally and faster.
If data does not load immediately, please wait a few seconds and refresh.

## Author
Siddhant Rajdeep Chakre
Electronics & Telecommunication Engineer
