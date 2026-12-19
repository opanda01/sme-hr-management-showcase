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

*Design previews* (Figma-derived mobile mockups and marketing web panel demos). The production apps may differ slightly in layout and copy.

### Mobile (design previews)

| Employee home | QR attendance | Leave request |
|:---:|:---:|:---:|
| ![Employee home — design preview](./assets/screenshots/mobile-employee-home.png) | ![QR attendance — design preview](./assets/screenshots/mobile-qr-attendance.png) | ![Leave request — design preview](./assets/screenshots/mobile-leave-request.png) |

| Manager dashboard | Approvals | Roster |
|:---:|:---:|:---:|
| ![Manager dashboard — design preview](./assets/screenshots/mobile-manager-dashboard.png) | ![Approvals — design preview](./assets/screenshots/mobile-approvals.png) | ![Staff roster — design preview](./assets/screenshots/mobile-roster.png) |

### Web admin (design previews)

| Panel overview | Shifts | Auto-scheduling |
|:---:|:---:|:---:|
| ![Web panel overview — design preview](./assets/screenshots/web-panel-overview.png) | ![Shifts — design preview](./assets/screenshots/web-shifts.png) | ![Auto-scheduling — design preview](./assets/screenshots/web-auto-scheduling.png) |

More context and live marketing demos: **[kobik.dev](https://kobik.dev)**

## At a glance

| | |
|---|---|
| **API surface** | 120+ REST endpoints + WebSocket realtime notifications + OpenAPI → TypeScript codegen |
| **Clients** | React Native (Expo) mobile app · React 19 web admin dashboard |
| **Backend** | FastAPI · SQLAlchemy 2 (`Mapped[]`) · PostgreSQL 15 (RLS) · Redis 7 · Silo (S3-compatible) |
| **Scheduling** | Dedicated OR-Tools CP-SAT Celery worker service (department-partitioned) |
| **Quality gates** | `mypy` 0 errors (271 files) · `ruff` · `import-linter` (3 contracts) · AST layer/tx gates |
| **Test suite** | 590+ API unit + integration tests (>85% combined, `≥90%` on critical modules) · 74 dashboard · 410 mobile |
| **Security & Ops** | Gitleaks · Bandit · Semgrep · Trivy (fs + images) · OWASP ZAP · k6 SLO gate · Prometheus/Grafana · OTLP/Jaeger |

This README describes a **production-grade system** maintained in a private repository; this public repo is the portfolio showcase (architecture, engineering quality gates, design previews, and sanitized code excerpts).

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
  - Mobile app has **410 unit tests** and **0 non-test `any`** (`@typescript-eslint/no-explicit-any` enforced repo-wide).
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

- **Today:** Explore the product walkthrough, interactive previews, and free Turkish Labor Law tools at **[kobik.dev](https://kobik.dev)**.
- **Planned:** One-click **guest demo** (read-only tenant with seeded data, daily reset, rate limits).

## Builder's note

I built Kobik HR because growing SMEs often juggle spreadsheets, chat threads, and generic tools that were never meant for workforce operations. I wanted one coherent stack—mobile-first for employees, a focused web panel for owners—without importing full enterprise HR suites.

What challenged me most:

- **Enforcing tenant isolation at the database layer** — PostgreSQL RLS with transaction-scoped `SET LOCAL`, role separation, and cross-tenant integration tests so a missing `WHERE company_id = ...` can never leak data.
- **Splitting concerns cleanly** — API, mobile, dashboard, and an OR-Tools CP-SAT scheduler as separate deployable units while sharing one domain model and an OpenAPI-generated TypeScript contract.
- **QR attendance with anti-spoofing** — Short-lived, rotating Redis session tokens paired with server-side geofence validation and mock-location rejection.
- **RBAC in the mobile app** — Parallel navigation patterns for owners/managers vs employees (Feature-Slice Design), without duplicating business logic on the client.

If you're reviewing this for hiring: the private codebase is where day-to-day delivery happens; this repo is the story, architecture summary, design previews, and sanitized code excerpts. Feedback welcome via [Issues](https://github.com/opanda01/sme-hr-management-showcase/issues/new/choose) (see [CONTRIBUTING.md](CONTRIBUTING.md)).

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

## Core features

### Authentication & access control

- Role-based access: Superadmin / Owner / Manager / Employee
- Company registration with superadmin approval & dynamic invite codes
- JWT auth (`httpOnly` refresh cookie on web, SecureStore on mobile), `token_version` revocation
- Email & SMS OTP verification, single-use password reset codes, per-account login throttling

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
- Employee camera scan with server-side **geofence radius verification**, mock-location rejection, and cooldown
- Live daily attendance summary, date-range reports, and automatic return from temporary department assignments on check-out

### Organization, performance & communications

- Departments, employee transfers, and expiring temporary department assignments
- Performance management: numeric/milestone goals, progress tracking, review periods & evaluations
- Pinnable announcements with attachments & read receipts; anonymous/identified feedback
- Realtime WebSocket notifications + email/SMS/push dispatcher; S3-backed documents & CSV/PDF exports

## API

The backend exposes **120+ REST endpoints** and WebSocket channels across:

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
