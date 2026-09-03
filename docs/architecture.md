# Architecture Design Document

**Project:** Student Placement Management System  
**Version:** 1.0  
**Architecture style:** Modular monolith with BFF (Backend for Frontend)

**Related docs:** [BRD](BRD.md) · [User Stories](user-stories.md) · [Database Design](database-design.md) · [Execution & Deployment](execution-deployment-flow.md)

---

## 1. Purpose

This document describes the system architecture used for teaching. The domain stays small; the engineering layers stay complete.

```text
React (Browser)
      ↓
BFF / FastAPI
      ↓
Business Logic (Services) + Auth
      ↓
Repository Layer
      ↓
PostgreSQL
```

The React application never talks to the database directly. That separation is the BFF lesson.

---

## 2. Context Diagram

```mermaid
flowchart TB
  student[Student]
  officer[PlacementOfficer]
  recruiter[Recruiter]
  system[StudentPlacementSystem]
  postgres[(PostgreSQL)]

  student --> system
  officer --> system
  recruiter --> system
  system --> postgres
```

External actors interact only with the web application. Persistence is PostgreSQL.

---

## 3. High-Level Architecture

```mermaid
flowchart TB
  browser[Browser_ReactApp]
  bff[BFF_FastAPI]
  services[DomainServices]
  auth[AuthService]
  repo[RepositoryLayer]
  db[(PostgreSQL)]

  browser -->|HTTPS_REST_JSON| bff
  bff --> services
  bff --> auth
  services --> repo
  auth --> repo
  repo --> db
```

| Layer | Responsibility |
|-------|----------------|
| Browser / React | UI, forms, dashboards, call REST APIs |
| BFF / FastAPI | HTTP endpoints, request validation, auth middleware |
| Domain Services | Business rules (eligibility, apply, status updates) |
| Auth Service | Register, login, JWT issue/verify, password hashing |
| Repository | Data access via SQLAlchemy |
| PostgreSQL | Durable storage |

---

## 4. Component Diagram

```mermaid
flowchart LR
  subgraph frontend [Frontend]
    pages[pages]
    components[components]
    feServices[services_API_clients]
    hooks[hooks]
  end

  subgraph backend [Backend_ModularMonolith]
    api[api_routers]
    schemas[schemas_Pydantic]
    svc[services]
    repositories[repositories]
    models[models_SQLAlchemy]
    core[core_config_security]
  end

  db[(PostgreSQL)]

  pages --> components
  pages --> hooks
  hooks --> feServices
  feServices -->|REST| api
  api --> schemas
  api --> svc
  api --> core
  svc --> repositories
  repositories --> models
  models --> db
```

Frontend modules map to screens; backend modules map to layers taught in industry code reviews.

---

## 5. Request / Response Flow

```mermaid
sequenceDiagram
  participant UI as ReactUI
  participant API as FastAPI
  participant Svc as Service
  participant Repo as Repository
  participant DB as PostgreSQL

  UI->>API: HTTP request + JWT
  API->>API: Validate schema and authorize role
  API->>Svc: Call use case
  Svc->>Repo: Read or write
  Repo->>DB: SQL via ORM
  DB-->>Repo: Rows
  Repo-->>Svc: Domain objects
  Svc-->>API: Result or domain error
  API-->>UI: JSON response + status code
```

---

## 6. Authentication Flow (JWT)

```mermaid
sequenceDiagram
  participant User as User
  participant UI as ReactUI
  participant API as AuthAPI
  participant Auth as AuthService
  participant DB as PostgreSQL

  User->>UI: Register or Login
  UI->>API: POST /auth/register or /auth/login
  API->>Auth: Validate credentials
  Auth->>DB: Lookup user / store hashed password
  Auth-->>API: Access token JWT
  API-->>UI: Token + role
  UI->>UI: Store token securely for session

  User->>UI: Protected action
  UI->>API: Request with Authorization Bearer token
  API->>Auth: Verify JWT and role
  Auth-->>API: Principal userId role
  API-->>UI: Authorized response or 401/403
```

**Teaching points**

- Passwords are hashed, never stored in plain text.
- JWT carries identity and role for RBAC.
- Frontend attaches the token; backend enforces authorization.

---

## 7. Student Application Flow

Implements BR-01…BR-03 and BR-08 from the [BRD](BRD.md).

```mermaid
flowchart TD
  start[Student clicks Apply]
  login{Logged in as Student?}
  profile{Profile complete?}
  open{Drive open before deadline?}
  eligible{All eligibility criteria pass?}
  dup{Already applied?}
  create[Create application APPLIED]
  history[Write status history]
  fail[Return clear error]
  ok[Return success]

  start --> login
  login -->|No| fail
  login -->|Yes| profile
  profile -->|No| fail
  profile -->|Yes| open
  open -->|No| fail
  open -->|Yes| eligible
  eligible -->|No| fail
  eligible -->|Yes| dup
  dup -->|Yes| fail
  dup -->|No| create
  create --> history
  history --> ok
```

