# Hardware and Software Requirements

**Project:** Student Placement Management System  
**Version:** 1.0  
**Audience:** Engineering students and lab instructors

**Related docs:** [Project Layout](project-layout.md) · [Execution & Deployment](execution-deployment-flow.md)

---

## 1. Purpose

List the minimum tools and machine capacity needed to learn and run the full stack locally (Docker Compose) and optionally deploy a teaching production environment.

---

## 2. Student Laptop — Hardware

| Item | Minimum | Recommended |
|------|---------|-------------|
| CPU | Dual-core 64-bit | Quad-core or better |
| RAM | 8 GB | 16 GB |
| Free disk | 20 GB | 40 GB+ |
| Display | 1366×768 | 1920×1080 |
| Network | Broadband for GitHub, package installs, optional cloud deploy | Same |

**OS:** macOS, Windows 10/11 (WSL2 recommended for Docker), or a recent Linux desktop (Ubuntu 22.04+).

Docker Desktop is the heaviest dependency; 8 GB RAM works for Compose with Postgres + API + frontend, but 16 GB is more comfortable.

---

## 3. Software — Local Development

| Software | Version guidance | Why |
|----------|------------------|-----|
| Git | Latest stable | Version control, PRs |
| Node.js | Current LTS (e.g. 20.x) | React + TypeScript frontend |
| npm or pnpm | Bundled / latest | Frontend packages |
| Python | 3.11+ | FastAPI backend |
| pip / venv | Bundled | Isolated Python deps |
| Docker Desktop (or Engine + Compose) | Latest stable | Local Postgres + multi-container run |
| VS Code or Cursor | Latest | Editing, debugging |
| Postman or Insomnia (or Bruno) | Latest | Manual API testing |
| Web browser | Chrome / Firefox / Edge latest | UI testing |

PostgreSQL **as a native install is optional**. Prefer the Postgres service from Docker Compose so every student gets the same database version.

### Optional but useful

| Tool | Why |
|------|-----|
| DBeaver / pgAdmin | Inspect tables and run SQL |
| Python extension / ESLint / Prettier | Consistent code style |
| GitHub CLI (`gh`) | PRs from terminal |

---

## 4. Accounts

| Account | Required? | Purpose |
|---------|-----------|---------|
| GitHub | Yes | Repo, PRs, Actions CI/CD |
| Docker Hub or GHCR | Optional | Push images for deploy demos |
| Vercel / Netlify (or similar) | Optional | Host frontend |
| Render / Railway / cloud VM | Optional | Host backend |
| Managed Postgres provider | Optional | Production database |

Free tiers are enough for teaching demos. Do not put production secrets in the repository.

---

## 5. Classroom / Lab Setup

| Mode | Recommendation |
|------|----------------|
| Individual laptop | Each student runs `docker compose up` locally |
| Shared lab PCs | Pre-install Git, Node LTS, Python 3.11+, Docker Desktop |
| Limited Docker | Backend venv + local Node + one shared Postgres container or campus DB (document connection string via `.env`) |

Instructors should provide a sample `.env.example` (never real secrets) with:

- `DATABASE_URL`
- `JWT_SECRET`
- `CORS_ORIGINS`
- Frontend `VITE_API_URL` (or equivalent)

---

## 6. Teaching Production — Sizing

Keep production small:

| Component | Sizing hint |
|-----------|-------------|
| Frontend host | Static hosting free tier |
| Backend | 512 MB–1 GB RAM instance (PaaS free/hobby or tiny VM) |
| Database | Managed Postgres free/hobby tier (limited connections) |
| Traffic | Classroom demo scale, not enterprise load |

Advanced track (optional later): single EC2/VM running Docker Compose behind HTTPS, or separate containers with a reverse proxy.

---

## 7. Network / Firewall Notes

Students need outbound HTTPS to:

- GitHub
- npm registry / PyPI
- Container registries (if pulling/pushing images)
- Chosen cloud hosts (if deploying)

Campus proxies may require instructor help for Docker Hub pulls.

---

## 8. Accessibility Checklist for Day 1

Before coding sprints start, verify:

- [ ] Git clone works
- [ ] Node and Python versions match course sheet
- [ ] Docker can pull `postgres` image
- [ ] GitHub login and PR permissions work
- [ ] Postman can hit a sample HTTP endpoint (once backend exists)

---

**Next:** [Execution and Deployment Flow](execution-deployment-flow.md)
