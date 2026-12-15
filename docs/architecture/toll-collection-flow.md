# Toll collection: end-to-end flow

Last verified: 2026-12-15 (dunlop b9ce35f40e0, toll-data-collection-msvc 7374a2a, toll-data-fetcher c1e690f)

Per-repo detail and file paths live in [dunlop](../repos/dunlop.md), [toll-data-collection-msvc](../repos/toll-data-collection-msvc.md) and [toll-data-fetcher](../repos/toll-data-fetcher.md). This page only covers the hand-offs. The code wins on conflict.

## Happy path

1. **dunlop trigger.** Reservation task `FETCH_TOLL_TRANSACTIONS` (`FetchTollTransactionsJob`) runs `TollApiServiceImpl.sendFetchTollTransactionMessage`. It only proceeds if the trip has ended and the host has a linked toll account. It upserts `automated_toll_transactions_state` to `TRIGGERED`.
2. **dunlop -> msvc (SQS).** Message on `toll-automation-data-collection-start-fetch-transactions-workflow` (msvc name: `start-fetch-transactions-workflow`). dunlop payload: `{turoUserId, vehicleId, reservationId}`.
3. **msvc starts Temporal.** `MessageListener` starts `FetchTollTransactionsWorkflow`, workflow id `FetchTollTransactionsWorkflow_<reservationId>`, task queue `fetch-transactions-workflow-queue`. Activities run on `tolls-shared-activity-queue`: `GetTollAccountsActivity`, `RequestTollDataActivity`, `ValidateTransactionsActivity`, `NotifyDunlopActivity`.
4. **msvc -> fetcher (Lambda, async).** `RequestTollDataActivity` invokes the fetcher with `InvocationType.EVENT` and `TollDataRequestDto{reservationId, tollAgency, turoUserId, uuid}`. The fetcher handler is `fetchTransactionsWorkflow` (no event source; direct invoke).
5. **fetcher scrapes.** It loads credentials from DynamoDB by `uuid` + `turoUserId` + `tollAgency` and decrypts them with KMS (credentials are never in the event), then logs in to the agency with Playwright.
6. **fetcher -> S3.** One JSON object per job (`TollDataGeneratedDto`) under a bare UUID key. `transactions`, `registeredVehicles` and `registeredTransponders` are raw agency CSV strings inside the JSON, not separate files.
7. **fetcher -> workflow (Temporal signal).** `tollDataGenerated{s3Key, tollAgency}` to `FetchTollTransactionsWorkflow_<reservationId>`.
8. **msvc parses and validates,** saves transactions to MySQL, then `NotifyDunlopActivity` sends `FormattedTollDataGeneratedDto{turoUserId, reservationId}` to SQS `...-formatted-toll-data-generated`.
9. **dunlop** sets the state to `READY_FOR_REVIEW` and notifies the host once.

## Account problems (side paths)

| Event                          | Path                                                                                                                                                                                                                                                     | Result                                                                                                           |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Invalid credentials            | fetcher -> SQS `...-user-account-info-changed`, `status=DISCONNECTED`                                                                                                                                                                                | msvc consumes it. Then `...-user-account-updated` goes to dunlop (`TollsAccountLoginPendingNotification`).  |
| Account closed / account issue | fetcher signals the workflow (`accountClosed` / `accountIssue`, payload `{tollAgency}`). **MA_EZPASS only (current):** sent to the SQS queue above instead (`ACCOUNT_CLOSED` / `ACCOUNT_ISSUE`), and msvc turns it into the same signal. | `accountIssue` delays the workflow 48h.                                                                        |
| No signal arrives              | The workflow waits up to 12h, then continues as new.                                                                                                                                                                                                     |                                                                                                                  |

## Cross-repo contract checks

Agree across sources:

- Workflow id `FetchTollTransactionsWorkflow_<reservationId>` and the signal names/payloads (`GeneratedTollKey`, `AccountClosedKey`, `AccountIssueKey`) match between msvc and fetcher.
- The Lambda input matches `{tollAgency, turoUserId, uuid, reservationId?}` on both sides.
- `UserAccountInfoChangedDto` and the queue `toll-automation-data-collection-user-account-info-changed` match between fetcher (producer) and msvc (consumer).

Resolved by combining reports:

- Who invokes `fetchTransactionsWorkflow`: the msvc `RequestTollDataActivity`
- Who sends `tollDataGenerated`: the fetcher Lambda

## Other dunlop <-> msvc interface

dunlop calls msvc over REST with the generated client `toll-data-collection-api-client:1.0.2`: `TollAccountCredentialsApi` (`getUsername`, `registerAccount`), `TollAccountManagementApi` (`getAccountDetails`, `getAccounts`, `deleteAccount`, `saveAccountDetails`, `updateCredentials`) and `TollTransactionsApi` (`getTransactions`, `getTransactionsDetails`). The account-connect HTTP lambdas in the fetcher (`connectAgencyAccount`, `updateAccount`, `fetchTollData`, `deleteAgencyCredentials`, `fetchUsername`) are presumably called by msvc on behalf of these.

## Open TODOs

- What schedules `FETCH_TOLL_TRANSACTIONS` in dunlop, who consumes `RETRY_ELIGIBLE`, and where `NO_TRANSACTIONS_TO_REVIEW` is set.
- Which msvc component produces `user-account-updated`.
- S3 key format and bucket name per environment; production queue names (only local names verified).
- Exact per-agency CSV headers (parsed in msvc; see its page).
- msvc base URL and auth for dunlop in non-local environments.
- DDL for `automated_toll_transactions_state`.
