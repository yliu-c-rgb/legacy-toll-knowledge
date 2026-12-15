# toll-data-collection-msvc

Last verified: 2026-12-15 (commit 7374a2a). All paths are relative to `../toll-data-collection-msvc` unless noted. `S` = `toll-data-collection-server/src/main/kotlin/com/turo`.

## Purpose

Spring Boot (Kotlin) service that (1) exposes a REST API to dunlop for toll accounts, credentials and transactions, (2) runs a Temporal workflow per reservation that triggers the fetcher Lambda per agency, validates the CSV the Lambda leaves in S3, persists transactions in MySQL/MariaDB, then tells dunlop via SQS. Also has a separate Fleetworthy/Bestpass provider integration (`S/fleetworthy/`, `S/tolldatacollection/services/Provider*`), not part of the Lambda flow.

## Modules

- `toll-data-collection-server`: the only module in `settings.gradle` (`include 'toll-data-collection-server'`). It holds all real code, including parser (`S/tolldataparser/`) and fetcher client (`S/tolldatafetcher/`).
- `toll-data-parser`, `toll-data-collection-common`: contain only `build/` output, no sources or build files. `toll-data-fetcher-client` has `src/` but is not included in `settings.gradle`. Treat as legacy leftovers.
- REST interfaces and `TollAgency` enum come from an external artifact `com.turo:toll-data-collection-api-server:2.0.1` (`build.gradle`), not this repo.

## Entry points

- `S/BootApplication.kt`: Spring Boot main, port 8086 (`application.yaml`).
- REST delegates (implement generated API): `S/tolldatacollection/delegates/TollAccountCredentialsApiDelegateImpl.kt` (registerAccount, getUsername), `TollAccountManagementApiDelegateImpl.kt` (getAccounts, getAccountDetails, saveAccountDetails, updateCredentials, deleteAccount), `TollTransactionsApiDelegateImpl.kt` (getTransactions by turoUserId/vehicleId/trip interval, getTransactionsDetails by uuids).
- SQS consumers: `S/tolldatacollection/legacy/MessageListener.kt` (skipped under the `turo-developer-sandbox` profile via `NotSandboxProfileCondition`).
- Credentials/account calls to the Lambda over HTTP: `S/tolldatafetcher/client/TollDataFetcherApiClient.kt` (POST `username`, POST `agencyConnection`, PUT `account`, POST `agencyCredentials`, POST `tollData`); props `tolldatafetcher.client.*` (`legacy/properties/TollDataFetcherClientProperties.kt`).

## Workflows, queues, signals

Inbound SQS (`application.yaml` `queue.*`; local names in `script/setup_local_queues.sh`):
- `start-fetch-transactions-workflow` (`toll-automation-data-collection-start-fetch-transactions-workflow` locally): payload `TollDataRequestStartedDto{reservationId, turoUserId, vehicleId, tollAgenciesToIgnore, retryDelayHours}` (`S/tolldatacollection/legacy/events/TollDataRequestStartedDto.kt`). `MessageListener.startTemporalWorkflow` starts the workflow. Producer is dunlop (not verified here).
- `user-account-info-changed`: payload `UserAccountInfoChangedDto{accountLabel, action(CREATED|DELETED|MODIFIED|NOOP), loginAttemptTimestamp, reservationId?, status(CONNECTED|DISCONNECTED|ACCOUNT_CLOSED|ACCOUNT_ISSUE), tollAgency, turoUserId, uuid, version}`, produced by the Lambda (KDoc in `legacy/events/UserAccountInfoChangedDto.kt`). CREATED creates the account; NOOP+DISCONNECTED handles failed login; ACCOUNT_CLOSED/ACCOUNT_ISSUE with a reservationId become workflow signals.

Outbound SQS: `formatted-toll-data-generated` with `FormattedTollDataGeneratedDto{turoUserId, reservationId}` (sent by `NotifyDunlopActivityImpl`). `user-account-updated` (`UserAccountUpdatedDto{turoUserId}`) is configured and documented as sent to dunlop.

