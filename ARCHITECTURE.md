# Architecture

A public-safe outline of how AssetsJe is built.

## Stack

- **Frontend**: React 18 + TypeScript, built with Vite, styled with Tailwind CSS, state in Zustand stores plus React context for auth, theme and toasts. Installable as a PWA so the barcode scanner works on a phone.
- **Backend**: ASP.NET Core 9 Web API in a clean-architecture layout: Domain (entities), Application (DTOs, interfaces), Infrastructure (EF Core, persistence), WebAPI (controllers, middleware, background workers).
- **Database**: PostgreSQL 16 through EF Core 9.

## Multi-tenancy

Every row carries a tenant id. A middleware resolves the tenant for each request from the `tenant_id` claim in the signed-in user's token; a tenant-override header is honoured only for SuperAdmin. EF Core global query filters add the tenant condition to every query, so one company can never read another company's records. Ids sent by the client (asset, user, vendor, location) are checked against the caller's tenant before they are saved. Automated tests check that isolation, including that an unauthenticated call returns nothing.

## Data lifecycle

Deletes are soft: a deleted row keeps its history for the audit trail and is hidden by the same global query filter. Unique indexes (asset tags, serial numbers, emails) are partial, so a deleted record's tag or email can be reused. Document numbers follow a timestamped `PREFIX-date-time-suffix` pattern.

## Helpdesk workflow

Ticket status changes follow an allowed-transition map. A resolved ticket closes only after the reporter confirms the fix; employees see only the tickets they reported.

## Background work

A hosted worker generates preventive-maintenance work orders on schedule and evaluates ticket SLAs for escalation.

## Auth

JWT bearer tokens issued by the API; role-based permissions (SuperAdmin, admin, technician, employee) enforced on every API endpoint and mirrored in the UI. Login checks the password before anything else is revealed, rejects inactive users and suspended workspaces, and asks for a workspace when one email belongs to several companies. Auth endpoints are rate-limited per IP, outgoing webhook tests refuse private and loopback addresses, and licence keys are masked for non-admin roles.

## Testing

18 xUnit tests cover tenant isolation and the tenant middleware, login rules, soft delete, ticket confirmation, SLA breach thresholds and depreciation maths.
