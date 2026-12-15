# dunlop (toll scope)

Last verified: 2026-12-15 (commit b9ce35f40e0, `../dunlop`). All paths below are repo-relative to dunlop; `J` = `src/main/java`.

## Purpose

Turo monolith (Java/Spring). For tolls it is the user-facing side and the system of record for per-reservation toll *status*. It does NOT store toll credentials or toll transactions: those live in toll-data-collection-msvc, reached over REST (`J/com/relayrides/dunlop/tolls/OpenApiTollsGatewayServiceImpl.java`). Dunlop (a) proxies account management for hosts, (b) kicks off collection per reservation via SQS, (c) consumes "data ready" / "account updated" SQS messages to notify hosts and mark reimbursement evidence ready.

No Temporal usage found in dunlop toll code (grep of `J/com/relayrides/dunlop/tolls/` and `build.gradle`). Workflows/signals are msvc-side; dunlop only touches SQS + REST.

## Entry points

- Host-facing REST: `J/com/relayrides/dunlop/api/tolls/TollController.java`, base `/api/tolls`: `GET /accounts`, `POST /login`, `PUT /login/{tollAccountId}`, `GET /credentials/{tollAccountId}`, `GET|POST|DELETE /accounts/{tollAccountId}`. Logic in `J/com/relayrides/dunlop/tolls/TollApiServiceImpl.java`.
- Trigger (outbound): `J/com/relayrides/dunlop/reservation/task/FetchTollTransactionsJob.java` -> `TollApiServiceImpl.sendFetchTollTransactionMessage`. Registered as reservation task `FETCH_TOLL_TRANSACTIONS` (`J/com/relayrides/dunlop/api/internal/workflow/controller/ReservationTaskName.java`), invoked through `RpcReservationWorkflowController` (same package; the external workflow engine that schedules it is not in this repo, TODO).
- Retry sweeper: `J/com/relayrides/dunlop/jobs/AutomateFetchTollTransactionsRetryJob.java` (scheduled task `AUTOMATE_FETCH_TOLL_TRANSACTIONS_RETRY`, `ScheduledTaskName.java`).
- Inbound SQS listeners: `J/com/relayrides/dunlop/tolls/TollsNotificationServiceImpl.java` (`consumeUserAccountUpdatedMessage`, `consumeFormattedTollDataGeneratedMessage`).
- Admin: `J/com/relayrides/dunlop/web/admin/reservation/AdminFetchTollTransactionsController.java` (`/admin/mgmt/fetch_automated_tolls`), `AdminSendAutomatedTollTransactionsReadyNotificationsController.java`, `AdminDeleteAutomatedTollTransactionsStateRecords.java`; JSPs in `src/main/webapp/WEB-INF/jsp/admin/mgmt/`.

## Data model

- Table `automated_toll_transactions_state` (entity `J/com/turo/incidental/internal/AutomatedTollTransactionsState.java`): `reservation_id`, `driver_id` (host), `status`. DAO/gateway in `J/com/turo/incidental/internal/AutomatedTollTransactionsState*`, exposed via `IncidentalSystemGateway.automatedTollTransactionsStates()`.
- Status enum `AutomatedTollTransactionsStatus` (`J/com/relayrides/dunlop/api/tolls/dto/entity/AutomatedTollTransactionsStatus.java`): `TRIGGERED`, `NO_TRANSACTIONS_TO_REVIEW`, `READY_FOR_REVIEW`, `RETRY_ELIGIBLE`.
- Reimbursement evidence: `ReimbursementEvidenceType.TOLL_TRANSACTIONS` (`J/com/relayrides/dunlop/reservation/entity/ReimbursementEvidenceType.java`); evidence rows hold UUIDs later resolved against msvc (`TollsGatewayService.getTransactionsDetails`). Reimbursement item type `TOLLS_AND_TICKETS` (`.../reservation/reimbursement/ReimbursementItemType.java`).
- Toll accounts/credentials/agencies/transactions: not in dunlop DB; msvc generated client `com.turo.tolldatacollection.client.generated.api.*` (dependency `toll-data-collection-api-client:1.0.2`, `build.gradle:720`).

## Outbound / inbound interfaces

Outbound REST to msvc (`J/com/relayrides/dunlop/tolls/TollsGatewayService.java`, impl `OpenApiTollsGatewayServiceImpl.java`, clients built in `TollGatewayConfiguration.java`): `TollAccountCredentialsApi` (`getUsername`, `registerAccount`), `TollAccountManagementApi` (`getAccountDetails(turoUserId, tollAccountId, refresh)`, `getAccounts`, `deleteAccount`, `saveAccountDetails`, `updateCredentials`), `TollTransactionsApi` (`getTransactions(turoUserId, vehicleId, tripStart, tripEnd)`, `getTransactionsDetails`). Circuit breaker `openApiTollDataCollection` (20% failure, window 10, 30s open).

SQS (property keys in `src/main/resources/application.properties` ~L2973; prod/xyz URLs in `application-turo-com.properties` / `application-turo-xyz.properties`):

