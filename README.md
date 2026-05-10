### S. Woi

Production-readiness reviews and workflow reliability for small engineering teams.

Most of what I do falls into three buckets:

- **Workflow reliability audits.** Static checks on n8n / Make / scripted automations to find the failure modes that only show up after deploy: missing error branches, unbounded loops, hardcoded secrets, retry gaps.
- **Schema and migration safety.** Diffs between Postgres schemas (and the DDL that gets you from one to the other) reviewed for the changes that lock tables, drop data, or break read paths under load.
- **API change-safety harnessing.** Recording real request/response traffic against an old endpoint, replaying it against the new one, and reporting the diffs that matter.

Each engagement is fixed-scope: one written deliverable, one clarification round, any implementation quoted separately. I do not take open-ended retainer work.

#### Pinned

- [workflow-diagnostic](https://github.com/swingwoi/workflow-diagnostic) — static reliability check for exported n8n / Make workflows.
- [pg-migration-check](https://github.com/swingwoi/pg-migration-check) — flag risky Postgres schema changes before they ship.
- [api-replay-harness](https://github.com/swingwoi/api-replay-harness) — record-and-replay HTTP traffic for endpoint migrations.

#### Stack

TypeScript / React / Node, Python, Postgres, automation tooling (n8n, Make), CI scripting.

#### Contact

`swingwoi815@gmail.com` — short scope sketches get the fastest reply.
