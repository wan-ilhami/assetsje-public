# Versions

| Package  | Stack                                                  |
|----------|--------------------------------------------------------|
| frontend | React 19, TypeScript, Vite 8, Tailwind 4, TanStack Query |
| backend  | ASP.NET Core 9, EF Core 9, PostgreSQL                  |

## 2026-12

- 2026-12-04: Server-verified audit hash chain, paging, row versions, user management, webhook alerts with retry.
- Asset list filters, sorts and pages on the server; saved views.
- Preventive-maintenance schedules stored on the server; employees see tickets for their own assets; ticket emails.
- Handover PDF generated on the server.
- Every list and form moved to TanStack Query; label wiring, empty states and an unsaved-changes warning across forms; segmented light/dark theme toggle.
- Stronger login lockout (per email and address, rolling window).
- Metrics endpoint for monitoring.

## 2026-11

- 2026-11-30: one asset lifecycle, ratings only by the reporter once, frozen job sheets cannot be deleted, audit writer unified.
- 2026-11-28: custom roles can grant the Audit, JML and Topology tabs; test coverage raised.
- 2026-11-24: EF migrations, cookie sessions with refresh and revocation, lockout, persisted notification settings, reminders, scan-to-ticket labels, home mode, single sign-on, calendar feed.
- 2026-11-23: first release (1.0.0), then 1.1.0 hardening: role-gated API, tenant from the token, tenant-checked references, soft delete with reusable tags, ticket confirmation by the reporter.
