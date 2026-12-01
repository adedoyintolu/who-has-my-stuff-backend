# who-has-my-stuff-backend

Backend API for **Who Has My Stuff?**, an app for tracking physical items lent to friends and family. It handles lending records, authentication, reminders, and data persistence.

> **Status:** early setup. The toolchain and local database are in place. The HTTP API, database access, and authentication are not built yet.

## Tech stack

- Node.js 24 + TypeScript (ESM)
- PostgreSQL 17 (Docker Compose for local development)
- Planned: Express, Drizzle ORM, Google authentication

## Prerequisites

- **Node.js 24**. With nvm, run `nvm use` in the project root to pick up the version in `.nvmrc`.
- **npm** (comes with Node)
- **Docker** with Compose v2 (`docker compose`, not `docker-compose`)

## Getting started

1. **Install dependencies**

   ```sh
   npm install
   ```

2. **Create your environment file**

   ```sh
   cp .env.example .env
   ```

   Replace the `change-me` password in **both** `POSTGRES_PASSWORD` and `DATABASE_URL`. `.env` is git-ignored. Never commit it.

3. **Start the database**

   ```sh
   docker compose up -d
   docker compose ps   # wait until the db service shows "healthy"
   ```

4. **Run the app in development mode**

   ```sh
   npm run dev
   ```

   This runs `src/index.ts` with `tsx` and restarts when files change.

## npm scripts

| Script              | What it does                                                       |
| ------------------- | ------------------------------------------------------------------ |
| `npm run dev`       | Run from source with `tsx` in watch mode. Does **not** type-check. |
| `npm run typecheck` | Type-check the whole project with `tsc --noEmit`.                  |
| `npm run build`     | Compile `src/` to `dist/` with `tsc`.                              |
| `npm start`         | Run the compiled app (`dist/index.js`). Run `build` first.         |

`tsx` skips type-checking, so run `npm run typecheck` before committing.

## Database

Postgres runs in Docker and listens on `127.0.0.1:5432` only, so other machines can't reach it. Data is stored in the named volume `pgdata`.

| Command                                                   | Effect                                      |
| --------------------------------------------------------- | ------------------------------------------- |
| `docker compose up -d`                                    | Start Postgres in the background            |
| `docker compose ps`                                       | Show status and health                      |
| `docker compose exec db psql -U whms -d who_has_my_stuff` | Open a SQL shell (adjust if you changed `.env`) |
| `docker compose down`                                     | Stop Postgres (data is kept)                |
| `docker compose down -v`                                  | Stop Postgres **and delete all data**       |

Credentials in `.env` only take effect the **first time** the volume is created. If you change them later, either reset with `docker compose down -v`, which deletes all data, or change them inside Postgres.

## Project structure

```
src/
  index.ts    # Entry point: starts the application
  server.ts   # Application startup logic
compose.yaml  # Local Postgres for development
.env.example  # Template for local environment variables
```

## Troubleshooting

- **Port 5432 already in use:** another Postgres is probably running. Stop it, or change the host port in `compose.yaml` (e.g. `127.0.0.1:5433:5432`) and update `DATABASE_URL` to match.
- **`npm start` fails with "Cannot find module dist/index.js":** run `npm run build` first.
- **Stale files in `dist/`:** `build` doesn't empty `dist/`. Delete it (`rm -rf dist`) and rebuild.
