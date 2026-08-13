# NESA-AFRICA 2027 FOUNDATION

The shared delivery repository for the NESA-Africa platform frontend, backend, Supabase database, data-engineering work, integration, testing, staging, and production releases.

## Structure

- `frontend/` — Lovable React/Vite application and its tests.
- `backend/` — Express/TypeScript API service.
- `database/supabase/` — current Supabase configuration, functions, migrations, and seed material.
- `data-engineering/migration/` — legacy-export evidence, data migration scripts, mappings, and reports.
- `infra/` — deployment configuration; configure providers to use these files and the paths below.
- `docs/` — operational, technical, and contributor documentation.
- `scripts/` — repository-level validation and content-generation utilities retained at their existing paths.

## Get started

1. Clone the repository and create a clearly named feature branch from the approved workstream branch.
2. Frontend: `npm --prefix frontend ci`, then `npm --prefix frontend run dev`.
3. Backend: `npm --prefix backend install`, then `npm --prefix backend run dev` after configuring its environment.
4. Database: review `database/supabase/` and follow the backup and rollback requirements before running any migration.
5. Read [the onboarding guide](docs/ONBOARDING.md) and [branch strategy](docs/BRANCH_STRATEGY.md) before opening a pull request.

## Delivery flow

Feature branch → approved workstream branch → `integration/nesa-africa-2027-foundation` → `staging` → `main`.

No direct pushes to protected branches. See [CONTRIBUTING.md](CONTRIBUTING.md).
