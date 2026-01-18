# Quick Start Guide

## Prerequisites
- PostgreSQL running with `crop_analytics` database
- Python 3.x with virtual environment
- Node.js and npm

## Running the Application

### Step 1: Start Backend (Terminal 1)
```bash
cd /home/mint/Projects/CropProject
source .venv/bin/activate
uvicorn backend.main:app --reload --port 8000
```

You should see logs like:
```
🚀 FastAPI app initialized
📚 CROP ANALYTICS API - LEARNING VERSION
```

### Step 2: Start Frontend (Terminal 2)
```bash
cd /home/mint/Projects/CropProject/frontend
npm run dev
```

### Step 3: Open Browser
Go to: **http://localhost:5173**

---

## Testing the API Directly

```bash
# Health check
curl http://localhost:8000/

# Get crop dominance data
curl http://localhost:8000/api/dominance

# Get efficiency scores
curl http://localhost:8000/api/efficiency
```

Watch the backend terminal - you'll see detailed logs for each request!
