# Database Design

**Project:** Student Placement Management System  
**Version:** 1.0  
**Database:** PostgreSQL  
**ORM / Migrations:** SQLAlchemy + Alembic

**Related docs:** [BRD](BRD.md) · [Architecture](architecture.md) · [User Stories](user-stories.md)

---

## 1. Design Goals

Keep the schema small enough to teach clearly, but rich enough to cover:

- Primary keys and foreign keys
- One-to-many and many-to-many
- Unique constraints
- Indexes
- Normalization
- Transactions (apply + status history)
- Migrations and seed data

**Seven logical entities** (plus one join table for skills many-to-many):

| Table | Purpose |
|-------|---------|
| `users` | Login identity and role |
| `students` | Placement profile (1:1 with student users) |
| `companies` | Recruiting organizations |
| `placement_drives` | Job drives with eligibility |
| `applications` | Student applications to drives |
| `application_status_history` | Audit trail of status changes |
| `skills` | Skill master list |
| `student_skills` | Many-to-many link (teaching M:N) |

---

## 2. Entity Relationship Diagram

```mermaid
erDiagram
  users ||--o| students : has
  students ||--o{ applications : submits
  companies ||--o{ placement_drives : hosts
  placement_drives ||--o{ applications : receives
  applications ||--o{ application_status_history : tracks
  students ||--o{ student_skills : has
  skills ||--o{ student_skills : tagged

  users {
    uuid id PK
    string email UK
    string password_hash
    string role
    datetime created_at
  }

  students {
    uuid id PK
    uuid user_id FK_UK
    string full_name
    string phone
    string roll_number UK
    string department
    int graduation_year
    numeric cgpa
    numeric tenth_percent
    numeric twelfth_percent
    int backlogs
    string resume_url
    boolean profile_complete
  }

  companies {
    uuid id PK
    string name
    string industry
    string location
    string website
    string contact_person
    string contact_email
  }

  placement_drives {
    uuid id PK
    uuid company_id FK
    string job_role
    string ctc
    string location
    numeric min_cgpa
    int max_backlogs
    string eligible_branches
    int graduation_year
    date application_deadline
    boolean is_active
  }

  applications {
    uuid id PK
    uuid student_id FK
    uuid drive_id FK
    string status
    datetime applied_at
  }

  application_status_history {
    uuid id PK
    uuid application_id FK
    string from_status
    string to_status
    uuid changed_by_user_id FK
    datetime changed_at
    string note
  }

  skills {
    uuid id PK
    string name UK
  }

  student_skills {
    uuid student_id FK
    uuid skill_id FK
  }
```

---

## 3. Table Definitions

### 3.1 `users`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `email` | VARCHAR(255) | NOT NULL, UNIQUE |
| `password_hash` | VARCHAR(255) | NOT NULL |
| `role` | VARCHAR(32) | NOT NULL — `STUDENT` \| `PLACEMENT_OFFICER` \| `RECRUITER` |
| `created_at` | TIMESTAMP | NOT NULL, default now |

### 3.2 `students`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `user_id` | UUID | FK → `users.id`, UNIQUE, NOT NULL |
| `full_name` | VARCHAR(150) | NOT NULL |
| `phone` | VARCHAR(20) | NOT NULL |
| `roll_number` | VARCHAR(50) | NOT NULL, UNIQUE |
| `department` | VARCHAR(100) | NOT NULL |
| `graduation_year` | INT | NOT NULL |
| `cgpa` | NUMERIC(3,2) | NOT NULL |
| `tenth_percent` | NUMERIC(5,2) | NOT NULL |
| `twelfth_percent` | NUMERIC(5,2) | NOT NULL |
| `backlogs` | INT | NOT NULL, ≥ 0 |
| `resume_url` | VARCHAR(500) | NULL |
| `profile_complete` | BOOLEAN | NOT NULL, default false |

### 3.3 `companies`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `name` | VARCHAR(200) | NOT NULL |
| `industry` | VARCHAR(100) | NOT NULL |
| `location` | VARCHAR(150) | NOT NULL |
| `website` | VARCHAR(255) | NULL |
| `contact_person` | VARCHAR(150) | NOT NULL |
| `contact_email` | VARCHAR(255) | NOT NULL |

### 3.4 `placement_drives`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `company_id` | UUID | FK → `companies.id`, NOT NULL |
| `job_role` | VARCHAR(150) | NOT NULL |
| `ctc` | VARCHAR(50) | NOT NULL |
| `location` | VARCHAR(150) | NOT NULL |
| `min_cgpa` | NUMERIC(3,2) | NOT NULL |
| `max_backlogs` | INT | NOT NULL |
| `eligible_branches` | VARCHAR(255) | NOT NULL — comma-separated or JSON text for v1 simplicity |
| `graduation_year` | INT | NOT NULL |
| `application_deadline` | DATE | NOT NULL |
| `is_active` | BOOLEAN | NOT NULL, default true |

### 3.5 `applications`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `student_id` | UUID | FK → `students.id`, NOT NULL |
| `drive_id` | UUID | FK → `placement_drives.id`, NOT NULL |
| `status` | VARCHAR(32) | NOT NULL — see status enum |
| `applied_at` | TIMESTAMP | NOT NULL, default now |

**Unique constraint (BR-01):** `UNIQUE (student_id, drive_id)`

