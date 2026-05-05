# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

CAMPLARK (找嘢营) is a campsite booking platform with three main services for local development:

| Service | Directory | Port | Start Command |
|---------|-----------|------|---------------|
| Backend API (Node.js) | `backend-node/` | 8080 | `npm start` |
| Platform Admin (Vue 3) | `admin-platform/` | 5173 | `npm run dev` |
| Camp/Club Admin (Vue 3) | `admin-camp/` | 5174 | `npm run dev` |

### Running Services

- **Backend**: `cd backend-node && npm start` — In-memory data store, no database needed. Data resets on restart.
- **Platform Admin**: `cd admin-platform && npm run dev` — Vite dev server on port 5173.
- **Camp Admin**: `cd admin-camp && npm run dev` — Vite dev server on port 5174.

### Default Credentials

- Platform admin: `admin` / `admin123`
- Camp admin: `camp1` / `camp123` (campId=1), `camp2` / `camp123` (campId=2)
- Club admin: `club1` / `club123` (clubId=1)

### Known Issues

- **admin-platform** (port 5173): The authenticated pages (after login) hit a "Maximum recursive updates exceeded in component `<Layout>`" error due to Vue Router 5 + Arco Design Menu reactivity conflict. Login itself works, but dashboard pages render blank. The **admin-camp** panel (port 5174) uses Vue Router 4 and works correctly.
- The build (`npm run build`) succeeds for both admin frontends despite the runtime issue on admin-platform.

### Node.js Version

Requires Node.js >= 20.19.0 (ES modules, Vite 7 in admin-platform).

### No Lint/Test Configuration

This codebase does not have ESLint, Prettier, or any test framework configured. There are no automated tests. Validation is done manually via the running services and API calls.

### API Base URL

Both frontends default to `http://localhost:8080/api` (configurable via `VITE_API_BASE` env var).
