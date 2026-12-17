# DSA Problem Tracker

A full-stack Data Structures & Algorithms (DSA) revision tracker with topic organization, revision notes, streak tracking, and automated email reminders.

**Tech Stack**
- **Frontend:** React 18, Vite, Tailwind CSS, TanStack React Query, React Router, Axios, Lucide Icons (served via Nginx in Docker)
- **Backend:** Node.js 20, Express, Prisma ORM, `node-cron`, `nodemailer`
- **Database:** PostgreSQL 15

---

## Features

- **Dashboard (`/`)**: View total problems, solved / revisiting / unsolved counts, daily practice streak, and trigger email reminders manually.
- **Topic Organization (`/topics`, `/topics/:topic`)**: Comes pre-loaded with comprehensive DSA topics (Arrays, Trees, Graphs, DP, Sliding Window, etc.), plus support for adding or deleting custom topics.
- **All Problems (`/problems`)**: Filter problems by topic and status (`unsolved`, `revisiting`, `solved`), track priority (`high`, `medium`, `low`), and store your approach notes and problem link.
- **Revision Notes**: Attach timestamped revision notes to any problem as you revisit it.
- **Automated Email Reminders**:
  - Runs daily at **9:00 AM** via `node-cron`.
  - Finds problems where `status != 'solved'`, `createdAt` is **5+ days ago**, and `reminderSent == false`.
  - Sends a formatted HTML summary email via Gmail and marks `reminderSent = true` + `lastRemindedAt`.
  - Also supports manual triggering anytime via **"Send Reminders Now"** on the Dashboard (`POST /api/reminders/trigger`).

---

## Project Structure

```text
Dsa-tracker/
├── docker-compose.yml        # Runs PostgreSQL, backend, and frontend together
├── .env.example              # Optional environment variables for Docker Compose
├── backend/
│   ├── Dockerfile            # Backend image (pushes Prisma schema on startup)
│   ├── .dockerignore
│   ├── .env.example          # Backend env template for local development
│   ├── prisma/
│   │   └── schema.prisma     # Database models (Problem, RevisionNote, CustomTopic, DeletedTopic)
│   └── src/
│       ├── index.js          # Express app, routes, health check, cron startup
│       ├── routes/           # /api/problems, /api/topics, /api/reminders
│       ├── services/         # Email reminder logic & cron job
│       └── middleware/       # Global error handler
└── frontend/
    ├── Dockerfile            # Multi-stage Vite build + Nginx static server
    ├── nginx.conf            # Proxies /api/* to backend:3001 and handles SPA routing
    ├── .dockerignore
    └── src/                  # React pages, components, hooks, and API client
```

---

## Option 1: Run with Docker (Recommended)

