<div align="center">

<h1>SME HR Management System</h1>
<p><em>A production-grade, multi-tenant Human Resources & Shift Optimization platform built for Small & Medium Enterprises</em></p>

[![Website](https://img.shields.io/website?url=https%3A%2F%2Fkobik.dev&label=kobik.dev&style=flat-square)](https://kobik.dev)
[![Live Demo](https://img.shields.io/badge/Live_Demo-app.kobik.dev-10B981?style=flat-square)](https://app.kobik.dev/login)
[![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://reactnative.dev)
[![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15_RLS-316192?style=flat-square&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io)
[![OR-Tools](https://img.shields.io/badge/OR--Tools_CP--SAT-4285F4?style=flat-square&logo=google&logoColor=white)](https://developers.google.com/optimization)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://docker.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://typescriptlang.org)

</div>

# Kobik HR — SME HR Management System

**Live interactive demo:** [app.kobik.dev/login](https://app.kobik.dev/login) *(1-click **"Demo Hesabıyla İncele"** button — `demo@kobik.dev` / `Demo-PCKZfEo3iIUX`, resets nightly)*  
**Marketing site:** [kobik.dev](https://kobik.dev) · **Free Turkish Labor Law tool:** [kobik.dev/araclar/yillik-izin-hesaplama](https://kobik.dev/araclar/yillik-izin-hesaplama)

A full-stack, multi-tenant Human Resources platform for **Small & Medium Enterprises (SMEs)**. One monorepo, three client/service applications, a shared REST + WebSocket API, and a dedicated **OR-Tools CP-SAT** scheduling worker for automated shift planning.

## Overview

Managing people in a growing business should not require expensive enterprise software. Kobik HR gives owners, managers, and employees a unified toolkit on **mobile and web**, covering onboarding, automated shift optimization, geofence-verified QR attendance, leave, shift swaps, performance goals, Turkish Labor Law / KVKK compliance, and realtime notifications.

## Screenshots

Captured from the running application with **fictional demo data** ("Defne Kafe"). The mobile screens were rendered through Expo's web build, so fonts and spacing can differ slightly from a physical device.

**Clickable mock:** download the repository and open [`mock/index.html`](mock/index.html) in a browser.

### Employee (mobile)

| Today | My shifts | Shift swaps | Leave |
|:---:|:---:|:---:|:---:|
| <img src="./assets/mockups/employee-home.png" alt="Today" width="200"> | <img src="./assets/mockups/employee-shifts.png" alt="My shifts" width="200"> | <img src="./assets/mockups/employee-swaps.png" alt="Shift swaps" width="200"> | <img src="./assets/mockups/employee-leaves.png" alt="Leave" width="200"> |

### Owner (mobile)

| Overview | Approvals | Attendance | QR session |
|:---:|:---:|:---:|:---:|
| <img src="./assets/mockups/owner-home.png" alt="Overview" width="200"> | <img src="./assets/mockups/owner-approvals.png" alt="Approvals" width="200"> | <img src="./assets/mockups/owner-attendance.png" alt="Attendance" width="200"> | <img src="./assets/mockups/owner-qr.png" alt="QR session" width="200"> |

### Web panel

**Overview**

<img src="./assets/mockups/web-overview.png" alt="Overview" width="900">

**Shift calendar**

<img src="./assets/mockups/web-shifts.png" alt="Shift calendar" width="900">

**Auto-generated schedule draft**

<img src="./assets/mockups/web-scheduler-draft.png" alt="Auto-generated schedule draft" width="900">

**Leave management**

<img src="./assets/mockups/web-leaves.png" alt="Leave management" width="900">

More context and live marketing demos: **[kobik.dev](https://kobik.dev)**

## At a glance

| | |
|---|---|
| **API surface** | 190+ REST operations + WebSocket realtime notifications + OpenAPI → TypeScript codegen |
| **Clients** | React Native (Expo) mobile app · React 19 web admin dashboard |
| **Backend** | FastAPI · SQLAlchemy 2 (`Mapped[]`) · PostgreSQL 15 (RLS) · Redis 7 · Silo (S3-compatible) |
| **Scheduling** | Dedicated OR-Tools CP-SAT Celery worker service (department-partitioned) |
| **Quality gates** | `mypy` 0 errors (271 files) · `ruff` · `import-linter` (3 contracts) · AST layer/tx gates |
| **Test suite** | 1,300+ API tests (>85% coverage, `≥90%` floors on critical modules) · 140+ scheduler · 80+ dashboard · 420+ mobile |
| **Security & Ops** | Gitleaks · Bandit · Semgrep · Trivy (fs + images) · OWASP ZAP · k6 SLO gate · Prometheus/Grafana · OTLP/Jaeger |

This README describes a **production-grade system** maintained in a private repository; this public repo is the portfolio showcase (architecture, engineering quality gates, screenshots, and sanitized code excerpts).

## Engineering & quality gates (S+ bar)

All architectural, security, performance, and coverage invariants are **enforced automatically in GitHub Actions CI**:

- **Database-level multi-tenant isolation (PostgreSQL RLS):**
  - Every tenant-scoped request sets `SET LOCAL app.current_tenant` with an `after_begin` SQLAlchemy session guard and a fail-closed sentinel UUID (`00000000-...`) when tenant context is absent.
  - Separate database roles (`kobhr_app` for runtime under RLS, `kobhr_migration` for Alembic DDL) plus CI lint checks preventing accidental `get_db` usage instead of `get_tenant_db`.
- **Strict layered architecture & transaction boundaries:**
  - `import-linter` enforces 3 architectural contracts (services are HTTP-free; routers never import feature ORM models; scheduler router accesses data exclusively through services).
  - AST architecture tests verify **0 direct DB calls** across all routers and **0 `commit()` calls** across all CRUD modules (single-commit boundary exclusively in service classes).
- **Static typing & test coverage:**
  - `mypy` passes with **0 errors** across 271 API source files and the scheduler service; `ruff` clean across the monorepo.
  - Combined API coverage exceeds **85%**, with CI-enforced **≥ 90% coverage floors** on critical modules (`auth`, `tenant`, `qr`, `leaves`).
  - Mobile app has **420+ unit tests** and **0 non-test `any`** (`@typescript-eslint/no-explicit-any` enforced repo-wide).
  - Automated **API Contract CI** verifies `packages/shared/openapi.json` and generated TypeScript types stay in lockstep with FastAPI schemas.
- **Security hardening:**
  - Web dashboard uses **`httpOnly` refresh cookies** + in-memory access tokens; WebSocket auth passes JWT via `Sec-WebSocket-Protocol` (never in URL query strings).
  - Token revocation via `token_version`; rate limits enforced on all public endpoints (verified by a meta-test); STRIDE threat model documented.
  - Security CI gates every PR with **Gitleaks**, **Bandit**, **Semgrep**, **Trivy** (filesystem + Docker images), and **OWASP ZAP baseline**.
- **Observability, performance & resilience:**
  - Structured JSON logs with end-to-end `request_id` propagation (including Celery scheduler tasks), Prometheus RED dashboards & alerts, optional OpenTelemetry + local Jaeger tracing, and `/health/live` vs `/health/ready` probe separation.
  - **k6** load testing suite (100 companies / 5,000 users model) with a 30-second CI smoke SLO gate (`p95 < 250ms`, `p99 < 700ms`, error rate `< 0.1%`).
  - Pure-ASGI admission control & security middlewares; documented zero-server backup/restore drill and expand/contract migration runbook; digest-pinned `pgsty/silo` S3 storage.

## Try it

- **Live demo:** [app.kobik.dev/login](https://app.kobik.dev/login) with the one-click demo account button.
- **Product walkthrough** and free Turkish Labor Law tools: **[kobik.dev](https://kobik.dev)**.

## Builder's note

I built Kobik HR because growing SMEs often juggle spreadsheets, chat threads, and generic tools that were never meant for workforce operations. I wanted one coherent stack—mobile-first for employees, a focused web panel for owners—without importing full enterprise HR suites.

What challenged me most:

- **Enforcing tenant isolation at the database layer** — PostgreSQL RLS with transaction-scoped `SET LOCAL`, role separation, and cross-tenant integration tests so a missing `WHERE company_id = ...` can never leak data.
- **Splitting concerns cleanly** — API, mobile, dashboard, and an OR-Tools CP-SAT scheduler as separate deployable units while sharing one domain model and an OpenAPI-generated TypeScript contract.
- **QR attendance with anti-spoofing** — Short-lived, rotating Redis session tokens paired with server-side geofence validation and mock-location rejection.
- **RBAC in the mobile app** — Parallel navigation patterns for owners/managers vs employees (Feature-Slice Design), without duplicating business logic on the client.

If you're reviewing this for hiring: the private codebase is where day-to-day delivery happens; this repo is the story, architecture summary, screenshots, and sanitized code excerpts. Feedback welcome via [Issues](https://github.com/opanda01/sme-hr-management-showcase/issues/new/choose) (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## Architecture

```
monorepo/
├── apps/
│   ├── api/          # FastAPI backend (Python 3.11, SQLAlchemy 2, PostgreSQL RLS)
│   ├── mobile/       # React Native / Expo app (FSD, TypeScript)
│   ├── dashboard/    # React 19 / Vite 7 web admin panel
│   └── scheduler/    # OR-Tools CP-SAT shift optimization Celery worker
├── packages/
│   └── shared/       # OpenAPI schema & generated TypeScript API contract
├── loadtest/         # k6 scenarios, SLO thresholds & CI smoke test
└── docs/             # ADRs (0001–0006), threat model, runbooks (private repo)
```

| Layer | Technology |
|-------|------------|
| **Backend API** | FastAPI · SQLAlchemy 2 (`Mapped[]`) · PostgreSQL 15 (RLS) · Redis 7 |
| **Mobile** | React Native · Expo · Zustand · NativeWind · TypeScript |
| **Web dashboard** | React 19 · Vite 7 · Tailwind CSS 4 · Zustand · Vitest |
| **Scheduler** | Python · Google OR-Tools (CP-SAT) · Celery |
| **Infrastructure** | Docker Compose · Caddy · Silo (S3) · Prometheus · Grafana · OTLP/Jaeger · GitHub Actions · EAS |

See [docs/architecture.md](docs/architecture.md) for request flow, tenant isolation, scheduling and QR check-in diagrams.

## Core features

### Authentication & access control

- Role-based access: Superadmin / Owner / Manager / Employee
- Company registration with superadmin approval & dynamic invite codes
- JWT auth (`httpOnly` refresh cookie on web, SecureStore on mobile), `token_version` revocation
- Email verification, single-use password reset codes, per-account login throttling

### Shift management & automated scheduling

- Create, bulk-create, update, and cancel shifts with overlap & daily work-limit checks
- **OR-Tools CP-SAT auto-scheduler**: shift templates, staff roles, employee preferences, draft review & row-locked approval
- Shift swap workflow: employee → peer response → manager approval

### Leave management & Turkish Labor Law / KVKK compliance

- Leave types (Annual / Sick / Personal / Unpaid) with file attachments and approval notifications
- **Turkish Labor Law (4857)**: seniority & age-based minimum annual leave calculation, Turkish public holidays bootstrap, 11-hour daily work limit checks, overtime summary, SGK preview
- **KVKK compliance**: versioned platform legal texts, explicit consent recording, employee data export, deletion request workflow & audit logs

### QR & geofenced attendance

- Manager starts a QR session (rotating token in Redis)
- Employee camera scan at check-in with server-side **geofence radius verification**, mock-location rejection, and cooldown
- Live daily attendance summary, date-range reports, and automatic return from temporary department assignments on check-out

### Organization, performance & communications

- Departments, employee transfers, and expiring temporary department assignments
- Performance management: numeric/milestone goals, progress tracking, review periods & evaluations
- Pinnable announcements with attachments & read receipts; anonymous/identified feedback
- Realtime WebSocket notifications + email/SMS/push dispatcher; S3-backed documents & CSV/PDF exports

## API

The backend exposes **190+ REST operations** and WebSocket channels across:

`auth` · `users` · `admin` · `companies` · `departments` · `employees` · `shifts` · `leaves` · `shift-swaps` · `qr` · `attendance` · `performance` · `feedback` · `announcements` · `scheduler` · `dashboard` · `reports` · `notifications` · `files` · `legal`

## Code examples

Sanitized excerpts from the production monorepo (not runnable as-is): **[examples/](examples/)**

- **API** — shift swap router (RBAC, Pydantic, multi-step approval)
- **Mobile** — Expo QR attendance scanner (camera, token parsing, UI state)
- **Scheduler** — OR-Tools CP-SAT shift assignment core

See [examples/README.md](examples/README.md) for context and production source paths.

## Status

This repository is a **public showcase** for portfolio and product marketing. **Production source and ongoing development** are maintained in a **private repository**.

**Contributions:** pull requests are not accepted. Open a **Portfolio feedback** issue or see [CONTRIBUTING.md](CONTRIBUTING.md).

## License & contact

This showcase repository is provided for portfolio and demonstration purposes only. See [LICENSE](LICENSE.md) in this repository. Product inquiries: [kobik.dev](https://kobik.dev).

---

Built by [kobik.dev](https://kobik.dev)

<div align="center">
<sub>FastAPI · React Native · React 19 · PostgreSQL RLS · Redis · Silo (S3) · OR-Tools · Docker · Prometheus · k6</sub>
</div>