Eligibility checks (all must pass):

- CGPA ≥ drive minimum CGPA
- Backlogs ≤ drive maximum backlogs
- Branch in eligible branches
- Graduation year matches drive requirement

---

## 8. Placement Officer Flow

```mermaid
flowchart TD
  login[Officer logs in]
  company[Create or select Company]
  drive[Create Placement Drive with eligibility]
  list[View applicants for drive]
  update[Update application status]
  hist[Append application_status_history]
  stats[View placement dashboard stats]

  login --> company
  company --> drive
  drive --> list
  list --> update
  update --> hist
  login --> stats
```

Recruiters follow a subset: view assigned drive → view applicants → update status (no company/drive creation).

---

## 9. Error-Handling Flow

```mermaid
flowchart TD
  req[Incoming request]
  validate{Schema valid?}
  authz{Authenticated and authorized?}
  biz{Business rules pass?}
  persist{DB operation succeeds?}
  ok[200 or 201 JSON]
  badReq[400 Validation error]
  unauth[401 or 403]
  conflict[409 Business conflict]
  server[500 Logged server error]

  req --> validate
  validate -->|No| badReq
  validate -->|Yes| authz
  authz -->|No| unauth
  authz -->|Yes| biz
  biz -->|No| conflict
  biz -->|Yes| persist
  persist -->|No| server
  persist -->|Yes| ok
```

Examples:

| Situation | Typical status |
|-----------|----------------|
| Missing required field | 400 |
| No / invalid token | 401 |
| Student tries to create a drive | 403 |
| Duplicate application | 409 |
| Unexpected DB failure | 500 (logged) |

---

## 10. Docker Architecture (Local / Lab)

```mermaid
flowchart LR
  subgraph compose [docker_compose]
    fe[frontend_container]
    be[backend_container]
    db[(postgres_container)]
  end

  studentDev[Developer_Browser] --> fe
  fe -->|API_URL| be
  be --> db
```

Typical Compose services:

| Service | Image / build | Port (example) |
|---------|---------------|----------------|
| `frontend` | React app image / Vite | 3000 |
| `backend` | FastAPI image | 8000 |
| `db` | Official PostgreSQL | 5432 |

Environment variables (examples): database URL, JWT secret, CORS origins. Secrets never committed to Git.

---

## 11. CI/CD Architecture (GitHub Actions)

```mermaid
flowchart LR
  push[Push or PullRequest]
  lint[Lint]
  test[Unit and Integration Tests]
  build[Build Docker Image]
  pushReg[Push Image to Registry]
  deploy[Deploy to Target]
  migrate[Run Alembic Migrations]
  smoke[Smoke Tests]

  push --> lint --> test --> build --> pushReg --> deploy --> migrate --> smoke
```

**CI (every PR):** lint + tests (+ optional image build).  
**CD (merge to main):** build → push image → deploy → migrate → smoke.

Details of branching and phases: [Execution and Deployment Flow](execution-deployment-flow.md).

---

## 12. Production Deployment Architecture (Teaching Target)

Keep production simple for Version 1:

```mermaid
flowchart TB
  users[Users]
  feHost[Frontend_Host_Vercel_or_similar]
  beHost[Backend_Host_Render_Railway_or_EC2]
  dbHost[(Managed_PostgreSQL)]

  users -->|HTTPS| feHost
  feHost -->|HTTPS_REST| beHost
  beHost --> dbHost
```

| Component | Teaching option |
|-----------|-----------------|
| Frontend | Vercel / Netlify / static host |
| Backend | Render / Railway / small cloud VM |
| Database | Managed PostgreSQL |
| Optional advanced | Docker on EC2 + reverse proxy |

Later advanced track can deepen AWS (EC2, RDS, ECR) without changing the modular monolith.

---

## 13. Layer Mapping to Code (Preview)

Matches [Project Layout](project-layout.md):

| Concern | Location |
|---------|----------|
| HTTP routes | `backend/app/api/` |
| Request/response shapes | `backend/app/schemas/` |
| Business rules | `backend/app/services/` |
| Data access | `backend/app/repositories/` |
| ORM entities | `backend/app/models/` |
| Config / security | `backend/app/core/` |
| UI pages | `frontend/src/pages/` |
| API clients | `frontend/src/services/` |

---

## 14. Design Decisions

| Decision | Choice | Why for teaching |
|----------|--------|------------------|
| Architecture | Modular monolith | Full stack practices without distributed-systems noise |
| API | REST + BFF | Clear frontend/backend boundary |
| Auth | JWT + roles | Industry-standard API security |
| DB | PostgreSQL + Alembic | Real migrations and constraints |
| Containers | Docker Compose | Reproducible local environments |
| CI/CD | GitHub Actions | Common industry pipeline |

---

## 15. Non-Goals for Architecture v1

- Microservices / service mesh
- Event-driven choreography
- Multi-region HA
- Real-time websockets

Those can be Phase 2 topics after students master the modular monolith.

---

**Next:** [User Stories and Tasks](user-stories.md)
