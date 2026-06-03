# Dockerized Python App

A production-ready Flask application containerized with Docker — includes multi-stage build, Docker Compose for local development, health checks, and non-root user setup.

---

## Tools Used

- **Python 3.11 + Flask** — web application
- **Docker** — containerization
- **Docker Compose** — local dev environment
- **Gunicorn** — production WSGI server
- **Nginx** — reverse proxy

## Project Structure

```
dockerized-python-app/
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── tests/
│       └── test_app.py
├── nginx/
│   └── nginx.conf
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
└── .dockerignore
```

## Prerequisites

- Docker installed
- Docker Compose installed

## Setup Instructions

```bash
# 1. Clone the repo
git clone https://github.com/deploydockz/dockerized-python-app
cd dockerized-python-app

# 2. Build and run locally
docker compose up --build

# 3. Test the app
curl http://localhost:8080/health
```

## Dockerfile (Multi-stage)

```dockerfile
# Stage 1 — Build
FROM python:3.11-slim AS builder

WORKDIR /app
COPY app/requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# Stage 2 — Production
FROM python:3.11-slim

# Non-root user for security
RUN useradd --create-home appuser
WORKDIR /home/appuser

COPY --from=builder /root/.local /home/appuser/.local
COPY app/ .

USER appuser

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1

CMD ["python", "-m", "gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

## Docker Compose

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - FLASK_ENV=development
    volumes:
      - ./app:/home/appuser
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - app
```

## Expected Output

```bash
$ curl http://localhost:8080/health
{"status": "healthy", "version": "1.0.0"}

$ docker compose ps
NAME                    STATUS          PORTS
dockerized-app-app-1    Up (healthy)    0.0.0.0:8080->8080/tcp
dockerized-app-nginx-1  Up              0.0.0.0:80->80/tcp
```

## Future Improvements

- Add Redis for caching
- Add PostgreSQL with volume persistence
- Add GitHub Actions CI/CD pipeline
- Push image to Docker Hub / ECR
- Deploy to Kubernetes using manifests
