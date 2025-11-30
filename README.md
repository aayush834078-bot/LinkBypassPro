# LinkBypassPro - Starter Repo

This is a starter scaffold for **LinkBypassPro** (sample code & structure).
It includes a minimal Node.js backend (Express) and a minimal React component for the frontend.

**What's included**
- backend/: Express API with a `/api/bypass` endpoint and Puppeteer fallback service (scaffolding)
- frontend/: React component (BypassBox) and minimal package.json
- infra/: docker-compose and migrations.sql
- .env.example

This starter is a foundation — you'll need to install dependencies, configure environment variables,
and expand production-ready features (auth, DB, robust puppeteer pooling, logging, security, etc).

## How to run (development)

### Backend
```bash
cd backend
npm install
# configure environment variables from ../.env.example
node src/server.js
```

### Frontend
This repo contains only a sample component; integrate into your React app or use as reference.

## Files of interest
- backend/src/server.js
- backend/src/routes/bypass.js
- backend/src/services/bypassService.js
- backend/src/services/puppeteerPool.js
- infra/docker-compose.yml
- infra/migrations.sql

