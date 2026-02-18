# FTGO — Full Stack FastAPI Food Delivery

This repository contains a full-stack example food-delivery system built with FastAPI (Python) microservices and a Vue.js frontend.

**Project layout**
- `backend/`: Python services, docker-compose orchestration, and infra definitions.
	- `backend/gateway/`: FastAPI gateway service and API router (see [backend/gateway/src/main.py](backend/gateway/src/main.py#L1)).
	- `backend/microservices/`: Independent microservices (user, restaurant, order, location, feedback, etc.).
	- `backend/docker-compose.yaml`: convenience compose that builds gateway + microservices (see [backend/docker-compose.yaml](backend/docker-compose.yaml#L1)).
- `ui/`: Vue.js single-page app (see [ui/package.json](ui/package.json#L1)).

Goals
- Demonstrate a microservices architecture with a FastAPI gateway, asynchronous messaging, and a Vue.js frontend.
- Provide local dev experience via Docker and per-service development workflows.

Prerequisites
- Docker & Docker Compose (v2+) for the easiest local run.
- Python 3.10+ for local dev of backend services.
- Node.js 16+ and npm or yarn for the UI.

Quick start (Docker)
1. From repository root, bring up the backend services (gateway + microservices):

```bash
docker-compose -f backend/docker-compose.yaml up --build
```

2. The gateway listens on port `8000` by default (exposed in the compose file).

Run the gateway locally (development)
1. Create and activate a virtual environment.
2. Install dependencies for the gateway (example):

```bash
cd backend/gateway
pip install -r requirements.txt
```

3. Run the gateway with Uvicorn:

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Run the UI (development)
1. Install dependencies and run dev server:

```bash
cd ui
npm install
npm run serve
```

Notes: The `ui` npm scripts use environment-variable syntax common on Unix (`export ...`) which may need adapting on Windows (use `set` or `cross-env`).

Testing
- Many microservices include pytest configuration and unit tests under their `tests/` directories. Run tests per-service:

```bash
cd backend/microservices/user
pytest
```

Configuration
- Services read configuration from environment variables and per-service `.env` files referenced by compose files. See `backend/docker-compose.yaml` for example environment variables and defaults.

Development pointers
- Core gateway initialization is in `backend/gateway/src/main.py` which wires routers, instrumentation, and middleware.
- Each microservice lives under `backend/microservices/<service_name>` and typically provides a `Dockerfile`, `requirements.txt`, and tests.
- Database migrations (where present) use Alembic; check individual services for migration configs.

Contributing
- Open an issue or submit a PR. When adding a new microservice:
	- Add a folder under `backend/microservices/` with a `Dockerfile` and `requirements.txt`.
	- Add build/service entries to `backend/docker-compose.yaml` (if you want compose convenience).

Troubleshooting
- If services fail to start, check logs for missing environment variables and verify dependent infra (Postgres, RabbitMQ, Redis) are running.
- For Windows-specific issues with npm scripts, replace `export VAR=...` with `set VAR=...` or use `cross-env`.

What's next
- I scanned the gateway, the top-level `backend/docker-compose.yaml`, and the UI `package.json` to generate this README. I can expand the README with per-service examples, architecture diagrams, or a step-by-step local development guide — tell me what you'd like next.
