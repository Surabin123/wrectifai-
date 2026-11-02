# Wrectifai

Wrectifai is a vehicle-care service marketplace prototype. It brings drivers, garages, and service workflows into one web/mobile/API monorepo: users can manage accounts and vehicles, submit vehicle issue details, and access marketplace and payment flows; garage and admin routes support service-side operations.

## Product and engineering scope

- **Customer workflows:** account access, profile and vehicle management, guided issue intake/diagnosis, marketplace requests, and payment history.
- **Garage workflows:** garage management and service-side request handling.
- **Operations:** admin, app configuration, and editable UI content routes.
- **Application clients:** Next.js web app and a small Expo/React Native mobile app.
- **Backend:** Express API with PostgreSQL access, bootstrapped tables, authentication/role middleware, and modular route groups.

The current source provides workflow and application infrastructure; this README does not claim that AI-generated diagnoses are medically/mechanically authoritative, payments are live, or remote deployments are operational. Verify provider configuration and transaction behavior before using those flows outside a development environment.

## Architecture

```mermaid
flowchart LR
  Web[Next.js web client] --> API[Express API]
  Mobile[Expo / React Native client] --> API
  API --> Auth[Session and role middleware]
  API --> Modules[Vehicles · Garage · Diagnosis · Marketplace · Payments · Admin]
  Modules --> DB[(PostgreSQL)]
```

The API is implemented in `apps/api/src`; it creates/updates the required PostgreSQL tables through `ensureDbBootstrap()` when the app starts. The web app lives in `apps/web`, and the mobile client in `apps/mobile`. `apps/api/api/[...path].ts` adapts the Express app for a serverless route handler.

## Repository structure

```text
apps/api/       Express API, auth, role middleware, PostgreSQL, domain modules
apps/web/       Next.js web application and public product assets
apps/mobile/    Expo / React Native application
Docs/           Product and engineering notes
tools/          Workspace tooling
render.yaml     Render service descriptors
nx.json         Nx workspace configuration
```

## Requirements

- Node.js 22 (the root manifest declares `22.x`).
- pnpm, using the committed `pnpm-lock.yaml`.
- PostgreSQL reachable by the API.
- Free local ports. The API defaults to `3000`; Next.js also defaults to `3000`, so choose a separate port for one process.

## Install and run locally

From the repository root in PowerShell:

```powershell
corepack enable
corepack prepare pnpm@latest --activate
pnpm install --frozen-lockfile
```

The API reads its configuration from process environment variables. No root `.env.example` or local `.env` loading step was found in the inspected source. In a dedicated PowerShell window, configure the API and start it:

```powershell
$env:DATABASE_URL = "postgresql://USER:PASSWORD@localhost:5432/wrectifai"
$env:JWT_SECRET = "replace-with-a-long-random-secret"
$env:WEB_ORIGINS = "http://localhost:3001"
$env:PORT = "3000"
pnpm api
```

In a second window, run the web app on port 3001:

```powershell
$env:PORT = "3001"
pnpm web
```

The API requires a PostgreSQL database. Its startup bootstrap creates/updates the application tables; no separate migration command was found in the inspected API tree. The web/API URL and cookie settings must match the local origins. The exact API base URL is configured through `NEXT_PUBLIC_API_BASE_URL` in the web code/configuration described by the existing deployment notes.

Other root scripts include:

```powershell
pnpm build:all
pnpm lint
pnpm mobile
```

`pnpm serve:prod` starts the built API and Next.js server together; review its process and port behavior before using it for a hosted deployment.

## Environment variables

| Variable | Purpose | Required for |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string | API |
| `JWT_SECRET` | Signing/authentication secret | Authenticated API flows |
| `WEB_ORIGINS` (or `WEB_ORIGIN`) | Comma-separated browser origin allowlist | Browser access to API |
| `COOKIE_SAME_SITE` | Cookie policy (`lax`, `strict`, or `none`) | Session cookies |
| `COOKIE_DOMAIN` | Optional shared cookie domain | Cross-subdomain deployment |
| `HOST` | API bind host (defaults to `0.0.0.0`) | API |
| `PORT` | API port (defaults to `3000`) | API |
| `NEXT_PUBLIC_API_BASE_URL` | API base URL used by web client | Web client |

Set real values in the host environment or an ignored local configuration file after confirming how each process loads it. Never commit credentials or reuse the example secret above.

## Tests and quality checks

The root package exposes a lint script, but I did not find a test script or test files in the inspected workspace paths. `pnpm lint` runs Nx lint targets. `pnpm build:all` builds the API and web projects. I have not run these commands in this documentation-preparation workspace.

## Deployment status

The repository contains Render descriptors and a Vercel catch-all API adapter, but configuration files are not proof of a successful deployment. In particular, the Render API start path should be checked against the Nx output path (`dist/apps/api/main.js`), and the repository currently contains both npm and pnpm lockfiles. Resolve those inconsistencies and verify the service build/start commands before presenting deployment as working.

## License

The root `package.json` declares MIT. Confirm that the repository includes the corresponding license text and that assets in `apps/web/public` are compatible before redistributing the project.
