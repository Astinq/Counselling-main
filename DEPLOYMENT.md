# Deployment Guide — EduForge Counselling Platform (`Counselling-main`)

This guide covers architecture, environment variables, build/start commands, GitHub preparation, and production deployment for **Counselling-main** (Node.js/Express/MongoDB backend + React/Vite frontend).

---

## 1. Architecture Overview

- **Backend (`server/`)**: Node.js + Express + Mongoose (`src/server.js`, `src/app.js`), exposing `/api/auth`, `/api/leads`, and healthcheck `/`.
- **Frontend (`EduForge-Landing/` & `client/`)**: React + Vite + Tailwind CSS v4 (`docker-compose.yml` builds `EduForge-Landing/`).
- **Database**: MongoDB (Atlas or local MongoDB) via `MONGO_URI`.

---

## 2. Environment Variables (`server/.env.example`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `PORT` | No | `5000` | Express server port |
| `NODE_ENV` | Yes in prod | `development` | Set `production` in production |
| `MONGO_URI` | Yes | `mongodb://localhost:27017/EduFordge` | MongoDB connection URI |
| `JWT_SECRET` | Yes in prod | Dev fallback only outside prod | JWT signing secret |

---

## 3. Build & Start Commands

- **Backend:** `cd server && npm install && npm start`
- **Frontend:** `cd EduForge-Landing && npm install && npm run build` (or `cd client && npm install && npm run build`)
- **Docker Compose:** `docker compose up --build` (frontend on port `80`, API on `5000`, MongoDB on `27017`)

---

## 4. GitHub & Cloud Deployment

1. **GitHub:** `.gitignore` excludes `node_modules/`, `dist/`, and `.env*` (except `.env.example`).
   ```bash
   git init && git add . && git commit -m "Prepare Counselling platform for production"
   ```
2. **Render (`render.yaml` included):** Deploy via Blueprint (`counselling-eduforge-api` + `counselling-eduforge-web`), setting `MONGO_URI`.
3. **Vercel (Frontend) + Render/Railway (Backend):** Deploy `EduForge-Landing/` to Vercel (`EduForge-Landing/vercel.json` handles SPA routing) and `server/` to Render/Railway.
