# CivicResolve — AI-Powered Civic Problem Reporting & Management (MERN)

![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)
![Stack: MERN](https://img.shields.io/badge/Stack-MERN-339933.svg)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933.svg)
![React](https://img.shields.io/badge/React-18-61DAFB.svg)
![Vite](https://img.shields.io/badge/Vite-5-646CFF.svg)
[![Live Demo: Vercel](https://img.shields.io/badge/Live%20Demo-Vercel-000000?logo=vercel)](https://civicresolve-virid.vercel.app)

> **Live Deployment (Vercel):** [https://civicresolve-virid.vercel.app](https://civicresolve-virid.vercel.app) · [API Health Check](https://civicresolve-virid.vercel.app/api/health)

A full-stack MERN application (internally scaffolded as `civicai`) for citizens to report civic problems—potholes, garbage, broken streetlights, drainage, water leakage, sanitation, and more—via photo + AI classification, track them through a controlled state-machine workflow, and enable Officers, Field Workers, and Central Administrators to manage resolution end-to-end.

> **Copyright Notice:** Copyright © 2026 **Vedant Khalshinge**. All rights reserved. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for full terms.

---

## Features

- **UI/UX Design — Calm Botanical Civic Minimalism**
  - Frosted glass-style translucent cards over a lush eucalyptus-and-fern botanical background (`client/public/images/eucalyptus-bg.jpg`)
  - Forest-green and leaf-green primary palette (`#234E34`, `#3B7A4D`, `#5E8C62`, `#8FAF8A`), rounded pill controls, and **Times New Roman** typography across all portals, forms, tables, and Chart.js visualizations
  - Lightweight custom SVG icon set (`client/src/components/Icons.jsx`) and responsive mobile navigation drawer
- **Citizen Portal**
  - Register/login and language selection (English, Hindi, and Marathi via `react-i18next`)
  - Personal dashboard and full reporting flow (photo upload or camera capture → GPS detection with an editable Leaflet map → AI analysis confirmation → submit)
  - Complaint tracking with full status timeline
  - Citizen verification of completed work, reopen-with-reason, and star rating + feedback
- **Officer Portal**
  - Department-scoped dashboard with table and map views, filters, and search
  - Complaint review/ownership and **Worker Assignment System**
  - Completion evidence review and department report generator
- **Worker Interface**
  - Task list with instructions, deadlines, and priority indicators
  - Start-work and photo-upload completion workflow
- **Central Administration Portal**
  - System-wide dashboard and interactive complaint map
  - Department performance tracking and Chart.js analytics (trend, category, department volume, priority)
  - Department and staff management (create officer/worker/admin accounts — never selectable during public registration)
- **Backend & Security**
  - Express + Mongoose REST API with JWT authentication and `bcryptjs` hashing
  - Role-based access control (`citizen`, `officer`, `worker`, `admin`) and department-scoping middleware
  - `helmet`, `cors`, `express-mongo-sanitize`, and `express-rate-limit`
  - **Controlled complaint status state machine** (`server/config/constants.js`) enforced server-side with full `ComplaintStatusHistory` and `AuditLog`
  - Cloudinary image storage, pluggable Google Gemini Vision AI classification (with an offline keyword-heuristic fallback when no API key is configured), and GPS-proximity duplicate detection
  - Demo data seed script (`server/scripts/seed.js`)

---

## Complaint Workflow (State Machine)

```text
Submitted → Under Review → Assigned to Officer → Worker Assigned → Work in Progress
  → Work Completed → Verification Pending → (Resolved | Reopened) → Closed
```

Every transition is validated server-side against `STATUS_TRANSITIONS` in `server/config/constants.js` and recorded in `ComplaintStatusHistory` with actor, role, timestamp, and comment. Reopened complaints transition back to `Worker Assigned` or `Work in Progress`.

---

## Project Structure

```text
CivicResolve/
├── .github/
│   ├── ISSUE_TEMPLATE/        Bug report and feature request templates
│   ├── workflows/ci.yml       GitHub Actions CI (client build + server syntax check)
│   └── PULL_REQUEST_TEMPLATE.md
├── client/                    React (Vite + Tailwind CSS) frontend
│   ├── public/images/         Botanical eucalyptus background wallpaper
│   ├── src/
│   │   ├── api/               Axios client with auth interceptor
│   │   ├── components/        Navbar, Icons, StatusBadge, MapView (Leaflet), ComplaintTable, etc.
│   │   ├── context/           AuthContext (JWT session, role-based routing)
│   │   ├── i18n/              react-i18next config + locale JSON files (en/hi/mr)
│   │   └── pages/             Landing, auth, and citizen/officer/worker/admin portals
│   ├── .env.example
│   ├── index.html
│   └── package.json
├── server/                    Express + MongoDB (Mongoose) backend
│   ├── config/                DB connection & shared constants (roles, state machine)
│   ├── controllers/           auth, complaints, departments, staff, notifications, reports
│   ├── middleware/            JWT auth, role/department guards, multer upload, error handler
│   ├── models/                User, Department, Complaint, ComplaintStatusHistory,
│   │                          Notification, Report, AuditLog
│   ├── routes/                Express routers
│   ├── scripts/seed.js        Demo data seeder
│   ├── services/              Cloudinary upload, Gemini AI classification, translation
│   ├── utils/                 Complaint ID generator, JWT helper, geo-distance helper
│   ├── validators/            Placeholder for Zod/Joi request validation schemas
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── CONTRIBUTING.md
├── LICENSE                    All Rights Reserved proprietary license
├── NOTICE                     Copyright & third-party software notice
├── SECURITY.md                Vulnerability reporting & pre-production checklist
└── README.md
```

---

## Getting Started (Local Development)

### Prerequisites
- Node.js 20+ and npm
- MongoDB Atlas cluster (or local MongoDB instance)
- Optional: Google Gemini API key & Cloudinary account

### 1. Backend (`server/`)
```bash
cd server
cp .env.example .env      # fill in MONGO_URI, JWT_SECRET, GEMINI_API_KEY, Cloudinary keys
npm install
npm run seed              # loads demo departments/officers/workers/citizens/complaints
npm run dev               # starts API on http://localhost:5000
```

### 2. Frontend (`client/`)
```bash
cd client
cp .env.example .env
npm install
npm run dev               # starts Vite dev server on http://localhost:5173 (proxies /api → :5000)
```

### Environment Variables

| File | Variable | Description |
| --- | --- | --- |
| `server/.env` | `PORT` | Backend server port (default `5000`) |
| `server/.env` | `NODE_ENV` | `development` or `production` |
| `server/.env` | `CLIENT_URL` | Allowed CORS origin (e.g., `http://localhost:5173`) |
| `server/.env` | `MONGO_URI` | MongoDB connection string |
| `server/.env` | `JWT_SECRET` | Secret key used to sign JWT tokens |
| `server/.env` | `JWT_EXPIRES_IN` | Token expiry (e.g., `7d`) |
| `server/.env` | `GEMINI_API_KEY` | Optional Google Gemini Vision API key |
| `server/.env` | `GEMINI_MODEL` | Gemini model ID (default `gemini-1.5-flash`) |
| `server/.env` | `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `server/.env` | `CLOUDINARY_API_KEY` | Cloudinary API key |
| `server/.env` | `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `client/.env` | `VITE_API_URL` | API base URL (default `http://localhost:5000/api`) |
| `client/.env` | `VITE_MAP_TILE_URL` | Map tile template URL (default OpenStreetMap) |

### External Services
- **MongoDB Atlas**: create a cluster, add a database user, allowlist your IP, and set `MONGO_URI`.
- **Google Gemini**: obtain an API key from [Google AI Studio](https://aistudio.google.com/apikey) and set `GEMINI_API_KEY`. Without it, `server/services/aiService.js` runs a keyword-based fallback classifier for demos.
- **Cloudinary**: create an account and set `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`.
- **Maps**: uses Leaflet + OpenStreetMap tiles by default (no API key required). Swap `VITE_MAP_TILE_URL` to use Mapbox or Google tiles.

---

## Demo Credentials (after `npm run seed`)

| Role | Email | Password |
| --- | --- | --- |
| Admin | `admin@civicai.gov.in` | `Admin@123` |
| Officer (Road Dept) | `officer.road@civicai.gov.in` | `Officer@123` |
| Officer (Waste Dept) | `officer.waste@civicai.gov.in` | `Officer@123` |
| Worker (Road Dept) | `worker.road@civicai.gov.in` | `Worker@123` |
| Worker (Waste Dept) | `worker.waste@civicai.gov.in` | `Worker@123` |
| Citizen | `citizen1@example.com` | `Citizen@123` |
| Citizen | `citizen2@example.com` | `Citizen@123` |

> **Important:** Change or remove all demo accounts before any real deployment.

---

## API Overview

Base path: `/api` (health check at `GET /api/health`)

| Group | Method & Path | Access |
| --- | --- | --- |
| Auth | `POST /api/auth/register`, `POST /api/auth/login` | Public |
| Auth | `GET /api/auth/me`, `PATCH /api/auth/language` | Authenticated |
| Auth | `POST /api/auth/staff` | Admin |
| Complaints | `POST /api/complaints/analyze`, `POST /api/complaints`, `GET /api/complaints/mine` | Citizen |
| Complaints | `POST /api/complaints/:id/verify`, `POST /api/complaints/:id/feedback` | Citizen |
| Complaints | `GET /api/complaints`, `GET /api/complaints/:id` | Role-scoped |
| Complaints | `POST /api/complaints/:id/review`, `/assign-officer`, `/assign-worker`, `/verify-completion` | Officer (same dept) |
| Complaints | `POST /api/complaints/:id/start-work`, `POST /api/complaints/:id/complete` | Worker |
| Departments | `GET /api/departments` | Authenticated |
| Departments | `POST /api/departments`, `PATCH /api/departments/:id`, `DELETE /api/departments/:id` | Admin |
| Staff | `GET /api/staff/workers`, `GET /api/staff/officers` | Officer, Admin |
| Staff | `PATCH /api/staff/:id/active` | Admin |
| Staff | `GET /api/staff/my-tasks` | Worker |
| Notifications | `GET /api/notifications`, `PATCH /api/notifications/:id/read`, `PATCH /api/notifications/read-all` | Authenticated |
| Reports | `POST /api/reports/generate` | Officer |
| Reports | `GET /api/reports` | Officer, Admin |
| Reports | `GET /api/reports/analytics` | Admin |

---

## Production Readiness Roadmap

Before deploying to production, consider completing:
- Automated unit/integration tests and Zod/Joi request validation schemas in `server/validators/`
- Overdue-complaint escalation/alerting jobs (e.g., scheduled cron jobs)
- PDF/CSV export for department reports and a dedicated duplicate-complaint review UI
- Full security hardening (see [SECURITY.md](./SECURITY.md))

---

## Rights & License

**All Rights Reserved.**

Copyright © 2026 **Vedant Khalshinge**.
No part of this repository may be copied, modified, distributed, sublicensed, or used for any commercial or non-commercial purpose without prior written permission from the copyright holder. See [LICENSE](./LICENSE) for full details.