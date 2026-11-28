# 🚀 RAIL-PULSE Free Hackathon Deployment Guide

This guide explains how to deploy **RAIL-PULSE** to the public internet **100% free with zero cloud bills**, with HTTPS and live WebSockets enabled for hackathon jury evaluation.

---

## 🏆 Recommended 100% Free Deployment Options

| Method | Platform | Cost | Sleep Behavior | Setup Time | Public URL |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Option 1 (Easiest)** | **Render.com** | **$0.00** | Sleeps after 15m inactivity (30s wake on first click) | 3 mins | `https://rail-pulse.onrender.com` |
| **Option 2 (No Sleep)** | **Koyeb.com** | **$0.00** | **Always active** (0s wake time, no spin-down) | 3 mins | `https://rail-pulse-<org>.koyeb.app` |
| **Option 3 (Instant Live)** | **Pinggy / Tunnel** | **$0.00** | Runs directly on your Mac Docker stack | 10 secs | `https://<subdomain>.a.pinggy.link` |

---

## Option 1: Render.com One-Click Blueprint (Recommended)

Render connects directly to your GitHub repository and uses our pre-configured `render.yaml` to deploy the Docker container with automatic HTTPS and WebSocket support.

### Step 1: Sign In
1. Go to **[https://render.com](https://render.com)**.
2. Sign in with your GitHub account (**rohit-jain-546**).

### Step 2: Deploy Blueprint
1. Click the **"New +"** button in the top right.
2. Select **"Blueprint"**.
3. Select your repository: **`rohit-jain-546/Rail-pulse`** (branch: `main`).
4. Render will automatically read `render.yaml` and configure:
   - Service name: `rail-pulse`
   - Runtime: `Docker` (Dockerfile)
   - Plan: `Free`
   - Region: `Singapore` (or Frankfurt / Oregon)
5. Click **"Apply"**.

### Step 3: Access Live App
- Within 2–3 minutes, the build will finish.
- Your application will be live at: **`https://rail-pulse.onrender.com`**
- Both the **compiled React 19 UI**, **REST APIs (`/api/v1`)**, and **WebSocket telemetry stream (`/ws/stream`)** are served simultaneously with zero CORS issues!

> [!NOTE]
> RAIL-PULSE is engineered with zero-dependency in-memory resilience (`LocalTopologyFallback` and circuit-breaker state store). It runs at 100% functionality on Render without needing external database servers.

---

## Option 2: Koyeb (Always Active, 0s Delay)

If you don't want your app to go to sleep when idle:

1. Go to **[https://www.koyeb.com](https://www.koyeb.com)** and sign in with GitHub.
2. Click **"Create App"**.
3. Choose **GitHub** as the deployment method and select **`rohit-jain-546/Rail-pulse`**.
4. Select **Dockerfile** as the build method.
5. In **Environment Variables**, add:
   - `ENVIRONMENT` = `production`
   - `MAPBOX_ACCESS_TOKEN` = `your_mapbox_token_here` (Optional; app automatically defaults to OpenStreetMap/OpenFreeMap if unset)
6. Choose the **Free Eco Instance** (Nano: 512MB RAM, 0.1 vCPU).
7. Click **"Deploy"**.
8. Your app will be live at `https://rail-pulse-<your-user>.koyeb.app` and will remain awake continuously!

---

## Option 3: Instant Live Hackathon Jury Link (10-Second Setup)

If you are at the hackathon venue and presenting to the jury right from your laptop, you can expose your local running Docker containers to a secure public HTTPS URL instantly:

### Using Pinggy (Free, Zero Install)
In a new terminal window on your machine, run:
```bash
ssh -p 443 -R0:localhost:8000 a.pinggy.io
```
- Pinggy will instantly print a public HTTPS link (e.g. `https://random-name.a.pinggy.link`).
- Open this URL on your phone or give it to the jury.
- All WebSockets, MapLibre 60 FPS radar, PostGIS database, and Redis state run live from your laptop at maximum performance!

### Using Localtunnel (Free)
```bash
npx localtunnel --port 8000
```
- Gives an instant `https://<name>.loca.lt` URL.

---

## (Optional) Free Persistent PostgreSQL + PostGIS via Supabase

If you want a free persistent cloud database rather than the local in-memory fallback:

1. Sign up for free at **[https://supabase.com](https://supabase.com)**.
2. Create a new project (select Singapore or closest region).
3. PostGIS is already enabled by default in Supabase!
4. Go to **Project Settings** -> **Database** -> **Connection string** (URI).
5. Copy the connection URI and prefix it with `postgresql+asyncpg://`:
   ```
   postgresql+asyncpg://postgres.[REF]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:6543/postgres
   ```
6. Add this string as `DATABASE_URL` in Render or Koyeb environment variables.
7. Run `python scripts/seed_database.py` once to seed all corridor stations and track blocks into Supabase.
