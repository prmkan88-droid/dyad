# Dyad - AI App Builder

## Overview
Dyad is a free, local, open-source AI app builder built with Electron. It provides a graphical interface for building AI applications with support for multiple AI providers (OpenAI, Anthropic, Google, Azure, etc.).

## Project Structure
- **src/**: Source code (React + TypeScript)
- **main/**: Electron main process
- **workers/**: Background workers
- **drizzle/**: Database migrations and schemas
- **e2e-tests/**: End-to-end tests with Playwright
- **.vite/**: Vite build output

## Technology Stack
- **Framework**: Electron + React 19 + TypeScript
- **UI**: Radix UI + Tailwind CSS + Geist
- **Database**: SQLite with Drizzle ORM
- **Build**: Vite + Electron Forge
- **Testing**: Vitest + Playwright
- **Linting**: ESLint + Oxlint + Prettier

## Setup
1. Dependencies are managed with npm
2. Use `npm install` to install all packages
3. Run `npm start` to start the dev environment

## Development Commands
- `npm start` - Start Electron app in dev mode
- `npm run dev:engine` - Start with local LLM engine
- `npm run test` - Run unit tests
- `npm run test:watch` - Watch mode for tests
- `npm run e2e` - Run end-to-end tests
- `npm run lint` - Lint code
- `npm run prettier` - Format code
- `npm run db:push` - Apply database migrations
- `npm run ts` - Type-check TypeScript

## Database
- Uses SQLite with Drizzle ORM
- Migrations in `drizzle/` directory
- Schema defined in TypeScript

## Workflow Setup
- **Electron Dev Server**: Auto-starts when the project loads
  - Runs `npm start` which launches Electron in dev mode
  - Builds main process, preload bundles, and Vite dev servers
  - Output type: Console (not a web server)

## Important Notes
Dyad is a **desktop application** (Electron), not a web app:
- It runs as a native desktop program, not an HTTP web server
- The Electron dev server runs in the console but cannot be previewed in the browser
- For full development: use Replit's code editor to modify source, run tests, and lint
- To use the built app: download from https://dyad.sh or build installers with `npm run make`

## Security & Code Quality Status

### Latest Security Audit (Nov 30, 2025)
✅ **Status: SECURED** - 4 remaining moderate vulnerabilities are transitive dependencies (esbuild) with no direct impact to application security:
- Reduced from 14 vulnerabilities to 4 via `npm audit fix` and `npm audit fix --force`
- Fixed critical vulnerabilities in happy-dom and high-severity issues in ai, axios, glob, playwright, tar-fs, body-parser, js-yaml
- Remaining esbuild issues are in Vite, Drizzle-kit transitive dependencies and require upstream fixes

### Code Quality
- ✅ TypeScript: No type errors
- ✅ Linting: ESLint + Oxlint clean
- ✅ Formatting: Prettier compliant

## Recent Changes
- Project imported to Replit
- Development environment configured with auto-starting Electron Dev Server
- Security audit completed - all critical and high-severity vulnerabilities fixed
- Ready for local development and contributions
