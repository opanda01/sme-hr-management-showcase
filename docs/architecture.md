# Architecture overview

A high-level tour of Kobik HR. The production source is private; this page describes how the pieces fit together.

## System context

```mermaid
flowchart LR
  M[Mobile app<br/>Expo / React Native] --> P[Caddy<br/>reverse proxy]
  W[Web admin panel<br/>React / Vite] --> P
  P --> A[API<br/>FastAPI + WebSocket]
  A --> DB[(PostgreSQL<br/>row-level security)]
  A --> R[(Redis<br/>cache, QR, rate limits, queue)]
  A --> S[(S3-compatible<br/>object storage)]
  R --> K[Scheduler worker<br/>Celery + OR-Tools CP-SAT]
  K --> DB
  A --> N[Email and push providers]
```

## Monorepo layout

| Unit | Responsibility |
|------|----------------|
| `apps/api` | REST and WebSocket API, organised by feature (identity, organisation, workforce, leave, attendance, performance, communications, legal, files, reports) |
| `apps/scheduler` | Turns a shift template, staff and preferences into a draft schedule |
| `apps/mobile` | One app with separate navigation for owners/managers and employees |
| `apps/dashboard` | Web panel for owners and managers |
| `packages/shared` | OpenAPI schema and generated TypeScript types used by the clients |

## Backend layering

```mermaid
flowchart TD
  Router[Router<br/>HTTP, auth, validation] --> Service[Service<br/>business rules, transaction boundary]
  Service --> CRUD[CRUD<br/>queries, flush only]
  CRUD --> DB[(PostgreSQL)]
```

Import contracts and syntax-tree tests in CI keep routers away from the database and keep commits inside services.

## Tenant isolation

```mermaid
sequenceDiagram
  participant C as Client
  participant A as API
  participant D as PostgreSQL
  C->>A: Request with access token
  A->>A: Resolve user, role and company
  A->>D: BEGIN, SET LOCAL app.current_tenant
  D->>D: Row-level security filters every tenant table
  D-->>A: Rows of that company only
  A-->>C: Response
```

The API connects with a database role that cannot bypass row-level security; migrations use a separate role.

## Automated scheduling

```mermaid
flowchart LR
  T[Template and staff roles] --> G[Generate request]
  Pref[Employee preferences<br/>and approved leave] --> G
  G --> Solve[CP-SAT solver]
  Solve --> Draft[Draft for review]
  Draft -->|approve| Shifts[Published shifts]
  Draft -->|reject| X[Discarded]
```

Nothing is published without a manager's approval.

## QR check-in

```mermaid
sequenceDiagram
  participant Mgr as Manager device
  participant A as API
  participant R as Redis
  participant E as Employee phone
  Mgr->>A: Start QR session
  A->>R: Store short-lived token
  Mgr->>Mgr: Show rotating QR code
  E->>A: Check in with token and location
  A->>R: Validate token
  A->>A: Check distance to workplace
  A-->>E: Attendance recorded (location is not stored)
```

## Delivery

GitHub Actions runs tests, type checks, lint, API contract checks and security scans. Production deployment needs a manual approval, takes a database backup before migrating, runs a health check and rolls the application back if it fails.
