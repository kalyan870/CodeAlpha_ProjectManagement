# CodeAlpha Project Management

<!-- live-demo:start -->
[![Live Demo](https://img.shields.io/badge/LIVE_DEMO-Open_App-087F6D?style=for-the-badge)](https://ca-project-mgmt.vercel.app/login)

🌐 **Live App:** [https://ca-project-mgmt.vercel.app/login](https://ca-project-mgmt.vercel.app/login)

<!-- live-demo:end -->


[![GitHub repository](https://img.shields.io/static/v1?label=GitHub&message=kalyan870%2FCodeAlpha_ProjectManagement&color=181717&style=flat-square&logo=github)](https://github.com/kalyan870/CodeAlpha_ProjectManagement) [![Primary language](https://img.shields.io/badge/Primary%20language-Dockerfile-2563eb?style=flat-square)](https://github.com/kalyan870/CodeAlpha_ProjectManagement) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://ca-project-mgmt.vercel.app/login)

<p align="center"><strong>A project and task-management prototype with a FastAPI backend, team membership, tasks, and comments.</strong></p>
**Live link:** [https://ca-project-mgmt.vercel.app/login](https://ca-project-mgmt.vercel.app/login)

<p align="center">Python · FastAPI · Clerk · Neon Postgres · HTML/CSS/JavaScript</p>

## Live preview

![Live screenshot of CodeAlpha Project Management](docs/screenshots/live-preview.png)

[Open the live app →](https://ca-project-mgmt.vercel.app/login)

## Project overview

Clerk authenticates users, while Neon stores projects, memberships, tasks, and comments. The interface supports private projects, shared team access, task status, priority, assignees, and comments. The repository includes a browser UI, screenshots, and a recorded demo.

## Architecture

![CodeAlpha_ProjectManagement architecture map](docs/images/codealpha-projectmanagement-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/codealpha-projectmanagement-architecture.svg)


```mermaid
flowchart LR
  U[Team member] --> F[Browser interface]
  F --> A[FastAPI service]
  A --> C[Verify Clerk session on server]
  C --> R[Project, membership, task, comment routes]
  R --> D[(Neon Postgres)]
  D --> R --> F
```

## Configure and run

Install `backend/requirements.txt`, copy `backend/.env.example` into the server environment, configure Clerk and Neon, and apply `backend/migrations/0001_clerk_neon.sql` to Neon before startup. Keep `CLERK_SECRET_KEY`, optional `CLERK_JWT_KEY`, and `DATABASE_URL` server-side. The public publishable Clerk key is returned by `/api/public-config` for the browser. Set exact origins in `CORS_ORIGINS` and `CLERK_AUTHORIZED_PARTIES`.

Build the container from the repository root with `docker build -f backend/Dockerfile -t codealpha-project-management .`; it exposes port `7860`. Local tests may use SQLite; production uses Neon.

Protected API routes validate Clerk session tokens on the server and check project membership before reading or changing project data. No R2 bucket is added because this project has no file upload or generated-media workflow.

Run backend tests with `python -m pip install -r backend/requirements-dev.txt` and `python -m pytest -q backend/tests`.

## Project media

- [Recorded demo](httpsca-project-mgmt.vercel.applogin.mp4)
- [Authentication and project workflow diagram](httpsca-project-mgmt.vercel.applogin.png)

![ProjectHub dashboard with two seeded demo projects and task progress](docs/screenshots/projecthub-dashboard.webp)

## Project structure

- `backend/app/main.py` — FastAPI routes
- `backend/app/auth.py` — Clerk session verification
- `backend/app/database.py` — SQLAlchemy engine and local SQLite test setup
- `backend/migrations/0001_clerk_neon.sql` — Neon schema and indexes
- `backend/requirements.txt` — Python dependencies
- `backend/Dockerfile` — container recipe
- `frontend/index.html` — browser interface
