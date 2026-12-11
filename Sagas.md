# Ingestion Sagas (overview)

This page lists every saga in Stream Services, the module it lives in, what it ingests, which Backbase (DBS) services it calls and how you can start it. It also describes the behaviour all sagas share: task history, failure handling and retries. It is for developers and integrators who need to find the right saga or understand how Stream reports results. For the pattern itself, see [Architecture](Architecture). For adding your own saga, see [Extending Stream](Extending-Stream).

## What a saga is

A saga is a class that implements `StreamTaskExecutor<T>`. It receives a `StreamTask` that wraps an aggregate (for example a `LegalEntity`), runs a chain of reactive steps and returns the same task. Each step calls DBS APIs through a service class and records what it did in the task history.

```mermaid
flowchart LR
    A[Entry point<br/>REST, composition, bootstrap, library call] --> B[UnitOfWorkExecutor<br/>optional]
    B --> C[StreamTaskExecutor<br/>saga.executeTask]
    A --> C
    C --> D[Service classes]
    D --> E[DBS APIs]
    C --> F[StreamTask history]
```

The `UnitOfWorkExecutor` is optional. Some entry points call `executeTask` directly. Others wrap tasks in a unit of work to run them asynchronously (see [Common behaviour](#common-behaviour)).

## All sagas

"Entry points" lists where the repository starts the saga. "Library only" means the saga is wired as a Spring bean but nothing in this repository calls it: you call it from your own code. API names in "DBS services" are the generated client interfaces that the saga, or the service class it uses, imports.

| Saga class | Module | What it ingests | DBS services called | Entry points | Idempotent | Details |
|---|---|---|---|---|---|---|
| [`LegalEntitySaga`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/LegalEntitySaga.java) | `legal-entity-core` | Legal entity hierarchy: realm link, parties, administrators, users, service agreement, job roles and profiles, limits, products, contacts, subsidiaries | Access Control (`LegalEntityApi`, `ServiceAgreementApi`, `FunctionGroupApi`, `DataGroupApi`, `AssignPermissionsApi`, `ArrangementsApi`), User Manager (`UserManagementApi`, `UserProfileManagementApi`), Identity (`IdentityManagementApi`, `IdentityIntegrationServiceApi`), Party management (`PartyManagementIntegrationApi`). Delegates to `BatchProductIngestionSaga`, `LimitsSaga`, `ContactsSaga`, `UserKindSegmentationSaga` | `legal-entity-http` (`POST /legal-entity`, `POST /async/legal-entity`), `legal-entity-composition-service`, `legal-entity-bootstrap-task` | Yes (upsert) | [Legal Entity Ingestion](Legal-Entity-Ingestion) |
| [`LegalEntitySagaV2`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/LegalEntitySagaV2.java) | `legal-entity-core` | Legal entity part only: realm link, parties, administrators, users, limits, contacts, subsidiaries, customer access groups. Service agreements move to `ServiceAgreementSagaV2` | Same legal entity, user and party APIs as `LegalEntitySaga`; `CustomerAccessGroupSaga` for access groups | Library only | Yes (upsert) | [Legal Entity Ingestion](Legal-Entity-Ingestion) |
| [`ServiceAgreementSagaV2`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/ServiceAgreementSagaV2.java) | `legal-entity-core` | Service agreement with job roles, job profiles, administrator permissions, limits, products, contacts, plans and customer access groups | Access Control via `AccessGroupService`, Plan Manager (`PlansApi`, `UserPlansApi`) | Library only | Yes (upsert) | [Legal Entity Ingestion](Legal-Entity-Ingestion) |
| [`UpdatedServiceAgreementSaga`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/UpdatedServiceAgreementSaga.java) | `legal-entity-core` | Update of an existing service agreement, then its products and job profiles | Access Control via `AccessGroupService`, Arrangements (`ArrangementsApi`) | `legal-entity-http` (`PUT /service-agreement`, `PUT /async/service-agreement`) | Yes (updates an existing agreement) | [Legal Entity Ingestion](Legal-Entity-Ingestion) |
| [`CustomerAccessGroupSaga`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/CustomerAccessGroupSaga.java) | `legal-entity-core` | Customer access groups. Skipped when `CustomerAccessGroupConfigurationProperties.enabled()` is false | Access Control (`CustomerAccessGroupApi`, `FunctionGroupApi`) | Called by `LegalEntitySagaV2` and `ServiceAgreementSagaV2` | Yes (upsert) | [Legal Entity Ingestion](Legal-Entity-Ingestion) |
| [`UserKindSegmentationSaga`](https://github.com/Backbase/stream-services/blob/master/stream-audiences/audiences-core/src/main/java/com/backbase/stream/audiences/UserKindSegmentationSaga.java) | `audiences-core` | A "customer onboarded" event that segments a user (retail or SME) | Audiences (`HandlersServiceApi.customerOnboarded`) | Called by the legal entity sagas. Enabled with `backbase.stream.audiences.segmentation.user-kind.enabled` | No lookup: it sends an event | [Legal Entity Ingestion](Legal-Entity-Ingestion) |
| [`ProductIngestionSaga`](https://github.com/Backbase/stream-services/blob/master/stream-product/product-ingestion-saga/src/main/java/com/backbase/stream/product/ProductIngestionSaga.java) | `product-ingestion-saga` | Product groups: arrangements, product-to-user permissions, business functions. Not a `StreamTaskExecutor`; it exposes `process(ProductGroupTask)` | Arrangements (`ArrangementsApi`), Access Control via `AccessGroupService`, Identity via `UserService` | Library only (see the batch subclass below) | Yes (upsert arrangements) | [Product Ingestion](Product-Ingestion) |
| [`BatchProductIngestionSaga`](https://github.com/Backbase/stream-services/blob/master/stream-product/product-ingestion-saga/src/main/java/com/backbase/stream/product/BatchProductIngestionSaga.java) | `product-ingestion-saga` | Same data as `ProductIngestionSaga`, grouped into batches. A single `ProductGroupTask` is wrapped into a batch task | Same as `ProductIngestionSaga`, using batch arrangement upsert | `product-composition-service`; called by `LegalEntitySaga` | Yes (batch upsert) | [Product Ingestion](Product-Ingestion) |
| [`LoansSaga`](https://github.com/Backbase/stream-services/blob/master/stream-loans/loans-core/src/main/java/com/backbase/stream/loan/LoansSaga.java) | `loans-core` | Loan arrangements, sent in batches of 50 | Loans (`LoansApi.postBatchUpsertLoans`) | Called by `ProductIngestionSaga`; has its own `LoansUnitOfWorkExecutor` | Yes (batch upsert) | [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans) |
| [`LimitsSaga`](https://github.com/Backbase/stream-services/blob/master/stream-limits/limits-core/src/main/java/com/backbase/stream/limit/LimitsSaga.java) | `limits-core` | Limits per user and entity. Skipped when `backbase.stream.limits.worker.enabled` is false | Limits (`LimitsServiceApi`: retrieval, create, update by UUID) | Called by the legal entity sagas; has its own `LimitsUnitOfWorkExecutor` | Yes (retrieve, then create or update) | [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans) |
| [`ContactsSaga`](https://github.com/Backbase/stream-services/blob/master/stream-contacts/contacts-core/src/main/java/com/backbase/stream/contact/ContactsSaga.java) | `contacts-core` | Contacts, posted in bulk per access context | Contacts (`ContactsApi.postContactsBulk`) | Called by the legal entity sagas; has its own `ContactsUnitOfWorkExecutor` | No (bulk POST, no lookup) | [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans) |
| [`ApprovalSaga`](https://github.com/Backbase/stream-services/blob/master/stream-approvals/approvals-core/src/main/java/com/backbase/stream/ApprovalSaga.java) | `approvals-core` | Approval types, policies, policy assignments, approval type levels | Approvals (`ApprovalTypesApi`, `PoliciesApi`, `PolicyAssignmentsApi`, `ApprovalTypeAssignmentsApi`); Access Control for service agreement lookup | `approvals-bootstrap-task` | No (POST only, no lookup) | [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans) |
| [`TransactionTaskExecutor`](https://github.com/Backbase/stream-services/blob/master/stream-transactions/transactions-core/src/main/java/com/backbase/stream/transaction/TransactionTaskExecutor.java) | `transactions-core` | Transactions, posted in batches. Fills `sequenceNumber` when it is missing or invalid | Transaction (`TransactionPresentationServiceApi.postTransactions`) | `transaction-composition-service` via `TransactionService`; `transactions-item-writer` | Stream sends a plain POST; duplicate handling is up to the DBS transaction service | [Transactions and Payment Orders](Transactions-and-Payment-Orders) |
| [`PaymentOrderTaskExecutor`](https://github.com/Backbase/stream-services/blob/master/stream-payment-order/payment-order-core/src/main/java/com/backbase/stream/paymentorder/PaymentOrderTaskExecutor.java) | `payment-order-core` | Payment orders: create, update status, delete | Payment Order (`PaymentOrdersApi`: post, update by `BANKREFERENCEID`, delete) | `payment-order-composition-service` via `PaymentOrderService` | No (each create generates a new UUID) | [Transactions and Payment Orders](Transactions-and-Payment-Orders) |
| [`PortfolioSaga`](https://github.com/Backbase/stream-services/blob/master/stream-portfolio/portfolio-core/src/main/java/com/backbase/stream/portfolio/PortfolioSaga.java) | `portfolio-core` | Regions, asset classes, instruments, portfolios, positions, aggregate portfolios | Portfolio (`PortfolioManagementApi`, `PositionManagementApi`, `AggregatePortfolioManagementApi` and related), Instrument (`InstrumentManagementApi`, `InstrumentAssetClassManagementApi`, `InstrumentRegionManagementApi` and related) | `portfolio-http` (`/portfolios/...` batch endpoints), `portfolio-bootstrap-task` | Yes (upsert steps) | [Portfolio Ingestion](Portfolio-Ingestion) |
| [`InvestmentSaga`](https://github.com/Backbase/stream-services/blob/master/stream-investment/investment-core/src/main/java/com/backbase/stream/investment/saga/InvestmentSaga.java) | `investment-core` | Investment clients, risk questions and assessments, model portfolios, investment products, portfolios, trading accounts, deposits, allocations, withdrawals. Skipped when `wealth-enabled` is false | Investment (`ClientApi`, `RiskAssessmentApi`, `InvestmentProductsApi`, `PortfolioApi`, `PortfolioTradingAccountsApi`, `PaymentsApi`, `AllocationsApi`, `AssetUniverseApi`, `AsyncBulkGroupsApi`) | Library only | Yes (upsert) | [Investment Ingestion](Investment-Ingestion) |
| [`InvestmentAssetUniverseSaga`](https://github.com/Backbase/stream-services/blob/master/stream-investment/investment-core/src/main/java/com/backbase/stream/investment/saga/InvestmentAssetUniverseSaga.java) | `investment-core` | Currencies, markets, special days, asset category types and categories, assets, prices, intraday prices. Skipped when `asset-universe-enabled` is false | Investment (`CurrencyApi`, `AssetUniverseApi`, `AsyncBulkGroupsApi`) | Library only | Yes (upsert) | [Investment Ingestion](Investment-Ingestion) |
| [`InvestmentContentSaga`](https://github.com/Backbase/stream-services/blob/master/stream-investment/investment-core/src/main/java/com/backbase/stream/investment/saga/InvestmentContentSaga.java) | `investment-core` | Market news tags and entries, document tags, content documents. Skipped when `content-enabled` is false | Investment (`ContentApi`) | Library only | Yes (upsert) | [Investment Ingestion](Investment-Ingestion) |

The three investment flags live under `backbase.bootstrap.ingestions.investment` (`wealth-enabled`, `asset-universe-enabled`, `content-enabled`; all default to `true`). The investment beans exist only when `backbase.bootstrap.ingestions.investment.enabled` is `true`.

### Supporting services (not sagas)

These modules hold service classes that the sagas call. They have no `StreamTaskExecutor` of their own.

| Module | Class | Used by |
|---|---|---|
| `access-control-core` | `AccessGroupService`, `LegalEntityService`, `UserService`, `UserProfileService`, `CustomerAccessGroupService` | Legal entity, service agreement, product and approval sagas |
| `customer-profile-core` | `CustomerProfileService` (`PartyManagementIntegrationApi`) | Legal entity sagas (party setup) |
| `plan-manager-core` | `PlansService` (`PlansApi`, `UserPlansApi`) | `ServiceAgreementSagaV2` |
| `product-core` | `ArrangementService` (`ArrangementsApi`) | Product sagas, `UpdatedServiceAgreementSaga` |

### Which entry point to use

| You want to | Use |
|---|---|
| Send legal entities over REST | `legal-entity-http`: `POST /legal-entity` (synchronous), `POST /async/legal-entity` (unit of work) |
| Update a service agreement over REST | `legal-entity-http`: `PUT /service-agreement`, `PUT /async/service-agreement` |
| Poll an async request | `GET /async/legal-entity/{unitOfWorkId}`, `GET /async/service-agreement/{unitOfWorkId}` |
| Send portfolios over REST | `portfolio-http`: `POST /portfolios` and the `/portfolios/.../batch` endpoints |
| Pull data from a core banking system | A composition service. See [Stream Compositions](Stream-Compositions) |
| Load a fixed data set at startup | A bootstrap task. See [Bootstrap Task](Bootstrap-Task) |
| Run `LegalEntitySagaV2`, `ServiceAgreementSagaV2`, the investment sagas, or any saga inside your own app | Inject the bean and call `executeTask`. See [Extending Stream](Extending-Stream) |

The REST contracts are the OpenAPI specs under [`api/`](https://github.com/Backbase/stream-services/tree/master/api).

## Common behaviour

### Task history

Every `StreamTask` carries a `history` list of `TaskHistory` entries. A saga adds an entry with one of three methods:

| Method | Severity | Use |
|---|---|---|
| `task.info(entity, operation, result, externalId, internalId, message, args...)` | `INFO` | A step ran |
| `task.warn(...)` | `WARN` | A step went on despite a problem |
| `task.error(...)` | `ERROR` | A step failed. Also sets `task.error` to the message |

Each entry stores the timestamp, entity, operation, result, external id, internal id, message and, for errors, the error message. `task.logSummary()` logs the whole history.

The `result` is a free-form string. The legal entity, access control and product sagas use this set:

| Result | Meaning |
|---|---|
| `created` | The entity did not exist and Stream created it |
| `updated` | The entity existed and Stream changed it |
| `exists` | The entity existed and needed no change |
| `removed` | Stream removed the entity |
| `skipped` | Stream did not process the entity |
| `rejected` | Stream refused the input, for example a validation error or a missing parent |
| `failed` | A DBS call or step failed |

Other sagas use their own words: `LimitsSaga`, `ContactsSaga` and `UserKindSegmentationSaga` write `success` or `error`; `TransactionTaskExecutor` writes `success` or `failed`; `LoansSaga` writes `success`. Treat `result` as a label, not as an enum.

### How failures surface

1. A step catches the error. For `WebClientResponseException` it logs the response body and calls `task.error(...)`. For other errors it uses the exception message.
2. The step returns `Mono.error(new StreamTaskException(task, cause, message))`. The exception holds the task, so you can read the history after a failure.
3. What happens next depends on the entry point:
   - **Direct call** (`executeTask`, `POST /legal-entity`): the error propagates to the caller as a reactive error.
   - **Unit of work** (`UnitOfWorkExecutor`): the executor catches the error, sets the task state to `FAILED`, stores the message in `task.error` and logs the task history. The unit of work then ends in state `FAILED` or `FAILED_RETRIES_EXHAUSTED`. The caller reads the state with the `GET /async/...` endpoints.
4. A few flows can continue after a failure. `ContactsSaga` reads `backbase.stream.contact.worker.continue-on-error`: when true it writes a `WARN` entry and returns the task; otherwise it writes an `ERROR` entry and returns an empty result. `TransactionsItemWriter` reads `backbase.stream.transaction.worker.continue-on-error` to decide whether a failed unit of work stops the batch job.
5. `UpdatedServiceAgreementSaga` ends with `checkFailure` and logs all `ERROR` entries of the task in one line when it fails.

Task states are `ACCEPTED`, `IN_PROGRESS`, `FAILED`, `COMPLETED`. Unit of work states are `NEW`, `ACCEPTED`, `IN_PROGRESS`, `FAILED`, `FAILED_RETRIES_EXHAUSTED`, `COMPLETED`, `ROLLBACK_IN_PROGRESS`, `ROLLBACK_COMPLETED`, `ROLLBACK_FAILED`. Most sagas implement `rollBack` as a no-op.

### Retries

This repository does not re-run a failed unit of work automatically. What exists:

- **Retry bookkeeping.** When a unit of work ends with a failed task, `UnitOfWorkExecutor` checks `retries < maxRetries`. If true, it increments `retries`, sets `nextAttemptAt` to now plus `retryDuration` and sets the state to `FAILED`. If false, it sets the state to `FAILED_RETRIES_EXHAUSTED`. Nothing in the repository reads `nextAttemptAt` to start a new run. `UnitOfWorkRepository.findAllByNextAttemptAtBefore` exists for a scheduler you write yourself.
- **Defaults** from `StreamWorkerConfiguration`, the base class of the worker properties listed under Worker properties (except product): `taskExecutors = 1`, `maxRetries = 3`, `bufferSize = 10`, `bufferMaxTime = 100ms`, `retryDuration = 1 minute`, `rateLimit = -1`.
- **In-memory storage.** The default `InMemoryReactiveUnitOfWorkRepository` deletes a unit of work after it ends. A restart loses all state.
- **HTTP retry in the investment services.** Some investment services retry DBS calls with `Retry.backoff(3, ...)`.

Most sagas are upserts, so the practical retry is to send the same payload again. Do not do this blindly for the non-idempotent flows in the table (`ApprovalSaga`, `ContactsSaga`, `PaymentOrderTaskExecutor`): a second run can create duplicates or fail on conflict.

### Worker properties

Each module that runs units of work has a properties class. All except the product one extend `StreamWorkerConfiguration`:

| Prefix | Module |
|---|---|
| `backbase.stream.legalentity.sink` | Legal entity |
| `backbase.stream.legalentity.serviceagreement.sink` | Updated service agreement |
| `backbase.stream.portfolio.sink` | Portfolio |
| `backbase.stream.limits.worker` | Limits (`enabled`, `continue-on-error`) |
| `backbase.stream.contact.worker` | Contacts (`continue-on-error`, `sequential-contacts-bulk`, `semaphore-permits-count`) |
| `backbase.stream.loans.worker` | Loans |
| `backbase.stream.transaction.worker` | Transactions (`continue-on-error`) |
| `backbase.stream.paymentorder.worker` | Payment orders |

The product properties class does not extend `StreamWorkerConfiguration`. `backbase.stream.product.sink` has only `identity-enabled` (default `false`), `unit-of-work-executors` (default `1`) and `task-executors` (default `3`).

See [Configuration](Configuration) for the property reference.

## Related pages

- [Architecture](Architecture): modules and the Saga and StreamTask pattern.
- [Legal Entity Ingestion](Legal-Entity-Ingestion), [Product Ingestion](Product-Ingestion), [Transactions and Payment Orders](Transactions-and-Payment-Orders), [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans), [Portfolio Ingestion](Portfolio-Ingestion), [Investment Ingestion](Investment-Ingestion): one page per saga family.
- [Troubleshooting](Troubleshooting): reading task history when an ingestion fails.
