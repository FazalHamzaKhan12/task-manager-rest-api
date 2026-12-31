# Task Manager REST API

A production-style, beginner-friendly REST API built with **Python** and **FastAPI** for practicing **Docker** and **GitHub Actions**.

It uses a clean, thread-safe in-memory store (`app/storage.py`) so you can run, test, lint, and containerize the service locally without needing an external database.

## Project Structure

```text
.
├── app/
│   ├── __init__.py
│   ├── main.py            # FastAPI app and REST endpoints
│   ├── models.py          # Pydantic request/response schemas
│   └── storage.py         # Thread-safe in-memory task store
├── tests/
│   ├── __init__.py
│   └── test_api.py        # pytest unit tests
├── .dockerignore          # Excludes local/dev files from Docker build context
├── .gitignore             # Excludes caches, venvs, and editor files from Git
├── Dockerfile             # Production-style slim image running as non-root user
├── docker-compose.yml     # Local container orchestration
├── pyproject.toml         # Ruff and pytest configuration
├── requirements.txt       # Production runtime dependencies
├── requirements-dev.txt   # Local development, testing, and linting dependencies
└── README.md
```

## API Endpoints

| Method | Path | Description | Success Status |
| --- | --- | --- | --- |
| `GET` | `/` | API welcome message and helpful links | `200 OK` |
| `GET` | `/health` | Health check endpoint for probes | `200 OK` |
| `GET` | `/tasks` | List all tasks | `200 OK` |
| `POST` | `/tasks` | Create a new task | `201 Created` |
| `DELETE` | `/tasks/{task_id}` | Delete a task by ID | `200 OK` (`404` if missing) |

Once running, interactive API documentation is available at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

---

## Local Setup (Without Docker)

### Prerequisites
- Python 3.12+

### 1. Create and activate a virtual environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

Install development dependencies (which also includes `requirements.txt`):
```bash
pip install -r requirements-dev.txt
```

### 3. Run the API locally

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Verify it is running:
```bash
curl http://localhost:8000/health
```

### Example API Calls

Create a task:
```bash
curl -X POST http://localhost:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Build Docker image", "description": "Verify non-root user"}'
```

List tasks:
```bash
curl http://localhost:8000/tasks
```

Delete a task:
```bash
curl -X DELETE http://localhost:8000/tasks/1
```

---

## Testing and Linting

### Run unit tests with pytest

```bash
pytest
```

### Run Ruff linter and format check

```bash
ruff check .
ruff format --check .
```

To auto-fix lint issues or format files locally:
```bash
ruff check --fix .
ruff format .
```

---

## Running with Docker

### Option 1: Docker CLI

Build the image:
```bash
docker build -t task-manager-api:latest .
```

Run the container:
```bash
docker run --rm -p 8000:8000 --name task-manager-api task-manager-api:latest
```

Verify the container runs as a non-root user (`appuser`):
```bash
docker exec task-manager-api whoami
```

### Option 2: Docker Compose

Build and start in the foreground:
```bash
docker compose up --build
```

Run in detached mode (background):
```bash
docker compose up --build -d
```

Stop and remove containers:
```bash
docker compose down
```

---

## Practicing GitHub Actions

No `.github/workflows` files are included in this repository so you can design and write your own CI/CD pipeline from scratch. Typical pipeline stages for this repo include:
1. Checkout code & set up Python 3.12
2. Install `requirements-dev.txt`
3. Run `ruff check .` and `ruff format --check .`
4. Run `pytest`
5. Build the Docker image (`docker build -t task-manager-api .`)
