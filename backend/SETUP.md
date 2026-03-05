# Backend Setup Guide

## Prerequisites

- Python 3.11+
- PostgreSQL 18
- Redis 7
- Node.js 18+ (for frontend)

## Installation

### 1. Install Python Dependencies

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure Environment

```bash
cp .env.example .env
# Edit .env file with your settings
```

### 3. Initialize Database

```bash
# Start PostgreSQL
docker run -d --name postgres \
  -e POSTGRES_PASSWORD=your_password \
  -e POSTGRES_DB=ai_novel_studio \
  -p 5432:5432 \
  postgres:18-alpine

# Run migration
python -m alembic upgrade head
```

### 4. Start Services

```bash
# Start Redis
docker run -d --name redis \
  -p 6379:6379 \
  redis:7-alpine

# Start FastAPI app
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

## API Documentation

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## Environment Variables

```bash
# Database
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/ai_novel_studio

# Redis
REDIS_URL=redis://localhost:6379/0

# JWT
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# AI Services
OPENAI_API_KEY=your_openai_key
GEMINI_API_KEY=your_gemini_key
ANTHROPIC_API_KEY=your_anthropic_key

# Application
APP_NAME=AI Novel Studio Pro
DEBUG=false
```

## Docker Deployment

```bash
docker-compose up -d
```

## Development

```bash
# Run tests
pytest

# Run linter
ruff check .

# Format code
ruff format .
```

## Monitoring

```bash
# Health check
curl http://localhost:8000/health

# Check database connection
curl http://localhost:8000/api/health/database
```
