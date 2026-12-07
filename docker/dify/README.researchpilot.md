# Dify Community Edition — ResearchPilot AI Deployment Notes

This directory contains the official Dify Community Edition Docker Compose configuration (`docker-compose.yaml` and supporting `envs/`), kept unmodified for maintainability.

## Host Resource Profile
- **CPU:** AMD Ryzen 5 5500U
- **RAM:** 15.34 GB total
- **Storage Requirement:** Docker Desktop disk image location **must** be set to `D:\DockerData` (drive `C:` has ~3.4 GB free; drive `D:` has ~293 GB free).
- **Docker Compose Compatibility:** Official `.env.example` requires Docker Compose `v2.35.0+`. Verified compatible with installed `Docker Compose v5.6.1`.

## Default Active Services (`COMPOSE_PROFILES=weaviate,postgresql,collaboration`)
- Core: `api`, `api_websocket`, `worker`, `worker_beat`, `web`, `nginx`
- Storage & Cache: `db_postgres`, `redis`, `weaviate`
- Plugins & Sandbox: `plugin_daemon`, `sandbox`, `local_sandbox`, `agent_backend`, `agent_ssrf_proxy`, `ssrf_proxy`, `init_permissions`

## Low-Resource Tuning (`.env.researchpilot.example`)
- `SERVER_WORKER_AMOUNT=1` (reduces Gunicorn worker memory footprint)
- `CELERY_WORKER_AMOUNT=1` (reduces default 4 Celery workers to 1)
- `GUNICORN_TIMEOUT=600` (prevents premature timeouts during local `llama3.2:3b` inference)

## Git Tracking Policy
- `docker/dify/volumes/` and `docker/dify/.env` are excluded via `.gitignore`.
- Never commit database files, vector indices, or generated tokens.
