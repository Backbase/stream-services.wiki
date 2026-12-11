# Architecture

This page explains how the Stream Services mono-repo is organised and how a unit of work runs at runtime. It is for developers who build on the SDK, add a domain module, or debug an ingestion run. For the per-domain flows, see [Ingestion Sagas](Sagas). For the deployable REST services, see [Stream Compositions](Stream-Compositions). For properties, see [Configuration](Configuration). To write your own saga, see [Extending Stream](Extending-Stream).

Stream Services is a multi-module Maven project. It is fully reactive (Spring WebFlux, Project Reactor). Each domain module ingests data into Backbase DBS through generated reactive clients.

## Layering

Callers sit on top. They hand tasks to a domain saga. The saga calls DBS through the generated clients in `stream-dbs-clients`.

```mermaid
flowchart TD
    A["Composition services<br/>(stream-compositions/services)"] --> D
    B["Bootstrap tasks<br/>(*-bootstrap-task, product-catalog-task)"] --> D
    C["Your own application<br/>(stream-http / stream-task starters)"] --> D
    D["Domain sagas and services<br/>(*-core modules)"] --> E
    D -. uses models .-> M["stream-models<br/>(generated from api/)"]
    E["stream-dbs-clients<br/>(generated reactive WebClient APIs)"] --> F["stream-dbs-web-client<br/>(WebClient, header forwarding)"]
    F --> G[("Backbase DBS")]
```

## Module map

