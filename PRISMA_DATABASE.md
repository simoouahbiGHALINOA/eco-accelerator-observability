# Repository database

This repository owns an isolated logical database; it must not reuse another repository's database name or store another project's records. The Prisma schemas define MongoDB and PostgreSQL variants for this service.

## Connection and generation

Set `DATABASE_URL` in the deployment platform's secret manager to this repository's database. Never commit a connection string or use a production URL for tests. The schema reads the URL through Prisma; no live database is provisioned by this change.

From `api/`, generate both clients with `npm run prisma:generate`. Validate a schema with `npx prisma validate --schema prisma/mongodb/schema.prisma` or `npx prisma validate --schema prisma/postgresql/schema.prisma`.

## ECO-SYS integration and isolation

Metric rows carry `ecosystemProjectId` so the ecosystem can associate data with this project. Integrations should exchange stable project identifiers or API/event references, not perform cross-repository database joins. Keep credentials and user data scoped to this service.

Schema changes are additive; deploy migrations only after reviewing the target environment and backup policy. The repository's existing license remains authoritative; this document does not change it.
