# Stream Compositions

Stream Compositions are small Spring Boot services that sit between an external system (a core banking system, a CRM, a file drop) and the Backbase Digital Banking Services (DBS). They fetch data from your integration service, hand it to the Stream sagas, and optionally trigger the next ingestion step. This page is for engineers who deploy compositions, configure chaining, or build integration services against them. For the sagas that do the DBS writes, see [Ingestion Sagas](Sagas). For property conventions shared by all services, see [Configuration](Configuration).

Source: [stream-compositions](https://github.com/Backbase/stream-services/tree/master/stream-compositions).

## What a composition service is

A composition service is a deployable application that:

1. Exposes a REST API (`/service-api/v2/...`) and consumes events to start an ingestion.
2. In pull mode, calls an **integration service** that you implement, to get the data from your source system.
3. Runs the matching Stream saga, which writes the data to DBS.
4. Optionally emits a completed or failed event, and optionally calls the next composition (a chain).

You do not change composition code to connect a new source system. You implement the integration API for the data you own and point the composition at it with a `direct-uri` property.

## Modules

| Module | Path | Purpose |
|---|---|---|
| Service API specs | [api/service-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/service-api) | OpenAPI contracts of the composition services (`service-api-v2.yaml` per service). |
| Integration API specs | [api/integrations-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api) | OpenAPI contracts that your integration service implements. |
| Cursors API spec | [api/cursors-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/cursors-api) | OpenAPI contract of the transaction cursor service. |
| Event specs | [events](https://github.com/Backbase/stream-services/tree/master/stream-compositions/events) | JSON schemas for ingress and egress events (`events/events/<domain>/{ingress,egress}`). |
| Services | [services](https://github.com/Backbase/stream-services/tree/master/stream-compositions/services) | The five deployable composition services. |
| Cursors | [cursors](https://github.com/Backbase/stream-services/tree/master/stream-compositions/cursors) | The transaction cursor service and its database scripts. |
| Postman | [docs/postman](https://github.com/Backbase/stream-services/tree/master/stream-compositions/docs/postman) | Request collections for all services. |

## The services

| Service | Module | Application name | Integration API it calls |
|---|---|---|---|
| Legal entity | `legal-entity-composition-service` | `legal-entity-composition` | `legal-entity-integration-api` |
| Product | `product-composition-service` | `product-composition` | `product-integration-api` |
| Product catalog | `product-catalog-composition-service` | `product-catalog-composition` | `product-catalog-integration-api` |
| Transaction | `transaction-composition-service` | `transaction-composition` | `transaction-integration-api` |
| Payment order | `payment-order-composition-service` | `payment-order-composition` | `payment-order-integration-api` |
| Transaction cursor | `cursors/transaction-cursor` | `transaction-cursor` | None (stores state, called by the transaction composition) |

All services read their ingestion settings from `backbase.stream.compositions.<name>.*` (the payment-order service is the exception, see below). Boolean flags in these properties default to `false` in the property classes, except the product catalog `enable-completed-events` and `enable-failed-events`, which default to `true`. The `application.yml` of each service overrides some of them, so check the file you ship.

### Legal entity composition

Ingests legal entities, their users, service agreements and job profiles.

| Item | Value |
|---|---|
| Pull endpoint | `POST /service-api/v2/ingest/pull` (`LegalEntityPullIngestionRequest`) |
| Push endpoint | `POST /service-api/v2/ingest/push` (`LegalEntityPushIngestionRequest`, carries a `legalEntity`) |
| Integration API | `POST /service-api/v2/legal-entity` (`pullLegalEntity`) |
| Property prefix | `backbase.stream.compositions.legal-entity` |
| Integration base URL | `backbase.communication.services.stream.legal-entity.integration.*` |
| Product composition base URL (chain) | `backbase.communication.services.stream.product.composition.*` |

Pull request fields: `legalEntityExternalId`, `taxId`, `userExternalId`, `parentLegalEntityExternalId`, `realmName`, `referenceJobRoleNames`, `isAdmin`, `identityUserLinkStrategy`, `productChainEnabled`, `additions`.

Events:

| Direction | Event | Handler or emitter |
|---|---|---|
| Consumed | `LegalEntityPullEvent` | `LegalEntityPullEventHandler` |
| Consumed | `LegalEntityPushEvent` | `LegalEntityPushEventHandler` |
| Consumed | Grand Central `PartyUpsertEvent` | `GrandCentralPartyEventListener` (maps the party to a legal entity and runs a push ingestion) |
| Produced | `LegalEntityCompletedEvent` | When `events.enableCompleted` is `true` |
| Produced | `LegalEntityFailedEvent` | When `events.enableFailed` is `true` |

Key properties:

| Property (under `backbase.stream.compositions.legal-entity`) | Default | Meaning |
|---|---|---|
| `chains.product-composition.enabled` | `false` (`true` in the shipped `application.yml`) | Call the product composition after ingestion. |
| `chains.product-composition.async` | `false` | Send a `ProductPullEvent` instead of calling the product composition synchronously. |
| `chains.include-subsidiaries` | `false` (`false` in `application.yml`) | Also chain product ingestion for each subsidiary legal entity. |
| `events.enableCompleted` | `false` (`true` in `application.yml`) | Emit `LegalEntityCompletedEvent`. |
| `events.enableFailed` | `false` (`true` in `application.yml`) | Emit `LegalEntityFailedEvent`. |
| `cursor.enabled` | `false` | Declared in the property class and set in the YAML files. The service code does not read it. |
| `ingestion-mode.function-groups` | `UPSERT` | `BatchProductIngestionMode.FunctionGroupsMode` used by the saga. |
| `ingestion-mode.data-groups` | `UPSERT` | `BatchProductIngestionMode.DataGroupsMode` used by the saga. |
| `ingestion-mode.arrangements` | `UPSERT` | `BatchProductIngestionMode.ArrangementsMode` used by the saga. |

Grand Central defaults for party events live under `backbase.stream.compositions.legal-entity.gc-defaults.party`: `realmName`, `parentExternalId`, `referenceJobRoleNames`, and `identityUserLinkStrategy` (default `CREATE_IN_IDENTITY`).

The service can also create a root legal entity at start-up. Set `bootstrap.enabled: true` and fill `bootstrap.legalEntity` (`RootLegalEntityBootstrapTask`). See [Bootstrap Task](Bootstrap-Task).

### Product composition

Ingests product groups (arrangements, data groups, function groups) for a legal entity and service agreement. It also ingests single arrangements.

| Item | Value |
|---|---|
| Product pull | `POST /service-api/v2/ingest/pull` (`ProductPullIngestionRequest`) |
| Product push | `POST /service-api/v2/ingest/push` (`ProductPushIngestionRequest`, carries a `productGroup`) |
| Arrangement pull | `PUT /service-api/v2/ingest/arrangement/pull` (`ArrangementPullIngestionRequest`) |
| Arrangement push | `PUT /service-api/v2/ingest/arrangement/push` (`ArrangementPushIngestionRequest`) |
| Integration API | `POST /service-api/v2/product-group` (`pullProductGroup`), `PUT /service-api/v2/arrangement` (`pullArrangement`) |
| Property prefix | `backbase.stream.compositions.product` |
| Integration base URL | `backbase.communication.services.stream.product.integration.*` |
| Transaction composition base URL (chain) | `backbase.communication.services.stream.transaction.composition.*` |
| Payment order composition base URL (chain) | `backbase.communication.services.stream.payment-order.composition.*` |

Product pull request fields: `legalEntityExternalId`, `legalEntityInternalId`, `serviceAgreementExternalId`, `serviceAgreementInternalId`, `userExternalId`, `userInternalId`, `source`, `referenceJobRoleNames`, `membershipAccounts`, `transactionChainEnabled`, `paymentOrderChainEnabled`, `additions`.

Events:

| Direction | Event | Handler or emitter |
|---|---|---|
| Consumed | `ProductPullEvent` | `ProductPullEventHandler` |
| Consumed | `ProductPushEvent` | `ProductPushEventHandler` |
| Consumed | `AuditMessagesCreatedEvent` | `ProductPullLoginEventHandler`. Active only when `login-event.enabled` is `true`. Starts a product pull when a matching successful login audit message arrives. |
| Produced | `ProductCompletedEvent` | When `events.enableCompleted` is `true` |
| Produced | `ProductFailedEvent` | When `events.enableFailed` is `true` |
| Produced | `ArrangementCompletedEvent` | After arrangement ingestion, when `events.enableCompleted` is `true`. A failed arrangement ingestion emits `ProductFailedEvent`. |

Key properties:

| Property (under `backbase.stream.compositions.product`) | Default | Meaning |
|---|---|---|
| `chains.transaction-composition.enabled` | `false` (`true` in `application.yml`) | Chain to the transaction composition. |
| `chains.transaction-composition.async` | `false` | Emit a `TransactionsPullEvent` instead of calling synchronously. |
| `chains.transaction-composition.excludeProductTypeExternalIds` | empty | Product types skipped when chaining transactions. |
| `chains.transaction-manager.enabled` | `false` | Call the DBS Transaction Manager refresh endpoint instead of the transaction composition. |
| `chains.transaction-manager.async` | `false` | Fire the refresh call without waiting. |
| `chains.transaction-manager.splitPerArrangement` | `true` | One refresh call per arrangement instead of one call for all. |
| `chains.transaction-manager.concurrency` | `1` | Parallel refresh calls in synchronous, split mode. |
| `chains.payment-order-composition.enabled` | `false` (`true` in `application.yml`) | Chain to the payment order composition. |
| `chains.payment-order-composition.async` | `false` | Fire the payment order call without waiting. |
| `chains.payment-order-composition.excludeProductTypeExternalIds` | empty | Declared in the property class. The payment order chain does not read it. |
| `events.enableCompleted` / `events.enableFailed` | `false` (`true` in `application.yml`) | Emit completed and failed events. |
| `cursor.enabled` | `false` | Declared in the property class. The service code does not read it. |
| `ingestion-mode.function-groups`, `data-groups`, `arrangements` | `UPSERT` | Batch ingestion modes passed to the saga. |
| `login-event.enabled` | `false` | Turns on `ProductPullLoginEventHandler`. |
| `login-event.realms` | `[customer]` | Realms that trigger an ingestion. |
| `login-event.event-category` | `Identity and Access` | Audit event category to match. |
| `login-event.event-action` | `Attempt Login` | Audit event action to match. |
| `login-event.object-type` | `Authentication` | Audit object type to match. |
| `login-event.status` | `SUCCESSFUL` | Audit status to match. |

`chains.transaction-composition.enabled` and `chains.transaction-manager.enabled` must not both be `true`. The service fails at start-up if they are.

### Product catalog composition

Ingests the product catalog (product kinds and product types).

| Item | Value |
|---|---|
| Pull endpoint | `POST /service-api/v2/pull-ingestion` (`ProductCatalogPullIngestionRequest`, optional `additionalParameters`) |
| Push endpoint | `POST /service-api/v2/push-ingestion` (`ProductCatalogPushIngestionRequest`, carries a `productCatalog`) |
| Integration API | `GET /service-api/v2/product-catalog` (`pullProductCatalog`) |
| Property prefix | `backbase.stream.compositions.product-catalog` |
| Integration base URL | `backbase.communication.services.stream.product-catalog.integration.*` |

Events:

| Direction | Event | Handler or emitter |
|---|---|---|
| Consumed | `ProductCatalogIngestPullEvent` | `ProductCatalogIngestPullEventHandler` |
| Consumed | `ProductCatalogIngestPushEvent` | `ProductCatalogIngestPushEventHandler` |
| Produced | `ProductCatalogIngestCompletedEvent` | By the pull event handler, unless `enable-completed-events` is `false` |
| Produced | `ProductCatalogIngestFailedEvent` | By the pull event handler, unless `enable-failed-events` is `false` |

Key properties:

| Property (under `backbase.stream.compositions.product-catalog`) | Default | Meaning |
|---|---|---|
| `enable-completed-events` | `true` (`false` in `application.yml`) | Emit the completed event. |
| `enable-failed-events` | `true` (`true` in `application.yml`) | Emit the failed event. |

This service uses flat property names, not an `events.*` block. It can also load a static catalog at start-up with `bootstrap.enabled: true` and `bootstrap.product-catalog.productTypes` (`ProductCatalogBootstrapTask`). See [Bootstrap Task](Bootstrap-Task).

### Transaction composition

Ingests transactions for one arrangement. It does not chain to anything.

| Item | Value |
|---|---|
| Pull endpoint | `POST /service-api/v2/ingest/pull` (`TransactionPullIngestionRequest`) |
| Push endpoint | `POST /service-api/v2/ingest/push` (`TransactionPushIngestionRequest`, carries `transactions`) |
| Integration API | `POST /service-api/v2/transactions` (`pullTransactions`) |
| Property prefix | `backbase.stream.compositions.transaction` |
| Integration base URL | `backbase.communication.services.stream.transaction.integration.*` |
| Cursor service base URL | `backbase.communication.services.stream.transaction.cursor.*` |

Pull request fields: `arrangementId`, `externalArrangementId`, `legalEntityInternalId`, `dateRangeStart`, `dateRangeEnd`, `billingCycles`, `additions`.

Events:

| Direction | Event | Handler or emitter |
|---|---|---|
| Consumed | `TransactionsPullEvent` | `TransactionIngestPullEventHandler` |
| Consumed | `TransactionsPushEvent` | `TransactionIngestPushEventHandler` |
| Produced | `TransactionsCompletedEvent` (the service sets `transactionIds`) | When `events.enableCompleted` is `true` |
| Produced | `TransactionsFailedEvent` | When `events.enableFailed` is `true` |

Key properties:

| Property (under `backbase.stream.compositions.transaction`) | Default | Meaning |
|---|---|---|
| `defaultStartOffsetInDays` | none (`30` in the shipped YAML) | Start of the date range, in days before now, when the request has no `dateRangeStart`. Set it, because the property has no default in code. |
| `events.enableCompleted` | `false` (`true` in `application.yml`) | Emit `TransactionsCompletedEvent`. |
| `events.enableFailed` | `false` (`true` in `application.yml`) | Emit `TransactionsFailedEvent`. |
| `cursor.enabled` | `false` (`true` in `application.yml`) | Read and update the cursor in the transaction cursor service. |
| `cursor.transactionIdsFilterEnabled` | `false` | Drop transactions whose `externalId` is in the cursor's last ingested ids. |

The property class gives `events` and `cursor` no initial value, so keep both blocks in your configuration.

Cursor behaviour in pull mode:

1. If the request has no `dateRangeEnd`, the service uses the current time. If it has no `dateRangeStart`, it uses now minus `defaultStartOffsetInDays`.
2. With the cursor enabled, the service reads the cursor for the arrangement. It creates one if none exists.
3. If the cursor has a `lastTxnDate`, that date replaces `dateRangeStart`. The cursor's `lastTxnIds` are passed on for the optional id filter.
4. The service sets the cursor to `IN_PROGRESS` before the pull. On success it stores `lastTxnDate` (the end of the date range) and, only when `cursor.transactionIdsFilterEnabled` is `true`, `lastTxnIds`. On failure it sets the cursor to `FAILED`.

### Payment order composition

Ingests payment orders. It has no ingestion events and no chain.

| Item | Value |
|---|---|
| Pull endpoint | `POST /service-api/v2/ingest/pull` (`PaymentOrderPullIngestionRequest`) |
| Push endpoint | `POST /service-api/v2/ingest/push` (`PaymentOrderPushIngestionRequest`, carries `paymentOrders`) |
| Integration API | `POST /service-api/v2/payment-order` (`pullPaymentOrders`) |
| Integration base URL | `backbase.communication.services.stream.payment-order.integration.*` |
| Saga settings | `backbase.stream.paymentorder.types` (shipped value `INT_TRANS_CLOSED`), `backbase.stream.paymentorder.worker.deletePaymentOrder` (shipped value `false`) |

Pull request fields: `memberNumber`, `internalUserId`, `legalEntityInternalId`, `legalEntityExternalId`, `serviceAgreementInternalId`, `arrangementId`, `externalArrangementId`, `dateRangeStart`, `dateRangeEnd`, `additions`.

This service has no `backbase.stream.compositions.payment-order.*` property class and no event handlers. The post-ingestion hooks only log. See [Transactions and Payment Orders](Transactions-and-Payment-Orders) for the saga.

### Transaction cursor service

Stores the ingestion position for each arrangement so the integration service can return only new transactions. It is a Spring Boot service with a SQL database (Liquibase manages the schema).

| Operation | Endpoint |
|---|---|
| Get by cursor id | `GET /service-api/v2/cursor/{id}` |
| Get by arrangement | `GET /service-api/v2/cursor/arrangement/{arrangementId}` |
| Patch by arrangement | `PATCH /service-api/v2/cursor/arrangement/{arrangementId}` |
| Delete by arrangement | `DELETE /service-api/v2/cursor/arrangement/{arrangementId}` |
| Create or update | `POST /service-api/v2/cursor/upsert` |
| Filter | `POST /service-api/v2/cursor/filter` |

The `cursors` module holds SQL scripts for MSSQL, MySQL and Oracle under [files/sql/transaction_cursor](https://github.com/Backbase/stream-services/tree/master/stream-compositions/cursors/files/sql/transaction_cursor). To drop and re-create the `transaction_cursor` database and `txn_cursor` table on a local MySQL (`localhost:3306`, user `root`), run `mvn clean install -Pclean-database` in the `cursors` module. The `local` profile points at a MySQL database on `localhost:3306` and reads `DB_USER` and `DB_PASSWORD` (both default to `root`).

## Pull and push modes

Every composition (except the cursor service) supports two ways to start an ingestion. The payment order service has no event handlers, so only REST starts it.

| Mode | Who supplies the data | Trigger |
|---|---|---|
| Pull | Your integration service | `POST .../ingest/pull` (or `pull-ingestion`), or a `*PullEvent`. The request carries only identifiers. |
| Push | The caller | `POST .../ingest/push` (or `push-ingestion`), or a `*PushEvent`. The request carries the full data model. |

```mermaid
sequenceDiagram
    autonumber
    participant Caller as Caller (API client or event)
    participant Comp as Composition service
    participant Int as Integration service
    participant Saga as Stream saga
    participant DBS as Backbase DBS

    rect rgb(235, 245, 255)
    Note over Caller,DBS: Pull mode
    Caller->>Comp: POST /service-api/v2/ingest/pull (identifiers)
    Comp->>Int: Pull request (integration API)
    Int-->>Comp: Data from the source system
    Comp->>Saga: Map and execute
    Saga->>DBS: Create or update entities
    DBS-->>Saga: Result
    Saga-->>Comp: Result
    Comp-->>Caller: Ingestion response
    end

    rect rgb(240, 255, 240)
    Note over Caller,DBS: Push mode
    Caller->>Comp: POST /service-api/v2/ingest/push (full data)
    Comp->>Saga: Map and execute
    Saga->>DBS: Create or update entities
    Saga-->>Comp: Result
    Comp-->>Caller: Ingestion response
    end
```

After a successful run, the composition runs its post-ingestion step. It starts any enabled chain and emits the completed event when that event is enabled. After a failure it emits the failed event when that event is enabled.

Event-driven ingestion uses the same code path. The handler maps the event to the same request object that the REST controller uses and blocks until the ingestion ends.

## Chaining

Chaining runs the next ingestion automatically from the result of the previous one.

```mermaid
flowchart LR
    LE[Legal entity composition] -->|"product-composition chain"| P[Product composition]
    P -->|"transaction-composition chain"| T[Transaction composition]
    P -->|"transaction-manager chain"| TM[DBS Transaction Manager refresh]
    P -->|"payment-order-composition chain"| PO[Payment order composition]
    T --> C[(Transaction cursor)]
```

| Chain | Configured in | Request-level override | Sync call | Async call |
|---|---|---|---|---|
| Legal entity to product | `legal-entity.chains.product-composition.{enabled,async}` | `productChainEnabled` on the legal entity pull request | `ProductCompositionApi.pullIngestProduct` | Emits `ProductPullEvent` |
| Product to transaction composition | `product.chains.transaction-composition.{enabled,async}` | `transactionChainEnabled` on the product pull request | Calls the transaction composition per arrangement | Emits one `TransactionsPullEvent` per arrangement |
| Product to transaction manager | `product.chains.transaction-manager.{enabled,async,splitPerArrangement,concurrency}` | `transactionChainEnabled` on the product pull request | Calls `postRefresh` on the DBS Transaction Manager | Same call, not awaited |
| Product to payment order | `product.chains.payment-order-composition.{enabled,async}` | `paymentOrderChainEnabled` on the product pull request | Calls the payment order composition | Same call, not awaited |
| Arrangement to transaction | Same `transaction-composition` and `transaction-manager` settings as above | `config.chains.transactionComposition.{enabled,async}` on the arrangement pull or push request | As above | As above |

Rules to know:

- **Sync** means the response of the first call waits for the chained ingestion. A failure in the legal entity to product chain fails the legal entity request. A failure in the transaction chain is logged and does not fail the product request. A failure in the payment order chain fails the product request.
- **Async** means the first call returns without waiting. For legal entity to product and product to transaction composition, the chain goes through an event, so the target service must consume that event.
- **Per-request enable flag.** When the request sets `productChainEnabled`, `transactionChainEnabled` or `paymentOrderChainEnabled`, that value wins over the configured `enabled`. When the request leaves it out, the configured value applies.
- **Per-request async flag.** Only the arrangement request carries an `async` override (`config.chains.transactionComposition.async`). For legal entity and product pull requests, `async` always comes from configuration.
- **Subsidiaries.** With `legal-entity.chains.include-subsidiaries: true`, the legal entity chain also sends one product pull request for each subsidiary.
- **Exclusions.** `excludeProductTypeExternalIds` removes products of the listed product types from the transaction chain.
- **Login-driven ingestion.** `ProductPullLoginEventHandler` builds its request with the configured transaction and payment order chain flags.

Example: ingest a legal entity and run the product chain for this request only.

```json
{
  "legalEntityExternalId": "model-bank-ret",
  "userExternalId": "jdoe",
  "realmName": "backbase",
  "productChainEnabled": true
}
```

## Local ports

Values come from each module's `application-local.yml`.

| Service | Composition port | Integration service port (`direct-uri`) |
|---|---|---|
| Legal entity | 9001 | 7001 |
| Product catalog | 9002 | 7002 |
| Product | 9003 | 7003 |
| Transaction | 9004 | 7004 |
| Payment order | 9005 | 7004 |
| Transaction cursor | 9005 | Not applicable |

Notes:

- The payment order composition and the transaction cursor service both use port 9005 in the `local` profile. Run one at a time, or change `server.port` in one of them.
- The payment order integration service points at port 7004 in `application-local.yml`, the same as the transaction integration service. Change `backbase.communication.services.stream.payment-order.integration.direct-uri` if your two integration services run side by side.
- The `README.md` in the `stream-compositions` module lists 9005 for the cursor only, and does not list payment order.
- The product `application-local.yml` points both the transaction composition and the payment order composition clients at `localhost:9004`. Change `payment-order.composition.direct-uri` to the payment order composition port if you use that chain locally.
- The local transaction composition calls the cursor service at `http://localhost:9005`.
- Other local dependencies in these files: user manager 8060, access control 8040, arrangement manager 8050, token endpoint 7779, ActiveMQ 61616, Eureka 8761.

Run a service locally:

```bash
cd stream-compositions/services/legal-entity-composition-service
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

## Configuration pattern

Composition services use the standard Backbase client properties to find other services. Each client has a `direct-uri` for local work and uses service discovery otherwise.

```yaml
backbase:
  communication:
    services:
      stream:
        legal-entity:
          integration:
            direct-uri: http://localhost:7001
        product:
          composition:
            direct-uri: http://localhost:9003
  stream:
    compositions:
      legal-entity:
        chains:
          include-subsidiaries: false
          product-composition:
            enabled: true
            async: false
        events:
          enableCompleted: true
          enableFailed: true
```

| Client property prefix (`backbase.communication.services.stream.`) | Used by |
|---|---|
| `legal-entity.integration` | Legal entity composition |
| `product.composition` | Legal entity composition |
| `product.integration` | Product composition |
| `transaction.composition` | Product composition |
| `payment-order.composition` | Product composition |
| `product-catalog.integration` | Product catalog composition |
| `transaction.integration` | Transaction composition |
| `transaction.cursor` | Transaction composition |
| `payment-order.integration` | Payment order composition |

Completed and failed events leave through the Backbase event bus. Enable them only when something consumes them.

## Postman collections

| Collection | Path |
|---|---|
| Stream Services 3.0 Ingestion, plus the `Streams 3.0 (Local)` environment | [docs/postman/services](https://github.com/Backbase/stream-services/tree/master/stream-compositions/docs/postman/services) |
| Transaction Cursor | [docs/postman/cursors](https://github.com/Backbase/stream-services/tree/master/stream-compositions/docs/postman/cursors) |

The services collection contains the Streams 3.0 requests (legal entity pull for SME and US employees and corporate and retail customers, product catalog pull, payment order push), requests to test your integration services, and login requests for corporate, retail, SME employee and US employee users. Use `productChainEnabled` in the legal entity request to turn the chain on or off for one call. The cursor collection covers get by arrangement, get by id, delete, upsert (save and update), patch and filter. Update the host and port to match your setup.

## Write your own integration service

An integration service is a plain web service that implements one OpenAPI contract from [api/integrations-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api). It returns data from your source system in the Stream model. It does not write to DBS.

| Contract | Operation | Returns |
|---|---|---|
| [legal-entity-integration-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api/legal-entity-integration-api) | `POST /service-api/v2/legal-entity` | `PullLegalEntityResponse`: `legalEntity`, `membershipAccounts` |
| [product-integration-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api/product-integration-api) | `POST /service-api/v2/product-group`, `PUT /service-api/v2/arrangement` | `PullProductGroupResponse`: `productGroups`, `additions`. `PullArrangementResponse`: `arrangementInternalId`, `arrangement`. |
| [product-catalog-integration-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api/product-catalog-integration-api) | `GET /service-api/v2/product-catalog` | `PullProductCatalogResponse`: `productCatalog` |
| [transaction-integration-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api/transaction-integration-api) | `POST /service-api/v2/transactions` | `PullTransactionsResponse`: `transactions`, `additions` |
| [payment-order-integration-api](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api/payment-order-integration-api) | `POST /service-api/v2/payment-order` | `PullPaymentOrderResponse`: `paymentOrder` |

Steps:

1. Generate server stubs from the contract, or write a controller by hand that matches the paths and models.
2. Map your source data to the response model. Fill identifiers that DBS needs (external ids, service agreement, users, arrangements).
3. Return `additions` when you need to pass values downstream. The composition merges `additions` from the response into the request and carries them on to chained calls.
4. Start the service and set the matching `direct-uri` in the composition (see the port table).
5. Test it with the *Integration Ingestion Services* requests in the Postman collection.

For transactions, honour `dateRangeStart` and `dateRangeEnd` from the request. With the cursor enabled, the composition sets `dateRangeStart` to the cursor's `lastTxnDate`, which is the end of the previous run's date range, so your service returns only the delta.

If you only need to load data once, skip the integration service and call the push endpoints with the full model.
