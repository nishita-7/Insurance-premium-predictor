# Insurance Premium Category Predictor

An end-to-end ML web app that predicts whether a person's insurance premium 
category will be Low, Medium, or High based on personal details.

## Project Structure
insurance-premium-predictor/
├── backend/          # FastAPI app
├── frontend/         # Streamlit app
├── notebooks/        # Model training notebook
└── docker-compose.yml

## Tech Stack
- Python 3.10
- FastAPI (REST API)
- Streamlit (frontend UI)
- Scikit-learn (ML model)
- Docker + Docker Compose

## How to Run Locally

### Prerequisites
- Docker Desktop installed and running

### Steps
```bash
git clone <your-repo-url>
cd insurance-premium-predictor
docker-compose up --build
```

- Streamlit UI: http://localhost:8501
- FastAPI docs: http://localhost:8000/docs

## API

**POST** `/predict`

Request body:
```json
{
  "age": 30,
  "weight": 70.0,
  "height": 1.75,
  "income_lpa": 10.0,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "private_job"
}
```

Response:
```json
{
  "predicted_category": "Low",
  "confidence": 0.47,
  "class_probabilities": {
    "High": 0.08,
    "Low": 0.47,
    "Medium": 0.45
  }
}
```

## Model
- Algorithm: Random Forest
- Target: Insurance premium category (Low / Medium / High)
- Training notebook: `notebooks/model_training.ipynb`