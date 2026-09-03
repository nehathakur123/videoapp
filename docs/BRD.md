# Business Requirements Document (BRD)

## 1. Document Information

| Item | Description |
|------|-------------|
| Project Name | Student Placement Management System |
| Version | 1.0 |
| Type | Web-based application |
| Primary Users | Student, Placement Officer, Recruiter |
| Goal | Manage student placement activities digitally |
| Architecture | Modular Monolith |
| Frontend | React + TypeScript |
| Backend | Python FastAPI (BFF) |
| Database | PostgreSQL |
| Deployment | Docker + CI/CD |
| API style | REST |
| Authentication | JWT |
| Database migration | Alembic |

**Related docs:** [Architecture](architecture.md) · [User Stories](user-stories.md) · [Database Design](database-design.md)

---

## 2. Business Problem

Currently, placement activities in many institutions may involve:

- Excel sheets
- Google Forms
- Emails
- WhatsApp communication
- Manual eligibility checking
- Manual application tracking
- Separate student records
- Manual placement reports

This creates problems such as:

- Duplicate data
- Incorrect eligibility
- Difficulty tracking applications
- Difficulty generating reports
- Lack of centralized information
- Manual work for placement officers
- Poor visibility of placement status

### Proposed solution

Create a centralized Student Placement Management System that manages:

- Students
- Companies
- Placement Drives
- Eligibility
- Applications
- Selection Status
- Placement Reports

---

## 3. Project Objectives

The system should:

1. Maintain student placement profiles.
2. Maintain company information.
3. Create and manage placement drives.
4. Define eligibility criteria.
5. Allow students to see eligible drives.
6. Allow students to apply.
7. Prevent duplicate applications.
8. Allow placement officers/recruiters to update application status.
9. Track selected/rejected students.
10. Generate basic placement statistics.
11. Provide role-based access.
12. Maintain an audit trail for important actions (application status changes).

---

## 4. Scope

### 4.1 In Scope

#### Student

- Registration / login
- Create profile
- Update profile
- Add academic information
- View eligible placement drives
- Apply for a drive
- View application status

#### Placement Officer

- Login
- Add company
- Create placement drive
- Define eligibility criteria
- View applicants
- Update application status
- View placement statistics

#### Recruiter

- Login
- View assigned placement drive
- View applicants
- Update applicant status

### 4.2 Out of Scope (Phase 2 / advanced)

To keep the project simple, Version 1 does **not** include:

- Online interview system
- Video calling
- Resume parsing using AI
- Email automation
- WhatsApp integration
- Payment system
- Complex recommendation engine
- Microservices
- Real-time chat
- AI-based candidate selection
- Payroll
- Employee onboarding

---

## 5. Users / Actors

```text
                 Placement Management System
                          |
          ┌───────────────┼───────────────┐
          ↓               ↓               ↓
       STUDENT       PLACEMENT OFFICER   RECRUITER
```

| Actor | Description |
|-------|-------------|
| **Student** | Uses the system to find and apply for placement opportunities. |
| **Placement Officer** | Manages companies, drives, and applications. |
| **Recruiter** | Manages candidates for the company's placement drive. |

---

## 6. Main Functional Requirements

### FR-01: User Authentication

The system shall allow users to:

- Register
- Login
- Logout
- Access features according to role

| Role | Landing experience |
|------|--------------------|
| Student | Student dashboard |
| Placement Officer | Officer dashboard |
| Recruiter | Recruiter dashboard |

### FR-02: Student Profile

Student should maintain:

| Field | Notes |
|-------|-------|
| Name | Required |
| Email | Required, unique via users |
| Phone | Required |
| Roll Number | Required, unique |
| Department / Branch | Required |
| Graduation Year | Required |
| CGPA | Required |
| 10th % | Required |
| 12th % | Required |
| Backlogs | Required (integer ≥ 0) |
| Resume | URL or file reference (simple) |
| Skills | Linked list of skills |

Keep the profile deliberately simple.

### FR-03: Company Management

Placement Officer can create:

| Field | Example |
|-------|---------|
| Company Name | ABC Technologies |
| Industry | Software |
| Location | Mumbai |
| Website | https://example.com |
| Contact Person | HR Manager |
| Contact Email | hr@example.com |

### FR-04: Placement Drive

Placement Officer creates a drive with:

