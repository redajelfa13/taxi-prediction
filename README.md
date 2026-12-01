# Taxi fare prediction

Web app that takes a CSV of taxi trips, runs it through a small pipeline (ingest, clean, aggregate, plot) and predicts fare from distance, or distance from fare.

FastAPI backend, React frontend, Plotly charts, scikit-learn models.

## Run

```bash
cd backend
pip install -r requirements.txt plotly scikit-learn joblib
uvicorn main:app --reload --port 8000
```

```bash
cd frontend
npm install && npm start
```

## API

| Endpoint | |
|---|---|
| `POST /upload` | upload a CSV |
| `GET /step/{ingest,clean,aggregate,plot}` | run a pipeline step |
| `POST /predict/fare` | `{"trip_distance": 5.2}` |
| `POST /predict/distance` | fare → distance |
