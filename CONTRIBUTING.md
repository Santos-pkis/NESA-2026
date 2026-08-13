# Contributing

## Branches and pull requests

Create an individual, clearly named feature branch from the approved workstream branch. Do not push directly to `main`, `staging`, or `integration/nesa-africa-2027-foundation`.

Open a pull request for every completed change. It must identify its workstream, include test evidence, resolve conflicts, and receive technical review. Database changes must include a verified backup, validation evidence, and a tested rollback plan.

Approved work moves through `integration/nesa-africa-2027-foundation`, then `staging`, then `main`.

## Commits

Use concise imperative commits with a scope when helpful, for example: `feat(frontend): add nominee review filter` or `fix(database): preserve voter audit trail`.

## Responsibility

Billy Oumarou coordinates technical integration and pull-request review. Frontend work is assigned to Mesha, Ali, and approved frontend developers; Phil and the Data Engineering Team own data-engineering work; Chukwuma owns the core backend work. See [branch strategy](docs/BRANCH_STRATEGY.md).