| Direction | Property key | Queue name (prod) | Payload (DTO in `J/com/relayrides/dunlop/util/sqs/dto/`) |
| --- | --- | --- | --- |
| dunlop -> msvc | `aws.sqs.queue.tolls.start_fetch_transactions_workflow` | `toll-automation-data-collection-start-fetch-transactions-workflow` | `FetchTollTransactionDto` `{turoUserId:Long, vehicleId:Long, reservationId:Long}` |
| msvc -> dunlop | `aws.sqs.queue.tolls.formatted_toll_data_generated` | `toll-automation-data-collection-formatted-toll-data-generated` | `FormattedTollDataGeneratedDto` `{turoUserId:String, reservationId:long}` |
| msvc -> dunlop | `aws.sqs.queue.tolls.user_account_updated` | `toll-automation-data-collection-user-account-updated` | `UserAccountUpdatedDto` `{turoUserId:String}` |

`application-local.properties` also lists `toll-automation-data-collection-toll-data-request-started` (key `...tolls.toll_data_request_started`); no dunlop code reads it (TODO confirm it is msvc-only/legacy). Mini/local profiles use different queue names for two keys (`dunlop-tolls-*`, `application-turo-mini.properties`).

Flow in dunlop: `sendFetchTollTransactionMessage` (`TollApiServiceImpl.java` ~L641-715) requires trip end set AND host has a connected toll account; creates/updates state to `TRIGGERED` (not downgraded if already `READY_FOR_REVIEW`), then `queueMessagingTemplate.convertAndSend` the DTO. On `formatted_toll_data_generated`, `TollsNotificationServiceImpl.handleAutomatedTollTransactionReady` sets state `READY_FOR_REVIEW` and notifies the host once per reservation (`HostReimbursementAutomatedTollTransactionReadyNotification` and cohost variant). On `user_account_updated` it sends `TollsAccountLoginPendingNotification`. Retry job flips `TRIGGERED` rows in a window (start 48h ago, end 15 min ago) to `RETRY_ELIGIBLE`; per its javadoc a "RetryFetchTransactionsJob" then re-sends them. That consumer is not located in dunlop (TODO).

## Config

- `src/main/resources/application.properties` ~L3177-3189: `toll_data_collection.service.url` (default `http://localhost:8086/`), `connect/read/write_timeout=30`; `toll.data.collection.*` bound by `J/com/relayrides/dunlop/tolls/AutomatedTollPropertiesConfiguration.java`: `hours_since_reservation_ended=168`, `automated_tolls_supported_countries=US`, `pending_feed_item_expiration_in_days=90`, `retry_fetch_toll_transactions_window_start_in_hours=48`, `..._end_in_minutes=15`.
- Gateway bean choice by profile: `OpenApiTollsGatewayServiceImpl` on sandbox/xyz/com, `MockTollsGatewayServiceImpl` elsewhere (`@Conditional` in each class).
- Flagr flags (`J/com/turo/dunlop/platform/featureflag/features/FlagrFeature.java` ~L7699-7735): `TOLL_AGENCY_DISABLED` (variant attachments `disabled_agency`, `uuid`, optional `type`), `TOLLS_AWARENESS` (banner after manual toll reimbursement). Permanently disabled agencies are also hardcoded: `PERMANENTLY_DISABLED_TOLL_AGENCIES` in `TollApiServiceImpl.java`. Per-agency recent-update cards: `J/com/turo/recent_updates/RecentProductUpdateCardType.java` (`TOLL_AGENCY_DISABLED_*`).
- Local queues auto-created by `J/com/relayrides/dunlop/config/ElasticMqSqsQueueConfig.java`.

## Gotchas

- The queue DTO field names are the contract; `turoUserId` is `Long` outbound but `String` inbound.
- Listeners rethrow on failure so SQS redelivers; parse failures emit New Relic custom events (`recordMessageAlertingMetaData`, `TollsNotificationServiceImpl.java`).
- Enqueue failures (`MessagingException`) are logged and swallowed; the state row stays `TRIGGERED` and relies on the retry job.
- Only US hosts are in scope by config; collection is skipped unless the host already has a linked account.
- Several log lines are marked "do not remove, used by NR dashboard" (`FetchTollTransactionsJob`, `TollApiServiceImpl`).
- Duplicate `formatted_toll_data_generated` messages are safe: notification is sent once if state is already `READY_FOR_REVIEW`.

## Unverified / TODO

- Which external scheduler invokes reservation task `FETCH_TOLL_TRANSACTIONS` and when relative to trip end (`hours_since_reservation_ended=168` usage not traced).
- Where `NO_TRANSACTIONS_TO_REVIEW` is set (not found in the files read).
- Who consumes `RETRY_ELIGIBLE` rows.
- DB migration/DDL location for `automated_toll_transactions_state` (not found under `db/` or `schema/`; likely `../toll-data-collection-mysql-schema` or another dunlop path).
- REST base URL per environment and auth for msvc calls (only local default found).
- Mobile/web client screens beyond `TollController`.
