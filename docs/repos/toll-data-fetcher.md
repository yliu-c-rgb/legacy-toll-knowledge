# toll-data-fetcher

Last verified: 2026-12-15 (commit c1e690f of `../toll-data-fetcher`, v1.123.1)

## Purpose

Serverless (Node 22, TypeScript, Playwright + `@sparticuz/chromium` layer) Lambdas that log in to toll agency websites, download vehicle / transponder / transaction CSVs, and hand the results to toll-data-collection-msvc. Also stores KMS-encrypted agency credentials in DynamoDB. (`README.md`, `serverless.yaml`, `package.json`)

## Entry points

All handlers are re-exported from `handler.ts`; wiring is in `serverless.yaml` (`functions:`).

| Lambda                        | Controller                                             | Trigger                                                                                                             | Notes                                                                              |
| ----------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `connectAgencyAccount`      | `src/api/controllers/connect-agency-account.ts`      | API GW `POST /agencyConnection`                                                                                   | New account: login, download vehicles+transponders, store credentials, return uuid |
| `updateAccount`             | `src/api/controllers/update-account.ts`              | `PUT /account`                                                                                                    | Re-validate and replace credentials                                                |
| `fetchTollData`             | `src/api/controllers/fetch-toll-data.ts`             | `POST /tollData`                                                                                                  | Same as connect but uses stored credentials (uuid)                                 |
| `fetchTransactionsWorkflow` | `src/api/controllers/fetch-transactions-workflow.ts` | No `events:` in `serverless.yaml`; direct invoke with the request object (comment says "for Temporal Workflow") | Transactions job; 600s timeout, 8192 MB, 10240 MB ephemeral                        |
| `deleteAgencyCredentials`   | `.../delete-agency-credentials.ts`                   | `POST /agencyCredentials`                                                                                         |                                                                                    |
| `fetchUsername`             | `.../fetch-username.ts`                              | `POST /username`                                                                                                  | Returns decrypted username                                                         |
| `seedData`                  | `src/dev/seed-data.ts`                               | `POST /seedData`                                                                                                  | Local dev only                                                                     |

Orchestration: `src/api/services/fetcher/toll-agency-router.ts` (`authenticateTollAgency`, `updateTollAgencyAccount`, `getTransactions`). Agency factory: `getDataFetcher` in `src/api/services/fetcher/types/toll-agency.ts`.

## Input / output contract

Input validation: `src/api/input.ts`; types: `src/api/types.ts`.

- API GW handlers read `event.body` JSON. `fetchTransactionsWorkflow` takes the payload directly (not an APIGateway event).
- Common fields: `tollAgency` (must be in `TOLL_AGENCY`), `turoUserId`. Connect adds `username`, `password`, optional `accountLabel`. Fetch/update/delete add `uuid` (credential id); transactions request also carries `reservationId` (optional number).
- HTTP response: `{statusCode, body}` JSON via `src/api/output.ts`. Success = `RegisteredAccountDto` (`licensePlates` = vehicles CSV string, `transponders` = transponder CSV string, `uuid`, `tollAgency`, `turoUserId`, `message`, `statusCode`) (`src/api/services/fetcher/types/response.ts`). Errors = `{code, message}`; status 400 for `TypeError`, `TollDataFetcherError.statusCode`, else 500 (`fetch-toll-data.ts`).

### Transactions job output (`getTransactions`)

1. Builds `TollDataGeneratedDto` (`src/api/toll-data-collection-common/toll-data-generated-types.ts`): `metadata`, `registeredTransponders`, `registeredVehicles`, `transactions` (all CSV strings as returned by agency), `reservationId?`, `status` ("SUCCESS"/"FAIL"; code only emits "SUCCESS"), `tollAgency`, `turoUserId`, `uuid`.
2. `MessageQueueClient.publishTransactionData` (`message-queue-client.ts`) writes `JSON.stringify(dto)` to S3 bucket `S3_BUCKET_NAME` with key = random UUID at bucket root (no prefix, no `.csv`; `file-storage-client.ts` `save`). Not CSV files: CSV is embedded in JSON string fields.
3. Sends Temporal signal `tollDataGenerated` with payload `{s3Key, tollAgency}` to workflow id `FetchTollTransactionsWorkflow_<reservationId>` (`sendTemporalSignal`; enum in `types/temporal-signal-types.ts`: `accountClosed`, `accountIssue`, `tollDataGenerated`).