**Status values:** `APPLIED`, `SHORTLISTED`, `INTERVIEW`, `SELECTED`, `REJECTED`

### 3.6 `application_status_history`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `application_id` | UUID | FK → `applications.id`, NOT NULL |
| `from_status` | VARCHAR(32) | NULL on first insert |
| `to_status` | VARCHAR(32) | NOT NULL |
| `changed_by_user_id` | UUID | FK → `users.id`, NOT NULL |
| `changed_at` | TIMESTAMP | NOT NULL, default now |
| `note` | VARCHAR(500) | NULL |

### 3.7 `skills`

| Column | Type | Constraints |
|--------|------|-------------|
| `id` | UUID | PK |
| `name` | VARCHAR(100) | NOT NULL, UNIQUE |

### 3.8 `student_skills`

| Column | Type | Constraints |
|--------|------|-------------|
| `student_id` | UUID | FK → `students.id`, PK part |
| `skill_id` | UUID | FK → `skills.id`, PK part |

**Composite PK:** `(student_id, skill_id)`

---

## 4. Relationships Summary

| Relationship | Type | Implementation |
|--------------|------|----------------|
| User → Student | One-to-one (for student role) | `students.user_id` UNIQUE FK |
| Company → Drives | One-to-many | `placement_drives.company_id` |
| Student → Applications | One-to-many | `applications.student_id` |
| Drive → Applications | One-to-many | `applications.drive_id` |
| Application → History | One-to-many | `application_status_history.application_id` |
| Student ↔ Skills | Many-to-many | `student_skills` |

```text
users
  └── students
        └── applications
              └── application_status_history

companies
  └── placement_drives
        └── applications
```

---

## 5. Indexes (Teaching Set)

| Index | Table | Columns | Why |
|-------|-------|---------|-----|
| `ix_users_email` | users | email | Login lookup (also UNIQUE) |
| `ix_students_roll_number` | students | roll_number | Unique student identity |
| `ix_students_user_id` | students | user_id | Join from auth user |
| `ix_drives_company_id` | placement_drives | company_id | List drives by company |
| `ix_drives_deadline` | placement_drives | application_deadline | Open drive filters |
| `ix_applications_student_id` | applications | student_id | My applications |
| `ix_applications_drive_id` | applications | drive_id | Applicants per drive |
| `uq_applications_student_drive` | applications | (student_id, drive_id) | BR-01 |
| `ix_history_application_id` | application_status_history | application_id | Audit fetch |

---

## 6. Normalization Notes

- **1NF:** Atomic columns; skills not stuffed as free-form multi-value without structure (master + join).
- **2NF / 3NF:** Student academics live on `students`, not repeated on `applications`; company attributes live on `companies`, not copied onto every drive beyond FK.
- **Drive eligibility** is stored on the drive (criteria), not duplicated per application — eligibility is evaluated at apply time in the service layer.
- **Status history** is separate so `applications.status` stays the current state while history preserves the timeline (audit without denormalized logs elsewhere).

For v1, `eligible_branches` may be a single text/JSON column to avoid an extra junction table; call that out as a deliberate teaching trade-off vs. full normalization.

---

## 7. Business Rules Enforced in the Database

| Rule | DB support |
|------|------------|
| BR-01 No duplicate apply | `UNIQUE (student_id, drive_id)` |
| BR-07 Drive belongs to company | FK `company_id` → `companies` |
| Status changed by known user | FK `changed_by_user_id` → `users` |

Rules BR-02, BR-03, BR-04, BR-05, BR-06, BR-08 are enforced primarily in the **service layer** (with RBAC), with tests — another teaching point: not everything belongs only in SQL.

---

## 8. Transactions (Teaching Moment)

**Apply** should be one transaction:

1. Re-check eligibility and deadline
2. Insert `applications` (`APPLIED`)
3. Insert first `application_status_history` row (`from_status` null → `APPLIED`)

**Status update** should be one transaction:

1. Update `applications.status`
2. Insert history row

If either step fails, roll back both.

---

## 9. Seed Data Intent

For local lab and demos, seed:

| Seed | Content |
|------|---------|
| Users | 1 Officer, 1 Recruiter, 2–3 Students (known passwords in `.env.example` only) |
| Companies | e.g. ABC Technologies |
| Drive | Software Developer, min CGPA 7.0, max backlogs 0, branches Computer/IT/AI&DS, year 2027 |
| Skills | Python, Java, SQL, React |
| Optional | One pre-applied application for dashboard demos |

Never commit real production secrets.

---

## 10. Alembic Migration Teaching Note

Schema changes must go through Alembic:

```text
Model change
    ↓
alembic revision --autogenerate -m "message"
    ↓
Review migration file
    ↓
alembic upgrade head
    ↓
Commit models + migration together in the same PR
```

There is **no migration code in this documentation phase**. When coding starts, the first migrations create the tables above.

---

## 11. Example Eligibility Data

**Drive**

| Field | Value |
|-------|-------|
| min_cgpa | 7.0 |
| max_backlogs | 0 |
| eligible_branches | Computer, IT, AI & DS |
| graduation_year | 2027 |

**Eligible student:** CGPA 8.2, backlogs 0, department Computer, year 2027  
**Ineligible student:** CGPA 6.5 (fails min CGPA)

---

**Next:** [Project Layout](project-layout.md)
