# Wrectifai

![Next.js](https://img.shields.io/badge/Next.js-111111?style=flat-square&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Express](https://img.shields.io/badge/Express-111111?style=flat-square&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Nx](https://img.shields.io/badge/Nx-143055?style=flat-square&logo=nx&logoColor=white)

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
corepack prepare pnpm@9 --activate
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
| `GEMINI_API_KEY` | Server-side key for the diagnosis question generator | Optional API diagnosis flow |
| `GEMINI_MODEL` | Primary model (defaults to `gemini-2.5-flash`) | Optional diagnosis flow |
| `GEMINI_FALLBACK_MODEL` | Backup model (defaults to `gemini-2.0-flash`) | Optional diagnosis flow |
| `NEXT_PUBLIC_TENANT_ID` | Client tenant identifier (defaults to `default`) | Optional web configuration |

Set real values in the host environment or an ignored local configuration file after confirming how each process loads it. Never commit credentials or reuse the example secret above.

## Tests and quality checks

The root package exposes a lint script, but I did not find a test script or test files in the inspected workspace paths. `pnpm lint` runs Nx lint targets. `pnpm build:all` builds the API and web projects. I have not run these commands in this documentation-preparation workspace.

## Deploy to Render

The committed `render.yaml` defines separate API and web services. The API build emits `dist/apps/api/main.js`, and the web app is built with Next.js. A deployment is not verified until both services are provisioned and their health and login flows are checked.

1. Create a PostgreSQL database and use its connection URL as `DATABASE_URL` on the API service.
2. Set a unique, high-entropy `JWT_SECRET` in the API service environment.
3. Set `WEB_ORIGINS` to the exact public web-service origin, without a trailing slash. The default cookie policy is `lax`; if the web and API use different registrable domains, set `COOKIE_SAME_SITE=none` and use HTTPS. Production cookies are marked secure by the API.
4. Set `NEXT_PUBLIC_API_BASE_URL` to the API origin plus `/api` on the web service before its build runs, for example `https://your-api.example/api`.
5. If enabling diagnosis generation, set `GEMINI_API_KEY` on the API service only. The key is read server-side and must never be added to a `NEXT_PUBLIC_` variable.
6. Deploy both services from the repository’s `render.yaml`, then check the API service logs and test registration/login from the deployed web origin.

The API calls `ensureDbBootstrap()` during startup; this repository does not currently provide a separate migration command. Review the bootstrap behavior before pointing it at a database with existing data. Render configuration is a deployment recipe, not evidence of a currently running or verified deployment.

## Troubleshooting

- **API returns 403 for browser requests:** make sure `WEB_ORIGINS` exactly matches the deployed web origin.
- **Login appears to succeed but the session is lost:** confirm both services use HTTPS, `COOKIE_SAME_SITE=none` is set for cross-site hosting, and the web app points to the API `/api` base URL.
- **API startup fails before serving requests:** check `DATABASE_URL`, PostgreSQL network access, and the API logs for schema bootstrap errors.
- **Diagnosis generation is unavailable:** configure `GEMINI_API_KEY` only on the API service and check the server logs.

## License

The root `package.json` declares MIT. Confirm that the repository includes the corresponding license text and that assets in `apps/web/public` are compatible before redistributing the project.