Temporal (`legacy/temporal/`):
- Workflow `FetchTollTransactionsWorkflow` (impl `FetchTollTransactionsWorkflowImpl`), id `FetchTollTransactionsWorkflow_<reservationId>`, task queue `fetch-transactions-workflow-queue`; ids are reusable (`ALLOW_DUPLICATE`) so an admin job can re-trigger (`constants/workers/FetchTransactionsWorkflowConstants.kt`).
- Signals: `tollDataGenerated(GeneratedTollKey{s3Key, tollAgency})`, `accountClosed(AccountClosedKey{tollAgency})`, `accountIssue(AccountIssueKey{tollAgency})`. The `tollDataGenerated` sender is not in this repo (only tests call it), so presumably the Lambda; the `accountClosed`/`accountIssue` senders are `MessageListener.dispatchAccountSignal`.
- Activities on queue `tolls-shared-activity-queue` (`SharedActivityWorker`): `GetTollAccountsActivity`, `RequestTollDataActivity`, `ValidateTransactionsActivity`, `NotifyDunlopActivity`.
- Flow: get accounts with active tokens (none: finish) -> per agency (minus `tollAgenciesToIgnore`) `RequestTollDataActivity` async-invokes the Lambda (`InvocationType.EVENT`, payload `TollDataRequestDto{reservationId, tollAgency, turoUserId, uuid}` in `S/tolldatafetcher/request/`; function name `tolldatafetcher.fetch-transactions-workflow.function-name`) -> await signals up to 12h. Each `tollDataGenerated` spawns `ValidateTransactionsActivity`. All agencies resolved (validated or closed) -> `NotifyDunlopActivity`. Timeout -> continue-as-new ignoring resolved agencies. Any `accountIssue` -> continue-as-new with `retryDelayHours=48`. All remaining agencies closed -> non-retryable failure `accountClosedSignal`. Run timeout 13h, execution timeout 30d.

S3 layout: `ValidateTransactionsActivityImpl` opens `GeneratedTollKey.s3Key` in bucket `s3.bucket.name` (`legacy/config/S3Config.kt`, `legacy/services/MediaStorageServiceImpl.kt`) and parses JSON as `TollDataGeneratedDto{metadata, registeredTransponders, registeredVehicles, reservationId, status(FAIL|SUCCESS), tollAgency, transactions (raw CSV string), turoUserId, uuid}`. Key naming is chosen by the Lambda; not defined here.

## Parser

`S/tolldataparser/parser/TollDataParserImpl.kt` maps `TollAgency` to a per-agency `*TransactionDto` (CSV bean, `model/`) and rules class (`rules/TollAgencyRulesMapper.kt`, for transponders and plates). Agencies: CA_FASTRAK, CA_TOLLROADS, CO_EXPRESSTOLL, FL_EPASS, FL_SUNPASS, IL_IPASS, MA_EZPASS, NC_QUICKPASS, NJ_EZPASS, NY_EZPASS (plus business rules variant), TX_HCTRA, TX_NTTA, VA_EZPASS, WA_GOODTOGO. Then `validator/TollTransactionDataValidatorImpl.kt` (missing header/value, currency, datetime, unsupported agency exceptions), then `LegacyTransactionServiceImpl.validateAndPersistTransactionsFromAgency` resolves `tagIdentifier` (plate vs transponder per agency and active `toll_token`), de-duplicates on (tagIdentifier, agency, transactionDateTime) and saves.

## Config

`toll-data-collection-server/src/main/resources/application*.yaml` (base, `com`, `dev`, `test`, `turo-developer-sandbox`). Keys: `queue.*.url`, `s3.bucket.name`, `tolldatafetcher.client.*`, `tolldatafetcher.fetch-transactions-workflow.function-name/function-url`, `temporal.endpoint/namespace/certificate`, `fleetworthy.*`, Flagr feature flags. Local: ElasticMQ and SeaweedFS replace SQS/S3 (`legacy/config/SqsConfig.kt`, `S3Config.kt`, `docker/docker-compose.yaml`, `script/setup_local_*.sh`). Secrets are injected externally; do not record them here.

## Deploy

`.github/workflows/release.yaml` calls `turo/jvm-tooling` reusable workflow, publishing to `turo/toll-data-collection-deployments`. ArgoCD app `toll-data-collection-com-v03` (`catalog-info.yaml`). Commits follow commitlint/semantic-release.

## DB

JPA (MariaDB driver, `ddl-auto: none`; schema lives in `../toll-data-collection-mysql-schema`). Tables: `account`, `data_fetcher_account`, `toll_token`, `transaction` (legacy flow, `legacy/data/entity/`), and `provider_*`, `fleetworthy_*` (`data/entity/`, `fleetworthy/data/entity/`).

## Gotchas

- Signals sent when no workflow is running are logged and skipped (`WorkflowNotFoundException` in `MessageListener`); `reservationId` null drops account signals.
- The workflow only completes when every agency has a validated payload or closure; a missing signal means 12h waits and continue-as-new.
- Most legacy beans are disabled in the sandbox profile (`SandboxTollDataFetcherClient`, `Sandbox*Service`).

## Unverified / TODO

- Who sends `tollDataGenerated` (Lambda vs other) and exact S3 key format: check `../toll-data-fetcher`.
- Which dunlop component produces `start-fetch-transactions-workflow` and consumes `formatted-toll-data-generated`; how dunlop then reads transactions (REST `getTransactions` vs other).
- Real queue names in prod (only local names confirmed in `script/setup_local_queues.sh`).
- Meaning of `toll-data-parser` / `toll-data-collection-common` dirs.
