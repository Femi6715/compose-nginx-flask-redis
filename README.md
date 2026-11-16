# Flask, Redis and Nginx with Docker Compose

A multi-container application run with Docker Compose. A Python Flask app counts page visits in Redis, and Nginx sits in front of it as a reverse proxy.

## Architecture

```
browser -> Nginx (port 8080) -> Flask app (port 8000) -> Redis
```

| Service | Image | Role |
|---|---|---|
| `nginx` | `nginx:alpine` | Reverse proxy on port 8080; forwards requests to the app and passes the client IP |
| `web` | Built from `web/` (Python 3.11) | Flask app that increments a hit counter in Redis |
| `redis` | `redis:7-alpine` | Key-value store for the counter |

The app finds Redis through the `REDIS_HOST` environment variable, and the services reach each other by name on the Compose network.

## Quick start

```bash
docker compose up --build
```

Open http://localhost:8080 and refresh to watch the counter go up.

Stop it:

```bash
docker compose down
```

## Files

| File | Purpose |
|---|---|
| `docker-compose.yml` | The three services |
| `web/app.py`, `web/Dockerfile`, `web/requirements.txt` | The Flask app and its image |
| `nginx/nginx.conf` | Reverse proxy settings |
