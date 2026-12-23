# ECO Accelerator Observability

**An ECO-SYS web application and starter workspace.** This repository currently combines a React-based ECO site, a small Node.js API, a separately deployed Reddit automation Worker, and language starter examples. The name describes the ecosystem project; it should not be read as a claim that a production telemetry collection or alerting platform is implemented here.

[![Deploy GitHub Pages](https://github.com/simoouahbiGHALINOA/eco-accelerator-observability/actions/workflows/pages.yml/badge.svg)](https://github.com/simoouahbiGHALINOA/eco-accelerator-observability/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Project at a glance

| Area | What is present in this repository |
| --- | --- |
| Web application | Vite, React 18, and TypeScript multi-page site with ECO project/profile views, a timeline, and a Reddit scheduler UI. |
| API service | Node.js HTTP server with GitHub OAuth sign-in, protected-user sessions, health status, and profile-click counter routes. |
| Data layer | Prisma schemas for PostgreSQL and MongoDB. Configure one provider for the API process. |
| Reddit integration | Cloudflare Worker configuration, a Durable Object binding, Workers AI binding, scheduled trigger, and a frontend connector. |
| Starter examples | Small examples for multiple languages and web formats under `starters/`; these are examples, not production services. |
| Deployment | GitHub Actions builds and deploys the static site to GitHub Pages. The Reddit Worker has a separate Wrangler configuration. |

## Project identity and implementation boundary

The web document title in `index.html` is **ECO | Simoouahbi**, and its description calls the site a personal ECO ecosystem starter. The root package is named `eco-accelerator-observability`. Those names describe the site's branding and its place in ECO-SYS; the checked-in API does not currently expose a general-purpose observability ingestion, querying, dashboard, or alerting API.

The PostgreSQL and MongoDB Prisma schemas include an `EcosysMetricSample` model, but the HTTP server in `api/src/server.ts` currently routes health, GitHub authentication, and profile-click operations. A schema model alone does not mean metric ingestion or an observability product endpoint is implemented. This README distinguishes repository content from future ecosystem ideas for that reason.

## What the repository implements

### ECO web application

The frontend is a Vite multi-page React application. `vite.config.ts` declares separate HTML build inputs for the home page, about page, timeline, Reddit automation page, and protected-users page. The main React entry loads the shared styling and registers the service worker on HTTPS. The home experience includes ECO project information and an interactive visual presentation; additional pages expose the timeline and connector UI.

The frontend derives deployment paths from Vite's `BASE_URL` through `src/sitePath.ts`, which supports deployment below a repository subpath (as used by GitHub Pages).

### Node.js API

`api/src/server.ts` creates a Node HTTP server. Its routes are:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Checks the configured data provider and returns service status. |
| `GET` | `/auth/github` | Starts the GitHub OAuth flow. |
| `GET` | `/auth/github/callback` | Completes OAuth and persists the user/session through the database helpers. |
| `GET` | `/api/auth/me` | Returns the current protected user for a valid session. |
| `POST` | `/api/auth/logout` | Ends the current protected-user session; requires an allowed frontend origin. |
| `GET` | `/api/profile-clicks` | Reads the profile-click counter. |
| `POST` | `/api/profile-clicks` | Records a profile click. |

The server validates `PORT`, applies an origin allowlist from `ALLOWED_ORIGINS`, and responds to preflight requests. The implementation is a focused site API; it is not an API gateway for the wider ECO-SYS ecosystem.

### Database options

The API package has independent Prisma schemas and generated clients for PostgreSQL and MongoDB. `DATABASE_PROVIDER` selects the configured provider and `DATABASE_URL` supplies its connection string. The schemas define profile-click data, protected users, protected-user sessions, and an ecosystem metric sample model. PostgreSQL migrations are under `api/prisma/postgresql/migrations/`.

See [`DOC/PRISMA_DATABASE.md`](DOC/PRISMA_DATABASE.md) for database notes. Use only one configured provider per API process; do not commit real connection strings.

### Reddit automation connector

The web page at `reddit-automation.html` calls a separately deployed Worker whose URL is supplied by `VITE_REDDIT_WORKER_URL`. The Worker is configured in `wrangler.reddit.jsonc`; that file declares a Workers AI binding, a Durable Object SQLite class, and a 15-minute cron trigger. The UI supports connecting an account, viewing status, saving scheduling preferences, generating a preview, and disconnecting. A generated preview is explicitly separate from publishing.

The repository's detailed setup, required Worker secrets, OAuth registration notes, and current integration status are in [`api/REDDIT_AUTOMATION.md`](api/REDDIT_AUTOMATION.md). Treat that guide and the deployed Cloudflare settings as authoritative for operational setup; do not put Reddit credentials in GitHub Pages variables or source files.

## Architecture

```mermaid
flowchart TD
  Browser[Browser] --> Pages[Vite / React site]
  Pages -->|VITE_API_BASE_URL| API[Node HTTP API]
  API --> OAuth[GitHub OAuth]
  API --> DB[(PostgreSQL or MongoDB via Prisma)]
  Pages -->|VITE_REDDIT_WORKER_URL| Worker[Cloudflare Reddit Worker]
  Worker --> DO[Durable Object storage]
  Worker --> AI[Workers AI binding]
  Pages -->|GitHub Actions build and deploy| GHPages[GitHub Pages]
```

This describes the integrations represented by the checked-in configuration. It does not imply that every remote service is available in a local development environment or that the Worker has production credentials configured.

## Repository map

| Path | Role |
| --- | --- |
| `src/` | React pages, components, styles, and path helpers for the site. |
| `index.html`, `about.html`, `timeline.html`, `reddit-automation.html` | Vite page entry documents. |
| `protectedUSERS_root_path_secure/` | Separate protected-users page entry. |
| `api/src/` | Node API routes, database access, and GitHub authentication. |
| `api/prisma/postgresql/` | PostgreSQL schema and migrations. |
| `api/prisma/mongodb/` | MongoDB schema. |
| `api/reddit-automation-worker.mjs` | Cloudflare Worker implementation for the Reddit connector. |
| `api/REDDIT_AUTOMATION.md` | Worker setup and operational guide. |
| `starters/` | Small language and web starter examples. |
| `.github/workflows/pages.yml` | Pull-request build and GitHub Pages deployment workflow. |
| `scripts/generate-language-metrics.mjs` | Regenerates the language-metrics asset used by the site. |
| `wrangler.jsonc`, `wrangler.reddit.jsonc` | Wrangler configuration for the site's Worker integration and Reddit Worker. |

## Starter-language coverage

The examples in `starters/` cover Rust, Go, Python, TypeScript, JavaScript, SQL, CSS, and HTML. The table is generated from source-file byte counts under `src/`, `starters/`, and `api/`; it describes this repository snapshot, not feature completeness or project maturity.

<!-- language-metrics:start -->
<!-- language-metrics:end -->

## Technology

- **Frontend:** React 18, TypeScript, Vite 6, Three.js, React Three Fiber, and Sass.
- **API:** Node.js HTTP modules, TypeScript, dotenv, and Prisma 5.22.
- **Data providers:** PostgreSQL or MongoDB, selected by API environment configuration.
- **Reddit Worker:** Cloudflare Workers, Wrangler, Durable Objects, Workers AI, and a scheduled trigger.
- **CI/deployment:** GitHub Actions, GitHub Pages, and Wrangler for the separate Worker deployment.

The root `package.json` and `api/package.json` are the source of truth for package versions and scripts.

## Run locally

### Requirements

Use Node.js 20, matching the version configured by the Pages workflow, plus npm. The API also requires a reachable PostgreSQL or MongoDB database and GitHub OAuth application credentials if you want to exercise sign-in.

### Install and run the website

```sh
npm ci
npm run dev
```

Vite prints the local URL when the development server starts. To create and preview a production build:

```sh
npm run build
npm run preview
```

The `predev` and `prebuild` lifecycle hooks run `generate:language-metrics` first. The site can also be configured with these frontend variables:

| Variable | Use |
| --- | --- |
| `VITE_API_BASE_URL` | Base URL for the Node API. The example value is `http://localhost:8787`. |
| `VITE_REDDIT_WORKER_URL` | Base URL of the deployed or locally served Reddit Worker; leave unset when the connector is not configured. |

See [`.env.example`](.env.example). Vite variables are embedded in client assets at build time; never place secrets in them.

### Run the API

Copy `api/.env.example` to an untracked local environment file and set the values appropriate for your environment. At minimum, configure `PORT`, `ALLOWED_ORIGINS`, `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GITHUB_CALLBACK_URL`, `DATABASE_PROVIDER`, and `DATABASE_URL` before using OAuth or database routes. The example supports either MongoDB or PostgreSQL; use the corresponding provider and URL together.

```sh
npm --prefix api install
npm --prefix api run dev
```

The API defaults to port `8787`. The configured GitHub OAuth callback URL must match the callback registered with the OAuth application, and `ALLOWED_ORIGINS` must contain the frontend origin.

### Run the Reddit Worker

The Worker is independent of the Node API. Follow [`api/REDDIT_AUTOMATION.md`](api/REDDIT_AUTOMATION.md) for the OAuth app, Cloudflare bindings, secrets, and deployment steps. Local development and deployment commands are:

```sh
npm run reddit:dev
npm run reddit:deploy
```

The Worker configuration uses `wrangler.reddit.jsonc`. Do not deploy it until its required secrets and account-specific settings are correctly configured.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server (also regenerates language metrics). |
| `npm run build` | Type-check and build the multi-page site (also regenerates language metrics). |
| `npm run preview` | Preview the production build locally. |
| `npm run api:dev` | Start the API development process. |
| `npm run api:build` | Generate Prisma clients and compile the API. |
| `npm run api:start` | Start the compiled API. |
| `npm --prefix api test` | Run the GitHub-authentication tests. |
| `npm run test:reddit-worker` | Run the Node test suite for the Reddit Worker. |
| `npm run generate:language-metrics` | Rebuild `public/language-metrics.json`. |
| `npm run reddit:dev` | Run the Reddit Worker locally with Wrangler. |
| `npm run reddit:deploy` | Deploy the Reddit Worker using its Wrangler config. |

The repository also defines Prisma schema push and migration commands in `api/package.json`; review the target database and schema before running them against shared or production data.

## Validation and deployment

The `pages.yml` workflow installs dependencies with `npm ci` and runs `npm run build` for pull requests targeting `main`. For non-PR events that meet the workflow conditions, it deploys the generated `dist/` artifact to GitHub Pages. This workflow validates the frontend build; it does not by itself prove that external OAuth, databases, Reddit credentials, or the Cloudflare Worker are operational.

The Worker has its own Wrangler configuration and deployment lifecycle. Keep static-site deployment and Worker deployment separate, and verify each service's required settings independently.

## Security and operations

- Keep OAuth client secrets, database URLs, Reddit credentials, and the Worker encryption key out of source control.
- Configure the API's `ALLOWED_ORIGINS` narrowly for the actual frontend origins.
- Register the exact GitHub OAuth callback URL used by the API.
- Use HTTPS for deployed frontends and API/Worker callbacks.
- Client-side `VITE_*` variables are public after build; they are configuration, not secret storage.
- Review database push/migration commands before using them on persistent data.
- The Reddit connector can be configured for scheduled posting; follow its guide, review generated previews, and ensure the connected account and subreddit settings are intentional.

## Current scope and possible next steps

Implemented behavior is described above and in the linked source and setup guides. The repository name and `EcosysMetricSample` schema point toward accelerator/observability work, but the API currently has no metric-ingestion route or observability query/dashboard endpoints. Such capabilities should be treated as future work until implemented and tested.

Potential, not-yet-implemented directions include a documented metrics ingestion contract, validation and authorization for metric writes, and tests for any new API endpoints. These are ideas only; this README does not claim they exist.

## Contributing

Keep changes focused on the site, API, Worker, or starter examples being modified. Include relevant tests, run the applicable build/test commands, and describe configuration or deployment implications in the pull request. Never include credentials or production data in commits.

## License

This repository declares the MIT License. See [`LICENSE`](LICENSE) for the license text.

## Project links

- [Source repository](https://github.com/simoouahbiGHALINOA/eco-accelerator-observability)
- [ECO-SYS ecosystem](https://github.com/simoouahbiGHALINOA/HYPERSCALE-ecosystem)
- [Reddit Worker setup guide](api/REDDIT_AUTOMATION.md)
- [Prisma database notes](DOC/PRISMA_DATABASE.md)