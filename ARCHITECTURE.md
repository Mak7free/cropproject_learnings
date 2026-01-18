# CropProject - Architecture & Learning Guide

## Project Structure (Tree Diagram)

```
CropProject/
├── database/                    # 🗄️ DATABASE LAYER
│   └── schema.sql               # SQL schema defining tables
│
├── scripts/                     # 🔧 DATA UTILITIES
│   └── seed_db.py               # Python script to load CSV → PostgreSQL
│
├── backend/                     # ⚙️ BACKEND (API) LAYER
│   └── main.py                  # FastAPI server with REST endpoints
│
├── frontend/                    # 🖥️ FRONTEND (UI) LAYER
│   ├── src/
│   │   ├── components/          # Reusable UI pieces
│   │   │   ├── Sidebar.jsx      # Navigation sidebar
│   │   │   ├── Layout.jsx       # Page wrapper
│   │   │   └── ChartContainer.jsx
│   │   ├── pages/               # Individual pages
│   │   │   ├── Home.jsx
│   │   │   ├── DominancePage.jsx
│   │   │   ├── EfficiencyPage.jsx
│   │   │   ├── VolatilityPage.jsx
│   │   │   └── ProductionPage.jsx
│   │   ├── App.jsx              # Main app with routing
│   │   └── main.jsx             # Entry point
│   └── package.json
│
├── area_production_yield_data_clean.csv  # Raw data file
└── .venv/                       # Python virtual environment
```

---

## Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           USER'S BROWSER                                    │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  React Frontend (http://localhost:5173)                              │   │
│  │                                                                      │   │
│  │   1. User clicks "Crop Dominance" in sidebar                        │   │
│  │   2. React Router loads DominancePage.jsx                           │   │
│  │   3. useEffect() triggtriggersers axios.get('/api/dominance')               │   │
│  └──────────────────────────────┬──────────────────────────────────────┘   │
└─────────────────────────────────┼───────────────────────────────────────────┘
                                  │
                                  │ HTTP GET Request
                                  │ (axios → fetch)
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FastAPI Backend (http://localhost:8000)                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  backend/main.py                                                     │   │
│  │                                                                      │   │
│  │   4. @app.get("/api/dominance") receives request                    │   │
│  │   5. get_db_connection() connects to PostgreSQL                     │   │
│  │   6. SQL query executed via psycopg2                                │   │
│  │   7. Results transformed to JSON                                    │   │
│  │   8. JSON response sent back                                        │   │
│  └──────────────────────────────┬──────────────────────────────────────┘   │
└─────────────────────────────────┼───────────────────────────────────────────┘
                                  │
                                  │ SQL Query
                                  │ (psycopg2 driver)
                                  ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PostgreSQL Database (localhost:5432)                     │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  Database: crop_analytics                                            │   │
│  │                                                                      │   │
│  │  Tables:                                                             │   │
│  │   ├── states (id, name)                                             │   │
│  │   ├── districts (id, state_id, name)                                │   │
│  │   ├── crops (id, name)                                              │   │
│  │   └── crop_statistics (district_id, crop_id, year, area, prod, yld) │   │
│  │                                                                      │   │
│  │   9. Query joins tables, aggregates by year                         │   │
│  │  10. Returns result set to backend                                  │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Step-by-Step Request Flow

| Step | Layer    | What Happens                                      |
|------|----------|---------------------------------------------------|
| 1    | Frontend | User navigates to `/dominance` page               |
| 2    | Frontend | React component mounts, `useEffect()` runs        |
| 3    | Frontend | `axios.get('http://localhost:8000/api/dominance')`|
| 4    | Backend  | FastAPI route `/api/dominance` handles request    |
| 5    | Backend  | Opens PostgreSQL connection via `psycopg2`        |
| 6    | Database | SQL query aggregates crop areas by year           |
| 7    | Database | Returns rows to backend                           |
| 8    | Backend  | Transforms rows to JSON, sends HTTP response      |
| 9    | Frontend | `setData(response.data)` updates React state      |
| 10   | Frontend | Plotly.js renders the chart with new data         |

---

## Key Technologies

| Layer      | Technology   | Purpose                          |
|------------|--------------|----------------------------------|
| Frontend   | React        | UI components & state management |
| Frontend   | Vite         | Fast dev server & bundler        |
| Frontend   | Plotly.js    | Interactive charts               |
| Frontend   | Tailwind CSS | Styling                          |
| Backend    | FastAPI      | REST API framework (Python)      |
| Backend    | psycopg2     | PostgreSQL driver                |
| Database   | PostgreSQL   | Relational data storage          |

---

## How to Run

```bash
# Terminal 1: Backend
cd /home/mint/Projects/CropProject
source .venv/bin/activate
uvicorn backend.main:app --reload --port 8000

# Terminal 2: Frontend
cd /home/mint/Projects/CropProject/frontend
npm run dev
```

Then open: **http://localhost:5173**