The root [pom.xml](https://github.com/Backbase/stream-services/blob/master/pom.xml) lists these modules: `stream-dbs-clients`, `stream-sdk`, `stream-models`, `stream-product`, `stream-investment`, `stream-access-control`, `stream-transactions`, `stream-cursor`, `stream-product-catalog`, `stream-limits`, `stream-legal-entity`, `stream-approvals`, `stream-payment-order`, `stream-portfolio`, `stream-contacts`, `stream-loans`, `stream-audiences`, `stream-compositions`, `stream-plan-manager` and `stream-customer-profile`.

### stream-sdk

[stream-sdk](https://github.com/Backbase/stream-services/tree/master/stream-sdk) holds the framework.

| Module | Purpose |
|---|---|
| `stream-parent/stream-worker` | Core model and runtime: `StreamTask`, `TaskHistory`, `UnitOfWork`, `UnitOfWorkExecutor`, `StreamTaskExecutor`, `UnitOfWorkRepository`, `StreamWorkerConfiguration`, `StreamTaskException`. |
| `stream-parent/stream-dbs-web-client` | Builds the `WebClient` used for DBS calls (`DbsWebClientConfiguration`, `DbsWebClientConfigurationProperties`). Adds `HeaderForwardingClientFilter`. |
| `stream-parent/stream-context-propagation` | Carries tenant and other headers through reactive chains. See [Tenant and header propagation](#tenant-and-header-propagation). |
| `stream-parent/stream-openapi-support` | Serves OpenAPI and Swagger UI resources for HTTP services (`OpenApiResource`, `SwaggerResource`, `ApolloDocAutoConfiguration`). |
| `stream-parent/stream-test-support` | Shared test helpers. |
| `stream-starter` | Parent POM for Stream applications. Brings common dependencies such as Micrometer tracing, Prometheus and MapStruct. |
| `stream-starter-parents/stream-http-starter-parent` | Parent for HTTP services. Adds WebFlux and Spring Security. |
| `stream-starter-parents/stream-task-starter-parent` | Parent for run-to-completion jobs. Adds Spring Cloud Task and JDBC. |

### stream-dbs-clients

[stream-dbs-clients](https://github.com/Backbase/stream-services/tree/master/stream-dbs-clients) generates reactive WebClient wrappers from the DBS OpenAPI specs with `boat-maven-plugin`. Never edit files under `target/generated-sources/`.

Each client has a configuration class (mostly `*ClientConfig`) that extends `CompositeApiClientConfig`. It binds properties under `backbase.communication.services.<name>`. `DbsApiClientsAutoConfiguration` imports all of them, plus `DbsWebClientConfiguration` and `ContextPropagationConfiguration`. Add it to your application and the clients are ready to inject.

### stream-models

[stream-models](https://github.com/Backbase/stream-services/tree/master/stream-models) holds the Stream data models. They are generated from the OpenAPI specs in the `api/` directory. To change a model, edit the YAML spec, not the Java output.

| Submodule | Models for |
|---|---|
| `legal-entity-model` | Legal entities, users, service agreements, product groups |
| `product-catalog-model` | Product catalog |
| `approval-model` | Approvals |
| `portfolio-model` | Portfolios |

### Domain modules

Each domain module has a `*-core` submodule with the saga or service. Some add an HTTP wrapper (`*-http`) or a Spring Cloud Task runner (`*-bootstrap-task`, `*-task`).

| Module | Submodules | Ingests | Main classes |
|---|---|---|---|
| `stream-legal-entity` | `legal-entity-core`, `legal-entity-http`, `legal-entity-bootstrap-task` | Legal entities, users, service agreements, access groups | `LegalEntitySaga`, `LegalEntitySagaV2`, `ServiceAgreementSagaV2`, `CustomerAccessGroupSaga`, `UpdatedServiceAgreementSaga` |
| `stream-product` | `product-core`, `product-ingestion-saga` | Product groups, arrangements | `ProductIngestionSaga`, `BatchProductIngestionSaga` |
| `stream-product-catalog` | `product-catalog-core`, `product-catalog-http`, `product-catalog-task` | Product catalog | `ProductCatalogService`, `ReactiveProductCatalogService` |
| `stream-access-control` | `access-control-core` | Access control services used by other sagas | `AccessGroupService`, `UserService`, `EntitlementsService`, `LegalEntityService` |
| `stream-transactions` | `transactions-core`, `transactions-item-writer` | Transactions | `TransactionTaskExecutor`, `TransactionUnitOfWorkExecutor` |
| `stream-payment-order` | `payment-order-core` | Payment orders | `PaymentOrderTaskExecutor`, `PaymentOrderUnitOfWorkExecutor` |
| `stream-limits` | `limits-core` | Limits | `LimitsSaga` |
| `stream-approvals` | `approvals-core`, `approvals-bootstrap-task` | Approvals | `ApprovalSaga` |
| `stream-contacts` | `contacts-core` | Contacts | `ContactsSaga` |
| `stream-loans` | `loans-core` | Loans | `LoansSaga` |
| `stream-portfolio` | `portfolio-core`, `portfolio-http`, `portfolio-bootstrap-task` | Portfolios | `PortfolioSaga` |
| `stream-investment` | `investment-core` | Investment content, asset universe, investment data | `InvestmentSaga`, `InvestmentContentSaga`, `InvestmentAssetUniverseSaga` |
| `stream-audiences` | `audiences-core` | User kind segmentation | `UserKindSegmentationSaga` |
| `stream-plan-manager` | `plan-manager-core` | Plans | `PlansService` |
| `stream-customer-profile` | `customer-profile-core` | Customer profiles | `CustomerProfileService` |
| `stream-cursor` | `api`, `cursor-core`, `cursor-store`, `cursor-publishers`, `cursor-http` | Ingestion cursors (progress tracking) | - |

Not every module follows the saga pattern. Classes that end in `Service` are plain reactive wrappers around DBS calls. Sagas call them.

### stream-compositions

[stream-compositions](https://github.com/Backbase/stream-services/tree/master/stream-compositions) holds deployable Spring Boot services that pull data from an integration service and ingest it through the domain sagas. See [Stream Compositions](Stream-Compositions).

| Submodule | Contents |
|---|---|
| `services` | `legal-entity-`, `product-`, `product-catalog-`, `transaction-` and `payment-order-composition-service` |
| `api` | OpenAPI specs: `service-api` (composition APIs), `integrations-api` (what your integration service implements), `cursors-api` |
| `events` | Ingress and egress event modules for legal entity, product, product catalog and transaction, plus `grandcentral` |
| `cursors` | `transaction-cursor` module and SQL files |
| `test-utils` | Shared test utilities |

## Runtime flow of a StreamTask

A saga does not run on its own. The `UnitOfWorkExecutor` registers the work, locks it, runs each task, and records the outcome.

```mermaid
flowchart TD
    A["Caller builds StreamTask(s)"] --> B["UnitOfWork.from(id, tasks)"]
    B --> C["UnitOfWorkExecutor.register()<br/>state ACCEPTED, saved in UnitOfWorkRepository"]
    C --> D["executeUnitOfWork()<br/>state IN_PROGRESS (lock)"]
    D --> E["executeTasks()<br/>tasks run on TaskScheduler threads"]
    E --> F["StreamTaskExecutor.executeTask() = saga"]
    F --> G["Step 1 -> Step 2 -> ... via flatMap<br/>each step calls DBS and writes TaskHistory"]
    G -->|success| H["Task COMPLETED"]
    G -->|error| I["Task FAILED, error stored"]
    H --> J["complete(): any task failed?"]
    I --> J
    J -->|no| K["UnitOfWork COMPLETED"]
    J -->|yes, retries left| L["UnitOfWork FAILED<br/>nextAttemptAt = now + retryDuration"]
    J -->|yes, no retries left| M["UnitOfWork FAILED_RETRIES_EXHAUSTED"]
```

### Core types

| Type | Role |
|---|---|
| `StreamTask` | Abstract base for the data being processed. Has `id`, `state` (`ACCEPTED`, `IN_PROGRESS`, `FAILED`, `COMPLETED`), `error`, timestamps and a `history` list. Subclasses wrap the aggregate and add a `getData()` accessor. |
| `TaskHistory` | One audit entry: timestamp, `entity`, `operation`, `result`, `externalId`, `internalId`, `message`, `errorMessage`, `resolution`, `severity`. |
| `UnitOfWork<T>` | A group of tasks with shared state: `NEW`, `ACCEPTED`, `IN_PROGRESS`, `FAILED`, `FAILED_RETRIES_EXHAUSTED`, `COMPLETED`, and the rollback states `ROLLBACK_IN_PROGRESS`, `ROLLBACK_COMPLETED`, `ROLLBACK_FAILED`. Tracks `retries`, `lockedAt`, `nextAttemptAt`, `finishedAt`. |
| `StreamTaskExecutor<T>` | Interface with `executeTask(T)` and `rollBack(T)`, both returning `Mono<T>`. Sagas implement it. |
| `UnitOfWorkExecutor<T>` | Abstract class that registers, locks, runs and completes units of work. Domains extend it, for example `LegalEntityUnitOfWorkExecutor`. |
| `UnitOfWorkRepository<T, ID>` | Reactive repository for units of work. Adds `findAllByRegisteredAtBefore` and `findAllByNextAttemptAtBefore`. |

### Recording progress in TaskHistory

Sagas record each step on the task:

```java
task.info(ENTITY, OPERATION, RESULT, externalId, internalId, "Created %s", name);
task.warn(ENTITY, OPERATION, RESULT, externalId, internalId, "Skipped %s", name);
task.error(ENTITY, OPERATION, RESULT, externalId, internalId, "Failed for %s", name);
```

`error(...)` also sets `StreamTask.error`. An overload takes a `Throwable` and an error message. `logSummary()` prints the task state and history. When a task fails, `UnitOfWorkExecutor` logs the full history.

### Error handling in sagas

Catch `WebClientResponseException`, log the response body, record it in the task history, then wrap the error in `StreamTaskException`:

```java
.onErrorResume(throwable -> {
    if (throwable instanceof WebClientResponseException wce) {
        task.error(ENTITY, OP, ERROR, extId, null, wce, wce.getResponseBodyAsString(), MESSAGE);
    } else {
        task.error(ENTITY, OP, ERROR, extId, null, throwable, throwable.getMessage(), MESSAGE);
    }
    return Mono.error(new StreamTaskException(task, throwable, MESSAGE));
})
```

`UnitOfWorkExecutor` catches the error, sets the task to `FAILED` and stores the message. A failed task does not stop other tasks in the same unit of work.

### UnitOfWorkRepository

The default implementation is `InMemoryReactiveUnitOfWorkRepository`. It keeps units of work in memory. Nothing survives a restart. Provide your own `UnitOfWorkRepository` if you need persistence.

### Retries and concurrency

`StreamWorkerConfiguration` is an abstract `@Data` class. Domain modules subclass it and bind their own property prefix. The defaults are:

| Field | Default | Meaning |
|---|---|---|
| `taskExecutors` | `1` | Threads in the `TaskScheduler` pool |
| `maxRetries` | `3` | Retries after a failed unit of work |
| `retryDuration` | `1 minute` | Delay before the next attempt (`nextAttemptAt`) |
| `bufferSize` | `10` | Buffer size for domain executors |
| `bufferMaxTime` | `100 ms` | Max wait to fill a buffer |
| `rateLimit` | `-1` | Rate limit. `-1` means off. |

When a unit of work ends with a failed task, `complete()` increments `retries` and sets `nextAttemptAt` while `retries < maxRetries`. After that, the state becomes `FAILED_RETRIES_EXHAUSTED`. `UnitOfWorkExecutor` only records the schedule. A caller must read `findAllByNextAttemptAtBefore` and call `executeUnitOfWork` again to retry.

## Tenant and header propagation

`stream-context-propagation` carries request headers through reactive chains, where thread locals are not safe.

1. `HeaderForwardingServerFilter` (a `WebFilter`) copies the configured headers from the incoming request into the Reactor context under `ForwardedHeadersAccessor.KEY`.
2. `ContextPropagationConfiguration` registers a `ForwardedHeadersAccessor` with the Micrometer `ContextRegistry` and calls `Hooks.enableAutomaticContextPropagation()`.
3. `HeaderForwardingClientFilter` in `stream-dbs-web-client` adds those headers, plus any configured additional headers, to every outgoing DBS request.
4. For events, `TenantEventMessageProcessor` and `TenantMessageInProcessor` handle the tenant header (`bbTenantId`). They are created only when the matching classes are on the classpath.

| Property | Default | Meaning |
|---|---|---|
| `backbase.stream.context.tenant-http-header-name` | `X-TID` | Tenant HTTP header name |
| `backbase.stream.context.headers-to-forward` | `[X-TID]` | Request headers forwarded to DBS calls |

## Tracing

The SDK uses Micrometer Tracing annotations.

- `UnitOfWorkExecutor.executeUnitOfWork` is annotated with `@NewSpan`.
- Locking uses `@ContinueSpan` and tags the unit of work ID as `unit-of-work`.
- Task execution tags the span with `stream-task`.
- `StreamTask.addHistory` is a `@ContinueSpan` method. It tags the span with `entity`, `operation`, `result`, `externalId`, `internalId`, `message` and `severity`.

Each history entry therefore shows up on the active trace. Annotate your own saga methods the same way.

## Wiring conventions

- There is no component scanning. Modules expose `@Configuration` classes and import each other with `@Import`. Register new beans in the module configuration class.
- Use Lombok (`@Slf4j`, `@RequiredArgsConstructor`, `@Data`) and MapStruct (`@Mapper`) for boilerplate and model mapping.
- Never block in production code. Return `Mono` or `Flux`.

## See also

- [Ingestion Sagas](Sagas): per-domain flows
- [Stream Compositions](Stream-Compositions): deployable services
- [Configuration](Configuration): properties
- [Extending Stream](Extending-Stream): write your own saga