Other S3 keys: `screenshots/<AGENCY>/<reservationId>_<uuid>.jpg` and `html/<key>/<index>.html` (debug artifacts, `file-storage-client.ts`).

### SQS: user account info changed

`pushAccountStatusChanged` publishes `UserAccountInfoChangedDto` (`.../user-account-info-changed-types.ts`) via `SendMessage` to `SQS_QUEUE_URL_USER_ACCOUNT_INFO_CHANGED`; queue name `toll-automation-data-collection-user-account-info-changed` (`serverless.yaml` params; queue lives in the "turo" sub-account). Fields: `accountLabel`, `action` (`CREATED|MODIFIED|DELETED|NOOP`; fetcher sends `NOOP`), `loginAttemptTimestamp` (ISO), `reservationId?`, `status` (`DISCONNECTED|CONNECTED|ACCOUNT_CLOSED|ACCOUNT_ISSUE`), `tollAgency`, `turoUserId`, `uuid`, `version` ("V0").

Queue `toll-automation-data-collection-user-authentication-started` appears only in IAM (ReceiveMessage) and seed config; no consumer found in `src/` (TODO).

## Credentials

Not passed in the transactions event. Mechanism (`src/api/services/fetcher/utils/handle-credentials.ts`, `agency-credentials-client.ts`, `src/encryption/kms-client.ts`): `uuid` + `turoUserId` + `tollAgency` look up a row in DynamoDB table `<DYNAMODB_TABLE_PREFIX>toll-automation-agency-credentials-<agency>`; username/password are decrypted with the KMS key `KMS_KEY_ARN`. New connects check for duplicate username (`ACCOUNT_ALREADY_LINKED`), then `validateLoginAndSaveCredentials` stores and returns a new uuid. The Temporal API key is read from Secrets Manager (`src/config/configuration.ts`, ids in `src/config/constants.ts`).

## Base class and helpers

- `AbstractTollDataFetcher` and interface `ITollDataFetcher`: `src/api/services/fetcher/agency-interactions/toll-data-fetcher.ts`. Constructor takes credentials, agency, and URLs (login, success, vehicles, transponders, transactions) from `src/properties.json`. Subclasses implement `login()`, `getVehicleData()`, `getTransponderData()`, `getTransactionData()` (each returns CSV string); optional `logout()`.
- Helpers: `utils/browser-automation.ts` (`launchBrowser`, `HEADLESS_BROWSER_ENABLED`), `utils/file-system.ts`, `utils/mock-user-agent.ts`, `captcha/simple-captcha-solver.ts` (tesseract.js), `utils/observability-utils.ts` (New Relic attributes), `config.ts` (`TIMEOUT_CONFIG`).

## Agencies

Fetcher dir: `src/api/services/fetcher/agency-interactions/`. Agency id list: `TOLL_AGENCY` in `types/toll-agency.ts`.

| Agency id            | File                                                                                     |
| -------------------- | ---------------------------------------------------------------------------------------- |
| CA_FASTRAK           | `ca-fastrak-data-fetcher.ts`                                                           |
| ~~CA_TOLLROADS~~   | `ca-tollroads-data-fetcher.ts`                                                         |
| ~~CO_EXPRESSTOLL~~ | `co-expresstoll-data-fetcher.ts`                                                       |
| FL_EPASS             | `fl-epass-data-fetcher.ts`                                                             |
| FL_SUNPASS           | `fl-sunpass-data-fetcher.ts`                                                           |
| IL_IPASS             | `il-ipass-data-fetcher.ts`                                                             |
| MA_EZPASS            | `ma-ezpass-data-fetcher.ts` (only agency in `TOLL_AGENCY_SUPPORT_SQS_SIGNAL`)        |
| NC_QUICKPASS         | `nc-quickpass-data-fetcher.ts`                                                         |
| NJ_EZPASS            | `nj-ezpass-data-fetcher.ts`                                                            |
| ~~NY_EZPASS~~      | `ny-ezpass-data-fetcher.ts`                                                            |
| TX_NTTA              | `tx-ntta-data-fetcher.ts`                                                              |
| TX_HCTRA             | `tx-hctra-data-fetcher.ts` (+ `errorHandler/tx-hctra/`)                              |
| ~~VA_EZPASS~~      | `va-ezpass-data-fetcher.ts`                                                            |
| ~~WA_GOODTOGO~~    | `wa-goodtogo-data-fetcher.ts`                                                          |
| ~~ZZ_TURO~~        | `zz-turo-data-fetcher.ts` (test agency; stage-gated check near `toll-agency.ts:221`) |

