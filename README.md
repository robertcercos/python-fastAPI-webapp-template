# Web App Template

Minimal modular web app template using FastAPI.

## Setup

```bash
pip install -r requirements.txt
```

## Run

```bash
uvicorn main:app --reload
```

## Structure

```
├── main.py              # FastAPI app entry point
├── requirements.txt     # Python dependencies
├── app/
│   ├── routers/        # API route modules
│   ├── models/         # Pydantic models
│   └── services/       # Business logic
└── README.md
``` 