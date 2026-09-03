# User Stories and Tasks

**Project:** Student Placement Management System  
**Version:** 1.0  
**Derived from:** [BRD](BRD.md) · Supported by: [Architecture](architecture.md) · [Database Design](database-design.md)

---

## 1. Agile Structure

```text
Epic
  ↓
User Story
  ↓
Acceptance Criteria
  ↓
Tasks
  ↓
Definition of Done
```

This document teaches how a BRD becomes backlog items engineers can implement and test.

---

## 2. Definition of Done (DoD)

A story is **Done** only when:

- [ ] Code merged via Pull Request (not directly to `main`)
- [ ] Acceptance criteria satisfied
- [ ] Unit and/or integration tests added for new logic
- [ ] API (if any) documented or reflected in OpenAPI
- [ ] Database changes applied via Alembic migration (if schema changed)
- [ ] Role-based access enforced where required
- [ ] Lint / CI checks pass
- [ ] Smoke-checked in local Docker Compose (for vertical slices)

---

## 3. Epics Overview

| Epic ID | Epic | Primary actors |
|---------|------|----------------|
| E1 | Authentication & Authorization | All |
| E2 | Student Profile | Student |
| E3 | Company Management | Placement Officer |
| E4 | Placement Drives & Eligibility | Placement Officer, Student |
| E5 | Applications & Status | Student, Officer, Recruiter |
| E6 | Placement Dashboard | Placement Officer |

---

## 4. Epic E1 — Authentication & Authorization

### US-01: Register

**As a** new user,  
**I want** to register with email, password, and role,  
**so that** I can access the system with the correct permissions.

**Acceptance criteria**

- Given valid registration data, when I submit, then an account is created with a hashed password.
- Given a duplicate email, when I register, then I receive a clear error (409/400).
- Given an invalid role, when I register, then registration is rejected.
- Student self-registration is allowed; Officer/Recruiter may be seeded or admin-created for teaching simplicity.

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-01.1 | Create `users` model and Alembic migration | Migration / Model |
| T-01.2 | Implement password hashing utility | Core |
| T-01.3 | Implement `POST /auth/register` | API / Service / Repo |
| T-01.4 | Add register form UI | Frontend |
| T-01.5 | Unit tests for hashing and duplicate email | Tests |

### US-02: Login / Logout

**As a** registered user,  
**I want** to log in and receive a JWT, and log out on the client,  
**so that** I can call protected APIs securely.

**Acceptance criteria**

- Given correct credentials, when I login, then I receive a JWT and my role.
- Given wrong password, when I login, then I receive 401.
- Given a valid JWT, when I call a protected route, then access is allowed according to role.
- Logout clears client-stored token (stateless JWT).

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-02.1 | Implement `POST /auth/login` issuing JWT | API / Auth Service |
| T-02.2 | Add auth dependency / middleware | Core / API |
| T-02.3 | Login page + token storage | Frontend |
| T-02.4 | Route guards by role | Frontend |
| T-02.5 | Tests for login success/failure and protected route | Tests |

---

## 5. Epic E2 — Student Profile

### US-03: Create and update student profile

**As a** Student,  
**I want** to create and update my placement profile,  
**so that** I can become eligible to apply for drives.

**Acceptance criteria**

- Given I am logged in as Student, when I save profile fields (name, phone, roll number, department, graduation year, CGPA, 10th %, 12th %, backlogs, resume, skills), then the profile is stored.
- Roll number is unique.
- Incomplete profile is marked incomplete (BR-08).
- I cannot edit another student’s profile.

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-03.1 | Create `students` and `skills` (+ link) schema | Migration / Model |
| T-03.2 | Profile create/update service + APIs | API / Service / Repo |
| T-03.3 | Profile form UI with validation | Frontend |
| T-03.4 | Tests for uniqueness and ownership | Tests |

---

## 6. Epic E3 — Company Management

### US-04: Create company

**As a** Placement Officer,  
**I want** to add a company,  
**so that** I can attach placement drives to it.

**Acceptance criteria**

- Given I am an Officer, when I submit company details, then the company is created (BR-07 prerequisite).
- Given I am a Student or Recruiter, when I try to create a company, then I receive 403.
- Company list is visible to Officers (and as needed for drive context).

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-04.1 | Create `companies` table migration | Migration |
| T-04.2 | CRUD (create/list) APIs with Officer RBAC | API / Service |
| T-04.3 | Company form + list UI | Frontend |
| T-04.4 | Authorization tests | Tests |

---

## 7. Epic E4 — Placement Drives & Eligibility

### US-05: Create placement drive

**As a** Placement Officer,  
**I want** to create a drive with job details and eligibility criteria,  
**so that** only suitable students can apply.

**Acceptance criteria**

- Drive must reference an existing company (BR-07).
- Only Officers can create drives (BR-04).
- Eligibility fields include min CGPA, max backlogs, eligible branches, graduation year, deadline.

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-05.1 | Create `placement_drives` migration | Migration |
| T-05.2 | Create drive API + validation | API / Service |
| T-05.3 | Drive create UI | Frontend |
| T-05.4 | Tests for BR-04 and BR-07 | Tests |

### US-06: View eligible drives

