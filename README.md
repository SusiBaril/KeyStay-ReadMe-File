# KeyStay

A multi-landlord tenant and property management platform. Landlords manage properties, units, residents, leases, billing, and payments from a web admin panel, and tenants use a mobile app to view their lease and balance, pay rent, and report problems.

> Personal full-stack project, built end to end: planning, architecture, database design, API, web, mobile, CI/CD, and deployment.

**Status:** In active development. The backend for landlords and tenants is built and tested; the admin web app is under construction. See [Project Status](#project-status) for what is done and what is next.

---

## The Problem

Landlords and property managers often track leases, rent, and maintenance through spreadsheets and chat apps. Tenants have no single place to see what they owe, pay, or report an issue. KeyStay gives landlords one place to run their properties and gives tenants a simple mobile app.

## Users and Roles

| Role                 | Platform               | What they do                                                                                            |
| -------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **Landlord / Admin** | Web (and mobile later) | Manage properties, units, residents, leases, billing, payments, maintenance requests, and announcements |
| **Tenant**           | Mobile                 | View lease and balance, pay rent, submit maintenance requests, read announcements                       |

A landlord can own several properties (scattered-site housing), each with its own units. One account can belong to several organizations, so the same person can be a landlord in one and a tenant in another.

## Key Feature: Tenant Join Code

Landlords do not create tenant accounts by hand. Instead:

1. The landlord picks a unit and generates a one-time invite code, shown as `XXX-XXX`.
2. The tenant signs up and enters the code.
3. The tenant is added to that landlord's tenant list, linked to the right unit.

Design decisions behind it:

- Codes are tied to one organization and one unit, so a tenant can never land in the wrong landlord's list.
- Only a **hash** of the code is stored. The landlord sees the plain code once, when it is created.
- Codes are 6 characters from an alphabet without look-alikes (no `0`, `O`, `1`, `I`), generated with a cryptographic random source.
- Codes are single-use, expire, and can be revoked.
- Redeeming is atomic: one conditional update claims the code, so two simultaneous redeems cannot both succeed. Claim, membership, and resident profile are created in one transaction.
- Wrong, used, expired, and revoked codes all return the same error, and failed attempts are rate-limited per user.

## Features

**Built (API)**

- Signup, login, refresh-token rotation with reuse detection, and logout
- Properties and units, scoped to the landlord's organization
- Tenant invite codes: create, list, revoke, and redeem
- Residents list and leases (one active lease per unit, rent snapshot on the lease)
- Monthly rent invoices with no double-billing, and payments with overpayment protection
- Scheduled monthly billing job
- Tenant-facing endpoints: a tenant's own residency, lease, invoices, balances, and payments

**Built (web)**

- Login with automatic session restore and token refresh
- Dashboard shell with a grouped sidebar, header, and the shadcn theme
- Properties list

**Planned**

- Dashboard numbers: collected, outstanding, overdue, and occupancy
- Add, edit, and archive properties; units and invite-code screens
- Residents, leases, invoices, and payments pages
- Maintenance requests with photos, announcements, and push notifications
- Tenant mobile app, online payment gateway, and reports

## Tech Stack

| Layer                | Technology                                                                     |
| -------------------- | ------------------------------------------------------------------------------ |
| Web admin            | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, React Router, TanStack Query |
| Mobile               | React Native with Expo and Expo Router (planned)                               |
| Backend              | Node.js, Express, TypeScript                                                   |
| Database             | PostgreSQL with Prisma ORM                                                     |
| Validation           | Zod, with schemas shared by the API and the web app                            |
| Background jobs      | BullMQ with Redis, run by a separate worker process                            |
| Auth                 | JWT access tokens (jose) and rotating refresh tokens, bcrypt for passwords     |
| Testing              | Vitest and Supertest against a separate Postgres test database                 |
| File storage         | S3-compatible object storage (planned)                                         |
| Payments             | Gateway behind a provider interface, such as PayMongo or Xendit (planned)      |
| Tooling              | pnpm workspaces monorepo, ESLint, Prettier, Husky, lint-staged                 |
| CI/CD                | GitHub Actions                                                                 |
| Local infrastructure | Docker Compose (PostgreSQL and Redis)                                          |

## Architecture

A **modular monolith**: one Express API with clear modules (auth, properties, leases, billing, payments, tenant), plus a separate worker process for scheduled jobs. It would be split into services only if scale demanded it.

```
Web Admin (React)  ─┐
                    ├──>  Express API (TypeScript) ──> PostgreSQL
Mobile (Expo)      ─┘            │
                                 └──> Redis <── Billing worker (BullMQ)
                                                     │
                                                     └──> PostgreSQL

Planned: object storage (photos), payment gateway (webhooks),
         push / email / SMS providers
```

### Repository Layout

```
keystay/
├── apps/
│   ├── api/        Express + Prisma backend, tests, and the billing worker
│   ├── web/        React admin panel
│   └── mobile/     Expo tenant app (planned)
└── packages/
    └── schemas/    Shared Zod schemas
```

## Data Model

```
Organization → Property → Unit → Lease → Invoice → Payment
```

Supporting tables: User, Membership, InviteCode, RefreshToken, ResidentProfile. Planned: MaintenanceRequest, Announcement, Notification, AuditLog.

Key design choices:

- **Multi-landlord from day one.** Every landlord-owned table carries an `organizationId`, and every query is scoped by it. A user can belong to several organizations through a `Membership` table that holds their role.
- **Money is never stored as a float.** Amounts use exact decimal types, are sent as strings, and are never rounded through JavaScript numbers.
- **Balances are derived, not stored.** An invoice's balance is its amount minus the sum of its payments, so it cannot drift out of sync. Payments are never edited or deleted.
- **Leases keep their own rent.** Rent is copied from the unit when a lease is created, so a later rent change never rewrites an existing agreement.
- **The database enforces billing rules.** A unique rule on lease, period, and type makes a duplicate charge impossible, even if the job runs twice.

## Security by Design

- Short-lived access tokens, plus single-use refresh tokens: reusing an old one revokes the whole session
- Passwords hashed with bcrypt; invite codes and refresh tokens stored only as hashes
- Login returns one generic error for a wrong password and an unknown email
- Role-based access plus per-record ownership checks, with the organization taken from the verified URL and token, never from the request body
- Another landlord's or tenant's records return `404`, the same as a missing record
- Tenants are scoped by their own user ID, and tenant responses list their fields explicitly so internal IDs never leak
- Rate limiting on login, signup, and invite redemption
- A global error handler that never exposes stack traces or internal details
- Secrets kept in environment variables and GitHub Actions secrets, never in the repository

## Testing

77 automated tests run against a real PostgreSQL database, locally and in CI. A guard refuses to run them against any database that is not the test database.

- **Data isolation:** one landlord can never list, create, read, edit, or delete another landlord's properties, units, invites, leases, invoices, or payments, and a tenant never sees a neighbor's or another landlord's data
- **Concurrency:** two simultaneous invite redeems, lease creations, invoice generations, or payments that together would overpay each produce exactly one winner
- **Money:** exact balances, overpayment rejected with nothing recorded, no double-billing when a month is run twice
- **Time zones:** the billing month is worked out in Asia/Manila, not server time
- **Security:** smuggled IDs in request bodies are ignored, and responses never contain hashes or internal fields

## Engineering Practices

- Short-lived feature branches merged by pull request into a protected `main`, each with a written description
- CI on every push and pull request: formatting, linting, type-checking, build, database migrations, and the full test suite
- Pre-commit hooks that lint and format staged files
- Strict TypeScript across the whole stack, with validation schemas shared between API and web
- Database changes tracked as versioned migrations
- Work delivered in thin vertical slices, from API to database to screen

## Project Status

| Area                                                                                                          | Status  |
| ------------------------------------------------------------------------------------------------------------- | ------- |
| Monorepo, tooling, and CI (format, lint, type-check, build, migrations, and tests against a Postgres service) | Done    |
| PostgreSQL and Prisma setup, migrations, and seed data for two sample landlords                               | Done    |
| Schema: 11 tables covering organizations, users, properties, units, invites, leases, invoices, and payments   | Done    |
| Authentication: signup, login, refresh-token rotation with reuse detection, logout, rate limiting             | Done    |
| Properties and units API, scoped to the landlord's organization                                               | Done    |
| Tenant invite flow: hashed single-use codes, atomic redeem, expiry, revocation                                | Done    |
| Residents and leases: one active lease per unit, rent snapshot on the lease                                   | Done    |
| Billing: monthly invoices with no double-billing, payments with overpayment protection, derived balances      | Done    |
| Scheduled monthly invoice generation (BullMQ worker, Manila time)                                             | Done    |
| Tenant-facing API: own residency, lease, invoices, and balances                                               | Done    |
| Global error handling                                                                                         | Done    |
| Automated tests (77): auth, isolation, invites, leases, invoices, payments, billing job, tenant API           | Done    |
| Admin web: login, session handling, theme, dashboard shell, grouped sidebar, properties list                  | Done    |
| Admin web: dashboard numbers                                                                                  | Next    |
| Admin web: add, edit, and archive properties; units and invite-code screens                                   | Planned |
| Admin web: residents, leases, invoices, and payments pages                                                    | Planned |
| Maintenance requests and announcements                                                                        | Planned |
| Audit log of sensitive actions                                                                                | Planned |
| Mobile app for tenants                                                                                        | Planned |
| Online payment gateway                                                                                        | Planned |
| Deployment and monitoring                                                                                     | Planned |

**Known limitation:** the web app keeps the refresh token in `localStorage` for now. Before deployment it moves to an `httpOnly` cookie with CSRF protection.

## Roadmap

1. Dashboard numbers, then property and unit management in the web app
2. Invite-code, residents, leases, invoices, and payments screens
3. Move the refresh token to an `httpOnly` cookie
4. Maintenance requests with photo uploads, announcements, and push notifications
5. Expo mobile app for tenants
6. Online payment gateway with idempotent webhooks
7. Security review and load testing
8. Deployment with automated releases, backups, and monitoring

Later: document storage, meter readings and utility splitting, late fees and proration, e-signatures, in-app chat, and multi-country support with configurable taxes.

## What I Practiced

- Designing a multi-tenant data model and enforcing data isolation, with tests that attack it
- Concurrency control: atomic claims, row locks inside transactions, and race-condition tests
- Modeling money and billing correctly (decimals, derived balances, idempotent jobs)
- Planning a secure invite and onboarding flow, and secure session handling with rotating refresh tokens
- Background jobs with a scheduler, retries, and time-zone-aware billing
- Setting up a TypeScript monorepo with shared validation schemas
- Building a CI pipeline against a real database, and a protected-branch workflow
- Building an admin UI on a component library with a design system

## Author

**Susi Baril**
GitHub: [@SusiBaril](https://github.com/SusiBaril)
