# AssetsJe

**Multi-company IT asset management and helpdesk, in one workspace per company.**

AssetsJe tracks every laptop, server, switch and licence a company owns, from purchase order to write-off, and runs the IT helpdesk around it. One deployment serves many companies; each company sees only its own data. It is for IT teams (admins, branch managers, technicians) and the employees who raise requests and receive equipment.

## Screenshots

![Dashboard](./assets/screenshots/dashboard.png)

| | |
|---|---|
| ![Asset inventory](./assets/screenshots/assets.png) | ![Helpdesk tickets](./assets/screenshots/tickets.png) |
| ![Office floor plan](./assets/screenshots/floor-plan.png) | ![Network topology](./assets/screenshots/network-map.png) |
| ![Procurement](./assets/screenshots/procurement.png) | ![Software licences](./assets/screenshots/licences.png) |

![Audit trail](./assets/screenshots/audit-trail.png)

All data shown is generated demo data for fictional companies.

## Features

**Assets**
- Asset register with tags, serials, categories, specs, cost fields and custodian; server-side search, filter, sort and paging; saved views and column chooser.
- Barcode and QR scanning (camera, installable PWA), label sheets (3x8), scan-to-ticket labels.
- Quick check-in/out and movement history; stocktake audits; network discovery import.
- CSV import with column mapping and a dry run; CSV export; financial register with depreciation.
- Warranty and lease expiry radar; failure-risk radar; hardware sub-component upgrade and swap history.
- Fleet refresh and buyback planning.
- Asset lifecycle rules: written-off and disposed assets are final.

**Helpdesk and maintenance**
- Tickets with an allowed-status flow, table and Kanban views, SLA watchdog with escalation (Critical 4h to Low 48h), reporter confirmation and rating.
- Preventive maintenance schedules, generated work orders, checklists, job sheets and a maintenance calendar.
- Self-service portal: employees see and raise tickets for their own assets.
- Service to-do list.

**Procurement and billing**
- Hardware requisitions through PR, PO and goods received, with PO documents and quotation comparison.
- Multi-currency view (MYR, USD, SGD, EUR, GBP, JPY).
- Vendor AMC agreements and SLAs; vendor and telco bill tracking.
- Account requisitions.

**Licences**
- Software contracts with seat allocation, renewal alerts and over-allocation exposure.
- Shadow IT scanner and true-up with dormant seat recovery.

**People lifecycle**
- Joiner, mover and leaver workflows.
- Equipment handover with e-signature and a server-generated PDF.
- Surveys and a feedback ledger.

**Facilities**
- Interactive floor plans: levels, desks, zoning, desk-level hardware allocation.
- Network topology graph with an outage blast-radius drill.

**Write-offs and sustainability**
- Write-offs with signed approval and destruction certificates.
- Green IT / ESG dashboard: embodied carbon, power use, e-waste diversion.

**Governance and security**
- Roles (SuperAdmin, company admin, branch manager, technician, employee), a permission matrix editable per tab, user management.
- Hash-chained audit trail with server-side verification.
- Sessions in httpOnly cookies with rotating refresh tokens, account lockout, rate limits, optional single sign-on.
- Soft delete, per-company data isolation, optimistic concurrency (a lost save race is reported, not overwritten).
- SOP and IT policy document library.
- Home mode: a household device register in place of the dashboard.

**Automation and integrations**
- Slack, Teams, Discord and custom webhook alerts; email reminders for expiring warranties and licences.
- Calendar feed (ICS) for warranty and renewal dates.
- Workflow automation rules; command palette (Ctrl K) and keyboard shortcuts; light and dark themes.
- Prometheus-style metrics endpoint and health checks.

## Tech stack

React 19, TypeScript, Vite 8, Tailwind CSS 4, TanStack Query, Zustand; ASP.NET Core 9, EF Core 9, PostgreSQL; xUnit and Playwright tests.

## How it is built

A single-page app talks to a clean-architecture .NET API (Domain, Application, Infrastructure, WebAPI). Every row carries a company id and a global query filter keeps companies apart. A background worker generates maintenance work orders, escalates SLAs and scans for expiring items. See [`ARCHITECTURE.md`](./ARCHITECTURE.md) and [`VERSIONS.md`](./VERSIONS.md).

## What this repository is

The **public** showcase of AssetsJe. The application code lives in a private repository. This repo holds only the product overview, architecture notes, versions and screenshots: no source code, credentials, internal URLs or personal data.
