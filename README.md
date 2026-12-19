# NYGBCA · SportsFes BC

<img src="public/favicon/web-app-manifest-192x192.png" width="72" height="72" alt="NYGBCA app icon" />

**A QR-code-based entry and exit management system for school festivals.**  
体育祭入退場管理システム

NYGBCA is a full-stack web application designed to help festival organizers register participants, organize them into groups, and record entry and exit status at event checkpoints. It brings registration, QR scanning, and participant management together in a browser-based workflow.

**Project status:** Completed showcase · selective maintenance and security updates

[View the live showcase](https://nygbca.vercel.app) · [Features](#features) · [Architecture](#architecture) · [Run locally](#run-locally) · [Deployment](#deployment)

> The public showcase is intended for demonstration, not live event operations. Explore the landing page without real participant information; use a dedicated local or test database for authenticated workflows. Camera scanning requires a compatible browser, camera permission, and a secure context (HTTPS or localhost).

## The problem

At a school festival, organizers need a practical way to identify participants, manage staff or participant groups, and determine whether a registered person is inside or outside the venue. NYGBCA explores how QR identifiers and a shared database can support those tasks through a single responsive web application.

## Features

| Area | Implemented functionality |
| --- | --- |
| **Registration and login** | Register participants and sign in by scanning a QR code or entering its identifier. |
| **Participant dashboard** | View account information, navigate groups, and access entry/exit workflows when the applicable group permission is present. |
| **Group management** | Create and join groups, distinguish group administrators and members, and generate join codes with configurable usage limits. |
| **Manual checkpoint mode** | Scan a participant’s QR identifier, look up their record, and confirm entry or exit. |
| **Automatic checkpoint mode** | Dedicated entry and exit scanner screens with status feedback and inside/outside checks. |
| **Language and web app support** | English and Japanese translations for supported screens, responsive layouts, and a web app manifest and service worker. |

### Example workflow

1. A participant registers with a QR identifier.
2. Organizers create groups and share appropriate group join codes.
3. A checkpoint operator scans a registered participant’s QR code.
4. The application determines the participant’s current inside/outside status and records the entry or exit through the selected mode.

## Architecture

```mermaid
flowchart LR
    P["Participant or checkpoint operator"] --> B["Browser: responsive UI and QR scanner"]
    B --> N["Next.js App Router"]
    N --> S["Server-side registration, group and checkpoint logic"]
    S --> C["Prisma Client"]
    C --> D[("PostgreSQL")]
```

The [Prisma schema](prisma/schema.prisma) models users, groups, and group join codes. Group membership is represented through administrator/member relationships, while each participant’s crossing count determines their current entry/exit state. The project uses Next.js server components and server actions for data-backed workflows and client components for camera scanning and interactive controls.

### Technology stack

| Layer | Technology |
| --- | --- |
| Application | Next.js 15 (App Router), React 19, TypeScript |
| Interface | Tailwind CSS 3, daisyUI 4 |
| QR scanning | html5-qrcode |
| Data | Prisma ORM 6, PostgreSQL |
| Delivery | Vercel, Docker (Node.js 22 Alpine), Next.js standalone server |

The precise dependency versions are tracked in [`package.json`](package.json) and [`package-lock.json`](package-lock.json).

### Repository structure

```text
prisma/           PostgreSQL data model
public/           App icons, static assets and service worker
src/
  app/            Next.js routes (login, dashboard, groups, checkpoints)
  components/     Shared interface and QR scanner components
  lib/            Registration, group, checkpoint and translation logic
  middleware.ts   Redirects unauthenticated requests to login
Dockerfile        Multi-stage standalone image
```

## Run locally

### Requirements

- Node.js 22 LTS (matches the Docker base image) and npm.
- A reachable PostgreSQL database dedicated to this project or local testing.
- A camera-enabled browser for QR scanning, or use the manual QR identifier option for registration and login.

```bash
git clone https://github.com/g6intdev/nygbca.git
cd nygbca
npm ci
cp .env.example .env
```

Edit `.env` and set `DATABASE_URL` to the connection string for **your test database**. Do not commit database credentials.

Initialize the schema and start the development server:

```bash
npx prisma db push
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Use fictional names, email addresses, and QR identifiers when demonstrating functionality. `prisma db push` changes the database schema; only run it against a database you own and intend to initialize.

### Build and validate

```bash
npm run build
npm audit --package-lock-only
npm audit --package-lock-only --omit=dev
```

The build generates Prisma Client and runs the Next.js production build, including linting and type checking. Audit results change over time; run a fresh audit when reviewing dependency updates.

## Deployment

All database-backed deployments require a provisioned PostgreSQL schema and a valid `DATABASE_URL` environment variable. Keep credentials outside source control.

### Vercel

Import the repository as a Next.js project and configure `DATABASE_URL` in the intended deployment environment. The build command is `npm run build`. Use a separate database for previews and synthetic demonstration data.

### Docker

The multi-stage [Dockerfile](Dockerfile) builds the application and copies its standalone output and static assets into a Node.js 22 Alpine runtime image.

```bash
docker build -t nygbca .
# Set DATABASE_URL in your shell before running:
docker run --rm -p 3000:3000 -e DATABASE_URL nygbca
```

The database hostname in `DATABASE_URL` must be reachable from the container, not just from the host. Open [http://localhost:3000](http://localhost:3000).

### Standalone Node.js server

With `DATABASE_URL` set in your environment:

```bash
npm run build
cp -R public .next/standalone/
cp -R .next/static .next/standalone/.next/
PORT=3000 HOSTNAME=0.0.0.0 node .next/standalone/server.js
```

## Project status and maintenance

This repository is maintained as a completed showcase rather than an actively expanding application. The [December 2026 maintenance refresh](https://github.com/g6intdev/nygbca/pull/160) updated Next.js and related dependencies while preserving the existing UI, data model, and application behavior. Subsequent work prioritizes security fixes, build reproducibility, and documentation over feature expansion.

Before deploying for a real event, review authentication and server-side authorization, data retention/privacy, scanner reliability, and database operations. The showcase is not a substitute for an operational safety or attendance system.

## License

[MIT](LICENSE.md) © 2024 g6intdev.
