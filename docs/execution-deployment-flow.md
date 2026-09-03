# Execution and Deployment Flow

**Project:** Student Placement Management System  
**Version:** 1.0

**Related docs:** [BRD](BRD.md) · [Architecture](architecture.md) · [User Stories](user-stories.md) · [Project Layout](project-layout.md) · [Hardware & Software](hardware-software.md)

---

## 1. Learning Objective

Do **not** teach: “Here is the code. Run it.”

Teach the industry path from idea to production verification:

```text
BUSINESS IDEA
      ↓
BRD
      ↓
Architecture
      ↓
User Stories
      ↓
Epic / Tasks
      ↓
Database Design
      ↓
API Design
      ↓
UI Design
      ↓
Git Repository
      ↓
Feature Branch
      ↓
Coding
      ↓
Unit Tests
      ↓
Integration Tests
      ↓
Pull Request
      ↓
Code Review
      ↓
Merge
      ↓
CI Pipeline
      ↓
Build
      ↓
Docker Image
      ↓
Deployment
      ↓
Database Migration
      ↓
Smoke Testing
      ↓
Production
      ↓
Monitoring / Logs
```

One vertical slice — **Student applies for a placement drive** — should travel this entire path once in the course.

---

## 2. Branching Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Always deployable; protected |
| `feature/<short-name>` | One story or task group |

Workflow:

```text
git checkout main
git pull
git checkout -b feature/apply-to-drive
# ... implement + tests ...
git push -u origin HEAD
# open Pull Request → review → CI green → merge
```

**Rules for students**

- No direct commits to `main` (enforce with GitHub branch protection when possible).
- One PR ≈ one coherent story or tightly related tasks.
- PR description links the user story ID (e.g. US-07).

---

## 3. Local Execution Path (Docker Compose)

When application code exists:

```text
Clone repo
    ↓
Copy .env.example → .env
    ↓
docker compose up --build
    ↓
Frontend :3000 (example)
Backend  :8000 (example) + OpenAPI /docs
Postgres :5432
    ↓
alembic upgrade head (or entrypoint runs migrations)
    ↓
Seed demo data
    ↓
Manual smoke: login → profile → apply
```

Developers may also run frontend (`npm run dev`) and backend (`uvicorn`) against Compose-only Postgres for faster UI iteration.

---

## 4. CI Pipeline (GitHub Actions)

Triggered on pull requests and pushes to `main`:

```mermaid
flowchart LR
  trigger[PR_or_Push]
  lint[Lint]
  beTest[Backend_Pytest]
  feTest[Frontend_Vitest]
  build[Build_Images]
  result[Pass_or_Fail_PR_Check]

  trigger --> lint
  lint --> beTest
  lint --> feTest
  beTest --> build
  feTest --> build
  build --> result
```

Suggested jobs:

| Job | Checks |
|-----|--------|
| Lint | Ruff/Black or equivalent; ESLint |
| Backend tests | Pytest (unit + API integration with test DB) |
| Frontend tests | Vitest / React Testing Library |
| Build | Docker build to prove Dockerfile health |

CI must fail the PR if tests fail.

---

## 5. CD Pipeline (Teaching Outline)

On merge to `main` (or manual workflow dispatch):

```mermaid
flowchart TD
  merge[Merge_to_main]
  image[Build_and_Push_Image]
  deployBe[Deploy_Backend]
  migrate[Run_Alembic_upgrade_head]
  deployFe[Deploy_Frontend]
  smoke[Smoke_Tests]
  done[Demo_URL_Ready]

  merge --> image
  image --> deployBe
  deployBe --> migrate
  migrate --> deployFe
  deployFe --> smoke
  smoke --> done
```

Smoke tests (minimal):

1. `GET /health` (or equivalent) returns OK  
2. Login with seed officer/student works  
3. OpenAPI docs reachable  
4. Frontend loads and can call API (CORS OK)

---

## 6. Database Migration in Production

```text
New release includes Alembic revision(s)
        ↓
Deploy application version that understands new schema
        ↓
Run: alembic upgrade head
        ↓
Verify with smoke tests
```

**Teaching rules**

- Never “hand edit” production tables as the primary process.
- Migrations are reviewed in the same PR as model changes.
- Prefer expand → migrate → contract for risky changes later; v1 stays additive when possible.

---

## 7. Rollback (Keep Simple)

If smoke fails after deploy:

1. Redeploy previous known-good image/version.
2. If a migration is not easily reversible, restore DB from pre-deploy snapshot/backup (lab: document that backups matter).
3. Fix forward on a hotfix branch with tests.

Students should practice naming releases and keeping the previous image tag.

---

## 8. Observability in Production

Minimum for the course:

| Signal | Approach |
|--------|----------|
| Logs | Structured application logs (request id, level, message) |
| Errors | Unhandled exceptions logged with stack traces |
| Health | `/health` endpoint for uptime checks |
| Auth failures | Logged without leaking passwords |

Advanced metrics/APM can wait for Phase 2.

---

## 9. Course Roadmap — 10 Phases

| Phase | Name | Outcomes |
|------:|------|----------|
| 1 | Requirement Engineering | BRD, scope, actors, FRs, NFRs, business rules |
| 2 | System Design | Architecture diagrams, request flows, Docker/CI sketches |
| 3 | Agile | Epics, stories, acceptance criteria, tasks, sprint plan, DoD |
| 4 | Database | ERD, tables, constraints, indexes, Alembic plan, seed intent |
| 5 | Development | Repo layout, backend, frontend, auth, business logic, UI |
| 6 | Testing | Unit, integration, API, frontend, negative cases, coverage basics |
| 7 | Git / Team Workflow | Feature branch, commits, PR, review, merge |
| 8 | DevOps | Dockerfile, Compose, env vars, GitHub Actions CI/CD |
| 9 | Production | Migrate, configure, smoke test, logging, simple rollback |
| 10 | Final Project | Production URL, API docs, repo, architecture, test & deploy reports, demo |

**Documentation phase (this repo state):** Phases 1–4 artifacts are captured under `docs/`. Phases 5–10 follow in implementation sprints.

---

## 10. Canonical Vertical Slice Checklist (US-07 Apply)

Use this as a grading rubric for “industry completeness”:

- [ ] Story and acceptance criteria understood  
- [ ] Tasks broken down (migration, service, API, UI, tests)  
- [ ] Alembic migration for applications/history (if not already present)  
- [ ] Service enforces BR-01…BR-03, BR-08  
- [ ] API + RBAC  
- [ ] React Apply action  
- [ ] Unit tests for failure paths + integration happy path  
- [ ] Feature branch + Pull Request + review  
- [ ] CI green  
- [ ] Image builds  
- [ ] Deployed environment migrated  
- [ ] Smoke test apply on deployed stack  

---

## 11. Final Student Deliverable Statement

A student completing this project should be able to say:

> I didn't just develop a web application. I took a business requirement, converted it into user stories and technical tasks, designed the architecture and database, implemented the application, wrote tests, created migrations, used Git and pull requests, containerized the application, built a CI/CD pipeline, deployed it, migrated the production database, and performed production verification.

---

## 12. What Comes After These Docs

1. Scaffold `frontend/` and `backend/` per [project-layout.md](project-layout.md)  
2. Add Compose + Dockerfiles  
3. Implement Sprint 1 (Auth) onward per [user-stories.md](user-stories.md)  
4. Wire GitHub Actions  
5. Deploy teaching production and record the demo URL  

Return to [docs index](README.md) for reading order.
