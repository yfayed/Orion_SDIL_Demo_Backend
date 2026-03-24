# Backend — Hello World FastAPI

A minimal FastAPI application that exposes a greeting endpoint and a health check.

## Requirements

- [uv](https://docs.astral.sh/uv/) (Python package manager)
- Python 3.12+

## Setup

```bash
# Install dependencies and create virtual environment
uv sync
```

## Run

```bash
uv run uvicorn main:app --reload --port 8000
```

The API will be available at <http://localhost:8000>.

## Endpoints

| Method | Path      | Description              |
|--------|-----------|--------------------------|
| GET    | `/`       | Returns a greeting JSON  |
| GET    | `/health` | Health check             |

### Example responses

```json
// GET /
{ "message": "Hello, World!" }

// GET /health
{ "status": "ok" }
```

## Interactive docs

FastAPI provides automatic API documentation at:

- Swagger UI: <http://localhost:8000/docs>
- ReDoc: <http://localhost:8000/redoc>
