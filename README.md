# Botforge

**Visual Automation & Workflow Platform** for building chatbot flows, content pipelines, and operational support systems.

Dockerized full-stack architecture with production-oriented service composition (Nginx, frontend, backend workers, scheduler).

## 🔗 Quick Links

| Resource | URL |
| --- | --- |
| Live Demo | [https://botforge.io.vn/](https://botforge.io.vn/) |
| Frontend Repo | [https://github.com/lethanhdat-swe/botforge](https://github.com/lethanhdat-swe/botforge) |
| Backend Repo | [https://github.com/lethanhdat-swe/botforge-api](https://github.com/lethanhdat-swe/botforge-api) |

## 🚀 Setup & Deployment

```bash
git clone https://github.com/lethanhdat-swe/botforge.git
cd botforge
cp frontend/.env.example frontend/.env
cp backend/.env.example backend/.env
docker compose --env-file ./frontend/.env -f docker-compose.prod.yml up -d --build
```

## 🛠 Architecture

- `Nginx` as reverse proxy and traffic entrypoint.
- `Frontend` (Next.js) containerized for build and runtime consistency.
- `Backend` API containerized with dedicated worker and scheduler services.
- `Docker Compose` orchestrates the full stack and networking.