## Error handling

Typed errors: `types/common-errors/login-errors.ts` (`LogInError`), `fetch-data-errors.ts` (`FetchDataError`), legacy `types/errors.ts` (`TollDataFetcherError`, codes e.g. `FAILED_LOGIN`, `ACCOUNT_LOCKED`, `TOLL_AGENCY_COMMUNICATION_FAILURE`). In `getTransactions` (`toll-agency-router.ts`): screenshot to S3, then invalid credentials -> SQS `DISCONNECTED`; account closed / account issue -> Temporal signal `accountClosed` / `accountIssue` (or SQS `ACCOUNT_CLOSED` / `ACCOUNT_ISSUE` for MA_EZPASS); anything else rethrown (msvc retries; 12h normal, 48h for account issue per `docs/account-signal-handling.md`). Always logs out and `destroy()`s the browser in `finally`. New Relic attributes set in `utils/observability-utils.ts`.

## Config (env var names; values not recorded)

`SERVICE_NAME`, `STAGE`, `REGION`, `HEADLESS_BROWSER_ENABLED`, `KMS_KEY_ARN`, `KMS_ENDPOINT`, `DEV_KEY_ALIAS`, `DYNAMODB_TABLE_PREFIX`, `DYNAMODB_ENDPOINT`, `S3_BUCKET_NAME`, `S3_BUCKET_URL`, `S3_ENDPOINT`, `SQS_ENDPOINT`, `SQS_QUEUE_URL_USER_ACCOUNT_INFO_CHANGED`, `TRANSACTION_DOWNLOAD_TIMEOUT` (ms; default 120000 in `config.ts`, 300000 in `serverless.yaml`), `TEMPORAL_REGIONAL_ENDPOINT`, `TEMPORAL_NAMESPACE`, `TEMPORAL_API_KEY`, `IS_OFFLINE`, `NODE_OPTIONS`; New Relic: `NEW_RELIC_ACCOUNT_ID`, `NEW_RELIC_API_KEY`. Per-stage values live in `serverless.yaml` `params:` and `serverless/environment.yaml`.

## Build / deploy

`yarn build` = `serverless package` (esbuild via `serverless-esbuild`, `plugins.js`); `yarn deploy` = `serverless deploy`; CI prep `yarn build:ci` (downloads chromium layer v138.0.2, builds OTel layer via `script/prepare-otel-layer.sh`, `tsc --noEmit`). Layers: chromium + otel, New Relic slim layer. Stages: dev/sandbox/staging/prod (`SERVERLESS_STAGE`). Terraform in `terraform/`; `script/deploy`. Infra also in `../tf-toll-automation`.

## Local run / test

`yarn setup`, `yarn local-dev` (docker-compose: DynamoDB, ElasticMQ, SeaweedFS S3, local KMS), `yarn start` (serverless-offline: HTTP 3000, lambda 3002), `yarn seed`, `yarn fetch-transactions` (`script/fetch-transactions.sh`). Tests: `yarn test` (jest, `test/`), `yarn lint`, `yarn check-types`. See `README.md`.

## Gotchas

See `../toll-data-fetcher/CLAUDE.md` (selectors, `TIMEOUT_CONFIG`, download popup race, CSP-safe `waitForURL`, typed errors) and `src/api/services/fetcher/types/common-errors/README.md`. Do not duplicate here.

## Unverified / TODO

- Who invokes `fetchTransactionsWorkflow` and how (Temporal activity in msvc invoking Lambda?). Confirm in `../toll-data-collection-msvc`.
- Exact CSV column headers per agency/operation (raw agency downloads; parsed in msvc `toll-data-parser`). Not normalized in this repo.
- Consumer of `...user-authentication-started` queue; consumer of `...user-account-info-changed` (msvc?) and how it converts to Temporal signals.
- Whether `status: "FAIL"` is ever sent; `metadata` always `""` in `getTransactions`.
- S3 bucket naming per stage is in `serverless.yaml` params; confirm against `../tf-toll-automation`.