You only need [Docker](https://docs.docker.com/get-docker/) (with Docker Compose) installed. No local Node.js or PostgreSQL setup is required.

### 1. Clone the repository

```bash
git clone https://github.com/Abhinavgupta2025/Dsa-tracker.git
cd Dsa-tracker
```

### 2. *(Optional)* Configure email reminders

The app works out of the box **without** a `.env` file. If you also want daily email reminders, create `.env` in the `Dsa-tracker/` root:

```bash
cp .env.example .env
```

Edit `.env` and fill in your Gmail details (see [Generating a Gmail App Password](#generating-a-gmail-app-password)):

```env
EMAIL_USER=your.gmail@gmail.com
EMAIL_APP_PASSWORD=your-16-char-app-password
MY_EMAIL=recipient@gmail.com
```

### 3. Start the app

```bash
docker compose up --build
```

Wait until all services are healthy, then open:
- **App (Frontend):** http://localhost:5173
- **API (Backend):** http://localhost:3001/api/health
- **PostgreSQL:** `localhost:5432`

On startup, the backend automatically runs `npx prisma db push` to create the database tables, and PostgreSQL data persists in the `pgdata` Docker volume.

### Useful Docker Commands

```bash
# Run in the background (detached mode)
docker compose up -d --build

# View live logs
docker compose logs -f

# Stop containers (keeps database data)
docker compose down

# Stop containers AND wipe database volume
docker compose down -v
```

---

## Option 2: Run Locally (Without Docker)

### Prerequisites
- Node.js 18+
- PostgreSQL 15+ (local install or a single Postgres container)

### 1. Start PostgreSQL

**macOS (Homebrew):**
```bash
brew install postgresql@15
brew services start postgresql@15
createdb dsa_tracker
```

**Or via a single Postgres Docker container:**
```bash
docker run --name dsa-pg \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=dsa_tracker \
  -p 5432:5432 \
  -d postgres:15-alpine
```

### 2. Backend Setup

```bash
cd backend
cp .env.example .env
# Edit backend/.env with your DATABASE_URL (and optional Gmail credentials)
npm install
npx prisma generate
npx prisma db push
npm run dev
```

Backend runs on **http://localhost:3001**.

### 3. Frontend Setup

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs on **http://localhost:5173** (Vite automatically proxies `/api` requests to `http://localhost:3001`).

---

## Generating a Gmail App Password

Gmail requires an App Password instead of your account password when sending via `nodemailer`:

1. Go to your Google Account → **Security**.
2. Enable **2-Step Verification** (required for App Passwords).
3. Search for **App passwords** in the Google Account search bar.
4. Create a new app password (e.g., name it `DSA Tracker`).
5. Copy the 16-character password and set it as `EMAIL_APP_PASSWORD` in your `.env`.

---

## How to Use the App

1. **Add a Problem**: Click **Add Problem** to log a problem's name, URL (e.g., LeetCode/Codeforces link), topic, priority (`high`, `medium`, `low`), status (`unsolved`, `revisiting`, `solved`), and your approach notes.
2. **Browse by Topic**: Open **Topics** in the sidebar to see problem counts per DSA pattern, filter into any topic, or create custom topics.
3. **Update Status & Add Revision Notes**: As you revisit a problem, open it to add timestamped revision notes and update its status to `revisiting` or `solved`.
4. **Track Progress & Reminders**: Check the **Dashboard** for your daily streak and status breakdown, or click **Send Reminders Now** to test reminder emails immediately.

---

## Deploying to Production

### Method A: Deploy Anywhere with Docker Compose (VPS / EC2 / DigitalOcean / Hetzner)

1. Provision a Linux server with Docker and Docker Compose installed.
2. Clone the repo and configure `.env`:
   ```bash
   git clone https://github.com/Abhinavgupta2025/Dsa-tracker.git
   cd Dsa-tracker
   cp .env.example .env
   ```
   Update `.env` with a strong `POSTGRES_PASSWORD` and your Gmail credentials.
3. Start in detached mode:
   ```bash
   docker compose up -d --build
   ```
4. *(Recommended)* Put a reverse proxy (Caddy, Nginx, or Cloudflare Tunnel) in front of port `5173` for HTTPS and a custom domain.

### Method B: Managed Cloud Platforms (Split Deployment)

You can also deploy each layer separately:
- **PostgreSQL:** Neon, Supabase, Railway, or AWS RDS.
- **Backend:** Deploy `backend/` to Railway, Render, or Fly.io.
  - Build command: `npm install && npx prisma generate`
  - Start command: `npx prisma db push --skip-generate && npm start`
  - Env vars: `DATABASE_URL`, `PORT`, `EMAIL_USER`, `EMAIL_APP_PASSWORD`, `MY_EMAIL`
- **Frontend:** Deploy `frontend/` to Vercel, Netlify, or Cloudflare Pages.
  - Build command: `npm run build`
  - Output directory: `dist`
  - Env var: `VITE_API_URL=https://your-backend-domain.com/api`

---

## Environment Variables Reference

| Variable | Required | Default (Docker) | Description |
|---|---|---|---|
| `POSTGRES_USER` | No | `postgres` | PostgreSQL username |
| `POSTGRES_PASSWORD` | No | `postgres` | PostgreSQL password |
| `POSTGRES_DB` | No | `dsa_tracker` | PostgreSQL database name |
| `DATABASE_URL` | Local only | Auto-built in Compose | Full PostgreSQL connection string |
| `PORT` | No | `3001` | Backend Express port |
| `EMAIL_USER` | For reminders | `""` | Gmail sender address |
| `EMAIL_APP_PASSWORD` | For reminders | `""` | 16-char Gmail App Password |
| `MY_EMAIL` | For reminders | `""` | Recipient email for reminders |
| `VITE_API_URL` | Split deploy only | `/api` | Backend API base URL for the frontend |

---

## API Reference

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/health` | Health check (`{ status: "ok", timestamp }`) |
| `GET` | `/api/problems?topic=&status=` | List problems (optional topic & status filters) |
| `GET` | `/api/problems/stats` | Dashboard counts and streak |
| `POST` | `/api/problems` | Create a problem |
| `PUT` | `/api/problems/:id` | Update a problem |
| `DELETE` | `/api/problems/:id` | Delete a problem |
| `GET` | `/api/topics` | List active topics |
| `POST` | `/api/topics` | Add a custom topic |
| `POST` | `/api/reminders/trigger` | Manually trigger reminder email |

---

## Troubleshooting

- **Port `5173`, `3001`, or `5432` already in use:** Stop the conflicting local service (e.g. local Postgres on `5432` or a running Vite dev server on `5173`), or change the host port mapping in `docker-compose.yml`.
- **Database tables missing:** Ensure the backend container started cleanly (`docker compose logs backend`). It runs `npx prisma db push --skip-generate` before starting Express.
- **Email reminders fail to send:** Verify 2-Step Verification is enabled on your Google Account and that `EMAIL_APP_PASSWORD` is a 16-character App Password (not your regular Gmail password).
