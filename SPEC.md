# QI Dashboard — Technical Specification

> **Version:** 1.0
> **Status:** Pre-development reference
> **Last updated:** 2026-03-16

---

## Table of Contents

1. [Recommended Tech Stack](#1-recommended-tech-stack)
2. [System Architecture](#2-system-architecture)
3. [Database Schema](#3-database-schema)
4. [Folder / Repo Structure](#4-folder--repo-structure)
5. [Phased Build Plan](#5-phased-build-plan)
6. [RCI Formula and Per-Measure SEM Values](#6-rci-formula-and-per-measure-sem-values)
7. [HIPAA Compliance Checklist](#7-hipaa-compliance-checklist)
8. [Top 5 Technical Risks](#8-top-5-technical-risks)
9. [Decisions to Make Before Writing Code](#9-decisions-to-make-before-writing-code)

---

## 1. Recommended Tech Stack

### Frontend — Next.js 14 (App Router) + TypeScript

**Why Next.js:**
- Server components and API routes in one repo eliminates a separate BFF layer for MVP
- Vercel deployment is zero-config for dev/staging
- Strong TypeScript support and a large ecosystem
- Server-side rendering is valuable for report pages and tablet in-session use

**Supporting libraries:**
| Library | Purpose |
|---|---|
| `tailwindcss` + `shadcn/ui` | Accessible, unstyled-first component system — easy to restyle |
| `recharts` | Composable charts for score trajectories; good tablet touch support |
| `react-hook-form` + `zod` | Forms with schema validation that matches backend types |
| `@tanstack/react-query` | Server state management, background refetch, stale-while-revalidate |
| `react-pdf` | Client-side PDF generation for simple reports; fallback to server for complex ones |

---

### Backend — Next.js API Routes (primary) + Python FastAPI (stats only)

**Why split:**
- All CRUD, auth, import, and notification logic lives in Next.js API routes — one language, one deploy
- The stats engine (RCI, regression, AR(1), benchmarking) is isolated in Python because `scipy`/`statsmodels`/`numpy` are the right tools and have no JS equivalents of equivalent quality
- The stats service is **called internally only** (never exposed to the browser directly) — Next.js API routes proxy to it

**Why not put stats in Next.js:**
JavaScript statistical libraries are less mature, less tested in clinical contexts, and harder to audit. Python is the lingua franca of clinical research computing.

---

### Database — Supabase (dev) → AWS RDS PostgreSQL (production)

**Why Supabase for development:**
- Managed Postgres with built-in Row Level Security (RLS)
- Auth with JWT and RBAC out of the box
- Supabase Studio is a fast way to iterate on schema
- Free tier is sufficient for all development and testing

**HIPAA path for production:**
Supabase Enterprise ($599+/month) is one option but is expensive for a new product. The recommended production path is:

- **AWS RDS PostgreSQL** (HIPAA-eligible under AWS BAA, ~$30–80/month at small scale)
- **AWS EC2 or ECS** for hosting the Next.js app and FastAPI service
- Sign the AWS BAA once; all services under your AWS account are covered

> **Critical rule:** Never put real patient data (PHI) into any dev/staging environment. All development uses synthetic data only. Production infrastructure is stood up only when the product is ready for real clinical use.

---

### Stats Engine — Python 3.11 + FastAPI

**Why FastAPI:**
- Async, fast, and auto-generates OpenAPI docs
- Pydantic models provide type-safe request/response contracts
- Trivially deployable as a Docker container alongside Next.js

**Key libraries:**
| Library | Purpose |
|---|---|
| `scipy` | RCI p-value calculations, t-tests for benchmarking |
| `statsmodels` | AR(1) autoregressive modeling, OLS regression |
| `numpy` | Array operations for batch score processing |
| `pandas` | CSV import parsing and validation |

---

### Notifications — Email + SMS

| Channel | Provider | HIPAA notes |
|---|---|---|
| Email | SendGrid (dev) / AWS SES (prod) | Requires BAA in production; SES offers a BAA, SendGrid requires enterprise for BAA |
| SMS | Twilio | Requires BAA; available on standard plans with signed agreement |
| In-app | Supabase Realtime / polling | No PHI sent over push; flag ID only, content fetched on open |

---

### PDF Report Generation — Server-side with WeasyPrint (Python)

**Why server-side:**
- Reports may contain sensitive data; generating them server-side avoids PHI in browser memory longer than necessary
- WeasyPrint (Python, HTML→PDF) integrates naturally in the FastAPI service
- The same Jinja2 HTML templates can be reused for on-screen preview

---

## 2. System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT BROWSER                            │
│                   (Next.js — tablet / desktop)                   │
└──────────────────────────┬───────────────────────────────────────┘
                           │  HTTPS / TLS 1.3
┌──────────────────────────▼───────────────────────────────────────┐
│                    NEXT.JS APP SERVER                            │
│            (Vercel dev  |  AWS EC2/ECS prod)                     │
│                                                                  │
│   ┌─────────────────┐        ┌──────────────────────────────┐   │
│   │  Server          │        │  API Routes                  │   │
│   │  Components      │        │  /api/clients                │   │
│   │  (RSC — SSR)     │        │  /api/assessments            │   │
│   │                  │        │  /api/import                 │   │
│   │  Dashboards      │        │  /api/reports                │   │
│   │  Client views    │        │  /api/flags                  │   │
│   │  Report previews │        │  /api/pdsa                   │   │
│   └─────────────────┘        │  /api/notifications          │   │
│                               └──────────────┬───────────────┘   │
└──────────────────────────────────────────────┼───────────────────┘
                                               │
               ┌───────────────────────────────┼────────────────────┐
               │                               │                    │
┌──────────────▼────────────┐    ┌─────────────▼──────────────┐    │
│    SUPABASE / POSTGRES     │    │    PYTHON FASTAPI           │    │
│    (dev: Supabase free)    │    │    STATS ENGINE             │    │
│    (prod: AWS RDS)         │    │    (Railway/Render dev)     │    │
│                            │    │    (AWS ECS prod)           │    │
│  • auth.users              │    │                             │    │
│  • Row Level Security      │    │  POST /stats/rci            │    │
│  • All core tables         │    │  POST /stats/regression     │    │
│  • Audit log table         │    │  POST /stats/ar1            │    │
│  • Realtime (in-app notif) │    │  POST /stats/benchmark      │    │
│                            │    │  POST /reports/generate     │    │
└────────────────────────────┘    └─────────────────────────────┘
                                               │
                                  ┌────────────▼─────────────────┐
                                  │   NOTIFICATION SERVICES       │
                                  │   AWS SES (email)             │
                                  │   Twilio (SMS)                │
                                  └──────────────────────────────┘

── Data flow for a new assessment score ──────────────────────────

  1. Therapist submits score via browser form
  2. Next.js API route validates, writes assessment row to Postgres
  3. API route calls Python stats service (async, internal only)
  4. Stats service reads all prior scores for that client+measure
  5. Stats service returns: RCI, slope, AR(1) coeff, CSC flag
  6. Next.js writes results to assessment_stats table
  7. Next.js evaluates flag rules → writes to flags table if triggered
  8. Next.js fan-out: in-app notification + email + SMS per user prefs
  9. Response returned to browser; chart re-renders
```

---

## 3. Database Schema

### Design principles
- Every table except `clinics`, `measures`, and `audit_logs` carries a `clinic_id` column — this is the multi-tenancy key enforced by RLS
- Soft deletes throughout (`deleted_at` nullable timestamp) — PHI is never hard-deleted
- All timestamps in UTC
- `uuid` primary keys throughout (no sequential integer IDs that leak row counts)

---

### `clinics`
The multi-tenant root. Every other data object belongs to a clinic.

```sql
CREATE TABLE clinics (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name              text NOT NULL,
  slug              text UNIQUE NOT NULL,          -- URL-safe identifier
  settings          jsonb NOT NULL DEFAULT '{}',   -- notification prefs, session timeout, etc.
  subscription_tier text NOT NULL DEFAULT 'solo'   -- 'solo' | 'group' | 'enterprise'
  CHECK (subscription_tier IN ('solo', 'group', 'enterprise')),
  created_at        timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz
);
```

---

### `user_profiles`
Extends Supabase `auth.users`. One profile per authenticated user.

```sql
CREATE TABLE user_profiles (
  id           uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  clinic_id    uuid NOT NULL REFERENCES clinics(id),
  role         text NOT NULL
    CHECK (role IN ('therapist', 'director', 'client', 'auditor')),
  full_name    text NOT NULL,
  is_active    boolean NOT NULL DEFAULT true,
  phone        text,                               -- for SMS notifications
  preferences  jsonb NOT NULL DEFAULT '{}',        -- notification opt-in/out per channel
  created_at   timestamptz NOT NULL DEFAULT now(),
  updated_at   timestamptz NOT NULL DEFAULT now(),
  deleted_at   timestamptz
);
```

---

### `clients`
Patient/client records. Not the same as a user account — most clients will never log in.

```sql
CREATE TABLE clients (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id       uuid NOT NULL REFERENCES clinics(id),
  therapist_id    uuid NOT NULL REFERENCES user_profiles(id),
  mrn             text,                            -- clinic-defined medical record number
  display_name    text NOT NULL,                   -- NOT stored as full legal name for low-risk tiers
  date_of_birth   date,
  gender          text,
  presenting_concerns text[],                      -- e.g. ['depression', 'anxiety']
  is_active       boolean NOT NULL DEFAULT true,
  intake_date     date,
  discharge_date  date,
  created_at      timestamptz NOT NULL DEFAULT now(),
  updated_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz,
  UNIQUE (clinic_id, mrn)                          -- MRN unique within a clinic
);
```

> **Note on client identity:** `display_name` intentionally avoids requiring legal name — a first name + initials is sufficient for therapist reference and reduces PHI surface area. Clinics that want full names can use the `mrn` + their own records.

---

### `measures`
Seeded reference table for all standardized assessments. Never modified by clinics.

```sql
CREATE TABLE measures (
  id                      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  code                    text UNIQUE NOT NULL,    -- 'PHQ9', 'GAD7', 'PCL5', etc.
  name                    text NOT NULL,
  description             text,
  min_score               numeric NOT NULL,
  max_score               numeric NOT NULL,
  higher_is_worse         boolean NOT NULL DEFAULT true,
  item_count              int,
  sem                     numeric NOT NULL,        -- Standard Error of Measurement
  sediff                  numeric NOT NULL,        -- SEM × √2
  rci_threshold           numeric NOT NULL,        -- 1.96 × SEdiff (rounded to nearest integer per literature)
  clinical_cutoff_entry   numeric,                -- score at which patient enters clinical range
  clinical_cutoff_recovery numeric,               -- score at which patient exits clinical range (may differ)
  population_mean         numeric,
  population_sd           numeric,
  scoring_notes           text,
  is_categorical          boolean NOT NULL DEFAULT false, -- true for C-SSRS
  is_system               boolean NOT NULL DEFAULT true,
  created_at              timestamptz NOT NULL DEFAULT now()
);
```

---

### `sessions`
One row per therapy session. Assessments are attached to sessions.

```sql
CREATE TABLE sessions (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id      uuid NOT NULL REFERENCES clinics(id),
  client_id      uuid NOT NULL REFERENCES clients(id),
  therapist_id   uuid NOT NULL REFERENCES user_profiles(id),
  session_date   date NOT NULL,
  session_number int NOT NULL,                     -- ordinal within this client's treatment
  created_at     timestamptz NOT NULL DEFAULT now(),
  updated_at     timestamptz NOT NULL DEFAULT now(),
  deleted_at     timestamptz,
  UNIQUE (client_id, session_number)
);
```

---

### `assessments`
Individual scored assessment instances.

```sql
CREATE TABLE assessments (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id       uuid NOT NULL REFERENCES clinics(id),
  client_id       uuid NOT NULL REFERENCES clients(id),
  session_id      uuid NOT NULL REFERENCES sessions(id),
  measure_id      uuid NOT NULL REFERENCES measures(id),
  raw_score       numeric NOT NULL,
  item_scores     jsonb,                           -- optional: {q1: 2, q2: 1, ...}
  administered_by uuid NOT NULL REFERENCES user_profiles(id),
  import_source   text NOT NULL DEFAULT 'manual'
    CHECK (import_source IN ('manual', 'csv_import')),
  import_batch_id uuid REFERENCES csv_imports(id), -- null if manual
  created_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at      timestamptz,
  UNIQUE (session_id, measure_id)                  -- one score per measure per session
);
```

---

### `assessment_stats`
Computed statistics written after each assessment. Updated, not re-inserted, on recompute.

```sql
CREATE TABLE assessment_stats (
  id                          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  assessment_id               uuid UNIQUE NOT NULL REFERENCES assessments(id),
  client_id                   uuid NOT NULL REFERENCES clients(id),
  measure_id                  uuid NOT NULL REFERENCES measures(id),
  clinic_id                   uuid NOT NULL REFERENCES clinics(id),

  -- RCI calculations
  baseline_score              numeric,             -- session 1 score for this measure
  rci_from_baseline           numeric,             -- (current - baseline) / SEdiff
  rci_from_previous           numeric,             -- (current - previous) / SEdiff
  is_reliable_change          boolean,             -- |rci_from_baseline| >= 1.96
  change_direction            text
    CHECK (change_direction IN ('improvement', 'deterioration', 'no_change')),

  -- Trend
  session_count               int,                 -- how many data points in this series
  regression_slope            numeric,             -- OLS slope across all sessions
  regression_r_squared        numeric,
  ar1_coefficient             numeric,             -- AR(1) phi coefficient
  ar1_residual_last           numeric,             -- residual at most recent point

  -- Clinical significance
  is_in_clinical_range        boolean,             -- score >= clinical_cutoff_entry
  clinically_significant_change boolean,           -- reliable change + crossed cutoff boundary
  csrs_severity               text,               -- C-SSRS only: 'none'|'ideation'|'behavior'

  computed_at                 timestamptz NOT NULL DEFAULT now()
);
```

---

### `flags`
Automatically generated concern alerts. Therapists and directors can acknowledge them.

```sql
CREATE TABLE flags (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id         uuid NOT NULL REFERENCES clinics(id),
  client_id         uuid NOT NULL REFERENCES clients(id),
  therapist_id      uuid NOT NULL REFERENCES user_profiles(id),
  assessment_id     uuid REFERENCES assessments(id),
  measure_id        uuid REFERENCES measures(id),

  flag_type         text NOT NULL CHECK (flag_type IN (
                      'no_reliable_change',        -- no RCI after N sessions
                      'deterioration_trend',        -- negative slope + negative RCI
                      'high_risk_csrs',             -- C-SSRS behavior-level score
                      'rapid_deterioration',        -- large single-session drop
                      'missed_reassessment'         -- no score logged after N sessions
                    )),
  severity          text NOT NULL CHECK (severity IN ('info', 'warning', 'critical')),
  message           text NOT NULL,

  is_acknowledged   boolean NOT NULL DEFAULT false,
  acknowledged_by   uuid REFERENCES user_profiles(id),
  acknowledged_at   timestamptz,

  triggered_at      timestamptz NOT NULL DEFAULT now(),
  deleted_at        timestamptz
);
```

**Flag rules (hardcoded for MVP):**

| Rule | Trigger condition | Severity |
|---|---|---|
| `no_reliable_change` | Session 8+ with no reliable improvement from baseline | `warning` |
| `deterioration_trend` | Regression slope negative AND RCI from baseline < −1.96 | `warning` |
| `high_risk_csrs` | C-SSRS score indicates suicidal behavior (not ideation only) | `critical` |
| `rapid_deterioration` | Single-session RCI from previous < −1.96 | `warning` |
| `missed_reassessment` | Enrolled client has no score in 4+ sessions for a tracked measure | `info` |

---

### `notifications`
One row per delivery attempt per channel.

```sql
CREATE TABLE notifications (
  id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id    uuid NOT NULL REFERENCES clinics(id),
  user_id      uuid NOT NULL REFERENCES user_profiles(id),
  flag_id      uuid REFERENCES flags(id),
  channel      text NOT NULL CHECK (channel IN ('in_app', 'email', 'sms')),
  title        text NOT NULL,
  body         text NOT NULL,
  is_read      boolean NOT NULL DEFAULT false,
  sent_at      timestamptz NOT NULL DEFAULT now(),
  read_at      timestamptz,
  deleted_at   timestamptz
);
```

> **PHI in notifications:** In-app notifications may reference client `display_name` (low sensitivity). Email and SMS bodies should be generic ("A client on your caseload has a new flag — log in to view details") with no PHI, linking back to the app.

---

### `pdsa_cycles`
A QI initiative with a goal and linked measures.

```sql
CREATE TABLE pdsa_cycles (
  id                  uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id           uuid NOT NULL REFERENCES clinics(id),
  created_by          uuid NOT NULL REFERENCES user_profiles(id),
  title               text NOT NULL,
  objective           text NOT NULL,
  linked_measure_ids  uuid[] NOT NULL DEFAULT '{}',
  status              text NOT NULL DEFAULT 'active'
    CHECK (status IN ('active', 'completed', 'archived')),
  started_at          date NOT NULL,
  completed_at        date,
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now(),
  deleted_at          timestamptz
);
```

---

### `pdsa_iterations`
Individual Plan-Do-Study-Act cycles within an initiative.

```sql
CREATE TABLE pdsa_iterations (
  id               uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  cycle_id         uuid NOT NULL REFERENCES pdsa_cycles(id),
  clinic_id        uuid NOT NULL REFERENCES clinics(id),
  iteration_number int NOT NULL,
  plan_text        text NOT NULL,
  do_text          text,
  study_text       text,
  act_text         text,
  baseline_data    jsonb,                           -- snapshot of measure averages at start
  outcome_data     jsonb,                           -- snapshot at end
  started_at       date NOT NULL,
  completed_at     date,
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz NOT NULL DEFAULT now(),
  UNIQUE (cycle_id, iteration_number)
);
```

---

### `csv_imports`
Audit trail for all bulk imports.

```sql
CREATE TABLE csv_imports (
  id              uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id       uuid NOT NULL REFERENCES clinics(id),
  imported_by     uuid NOT NULL REFERENCES user_profiles(id),
  filename        text NOT NULL,
  row_count       int,
  success_count   int,
  error_count     int,
  errors          jsonb,                            -- [{row: 5, message: "Invalid score"}]
  status          text NOT NULL DEFAULT 'pending'
    CHECK (status IN ('pending', 'processing', 'complete', 'failed')),
  created_at      timestamptz NOT NULL DEFAULT now(),
  completed_at    timestamptz
);
```

---

### `audit_logs`
Immutable HIPAA audit trail. No updates, no deletes — ever.

```sql
CREATE TABLE audit_logs (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  clinic_id      uuid,                             -- null for pre-login events
  user_id        uuid,                             -- null for unauthenticated events
  action         text NOT NULL CHECK (action IN (
                   'login', 'logout', 'login_failed',
                   'read', 'create', 'update', 'delete',
                   'export', 'import', 'report_generated'
                 )),
  resource_type  text,                             -- 'client', 'assessment', 'report', etc.
  resource_id    uuid,
  ip_address     inet,
  user_agent     text,
  metadata       jsonb,                            -- additional context
  created_at     timestamptz NOT NULL DEFAULT now()
  -- No deleted_at. No RLS delete policy. Append-only.
);
```

---

### Row Level Security Policy Summary

Every table (except `measures`, `audit_logs`) gets RLS enabled with policies of the form:

```sql
-- Example for assessments
ALTER TABLE assessments ENABLE ROW LEVEL SECURITY;

CREATE POLICY "clinic_isolation" ON assessments
  USING (clinic_id = (
    SELECT clinic_id FROM user_profiles WHERE id = auth.uid()
  ));

CREATE POLICY "therapist_own_caseload" ON assessments
  FOR SELECT USING (
    (SELECT role FROM user_profiles WHERE id = auth.uid()) = 'director'
    OR therapist_id = auth.uid()   -- therapists see only their clients
  );
```

Directors see all rows for their clinic. Therapists see only their own caseload. Client role (future) sees only their own `client_id`.

---

## 4. Folder / Repo Structure

```
qi-dashboard/
├── SPEC.md
│
├── apps/
│   │
│   ├── web/                              # Next.js 14 (App Router)
│   │   ├── app/
│   │   │   ├── (auth)/
│   │   │   │   ├── login/
│   │   │   │   │   └── page.tsx
│   │   │   │   └── register/
│   │   │   │       └── page.tsx
│   │   │   │
│   │   │   ├── (dashboard)/
│   │   │   │   ├── layout.tsx            # sidebar, nav, session timeout wrapper
│   │   │   │   ├── page.tsx              # home — redirects by role
│   │   │   │   │
│   │   │   │   ├── clients/
│   │   │   │   │   ├── page.tsx          # caseload list
│   │   │   │   │   ├── new/page.tsx      # add client
│   │   │   │   │   └── [id]/
│   │   │   │   │       ├── page.tsx      # client overview + charts
│   │   │   │   │       ├── scores/
│   │   │   │   │       │   └── new/page.tsx  # enter a new score
│   │   │   │   │       └── report/page.tsx   # printable report preview
│   │   │   │   │
│   │   │   │   ├── import/
│   │   │   │   │   └── page.tsx          # CSV upload + validation preview
│   │   │   │   │
│   │   │   │   ├── flags/
│   │   │   │   │   └── page.tsx          # all flags (director) or own caseload flags
│   │   │   │   │
│   │   │   │   ├── pdsa/
│   │   │   │   │   ├── page.tsx          # list QI cycles
│   │   │   │   │   ├── new/page.tsx
│   │   │   │   │   └── [id]/page.tsx     # cycle detail + iterations
│   │   │   │   │
│   │   │   │   └── settings/
│   │   │   │       └── page.tsx          # clinic settings, user management
│   │   │   │
│   │   │   └── api/
│   │   │       ├── clients/
│   │   │       │   ├── route.ts          # GET list, POST create
│   │   │       │   └── [id]/route.ts     # GET, PATCH, DELETE
│   │   │       ├── sessions/
│   │   │       │   └── route.ts
│   │   │       ├── assessments/
│   │   │       │   └── route.ts          # POST triggers stats computation
│   │   │       ├── import/
│   │   │       │   └── route.ts          # POST CSV, GET import history
│   │   │       ├── flags/
│   │   │       │   └── route.ts
│   │   │       ├── reports/
│   │   │       │   └── [clientId]/route.ts  # proxies to Python PDF service
│   │   │       ├── pdsa/
│   │   │       │   └── route.ts
│   │   │       └── notifications/
│   │   │           └── route.ts
│   │   │
│   │   ├── components/
│   │   │   ├── charts/
│   │   │   │   ├── ScoreTrajectoryChart.tsx
│   │   │   │   ├── BenchmarkChart.tsx
│   │   │   │   └── RCIIndicator.tsx
│   │   │   ├── forms/
│   │   │   │   ├── AssessmentForm.tsx
│   │   │   │   ├── ClientForm.tsx
│   │   │   │   └── ImportForm.tsx
│   │   │   ├── tables/
│   │   │   │   ├── ClientTable.tsx
│   │   │   │   └── FlagTable.tsx
│   │   │   └── ui/                       # shadcn/ui components
│   │   │
│   │   ├── lib/
│   │   │   ├── supabase/
│   │   │   │   ├── client.ts             # browser client
│   │   │   │   ├── server.ts             # server/API route client
│   │   │   │   └── middleware.ts         # session refresh
│   │   │   ├── stats-client.ts           # typed HTTP client for FastAPI
│   │   │   ├── audit.ts                  # audit log helper
│   │   │   ├── notifications.ts          # fan-out helper
│   │   │   └── measures.ts               # measure config constants
│   │   │
│   │   ├── middleware.ts                 # auth guard + session timeout
│   │   ├── next.config.js
│   │   ├── tailwind.config.ts
│   │   └── package.json
│   │
│   └── stats/                            # Python FastAPI microservice
│       ├── main.py                       # app init, CORS, health check
│       ├── routers/
│       │   ├── stats.py                  # /stats/compute — main entry point
│       │   ├── reports.py                # /reports/generate — PDF generation
│       │   └── benchmarks.py             # /benchmarks/clinic
│       ├── services/
│       │   ├── rci.py                    # RCI + reliable change logic
│       │   ├── regression.py             # OLS slope + R²
│       │   ├── ar1.py                    # AR(1) autoregressive modeling
│       │   ├── csc.py                    # Clinically Significant Change
│       │   └── pdf.py                    # WeasyPrint report rendering
│       ├── models/
│       │   ├── measures.py               # Pydantic schemas + hardcoded SEM values
│       │   └── requests.py               # request/response schemas
│       ├── templates/
│       │   └── report.html.j2            # Jinja2 PDF template
│       ├── tests/
│       │   ├── test_rci.py
│       │   ├── test_regression.py
│       │   └── test_ar1.py
│       ├── Dockerfile
│       └── requirements.txt
│
├── supabase/
│   ├── migrations/
│   │   ├── 0001_initial_schema.sql
│   │   ├── 0002_rls_policies.sql
│   │   └── 0003_seed_measures.sql
│   ├── seed/
│   │   └── measures.sql                  # insert all 11 measures with SEM values
│   └── config.toml
│
└── docker-compose.yml                    # local dev: Next.js + FastAPI + Supabase local
```

---

## 5. Phased Build Plan

### Phase 1 — MVP

**Goal:** A working app a solo therapist can use in practice with synthetic data, demonstrating the core loop of: enter score → see chart → get flagged → view flag.

**Scope:**

| Area | Included |
|---|---|
| Auth | Email/password login. Roles: therapist, director only |
| Multi-tenancy | Clinic isolation via RLS. Solo therapist = single-person clinic |
| Client management | Create, edit, deactivate clients. Basic metadata (name/MRN/intake date) |
| Score entry | Manual entry form for all 11 launch measures |
| CSV import | Consistent-format CSV (spec below). Validation preview. Error report |
| Statistics | RCI from baseline, RCI from previous, regression slope. Written to `assessment_stats` |
| Charts | Score trajectory line chart per client per measure. RCI threshold lines overlaid |
| Flags | `no_reliable_change`, `deterioration_trend`, `high_risk_csrs`. In-app notifications only |
| Notifications | In-app badge + toast. Email on flag creation. SMS on `critical` flags |
| Reports | On-demand single-client PDF: score table + trajectory chart + flag history |
| Audit logging | All auth events, all PHI reads/writes |
| Infrastructure | Supabase free tier + Vercel + Railway (Python). Synthetic data only |

**Not in MVP:** PDSA cycles, AR(1) modeling, cross-therapist benchmarking, auditor role, client in-session view, CSC calculation, scheduled reports.

---

### Phase 2 — First Expansion

**Goal:** Make it useful for a group practice director and add clinical depth.

| Feature | Notes |
|---|---|
| PDSA cycles | Create initiative, log iterations, link to measure, view before/after averages |
| Client in-session view | Therapist-driven — show client their chart during session, no client login |
| AR(1) modeling | Session-to-session trajectory modeling, surface in chart as forecast band |
| Clinically Significant Change | CSC flag when client crosses clinical cutoff + has reliable change |
| Cross-therapist benchmarking | Practice-level: average RCI by therapist (anonymized for therapist-role view) |
| Director dashboard | Practice-wide: active caseload size, % with reliable improvement, open flags |
| Auditor role | Read-only access to reports and aggregate stats, no PHI |
| Notification preferences | Per-user opt-in/out per channel and per flag type |
| Missed reassessment flag | Configurable: flag if no score in N sessions (default 4) |

---

### Phase 3 — Full Vision

| Feature | Notes |
|---|---|
| Research data export | De-identified CSV/JSON export. Field-level de-identification logic |
| Accreditation report templates | CARF / Joint Commission narrative report format |
| Insurance/authorization reports | Customizable per payer |
| Custom measures | Director can define a custom scale with SEM and cutoffs |
| Therapist personal growth reports | Self-reflection: my outcomes vs practice average over time |
| Multi-site organizations | Org-level admin above clinic level |
| API access | Authenticated REST API for EHR integrations |
| Mobile optimization | Dedicated mobile layout; consider PWA for offline score entry |

---

## 6. RCI Formula and Per-Measure SEM Values

### The Formula

**Reliable Change Index (Jacobson & Truax, 1991):**

```
RCI = (x₂ − x₁) / SEdiff

where:
  SEdiff = SEM × √2
  SEM    = SD_population × √(1 − r_xx)
  r_xx   = test-retest reliability coefficient
  x₁     = baseline score (session 1)
  x₂     = current score

Interpretation:
  |RCI| ≥ 1.96  →  reliable change (p < .05, two-tailed)
  RCI > 0       →  worsening (for higher-is-worse measures)
  RCI < 0       →  improvement (for higher-is-worse measures)
```

**Clinically Significant Change (CSC)** requires both:
1. Reliable change (`|RCI| ≥ 1.96`)
2. Score crosses the clinical cutoff boundary (entered or exited clinical range)

---

### Hardcoded Measure Values for Launch

> **Important:** SEM and reliability values are drawn from published validation studies. The specific values below are widely cited but you should record the source for each in your clinical documentation. Updated values from more recent or population-specific studies can be swapped into the `measures` seed table at any time.

```python
# services/measures.py — authoritative source of truth

MEASURES = {
  "PHQ9": {
    "name": "Patient Health Questionnaire-9",
    "min": 0, "max": 27,
    "higher_is_worse": True,
    "item_count": 9,
    "sem": 2.7,            # Kroenke et al. (2001); r=0.84, SD≈6.9
    "sediff": 3.82,        # 2.7 × √2
    "rci_threshold": 6,    # 1.96 × 3.82 = 7.49; literature rounds to 5–6
    "clinical_cutoff_entry": 10,       # moderate depression threshold
    "clinical_cutoff_recovery": 5,     # minimal symptoms
    "population_mean": 3.0,
    "population_sd": 4.2,
    "scoring_notes": "Score 0–4 minimal, 5–9 mild, 10–14 moderate, 15–19 mod-severe, 20–27 severe",
  },
  "GAD7": {
    "name": "Generalized Anxiety Disorder-7",
    "min": 0, "max": 21,
    "higher_is_worse": True,
    "item_count": 7,
    "sem": 2.3,            # Spitzer et al. (2006); r=0.83, SD≈5.6
    "sediff": 3.25,
    "rci_threshold": 6,    # 1.96 × 3.25 = 6.37
    "clinical_cutoff_entry": 10,
    "clinical_cutoff_recovery": 5,
    "population_mean": 2.9,
    "population_sd": 3.8,
    "scoring_notes": "Score 0–4 minimal, 5–9 mild, 10–14 moderate, 15–21 severe",
  },
  "PCL5": {
    "name": "PTSD Checklist for DSM-5",
    "min": 0, "max": 80,
    "higher_is_worse": True,
    "item_count": 20,
    "sem": 6.4,            # Blevins et al. (2015); r=0.82, SD≈15.0
    "sediff": 9.05,
    "rci_threshold": 10,   # 1.96 × 9.05 = 17.7; many VA studies use 10–12 as conservative
    "clinical_cutoff_entry": 33,       # provisional PTSD diagnosis threshold
    "clinical_cutoff_recovery": 28,
    "population_mean": None,
    "population_sd": None,
    "scoring_notes": "Score ≥33 provisional PTSD. Each item 0–4. No general population norms.",
  },
  "ORS": {
    "name": "Outcome Rating Scale",
    "min": 0, "max": 40,
    "higher_is_worse": False,          # higher = better functioning
    "item_count": 4,
    "sem": 5.0,            # Miller et al. (2003); r=0.66 (by design — session fluctuation)
    "sediff": 7.07,
    "rci_threshold": 5,    # 1.96 × 7.07 = 13.9; ORS literature uses 5 as RCI (Anker et al.)
    "clinical_cutoff_entry": 25,       # below 25 = clinical range
    "clinical_cutoff_recovery": 25,
    "population_mean": 25.0,
    "population_sd": 8.5,
    "scoring_notes": "Each item 0–10 VAS. Score <25 indicates clinical-level distress. Higher is better.",
  },
  "SRS": {
    "name": "Session Rating Scale",
    "min": 0, "max": 40,
    "higher_is_worse": False,
    "item_count": 4,
    "sem": 3.8,            # Duncan et al. (2003)
    "sediff": 5.37,
    "rci_threshold": 5,
    "clinical_cutoff_entry": 36,       # below 36 warrants alliance discussion
    "clinical_cutoff_recovery": 36,
    "population_mean": 38.0,
    "population_sd": 3.5,
    "scoring_notes": "Alliance measure. Scores <36 suggest therapeutic relationship concerns.",
  },
  "CORE_OM": {
    "name": "Clinical Outcomes in Routine Evaluation — Outcome Measure",
    "min": 0, "max": 40,
    "higher_is_worse": True,
    "item_count": 34,
    "sem": 2.5,            # Evans et al. (2000); r=0.90
    "sediff": 3.54,
    "rci_threshold": 5,
    "clinical_cutoff_entry": 10,       # mean item score ≥1.0; total ÷34 × 40
    "clinical_cutoff_recovery": 7,
    "population_mean": 4.5,
    "population_sd": 5.0,
    "scoring_notes": "34 items each 0–4. Commonly reported as mean item score. Cutoff 1.0 mean = 34 total.",
  },
  "CSRS": {
    "name": "Columbia Suicide Severity Rating Scale",
    "min": 0, "max": 5,   # severity levels, not continuous sum
    "higher_is_worse": True,
    "item_count": None,
    "sem": None,           # NOT a continuous scale — categorical severity
    "sediff": None,
    "rci_threshold": None,
    "clinical_cutoff_entry": 3,        # level 3+ (active ideation with plan) triggers critical flag
    "clinical_cutoff_recovery": None,
    "is_categorical": True,
    "scoring_notes": (
      "Categorical, not additive. Levels: 0=none, 1=passive ideation, 2=active ideation, "
      "3=ideation+plan, 4=ideation+intent+plan, 5=suicidal behavior. "
      "RCI does not apply. Any score ≥3 triggers critical flag regardless of change. "
      "STORE THE FULL STRUCTURED RESPONSE, not just the level number."
    ),
  },
  "WSAS": {
    "name": "Work and Social Adjustment Scale",
    "min": 0, "max": 40,
    "higher_is_worse": True,
    "item_count": 5,
    "sem": 3.5,            # Mundt et al. (2002)
    "sediff": 4.95,
    "rci_threshold": 8,
    "clinical_cutoff_entry": 20,       # score ≥20 significant functional impairment
    "clinical_cutoff_recovery": 10,
    "population_mean": None,
    "population_sd": None,
    "scoring_notes": "Score 0–8 sub-clinical, 10–20 significant impairment, >20 moderately severe.",
  },
  "AUDIT": {
    "name": "Alcohol Use Disorders Identification Test",
    "min": 0, "max": 40,
    "higher_is_worse": True,
    "item_count": 10,
    "sem": 2.0,            # Reinert & Allen (2002); r=0.86
    "sediff": 2.83,
    "rci_threshold": 4,
    "clinical_cutoff_entry": 8,        # hazardous/harmful use
    "clinical_cutoff_recovery": 7,
    "population_mean": None,
    "population_sd": None,
    "scoring_notes": "Score 8–15 hazardous use, 16–19 harmful use, ≥20 probable dependence.",
  },
  "DAST10": {
    "name": "Drug Abuse Screening Test-10",
    "min": 0, "max": 10,
    "higher_is_worse": True,
    "item_count": 10,
    "sem": 1.5,            # Skinner (1982); r=0.78
    "sediff": 2.12,
    "rci_threshold": 3,
    "clinical_cutoff_entry": 3,        # moderate drug use problems
    "clinical_cutoff_recovery": 2,
    "population_mean": None,
    "population_sd": None,
    "scoring_notes": "Score 1–2 low, 3–5 moderate, 6–8 substantial, 9–10 severe.",
  },
  "SDQ": {
    "name": "Strengths and Difficulties Questionnaire",
    "min": 0, "max": 40,   # total difficulties score
    "higher_is_worse": True,
    "item_count": 25,
    "sem": 2.7,            # Goodman (1997); applies to total difficulties score
    "sediff": 3.82,
    "rci_threshold": 6,
    "clinical_cutoff_entry": 17,       # total difficulties; abnormal range ≥17
    "clinical_cutoff_recovery": 15,
    "population_mean": 8.5,
    "population_sd": 5.5,
    "scoring_notes": (
      "Total difficulties = Emotional + Conduct + Hyperactivity + Peer subscales (0–40). "
      "Prosocial subscale scored separately (higher = better). "
      "Age-appropriate norms vary (4–10, 11–17). Apply SEM to total difficulties only."
    ),
  },
}
```

---

### C-SSRS Special Handling

The C-SSRS is **not** scored on a continuous scale. Do not compute RCI or regression slope on it. Instead:

1. Store the categorical severity level (0–5) per session
2. Flag immediately on any level ≥ 3 (`critical` severity)
3. Track level over time as a categorical sequence in the chart (discrete step chart, not line)
4. Any increase in level from previous session triggers a `critical` flag regardless of absolute level

---

### CSV Import Format

The required CSV format for bulk import (one row per client per session per measure):

```csv
client_mrn,therapist_email,session_date,session_number,measure_code,score
CLI001,jane@clinic.com,2024-01-15,1,PHQ9,14
CLI001,jane@clinic.com,2024-01-22,2,PHQ9,11
CLI001,jane@clinic.com,2024-01-22,2,GAD7,9
CLI002,john@clinic.com,2024-01-16,1,PHQ9,18
```

**Field rules:**
- `client_mrn`: string, matched to existing client by MRN (client must exist first, or be created on import — decide in code)
- `therapist_email`: matched to user account in the clinic
- `session_date`: ISO 8601 (`YYYY-MM-DD`)
- `session_number`: positive integer
- `measure_code`: must match a value in the `measures` table (`PHQ9`, `GAD7`, `PCL5`, `ORS`, `SRS`, `CORE_OM`, `CSRS`, `WSAS`, `AUDIT`, `DAST10`, `SDQ`)
- `score`: numeric, within `min_score`–`max_score` for the measure

**Import behavior:**
- Parse entire file first (no partial writes)
- Show validation errors per row before committing
- If any rows are valid, offer "import valid rows only" or "fix and re-upload"
- Duplicate detection: skip rows where `(client_id, session_number, measure_id)` already exists

---

## 7. HIPAA Compliance Checklist

This checklist covers the HIPAA Security Rule (technical safeguards) and Privacy Rule elements relevant to a SaaS clinical application. Check each item off before going live with real patient data.

### Access Controls (§164.312(a))
- [ ] Unique user account per person — no shared logins
- [ ] Role-based access control enforced at database level (RLS), not just UI
- [ ] Therapists cannot access other therapists' clients
- [ ] Automatic session timeout after 15 minutes of inactivity (configurable down to 5 min)
- [ ] Password complexity requirements enforced (via Supabase auth settings)
- [ ] Account lockout after N failed login attempts
- [ ] MFA available (Supabase supports TOTP — enable in production)

### Audit Controls (§164.312(b))
- [ ] All PHI access logged: who, what resource, what action, when, from where
- [ ] All authentication events logged (login, logout, failed login)
- [ ] All data exports logged
- [ ] All report generations logged
- [ ] `audit_logs` table is append-only (no UPDATE or DELETE policy in RLS)
- [ ] Audit logs retained for minimum 6 years
- [ ] Audit logs backed up separately from application data

### Transmission Security (§164.312(e))
- [ ] All client-server communication over HTTPS (TLS 1.2+ minimum, 1.3 preferred)
- [ ] Internal service-to-service calls (Next.js → FastAPI) over TLS or private network only
- [ ] API keys/secrets stored as environment variables, not in code
- [ ] HSTS header enabled
- [ ] No PHI in URLs (use POST bodies; no client names or MRNs in query strings)

### Encryption at Rest (§164.312(a)(2)(iv))
- [ ] Database encrypted at rest (AWS RDS: AES-256 by default when enabled)
- [ ] Database backups encrypted
- [ ] File storage (if any) encrypted
- [ ] Application server disk encryption enabled

### Integrity Controls (§164.312(c))
- [ ] No hard deletes of PHI — soft delete (`deleted_at`) only
- [ ] Foreign key constraints prevent orphaned records
- [ ] Transactions used for multi-table writes (session + assessment atomically)
- [ ] Input validation on all score values (range checks, type checks)

### Business Associate Agreements (Required before any PHI enters the system)
- [ ] BAA signed with cloud hosting provider (AWS)
- [ ] BAA signed with database provider (AWS RDS, or Supabase Enterprise)
- [ ] BAA signed with email provider (AWS SES preferred; SendGrid requires enterprise)
- [ ] BAA signed with SMS provider (Twilio — available on standard plans)
- [ ] BAA signed with any monitoring/logging service (e.g. Datadog, Sentry)
- [ ] BAA signed with any CDN (Cloudflare has a BAA option)

### Minimum Necessary (Privacy Rule §164.502(b))
- [ ] Clients see only their own data (future client role)
- [ ] Therapists see only their own caseload (enforced in RLS)
- [ ] Directors see aggregate data; session notes not surfaced in director view
- [ ] Auditor role is read-only, no ability to modify or export raw data
- [ ] Email/SMS notifications contain no PHI — link back to app only
- [ ] PDF reports do not contain more information than the recipient is authorized to see

### Backup and Disaster Recovery (§164.308(a)(7))
- [ ] Automated daily database backups
- [ ] Point-in-time recovery enabled (AWS RDS: 7-day minimum, 35-day recommended)
- [ ] Backup restoration tested at least annually
- [ ] Recovery Time Objective (RTO) documented
- [ ] Recovery Point Objective (RPO) documented

### Breach Notification (§164.400–414)
- [ ] Incident response plan documented (even a simple one-page runbook)
- [ ] 60-day maximum notification to affected individuals after discovery
- [ ] HHS notification required for breaches affecting 500+ individuals
- [ ] Contact list maintained for notification recipients

### Developer / Operational Practices
- [ ] Production credentials never stored in git (use secrets manager or env vars)
- [ ] Dev/staging environments use synthetic data only — never real PHI
- [ ] Dependency vulnerability scanning in CI (e.g. `npm audit`, `pip-audit`)
- [ ] Regular penetration testing or security review before launch
- [ ] Security headers set: `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy`

---

## 8. Top 5 Technical Risks

### Risk 1: RLS misconfiguration leaks data across clinics
**What goes wrong:** A missing or incorrect Supabase RLS policy allows a therapist at Clinic A to query clients belonging to Clinic B. In a mental health context, this is both a HIPAA breach and a catastrophic trust failure.

**Mitigation:**
- Write RLS integration tests against every table from day one, using two separate clinic accounts
- Adopt the convention: every query that returns data must include `clinic_id = current_clinic_id()` as a filter, even if RLS should handle it — defense in depth
- Use Supabase's RLS policy test tooling before each migration
- Never bypass RLS in application code (avoid `service_role` key in end-user-facing code paths)

---

### Risk 2: Stats service becomes a latency bottleneck
**What goes wrong:** Every score entry synchronously calls the Python FastAPI service to compute RCI, regression, and AR(1). As a caseload grows, the client must wait for stats before the chart updates, degrading the in-session experience.

**Mitigation:**
- Make stats computation **asynchronous from the user's perspective**: write the raw assessment row, return success to the user immediately, then compute stats in the background and update `assessment_stats` via a second write
- Use `@tanstack/react-query` to optimistically update the UI and then re-fetch when the background job completes
- Cap the computation scope: regression and AR(1) only run on the last 20 sessions (configurable), not the full history
- Cache the results in `assessment_stats` — recompute only on new data, not on every page load

---

### Risk 3: C-SSRS creates legal and clinical liability if mishandled
**What goes wrong:** A high C-SSRS score is logged, the flag fires, but the notification fails silently (email bounces, SMS quota exceeded). The director and therapist are unaware. An adverse event occurs.

**Mitigation:**
- `critical` severity flags (C-SSRS ≥ 3) must trigger at least two notification channels
- Log all notification delivery attempts and failures in the `notifications` table with the delivery status
- Add a "critical flags requiring acknowledgment" banner to every page for the therapist and director until the flag is acknowledged
- Do not allow the flag to be silenced without a logged acknowledgment and a free-text note
- Document clearly in the UI and user onboarding that the app is a **decision support tool**, not a substitute for clinical judgment or crisis protocols

---

### Risk 4: The production HIPAA migration is deferred too long
**What goes wrong:** The app works great in development, real clients start being entered "just temporarily" into the dev environment, and now there is real PHI in a non-BAA-covered system. The clinic is now technically non-compliant.

**Mitigation:**
- The app should display a persistent banner in any environment without the `HIPAA_COMPLIANT=true` environment variable set: **"Development environment — do not enter real patient data"**
- Write the infrastructure-as-code (Terraform or CDK) for the production AWS stack during Phase 1, so migration is a `terraform apply` + credential rotation, not a new project
- Set a personal deadline: production HIPAA infrastructure must be in place before you demo to any real clinic

---

### Risk 5: CSV import corrupts historical data with duplicate or conflicting records
**What goes wrong:** A clinic imports a spreadsheet that overlaps with data already manually entered. The system creates duplicate assessments for the same session, double-counting scores and producing incorrect RCI values.

**Mitigation:**
- Enforce a unique constraint on `(client_id, session_number, measure_id)` at the database level — duplicate inserts will fail hard
- The import preview step must show a "conflicts detected" section listing rows that would violate this constraint, with options: skip, overwrite (with audit log), or abort
- After every import, re-run stats computation for all affected clients' affected measures
- Allow importing clients by MRN — if the MRN does not exist, offer to create the client record as part of the import flow rather than silently dropping rows

---

## 9. Decisions to Make Before Writing Code

These are design questions where the wrong default will require painful refactoring later. Resolve them now.

---

**1. Client identifier strategy**

The `clients` table has both a UUID primary key and an optional clinic-defined `mrn`. You need to decide:
- Is MRN **required** or optional? (Recommended: required for any clinic that wants CSV import to work reliably)
- Who assigns MRN — the system (auto-increment) or the clinic (their own numbering)? (Recommended: clinic-assigned, because they already have one in their EHR)
- What do you display in the UI — MRN, display name, or both? (Recommended: both, with MRN as the stable identifier and display name for readability)

---

**2. Session timeout duration**

HIPAA requires "automatic logoff" but does not specify a duration. 15 minutes is the industry standard for clinical software. However, therapists use this on tablets during sessions. Consider:
- Default: 30 minutes with a 5-minute warning dialog
- Director/auditor: 15 minutes
- Make it configurable per clinic in settings (floor of 10 minutes)

---

**3. How RCI threshold sessions are counted**

The `no_reliable_change` flag fires after "N sessions." But does "session" mean:
- Any session, even if the measure wasn't administered?
- Any session where the specific measure was administered?

Recommended: count sessions where the measure was administered. A client who has 8 PHQ-9 scores with no reliable change should be flagged, even if they have had 12 total sessions.

---

**4. Soft delete behavior for clients**

When a client is "discharged" or deleted:
- Do all their assessments and flags stay visible in historical reports? (Yes — required for continuity of care documentation and HIPAA retention)
- Can their MRN be reassigned? (No — treat MRNs as permanently retired within a clinic)
- Is a discharged client hidden from the active caseload but visible in a "discharged" filter? (Recommended: yes)

---

**5. Multi-measure sessions**

A client might complete 3 measures in one session (e.g., PHQ-9 + GAD-7 + ORS). The current schema links assessments to a session, which is the right design. But you need to decide:
- Is the session record created first (explicitly) and then measures are added to it?
- Or does submitting a score auto-create a session if one for that date doesn't exist?

Recommended: auto-create the session on first score entry for a given `(client_id, session_date)` — this reduces friction for manual entry.

---

**6. De-identification strategy for research export (decide now, implement later)**

Phase 3 includes research export. The de-identification approach affects what you store now:
- Direct identifiers (name, DOB, MRN) should never appear in exported CSVs
- Quasi-identifiers (age, gender, session count, diagnosis categories) require either removal or generalization (age band instead of DOB)
- Recommended approach: assign a permanent, non-reversible `research_id` (UUID) to each client at creation time — this becomes the export identifier, never linked to PHI in export files

If you add the `research_id` column to `clients` at schema creation, you don't have to migrate later.

---

**7. Notification opt-out scope**

Notifications are per-flag-type and per-channel. You need a policy:
- Can therapists opt out of **all** notifications for a given flag type? (Not recommended for `critical` flags)
- Can directors override a therapist's notification preferences for `critical` flags?

Recommended: `critical` severity notifications cannot be fully opted out — at minimum, one channel must always be active. Store this as a clinic-level policy in `clinics.settings`.

---

**8. Measure selection per client**

Should therapists select which measures to track for each client at intake, or can they add measures ad hoc at any session?
- **Structured approach:** Assign a measure set at intake (e.g., "depression track" = PHQ-9 + WSAS + ORS). Missed assessments generate flags.
- **Ad hoc approach:** Enter any measure at any session. No missed-assessment flagging possible.

Recommended: structured approach with a client-level measure assignment — it's more clinically valid and enables the `missed_reassessment` flag. Allow ad hoc additions at any time.

---

*End of specification.*
