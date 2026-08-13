# Branch strategy

| Branch | Purpose | Owner / contributors | Merge direction |
|---|---|---|---|
| `frontend/lovable-latest` | Latest Lovable frontend: public pages, dashboards, nomination, voting, responsive components, and integrations. | Mesha, Ali, approved frontend developers. | Feature branches → frontend → integration. |
| `database/lovable-supabase` | Complete current Lovable/Supabase backup and documentation. | Owner not named in the assignment; use approved database access only. | Verified database work → integration. |
| `data-engineering/phil-database-foundation` | Architecture review, mapping, cleaning, ingestion, analytics datasets, and migration planning. | Phil and Data Engineering Team. | Reviewed work → controlled database merge/integration. |
| `data-engineering/lovable-phil-database-merge` | Controlled Supabase/Phil architecture consolidation. | Phil and Data Engineering Team. | Only after comparison, mapping, testing, backup, and rollback evidence → integration. |
| `backend/chukwuma-core` | Approved APIs, auth, roles, nomination, jury, governance, voting, notifications, audit logs, and database connections. | Chukwuma; other backend developers use individual branches. | Feature branches → backend → integration. |
| `integration/nesa-africa-2027-foundation` | First shared integration point for approved frontend, backend, database, and data-engineering contributions. | Billy Oumarou coordinates integration and technical review. | Integration → staging. |
| `staging` | System, acceptance, API, security, migration, mobile, permissions, and performance testing. | Release approval is required; named owner not specified. | Staging → main after final approval. |
| `main` | Formally approved production platform only. | Administrative access limited to formally authorised people. | Production endpoint; no routine development. |

Protected branches required by the assignment: `main`, `staging`, `integration/nesa-africa-2027-foundation`, `database/lovable-supabase`, `data-engineering/phil-database-foundation`, and `data-engineering/lovable-phil-database-merge`.
