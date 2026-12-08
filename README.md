# ECO-SYS Accelerator Observability

> A local starter for Accelerator Observability in the compute simulation area of ECO-SYS.

## What this repository is for

Accelerator Observability is the ECO-SYS component for models resource-aware CPU/GPU job placement without requiring accelerator hardware. Use it as a runnable starting point for exploring that problem area, adding domain rules, and validating changes locally.

## What it can do today

The demo schedules sample CPU/GPU jobs against in-memory capacity and reports which jobs are queued. It does not benchmark or access physical devices.

## What you will find

- `src/core.js` — tested domain helpers for the compute simulation demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A deterministic way to test scheduling rules and capacity edge cases before connecting real compute backends.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Add workload constraints and measurable simulation cases before integrating hardware or external schedulers.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