| Field | Example |
|-------|---------|
| Company | ABC Technologies |
| Job Role | Software Developer |
| CTC | 8 LPA |
| Location | Pune |
| Minimum CGPA | 7.0 |
| Maximum Backlogs | 0 |
| Eligible Branches | Computer, IT, AI & DS |
| Graduation Year | 2027 |
| Application Deadline | 15 September 2026 |

### FR-05: Eligibility

The system evaluates all mandatory eligibility criteria before allowing an apply action.

**Example — eligible**

| Criterion | Drive | Student | Result |
|-----------|-------|---------|--------|
| CGPA | ≥ 7.0 | 8.2 | Pass |
| Backlogs | ≤ 0 | 0 | Pass |
| Branch | Computer / IT / AI & DS | Computer | Pass |
| Graduation Year | 2027 | 2027 | Pass |

→ **ELIGIBLE**

**Example — not eligible**

| Criterion | Drive | Student | Result |
|-----------|-------|---------|--------|
| CGPA | ≥ 7.0 | 6.5 | Fail |

→ **NOT ELIGIBLE**

This requirement teaches business rules, not only CRUD.

### FR-06: Application Management

When a student clicks **Apply**, the system shall check:

1. Is the student logged in?
2. Is the drive open (before deadline)?
3. Is the student eligible?
4. Has the student already applied?
5. Does the student have a completed profile?

If all checks pass, create an application.

**Application status lifecycle**

```text
APPLIED
   ↓
SHORTLISTED
   ↓
INTERVIEW
   ↓
SELECTED

or:

APPLIED → SHORTLISTED → REJECTED
(or REJECTED from other intermediate states by authorized users)
```

Status values: `APPLIED`, `SHORTLISTED`, `INTERVIEW`, `SELECTED`, `REJECTED`.

### FR-07: Placement Dashboard

The Placement Officer shall see basic statistics, for example:

| Metric | Example |
|--------|---------|
| Total Students | 850 |
| Total Companies | 42 |
| Active Drives | 12 |
| Total Applications | 1,540 |
| Selected Students | 180 |
| Placement Percentage | 72% |

This teaches aggregation queries, SQL, APIs, dashboard UI, and simple charts — without complex analytics.

### FR-08: Audit Trail

Important application status changes shall be recorded in `application_status_history` (who changed what, when, and from/to status).

---

## 7. Non-Functional Requirements

### Performance

Typical API requests should respond quickly under normal classroom / lab load.

### Security

- Passwords must not be stored as plain text (hashing required).
- Protected APIs require authentication (JWT).
- Users can access only authorized functionality (role-based access control).

### Reliability

The application should handle invalid requests gracefully (clear HTTP errors and messages).

### Maintainability

Code should follow layered structure:

```text
Controller / API
      ↓
Service
      ↓
Repository
      ↓
Database
```

### Scalability

The modular monolith should allow additional functionality later without rewriting the core.

### Availability

The application should be deployable to a cloud or server environment.

### Observability

The application should produce:

- Logs
- Errors
- Request information

---

## 8. Business Rules

| ID | Rule |
|----|------|
| **BR-01** | A student cannot apply twice to the same placement drive. |
| **BR-02** | A student cannot apply after the application deadline. |
| **BR-03** | A student must satisfy all mandatory eligibility criteria. |
| **BR-04** | Only Placement Officers can create placement drives. |
| **BR-05** | Only authorized users (Placement Officer, Recruiter) can modify application status. |
| **BR-06** | A student cannot change their own application status (e.g. to SELECTED). |
| **BR-07** | A drive must belong to an existing company. |
| **BR-08** | A student must have a completed profile before applying. |

These rules become user stories → tasks → APIs → service logic → test cases.

---

## 9. High-Level Process Flow

```text
Student
   ↓
Create Profile
   ↓
Placement Officer creates Company
   ↓
Placement Officer creates Placement Drive
   ↓
System checks eligibility
   ↓
Student applies
   ↓
Recruiter / Officer updates status
   ↓
Selected / Rejected
   ↓
Placement statistics
```

---

## 10. Success Criteria (Version 1)

Version 1 is successful when:

1. All three roles can authenticate and reach role-appropriate screens.
2. Officers can create companies and drives with eligibility.
3. Students see only eligible open drives and can apply once.
4. Officers/Recruiters can update application status with history recorded.
5. Officer dashboard shows basic placement statistics.
6. The system is containerized and deployable via documented CI/CD steps.

---

## 11. Document Control

| Version | Date | Description |
|---------|------|-------------|
| 1.0 | 2026-09-03 | Initial BRD for teaching project |

**Next:** [Architecture Design Document](architecture.md)
