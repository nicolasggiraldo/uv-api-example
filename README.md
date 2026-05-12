# FastAPI Example

This is a simple FastAPI example that demonstrates a health check endpoint and a POST endpoint for a Model Inference.

## Setup

1. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the API

To run the API, execute:
```bash
python main.py
```

The API will be available at `http://localhost:8000`

## Available Endpoints

### Health Check
- **URL**: `/health`
- **Method**: GET
- **Response**: Returns the API status and version

### Model Prediction
- **URL**: `/predict`
- **Method**: POST
- **Body Example**:
```json
{
    "lot_size": 5000,
    "bedrooms": 3
}
```

## API Documentation

Once the API is running, you can access:
- Swagger UI documentation at: `http://localhost:8000/docs`
- ReDoc documentation at: `http://localhost:8000/redoc` 