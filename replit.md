# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Each package manages its own dependencies.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Key Commands

- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- `pnpm --filter @workspace/api-server run dev` — run API server locally

See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details.

## Artifacts

### Employee Attendance App (`artifacts/attendance`)
- React + Vite frontend at `/`
- API server at `/api`
- Full attendance flow: Splash → Check In/Out → Select Employee → PIN → Status

### Employee Configuration
Employees, office settings, and leave requests are stored in **Google Sheets** (tabs: `Employees`, `Settings`, `LeaveRequests`, `AttendanceLogs`). They are managed via the admin UI at `/admin` (default password `admin123`, override via `ADMIN_PASSWORD` env var).

The first time the app runs, missing sheets/tabs are auto-created and the `Employees` tab is seeded with the original 7 employees if empty.

Per-employee schedule overrides: each employee can either inherit office defaults (set in the Settings tab) or set custom morning/afternoon hours. Backend logic lives in `artifacts/api-server/src/lib/{employees,settings,leaveRequests}.ts`. Admin CRUD endpoints are in `artifacts/api-server/src/routes/admin.ts`.

### Admin Dashboard (`/admin`)
- **Rankings / Summary / Raw Logs**: attendance analytics with PDF export
- **Employees**: add/edit/deactivate employees, manage PINs, set per-employee schedules
- **Leave**: create and approve/reject employee leave requests
- **Settings**: edit default office hours
- Sound alerts (chime + banner) at 1:30 PM and 7:00 PM

### Google Sheets Integration
The app writes attendance logs to Google Sheets using a **Service Account** (NOT the Replit OAuth connector — the user dismissed that).

Required environment variables (set in Replit Secrets):
- `GOOGLE_SERVICE_ACCOUNT_EMAIL` — service account email from JSON key file
- `GOOGLE_PRIVATE_KEY` — private key from JSON key file (with `\n` for newlines)
- `GOOGLE_SHEET_ID` — the ID from the Google Sheet URL

**Important**: The Google Sheet must be shared with the service account email (Editor access).
If these env vars are not set, the app still works — it just logs attendance locally only (no Google Sheets).

The Google Sheets code is in `artifacts/api-server/src/lib/googleSheets.ts`.