**As a** Student,  
**I want** to see only drives I am eligible for and that are still open,  
**so that** I apply only where I qualify.

**Acceptance criteria**

- Given my completed profile, when I open drives, then only eligible + open drives are listed.
- Given incomplete profile, when I open drives, then I am prompted to complete profile (BR-08).
- Closed (past deadline) drives are not actionable for Apply.

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-06.1 | Eligibility evaluation service | Service |
| T-06.2 | `GET /drives/eligible` for current student | API |
| T-06.3 | Eligible drives list UI | Frontend |
| T-06.4 | Unit tests for eligibility matrix | Tests |

---

## 8. Epic E5 — Applications & Status

### US-07: Apply for a placement drive *(canonical teaching vertical slice)*

**As a** Student,  
**I want** to apply for an eligible open drive once,  
**so that** my candidature is recorded for the company process.

**Acceptance criteria**

- Given I am logged in, profile complete, drive open, eligible, and I have not applied, when I click Apply, then an application with status `APPLIED` is created and history is written.
- Given I already applied, when I apply again, then the system rejects with conflict (BR-01).
- Given deadline passed, when I apply, then the system rejects (BR-02).
- Given I fail eligibility, when I apply, then the system rejects (BR-03).
- Given incomplete profile, when I apply, then the system rejects (BR-08).
- Students cannot set status themselves (BR-06).

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-07.1 | Create `applications` + `application_status_history` | Migration |
| T-07.2 | Unique constraint `(student_id, drive_id)` | Database |
| T-07.3 | Apply use case in service (all business checks) | Service |
| T-07.4 | `POST /drives/{id}/apply` | API |
| T-07.5 | Apply button + confirmation UI | Frontend |
| T-07.6 | Unit tests for each business rule failure path | Tests |
| T-07.7 | Integration test happy path apply | Tests |
| T-07.8 | Feature branch, PR, CI green | Git / CI |

This single story maps to the full industry chain: BRD → story → tasks → migration → API → service → UI → tests → PR → CI → deploy.

### US-08: View my applications

**As a** Student,  
**I want** to see my applications and current status,  
**so that** I know where I stand.

**Acceptance criteria**

- I see only my applications.
- Status values display correctly: `APPLIED`, `SHORTLISTED`, `INTERVIEW`, `SELECTED`, `REJECTED`.

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-08.1 | `GET /applications/me` | API |
| T-08.2 | My applications page | Frontend |
| T-08.3 | Ownership tests | Tests |

### US-09: Update application status

**As a** Placement Officer or Recruiter,  
**I want** to update an applicant’s status,  
**so that** the placement process progresses with an audit trail.

**Acceptance criteria**

- Only Officer/Recruiter can update status (BR-05).
- Students receive 403 if they attempt status change (BR-06).
- Each change appends a row to `application_status_history`.
- Invalid transitions can be rejected simply (e.g. cannot move from `REJECTED` back to `SELECTED` without an explicit allowed path — keep rules minimal but documented).

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-09.1 | Status update service + history write (transaction) | Service |
| T-09.2 | `PATCH /applications/{id}/status` with RBAC | API |
| T-09.3 | Applicants table + status dropdown UI | Frontend |
| T-09.4 | Tests for RBAC and history creation | Tests |

---

## 9. Epic E6 — Placement Dashboard

### US-10: View placement statistics

**As a** Placement Officer,  
**I want** a simple dashboard of totals and placement percentage,  
**so that** I can report placement progress.

**Acceptance criteria**

- Dashboard shows: total students, companies, active drives, applications, selected students, placement percentage.
- Only Officers can access the statistics API/UI.
- Numbers match aggregation queries against the database.

**Tasks**

| ID | Task | Layer |
|----|------|-------|
| T-10.1 | Aggregation queries in repository/service | Repo / Service |
| T-10.2 | `GET /dashboard/stats` | API |
| T-10.3 | Dashboard cards / simple chart | Frontend |
| T-10.4 | Tests with seed data asserting totals | Tests |

---

## 10. Suggested Sprint Planning (Teaching)

| Sprint | Focus | Stories |
|--------|-------|---------|
| Sprint 1 | Auth foundation | US-01, US-02 |
| Sprint 2 | Profile + Company | US-03, US-04 |
| Sprint 3 | Drives + Eligibility | US-05, US-06 |
| Sprint 4 | Apply vertical slice | US-07, US-08 |
| Sprint 5 | Status + Dashboard | US-09, US-10 |
| Sprint 6 | Hardening | Tests, Docker, CI, deploy smoke |

Adjust sprint length to course calendar (1–2 weeks typical).

---

## 11. Traceability (BRD → Stories)

| Business rule / FR | Stories |
|--------------------|---------|
| FR-01 Auth | US-01, US-02 |
| FR-02 Profile | US-03 |
| FR-03 Company | US-04 |
| FR-04 / FR-05 Drive & Eligibility | US-05, US-06 |
| FR-06 Applications | US-07, US-08, US-09 |
| FR-07 Dashboard | US-10 |
| FR-08 Audit | US-07, US-09 |
| BR-01…BR-08 | Primarily US-07, US-05, US-09 |

---

**Next:** [Database Design](database-design.md)
