# Architecture

A public-safe outline of how AssetsJe is built.

```mermaid
flowchart LR
  B[Browser app] -->|session cookies| N[Web server]
  N --> A[.NET API]
  A -->|EF Core| P[(PostgreSQL)]
  W[Background worker] --> P
  W -->|optional| S[Email]
  A -->|alerts| H[Slack / Teams / Discord]
  A -.->|optional| I[Single sign-on]
```

## Stack

- **Frontend**: React 19 + TypeScript, Vite, Tailwind CSS 4. Server data through TanStack Query; Zustand keeps only UI state. Installable as a PWA so the barcode scanner works on a phone.
- **Backend**: ASP.NET Core 9 Web API, clean layers: Domain (entities, lifecycle rules), Application (DTOs, interfaces), Infrastructure (EF Core, migrations, seed), WebAPI (controllers, middleware, background workers).
- **Database**: PostgreSQL through EF Core 9 migrations, applied on start.

## Multi-tenancy

Every row carries a tenant id, taken from the signed-in user's token. Global query filters add the tenant condition (and hide deleted rows) to every query, so one company cannot read another's records. Ids sent by the client are checked against the caller's company before saving. Tests cover that isolation.

## Data lifecycle

Deletes are soft and keep history for the audit trail. Unique indexes are partial, so a deleted record's tag or email can be reused. The main records carry a row version: a save that lost a race returns a conflict.

## Auth and sessions

Short-lived access cookie plus a rotating refresh token (stored hashed); reuse of a rotated token revokes the user's sessions. Roles are enforced on every endpoint and mirrored in the UI. Login is rate-limited and locks after repeated failures. Optional single sign-on with a central identity provider. Webhook targets must be public addresses.

## Audit trail

Every audit event is chained to the previous one with a SHA-256 hash; the server can verify the chain and report the first broken link.

## Background work

A hosted worker runs every 30 minutes: preventive-maintenance work orders, SLA escalation, expiring warranty and licence reminders. Alerts go out through an in-process queue with retries.

## Testing

About 210 xUnit tests (tenant isolation, sessions, permissions, SLA, workers, controllers), frontend unit tests and a Playwright smoke test.
