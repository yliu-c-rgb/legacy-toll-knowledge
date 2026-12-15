# legacy-toll-knowledge

Knowledge base for maintaining the toll automation platform. It documents how three systems work together, audits past EMT tickets, and holds skills for triaging and resolving new issues. It contains no production code.

> Status: scaffold. Sections marked TODO are unverified; confirm against the code before relying on them.

## Systems in scope

Sibling checkouts are expected at `../<repo>` (all under `~/workspace/github/`).

| System | Path | Role |
| ------ | ---- | ---- |
| dunlop | `../dunlop` | Main Turo monolith. Owner of toll/account data and the user-facing side. TODO: document the toll-related modules. |
| toll-data-collection-msvc | `../toll-data-collection-msvc` | JVM/Gradle service (`toll-data-collection-server`, `toll-data-fetcher-client`, `toll-data-parser`, `toll-data-collection-common`). Orchestrates collection and parses fetched data. |
| toll-data-fetcher | `../toll-data-fetcher` | Playwright-driven AWS Lambda. Logs in to toll agency sites via browser automation and publishes CSV results to SQS/S3. One `*-data-fetcher.ts` class per agency. |
| Related infra | `../tf-toll-automation`, `../toll-data-collection-deployments`, `../toll-data-collection-mysql-schema` | Terraform, deployments, DB schema. |

Note: the "toll-automation-msvc" name used informally maps to `toll-data-collection-msvc`. TODO: confirm.

## High-level flow (verify and refine in `docs/architecture/`)

TODO: dunlop → toll-data-collection-msvc → (Temporal / SQS signal) → toll-data-fetcher (Lambda, Playwright) → agency site → CSV to S3/SQS → toll-data-collection-msvc parser → dunlop.

## How to work in this repo

1. For facts about behavior, read the code in the sibling repos. Docs here capture intent, history and gotchas; the code wins on conflict.
2. Look up the agency in `docs/agencies/` and past tickets in `tickets/index.csv` and `tickets/patterns.md` before proposing a fix.
3. Cite the file path (and repo) for every claim you add to a doc.
4. Never write secrets, credentials, account numbers, plates, or customer PII into this repo. Scrub ticket exports first.
5. After resolving a ticket, run the `update-knowledge` skill.

## Layout

- `docs/architecture/` end-to-end flows across the three systems
- `docs/repos/` one page per repo: purpose, entry points, config, deploy, owners
- `docs/agencies/` one page per toll agency: login flow, download method, quirks, failure modes, last verified date
- `docs/contracts/` signal/message schemas, SQS payloads, S3 layout, CSV formats
- `docs/operations/` runbooks: secrets, Temporal, Lambda limits, reprocessing, rollback
- `docs/glossary.md` shared vocabulary
- `tickets/audit/` one file per EMT ticket (or cluster); `tickets/index.csv` machine-readable index; `tickets/patterns.md` ranked root causes
- `.claude/skills/` triage-emt-ticket, debug-agency-failure, add-toll-agency, trace-flow, update-knowledge (stubs, to be written from ticket patterns)
- `.claude/agents/` optional read-only explorers per repo
- `scripts/` ticket export and doc-freshness helpers

## Doc conventions

- Agency pages: start with a `Last verified: YYYY-MM-DD (commit <sha>)` line.
- Ticket audit entries: ticket key, agency, category (login, selector drift, timing, CSP, download context, data format, infra, other), repo, root cause, fix PR, time to resolve.
- Keep pages short and link to code instead of copying it.

## Known fetcher gotchas (from toll-data-fetcher/CLAUDE.md)

- Intermittent failures are usually timing races, wrong download context (page vs popup) or modal interference, not logic errors.
- Sites with strict CSP break `page.waitForFunction`; use `waitForURL`.
- Full conventions live in `../toll-data-fetcher/CLAUDE.md`; do not duplicate them here.

## Open questions

- EMT Jira project key and export method.
- Owners/on-call for each of the three systems.
- Which log/metrics tools to query (New Relic apps, CloudWatch groups).
