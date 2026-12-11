# Transactions and Payment Orders

This page covers three modules: `stream-transactions` (transaction ingestion), `stream-payment-order` (payment order synchronisation) and `stream-cursor` (events that trigger ingestion). It is for developers who run or extend these modules, or who tune their throughput. For the shared task and unit-of-work model, see [Ingestion Sagas](Sagas). For the deployable services that wrap these libraries, see [Stream Compositions](Stream-Compositions).

| Module | Purpose | Source |
|---|---|---|
| `stream-transactions` | Post, query, patch and delete transactions in Transaction Manager. | [tree](https://github.com/Backbase/stream-services/tree/master/stream-transactions) |
| `stream-payment-order` | Create, update and delete payment orders in DBS so they match the core banking system. | [tree](https://github.com/Backbase/stream-services/tree/master/stream-payment-order) |
| `stream-cursor` | Turn DBS and login events into ingestion cursors. | [tree](https://github.com/Backbase/stream-services/tree/master/stream-cursor) |

Both ingestion modules use the worker model from `stream-sdk`: a `StreamTask` holds the data, a `StreamTaskExecutor` does the work, and a `UnitOfWorkExecutor` schedules tasks and tracks their state. They do not use the multi-step saga chain of other domains.

## Transactions

### Modules

| Module | Content |
|---|---|
| [`transactions-core`](https://github.com/Backbase/stream-services/tree/master/stream-transactions/transactions-core) | `TransactionService`, `TransactionTask`, `TransactionTaskExecutor`, `TransactionUnitOfWorkExecutor`, worker properties. |
| [`transactions-item-writer`](https://github.com/Backbase/stream-services/tree/master/stream-transactions/transactions-item-writer) | `TransactionsItemWriter`, a Spring Batch `ItemWriter` that writes chunks of transactions through the unit-of-work executor. |

### Main classes

| Class | Role |
|---|---|
| `TransactionServiceImpl` | Entry point. `processTransactions(Flux<TransactionsPostRequestBody>)` batches, wraps and executes transactions. It also offers `getTransactions`, `getLatestTransactions`, `patchTransactions`, `deleteTransactions` and `postRefresh`, which call Transaction Manager directly. |
| `TransactionTask` | A `StreamTask` named `transaction`. `getData()` returns a `List<TransactionsPostRequestBody>`. After execution, `getResponse()` returns the `TransactionsPostResponseBody` list. |
| `TransactionUnitOfWorkExecutor` | Splits the input into units of work. |
| `TransactionTaskExecutor` | Calls `TransactionPresentationServiceApi.postTransactions` and records the result in the task history. `rollBack` does nothing. |
| `TransactionsQuery` | Filter object for `getTransactions` (booking date, amount, type, counterparty, arrangement, paging and sort fields). |

### Ingestion flow

`TransactionServiceImpl.processTransactions` takes an unbounded `Flux` of transactions.

1. `TransactionUnitOfWorkExecutor.prepareUnitOfWork(Flux)` buffers the flux with `bufferTimeout(bufferSize, bufferMaxTime)`. A buffer closes when it holds `bufferSize` items or when `bufferMaxTime` has passed, whichever comes first.
2. Each buffer becomes one or more units of work (see [Grouping](#grouping)).
3. `executeUnitOfWork` locks the unit, runs its tasks, then marks it completed or failed.
4. `TransactionTaskExecutor` makes sure every transaction has a valid `sequenceNumber`, then posts the whole task as one batch.

```mermaid
sequenceDiagram
    participant C as Caller
    participant S as TransactionServiceImpl
    participant U as TransactionUnitOfWorkExecutor
    participant T as TransactionTaskExecutor
    participant TM as Transaction Manager (service-api v4)

    C->>S: processTransactions(Flux of TransactionsPostRequestBody)
    S->>U: prepareUnitOfWork(flux)
    Note over U: bufferTimeout(bufferSize, bufferMaxTime)
    U-->>S: Flux of UnitOfWork with TransactionTask
    S->>U: executeUnitOfWork(unit)
    U->>U: lock unit, state IN_PROGRESS
    U->>T: executeTask(task)
    T->>T: ensureSequenceNumber for each transaction
    T->>TM: postTransactions(list)
    alt success
        TM-->>T: list of TransactionsPostResponseBody
        T->>T: task.info(...), setResponse(...)
        T-->>U: task COMPLETED
        U->>U: unit COMPLETED
    else WebClientResponseException
        TM-->>T: error response
        T->>T: task.error(...), throw StreamTaskException
        T-->>U: task FAILED
        U->>U: unit FAILED, retry counter +1, or FAILED_RETRIES_EXHAUSTED
    end
    U-->>C: UnitOfWork
```

### Grouping

`groupPerArrangementId` controls how a buffer is split:

| Value | Behaviour |
|---|---|
| `false` (default) | One unit of work with id `transactions-mixed-<timestamp>` holds the whole buffer. |
| `true` | The buffer is grouped by `externalArrangementId`. Each group becomes its own unit of work with id `transactions-grouped-<externalArrangementId>-<timestamp>`. |

When grouping is on, every transaction must carry an `externalArrangementId`. A null value fails the grouping.

### Sequence numbers (Transaction Manager service-api v4)

Release 11.4.0 moved the Transaction Manager client from service-api v3 to v4. This is a breaking change. Transaction Manager v3 is removed in 2026.10.

What changed in 11.4.0:

- The `stream-dbs-clients` module generates its client from the `transaction-manager-service-api-v4*.yaml` specs.
- The composition OpenAPI files reference `transaction-manager-service-api-v4.3.0`.
- `sequenceNumber` is required on the transaction composition push API. A missing or invalid value returns HTTP 400. It is also required in the Stream transaction event schema.
- On the event, pull and bootstrap paths, Stream fills in the value for you before it posts to DBS.

The v4 rule for `sequenceNumber` is a string of at most 20 characters that is either `0` or a number with no leading zero (`^(?:0|[1-9]\d{0,19})$`).

`TransactionTaskExecutor.ensureSequenceNumber` applies this rule to every transaction before posting:

1. If the existing `sequenceNumber` is valid, keep it.
2. Else, if `externalId` is valid under the same rule, use `externalId`.
3. Else, set `"0"`.

If you call the library directly, set a meaningful `sequenceNumber` yourself. The fallback to `"0"` makes the request valid but loses ordering information.

### Worker properties

Prefix: `backbase.stream.transaction.worker`. The class `TransactionWorkerConfigurationProperties` extends `StreamWorkerConfiguration`, so it inherits the common worker settings.

| Property | Default | Description |
|---|---|---|
| `task-executors` | `1` | Number of threads in the parallel scheduler that runs tasks. |
| `max-retries` | `3` | How many times a failed unit of work is marked for retry. After that, its state is `FAILED_RETRIES_EXHAUSTED`. |
| `retry-duration` | `1m` | Delay written to `nextAttemptAt` on a failed unit of work. |
| `buffer-size` | `10` | Maximum number of transactions in one buffer. |
| `buffer-max-time` | `100ms` | Maximum time to wait before a buffer is flushed. |
| `rate-limit` | `-1` | Declared in `StreamWorkerConfiguration`. No code in this repository reads it, so it has no effect today. |
| `group-per-arrangement-id` | `false` | Create one unit of work per arrangement. |
| `continue-on-error` | `false` | Read only by `TransactionsItemWriter`, in its `StreamTaskException` handler. When `true`, the exception is logged. When `false`, the writer rethrows it as `Failed to write transactions`. |

```yaml
backbase:
  stream:
    transaction:
      worker:
        task-executors: 4
        buffer-size: 100
        buffer-max-time: 500ms
        group-per-arrangement-id: true
```

Retry behaviour: when a unit of work fails, `UnitOfWorkExecutor` increments `retries`, sets `nextAttemptAt` to now plus `retry-duration` and sets the state to `FAILED`. It does not reschedule the unit by itself. A caller that wants a retry must read the unit from the repository and run it again. Units are kept in memory by default (`backbase.stream.persistence=memory`, or unset). The in-memory repository removes a unit after its execution ends.

### Spring Batch item writer

`TransactionsItemWriter` suits file-based loads with Spring Batch. For each chunk it:

1. Calls `prepareUnitOfWork(List)`, which applies the grouping rule.
2. Executes the tasks of every unit and blocks until all finish.
3. On `StreamTaskException`, either logs the error (`continue-on-error: true`) or throws `Failed to write transactions`. `UnitOfWorkExecutor.executeTasks` catches task errors and marks the task `FAILED` instead of rethrowing them, so check the unit of work state after the write.

Wire it with `TransactionItemWriterConfiguration`.

## Payment orders

### Module

[`payment-order-core`](https://github.com/Backbase/stream-services/tree/master/stream-payment-order/payment-order-core) holds all the code.

| Class | Role |
|---|---|
| `PaymentOrderServiceImpl` | Entry point: `processPaymentOrder(Flux<PaymentOrderPostRequest>)`. |
| `PaymentOrderUnitOfWorkExecutor` | Compares the incoming orders with the orders already in DBS and builds a list of create, update and delete requests. |
| `PaymentOrderTask` | A `StreamTask` named `paymentorder`. `getData()` returns a `List<PaymentOrderIngestRequest>`. `getResponses()` returns the DBS responses. |
| `PaymentOrderTaskExecutor` | Sends each request to the Payment Order service. |
| `PaymentOrderTypeMapper` | MapStruct mapper from `PaymentOrderPostRequest` to the update request. |
| `PaymentOrderIngestContext` | Holds the incoming orders, the resolved arrangement ids, the internal user id and the existing DBS orders during preparation. |

### What it does

The input is the full set of payment orders that the core banking system holds for one user. The module makes DBS match that set. It uses `bankReferenceId` as the key.

| Case | Request type | DBS call |
|---|---|---|
| `bankReferenceId` is in the input but not in DBS | `NewPaymentOrderIngestRequest` | `PaymentOrdersApi.postPaymentOrder`. The executor sets a new random UUID as the order `id`. |
| `bankReferenceId` is in both | `UpdatePaymentOrderIngestRequest` | `PaymentOrdersApi.updatePaymentOrder`, using `BANKREFERENCEID` as the id field. |
| `bankReferenceId` is in DBS but not in the input | `DeletePaymentOrderIngestRequest` | `PaymentOrdersApi.deletePaymentOrder`. Only when `delete-payment-order` is `true`. |

### Preparation steps

`PaymentOrderUnitOfWorkExecutor.prepareUnitOfWork(Flux<PaymentOrderPostRequest>)` runs these steps:

1. Collect the whole flux into a list and build the `PaymentOrderIngestContext`. The internal user id comes from the first order.
2. For each order, look up the originator arrangement by `externalArrangementId` through `ArrangementsApi.postSearchArrangements`. Orders without an `originatorAccount` are skipped in this step.
3. Load the existing orders from DBS (see [Paging and retry](#paging-and-retry)).
4. Compare input and existing orders and build the new, update and delete requests. If the internal user id is empty, no requests are built. For new orders, the executor fills the internal `arrangementId` into the originator account.
5. Buffer the requests with `bufferTimeout(bufferSize, bufferMaxTime)` and create one unit of work per buffer. The unit id is `payment-orders-mixed-<timestamp>`.

### Paging and retry

The executor reads existing orders with `PaymentOrdersApi.postFilterPaymentOrders`.

| Aspect | Behaviour |
|---|---|
| Page size | `1000` (fixed in code). Pages are read until the number read reaches `totalElements`, or a page comes back empty. |
| Filter | One access filter per configured payment type (see `types` below), limited to the resolved arrangement ids. |
| Statuses | `READY`, `ACCEPTED`, `PROCESSED`, `CANCELLED`, `REJECTED`, `CANCELLATION_PENDING`. |
| Retry | Up to 3 retries with a fixed delay of 2 seconds. Only for `WebClientRequestException` and HTTP 503 (`ServiceUnavailable`). Other errors fail at once. |

`PaymentOrderTaskExecutor` runs the requests of a task with `flatMap`. A `WebClientResponseException` is written to the task history (entity `payments`, operation `post`, result `failed`) and rethrown as a `StreamTaskException`. The unit-of-work retry rules are the same as for transactions.

### Properties

| Property | Default | Description |
|---|---|---|
| `backbase.stream.paymentorder.types` | none, required | List of payment types used in the DBS filter. The application fails validation without it. |
| `backbase.stream.paymentorder.worker.delete-payment-order` | `false` | Delete orders that exist in DBS but not in the input. |
| `backbase.stream.paymentorder.worker.buffer-size` | `10` | Maximum requests per unit of work. |
| `backbase.stream.paymentorder.worker.buffer-max-time` | `100ms` | Maximum wait before a buffer is flushed. |
| `backbase.stream.paymentorder.worker.task-executors` | `1` | Threads in the task scheduler. |
| `backbase.stream.paymentorder.worker.max-retries` | `3` | Unit-of-work retries before `FAILED_RETRIES_EXHAUSTED`. |
| `backbase.stream.paymentorder.worker.retry-duration` | `1m` | Delay written to `nextAttemptAt`. |
| `backbase.stream.paymentorder.worker.rate-limit` | `-1` | Declared but not read by any code. |
| `backbase.stream.paymentorder.worker.group-per-arrangement-id` | `false` | Declared in the properties class. The payment order executor does not read it. |
| `backbase.stream.paymentorder.worker.continue-on-error` | `false` | Declared in the properties class. The payment order executor does not read it. |

```yaml
backbase:
  stream:
    paymentorder:
      types:
        - SEPA_CREDIT_TRANSFER
      worker:
        delete-payment-order: false
        buffer-size: 50
```

Treat `delete-payment-order: true` with care. An incomplete input list deletes every payment order in DBS that is missing from it, for the arrangements of that user.

## Cursors

### What stream-cursor does

`stream-cursor` publishes **ingestion cursors**. An ingestion cursor is a small record that says "something happened that may need data ingestion", for example a user logged in. A downstream ingestion service subscribes to the stream and decides what to fetch from the core banking system.

| Module | Content |
|---|---|
| [`cursor-core`](https://github.com/Backbase/stream-services/tree/master/stream-cursor/cursor-core) | Generated `IngestionCursor` model. |
| [`cursor-publishers`](https://github.com/Backbase/stream-services/tree/master/stream-cursor/cursor-publishers) | JMS listeners that create cursors from events, and `CursorStreamService`, which merges them into one `Flux`. |
| [`cursor-store`](https://github.com/Backbase/stream-services/tree/master/stream-cursor/cursor-store) | `CursorService` and an R2DBC repository that persist cursors. |
| [`cursor-http`](https://github.com/Backbase/stream-services/tree/master/stream-cursor/cursor-http) | Spring Boot application `StreamCursorApplication` with the REST and streaming endpoints. |

The API is defined in [`stream-cursor/api/openapi.yaml`](https://github.com/Backbase/stream-services/blob/master/stream-cursor/api/openapi.yaml).

### From login event to cursors

```mermaid
sequenceDiagram
    participant Bus as Message broker
    participant L as Login listener
    participant E as EntitlementsService
    participant CS as CursorStreamService
    participant Sub as Subscriber (ingestion service)

    Bus->>L: login event (JMS)
    L->>E: getLegalEntityForUserName(username)
    E-->>L: user and legal entity
    L->>CS: IngestionCursor, source LOGIN_EVENT, state NOT_STARTED
    opt publish-entitled-arrangements is true
        L->>E: getAssignedPermissionsForUser(Transactions, view)
        E-->>L: permitted arrangements
        L->>CS: one IngestionCursor per arrangement
    end
    CS-->>Sub: Flux of IngestionCursor
```

If the user is not found in DBS, the listener logs it and publishes nothing.

### Event sources

All listeners are JMS listeners on virtual topics. Each one pushes cursors into a hot `Flux`. `CursorStreamService.findAllCursors` merges the five sources and filters them by source and state.

| Listener | Topic | Cursor source |
|---|---|---|
| `LoginEventListener` | `VirtualTopic.Backbase.auth.login` | `login_event` |
| `AuditLoginEventListener` | `VirtualTopic.com.backbase.audit.persistence.event.spec.v1.AuditMessagesCreatedEvent`. It accepts only audit messages for category `Identity and Access`, object `Authentication`, action `Attempt Login`, status `Successful`. Needs the Audit service to emit events. | `login_event` |
| `ArrangementListener` | `VirtualTopic.com.backbase.pandp.arrangement.event.spec.v1.ArrangementAddedEvent` | `arrangement_added_event` |
| `ArrangementListener` | `VirtualTopic.com.backbase.pandp.arrangement.event.spec.v1.ArrangementUpdatedEvent` | `arrangement_updated_event` |
| `PaymentListener` | `VirtualTopic.com.backbase.paymentorder.event.spec.v1.PaymentOrderCreatedEvent` | `payment_created_event` |

Login cursors carry the user, the legal entity and the original event in `additionalProperties`. Per-arrangement login cursors also carry `arrangementId`, `externalArrangementId` and the `product`. Arrangement cursors carry the arrangement id from the event. Payment cursors carry the external user id and a `dateFrom` taken from the order creation date. Arrangement and payment cursors also copy the event `additions` into `additionalProperties`. Every new cursor starts in state `not_started`.

Cursor states: `not_started`, `abandoned`, `completed`, `failed`, `started`, `starting`, `stopped`, `stopping`, `unknown`. Cursor types: `BATCH`, `REAL_TIME`.

### Properties

| Property | Default | Description |
|---|---|---|
| `backbase.stream.events.publish-entitled-arrangements` | `true` | After a login event, also publish one cursor for each arrangement the user may view transactions for. |

### HTTP endpoints

| Method and path | Description |
|---|---|
| `POST /cursors` | Create a cursor and store it. |
| `GET /cursors` | List all stored cursors. |
| `DELETE /cursors` | Delete all stored cursors. For development only. |
| `GET /cursors/{cursorId}` | Get one cursor. |
| `PUT /cursors/{cursorId}` | Update a cursor. |
| `DELETE /cursors/{cursorId}` | Declared in the API, but the controller returns no response, so do not rely on it. |
| `GET /cursor-stream?source=&state=` | Reactive stream of cursors as they are published. Both filters are optional. |

The security filter chain of `StreamCursorApplication` permits all requests and disables CSRF. Put the service behind your own gateway or network controls.

### Relation to the transaction cursor

Two different things carry the word "cursor". Do not confuse them.

| | `stream-cursor` | `stream-compositions/cursors/transaction-cursor` |
|---|---|---|
| Question it answers | "What event just happened that may need ingestion?" | "Up to which transaction did we already ingest for this arrangement?" |
| Key data | Event source, user, legal entity, arrangement, state. | Arrangement id, external arrangement id, last transaction date, last transaction ids, legal entity id. |
| Storage | R2DBC store in `cursor-store`. | JPA entity `TransactionCursorEntity`, table `txn_cursor`, managed with Liquibase. SQL scripts for MSSQL, MySQL and Oracle are in [`stream-compositions/cursors/files/sql`](https://github.com/Backbase/stream-services/tree/master/stream-compositions/cursors/files/sql). |
| Consumer | An ingestion service that reacts to events. | `transaction-composition-service`, which reads it to fetch only new transactions on the next run. |

They complement each other. `stream-cursor` tells a subscriber that an arrangement may have new data. The transaction cursor tells the transaction composition service where the last run stopped, so that it fetches only the delta. The transaction composition service uses the transaction cursor when `backbase.stream.compositions.transaction.cursor.enabled` is `true`. This repository does not contain a component that connects the two automatically: the subscriber of the cursor stream is your own ingestion service.

For the composition services and the transaction cursor service, see [Stream Compositions](Stream-Compositions) and the [cursors README](https://github.com/Backbase/stream-services/blob/master/stream-compositions/cursors/README.md).
