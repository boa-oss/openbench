# Open bench rules

This is a openbench project for running benchmarks on AI models.

## Project Structure

This is a monorepo with the following structure:

- **`apps/web/`** - Frontend application (React with TanStack Router)

- **`apps/server/`** - Backend server (Hono)

- **`packages/auth/`** - Authentication logic and utilities
- **`packages/db/`** - Database schema and utilities
- **`packages/env/`** - Shared environment variables and validation
- **`packages/config/`** - Shared TypeScript configuration
- **`packages/sdk/`** - OpenBench SDK (library package built with bunup)

## Available Scripts

- `bun run dev` - Start all apps in development mode
- `bun run dev:web` - Start only the web app
- `bun run dev:server` - Start only the server
- `bun run build` - Build all apps
- `bun run lint` - Lint all packages
- `bun run typecheck` - Type check all packages

## Database Commands

All database operations should be run from the server workspace:

- `bun run db:push` - Push schema changes to database
- `bun run db:studio` - Open database studio
- `bun run db:generate` - Generate Drizzle files
- `bun run db:migrate` - Run database migrations

Database schema files are located in `packages/db/src/schema/`

## Authentication

Authentication is powered by Better Auth:

- Auth configuration is in `packages/auth/src/`
- Web app auth client is in `apps/web/src/lib/auth-client.ts`

## SDK Package

The `packages/sdk/` directory contains the OpenBench SDK - a TypeScript library package built with [bunup](https://bunup.sh). Unlike app packages, library packages:

- Output compiled code to `dist/`
- Generate declaration files (`.d.ts`) for types
- Use `exports` field in package.json for public API
- Are intended to be published or consumed by other projects

Build SDK with: `bun run build` (from root) or `bun run build` (from `packages/sdk/`)

## Key Points

- This is a monorepo using bun workspaces
- Each app has its own `package.json` and dependencies
- Run commands from the root to execute across all workspaces
- Run workspace-specific commands with `bun run command-name`

## MUST DO

- Read `.agents/OVERVIEW.md` to understand the project and the scope
