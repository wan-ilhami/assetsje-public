# Architecture

A public-safe outline of how AssetsJe is built.

## Stack

- **Frontend**: React 18 + TypeScript, built with Vite, styled with Tailwind CSS, state in Zustand stores plus React context for auth, theme and toasts. Installable as a PWA so the barcode scanner works on a phone.
- **Backend**: ASP.NET Core 9 Web API in a clean-architecture layout: Domain (entities), Application (DTOs, interfaces), Infrastructure (EF Core, persistence), WebAPI (controllers, middleware, background workers).
- **Database**: PostgreSQL 16 through EF Core 9.

## Multi-tenancy

Every row carries a tenant id. A middleware resolves the tenant for each request from the signed-in user, and EF Core global query filters add the tenant condition to every query, so one company can never read another company's records. Automated tests check that isolation, including that an unauthenticated call returns nothing.

## Background work

A hosted worker generates preventive-maintenance work orders on schedule and evaluates ticket SLAs for escalation.

## Auth

JWT bearer tokens issued by the API; role-based permissions (SuperAdmin, admin, technician, employee) enforced in both the API and the UI.

## Testing

xUnit tests cover tenant isolation, SLA breach thresholds and depreciation maths.
