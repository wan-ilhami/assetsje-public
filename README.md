# AssetsJe

**Multi-company IT asset management and helpdesk, in one workspace per company.**

AssetsJe tracks every laptop, server, switch and licence a company owns, from purchase order to write-off, and runs the IT helpdesk around it. One deployment serves many companies; each company sees only its own data.

## Screenshots

![Dashboard](./assets/screenshots/dashboard.png)

| | |
|---|---|
| ![Asset inventory](./assets/screenshots/assets.png) | ![Helpdesk tickets](./assets/screenshots/tickets.png) |

All data shown is generated demo data for a fictional company.

## What's inside

- **Asset inventory**: register, tag, scan (barcode/QR) and audit hardware; warranty and lease expiry radar; CSV import with column mapping; depreciation register.
- **Helpdesk and maintenance**: tickets with SLA escalation (Critical 4h → Low 48h), a Kanban board, preventive maintenance schedules and job sheets.
- **Procurement and billing**: purchase requests and orders, vendor and telco bill tracking.
- **People lifecycle**: joiner/mover/leaver workflows, equipment handover with e-signature, account requisitions.
- **Floor plans and network topology**: desk-level hardware allocation and a switch/port dependency graph with outage blast-radius simulation.
- **Governance**: role-based access on every endpoint, soft delete with a full audit trail, software licence compliance, write-offs with destruction certificates.

## Architecture

See [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## What this repository is

The **public** showcase of AssetsJe. The application code lives in a private repository. This repo holds only the product overview, architecture notes, versions and screenshots: no source code, credentials, internal URLs or personal data.
