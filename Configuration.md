# Configuration

This page is the reference for the Spring Boot properties that Stream Services read. It covers how to connect to Backbase Digital Banking Services (DBS), the cross-cutting `backbase.stream.*` properties, the properties shared by all saga workers, and the properties of each ingestion domain. It is for engineers who deploy or embed Stream.

All properties use standard Spring Boot relaxed binding: `directUri`, `direct-uri` and `DIRECT_URI` are equivalent. Defaults come from field initializers in the code. "none" means the field has no initializer.

## DBS connectivity

Every DBS client is a class in [`stream-dbs-clients`](https://github.com/Backbase/stream-services/tree/master/stream-dbs-clients/src/main/java/com/backbase/stream/clients/config). Each extends `CompositeApiClientConfig`, which extends the Backbase SSDK `ApiClientConfig`, and binds to a `backbase.communication.services.<segment>` prefix.

The base URL of a client is built like this:

1. If a Spring Cloud load balancer is present, the client resolves the service id (see the table) through it.
2. If no load balancer is present and `direct-uri` is set, the client uses `direct-uri` as base path.
3. Otherwise the client falls back to the SSDK default, built from the service id and port.

### Client properties

Set these under `backbase.communication.services.<segment>.`:

| Property | Description |
|---|---|
| `direct-uri` | Base URL used when load balancing is not available, for example `http://user-manager:8080`. |
| `service-port` | Port for this client (from the SSDK `ApiClientConfig`). If unset, `backbase.communication.http.default-service-port` is used. |

### Clients

| Segment (`backbase.communication.services.`) | Service id | Config class |
|---|---|---|
| `access-control` | `access-control` | `AccessControlClientConfig` |
| `approval` | `approval-service` | `ApprovalClientConfig` |
| `arrangement.manager` | `arrangement-manager` | `ArrangementManagerClientConfig` |
| `user-segments-collector` | `user-segments-collector` | `AudiencesCollectorClientConfig` |
| `contactmanager` | `contact-manager` | `ContactManagerClientConfig` |
| `customer-profile` | `customer-profile` | `CustomerProfileClientConfig` |
| `identity.integration` | `identity-integration-service` | `IdentityIntegrationClientConfig` (active only when `backbase.stream.legalentity.sink.use-identity-integration` is set and not `false`) |
| `instrument` | `portfolio` | `InstrumentApiConfiguration` |
| `limit` | `limit` | `LimitsClientConfig` |
| `loan` | `loan` | `LoansApiClientConfig` |
| `payment.order` | `payment-order-service` | `PaymentOrderClientConfig` |
| `plan.manager` | `plan-manager` | `PlanManagerClientConfig` |
| `portfolio` | `portfolio` | `PortfolioApiConfiguration` |
| `transaction.manager` | `transaction-manager` | `TransactionManagerClientConfig` |
| `usermanager` | `user-manager` | `UserManagerClientConfig` |
| `user.profile` | `user-profile-manager` | `UserProfileManagerClientConfig` |

The segments are not uniform: some use dots (`arrangement.manager`), some hyphens (`access-control`), some neither (`usermanager`). Copy them exactly.

The Investment clients use their own prefixes (see [Domain saga properties](#portfolio-and-investment)).

### Shared HTTP and OAuth properties

| Property | Description |
|---|---|
| `backbase.communication.http.default-service-port` | Port for every client without its own `service-port`. Must be positive. |
| `backbase.communication.http.client-id` | OAuth client id for the client-credentials grant. |
| `backbase.communication.http.client-secret` | OAuth client secret. |
| `backbase.communication.http.access-token-uri` | Token endpoint. |
| `spring.cloud.loadbalancer.enabled` | Set to `false` when you use `direct-uri`. |

The `client-id`, `client-secret` and `access-token-uri` properties are read by the Backbase SSDK, not by code in this repository. The names come from this repository's own `application-local.yml` and test configs. Never commit real secrets: inject them from your secret store.

## Cross-cutting properties

| Property | Default | Description |
|---|---|---|
| `backbase.stream.client.additional-headers` | none | Map of headers added to every DBS request, for example `x-tid` for a fixed tenant. Values from `headers-to-forward` override these. Class: `DbsWebClientConfigurationProperties`. |
| `backbase.stream.context.tenant-http-header-name` | `X-TID` | Name of the tenant HTTP header. Class: `ContextPropagationConfigurationProperties`. |
| `backbase.stream.context.headers-to-forward` | `[X-TID]` | Headers copied from the incoming request to outgoing DBS calls. |
| `backbase.stream.persistence` | `memory` | The in-memory unit-of-work repositories of the Legal Entity, Updated Service Agreement, Transactions, Payment Orders, Limits, Contacts and Loans modules are created only when this is `memory` or unset. Any other value means you provide your own repository bean. |
| `backbase.stream.dbs.batch.validate-atomic-response` | `true` | Validate item results of atomic batch responses (`BatchResponseUtils`). |
| `backbase.stream.dbs.deletion.function-group-item-type` | `NONE` | Function group item type to delete. Values: `NONE`, `TEMPLATE`. |

### Wire logging

`DbsWebClientConfiguration` enables Reactor Netty wiretap on the DBS web client. The logger is `reactor.netty.http.client.HttpClient`, at `DEBUG`:

```yaml
logging:
  level:
    reactor.netty.http.client.HttpClient: DEBUG
```

This logs headers and bodies, which can contain personal data. Use it only in non-production environments.

## Worker properties

Each saga runs on a worker. Properties classes that extend `StreamWorkerConfiguration` share the properties below. Replace `<prefix>` with a prefix from the next table.

| Property | Default | Description |
|---|---|---|
| `<prefix>.task-executors` | `1` | Number of parallel task executors. |
| `<prefix>.max-retries` | `3` | Retry attempts for a failed task. |
| `<prefix>.buffer-size` | `10` | Number of items buffered per batch. |
| `<prefix>.buffer-max-time` | `100ms` | Maximum wait before a partial buffer is processed. |
| `<prefix>.retry-duration` | `1m` | Retry duration. |
| `<prefix>.rate-limit` | `-1` | Rate limit. `-1` means no limit. |

### Worker prefixes

| Prefix | Domain | Class | Extra properties |
|---|---|---|---|
| `backbase.stream.legalentity.sink` | Legal entities | `LegalEntitySagaConfigurationProperties` | [see below](#legal-entity-and-access-control) |
| `backbase.stream.legalentity.serviceagreement.sink` | Updated service agreements | `UpdatedServiceAgreementSagaConfigurationProperties` | none |
| `backbase.stream.portfolio.sink` | Portfolio | `PortfolioSagaProperties` | none |
| `backbase.stream.transaction.worker` | Transactions | `TransactionWorkerConfigurationProperties` | `group-per-arrangement-id`, `continue-on-error` |
| `backbase.stream.paymentorder.worker` | Payment orders | `PaymentOrderWorkerConfigurationProperties` | `group-per-arrangement-id`, `continue-on-error`, `delete-payment-order` |
| `backbase.stream.limits.worker` | Limits | `LimitsWorkerConfigurationProperties` | `continue-on-error`, `enabled` |
| `backbase.stream.contact.worker` | Contacts | `ContactsWorkerConfigurationProperties` | `continue-on-error`, `sequential-contacts-bulk`, `semaphore-permits-count` |
| `backbase.stream.loans.worker` | Loans | `LoansWorkerConfigurationProperties` | `continue-on-error` |

The product saga does not extend `StreamWorkerConfiguration`. It has its own executor properties (see [Product](#product)).

## Domain saga properties

### Legal entity and access control

See [Legal Entity Ingestion](Legal-Entity-Ingestion).

| Property | Default | Description |
|---|---|---|
| `backbase.stream.legalentity.sink.use-identity-integration` | `true` | Use the Identity Integration Service. |
| `backbase.stream.legalentity.sink.user-profile-enabled` | `false` | Enable user profile handling. |
| `backbase.stream.legalentity.sink.service-agreement-update-enabled` | `false` | Enable service agreement update. |
| `backbase.stream.legalentity.sink.service-agreement-purposes` | none | Set of service agreement purposes. |
| `backbase.stream.legalentity.sink.concurrency` | `1` | Concurrency for job role creation and assignment. Minimum `1`. |
| `backbase.stream.access.control.user-context-page-size` | `10` | Page size for user context reads. Minimum `1`. |
| `backbase.stream.access.control.concurrency` | `1` | Concurrency of access control calls. Minimum `1`. |
| `backbase.stream.user.management.update-identity` | `true` | Update the identity when a user is updated. |
| `backbase.stream.customer-access-groups.enabled` | `false` | Customer access groups switch. |
| `backbase.stream.audiences.segmentation.user-kind.enabled` | `false` | User-kind segmentation switch. |
| `backbase.stream.audiences.segmentation.user-kind.default-customer-category` | none | Default customer category. |

### Product

See [Product Ingestion](Product-Ingestion).

| Property | Default | Description |
|---|---|---|
| `backbase.stream.product.sink.identity-enabled` | `false` | Enable identity integration. |
| `backbase.stream.product.sink.unit-of-work-executors` | `1` | Worker threads for unit-of-work executors. |
| `backbase.stream.product.sink.task-executors` | `3` | Worker threads for tasks. |
| `backbase.stream.plans.enabled` | `false` | Plan Manager ingestion switch. |

### Transactions and payment orders

See [Transactions and Payment Orders](Transactions-and-Payment-Orders).

| Property | Default | Description |
|---|---|---|
| `backbase.stream.paymentorder.types` | required | List of payment order types. Validated as not null. |
| `backbase.stream.transaction.worker.group-per-arrangement-id` | `false` | Group by arrangement id. |
| `backbase.stream.transaction.worker.continue-on-error` | `false` | Continue after a failure. |
| `backbase.stream.paymentorder.worker.group-per-arrangement-id` | `false` | Group by arrangement id. |
| `backbase.stream.paymentorder.worker.continue-on-error` | `false` | Continue after a failure. |
| `backbase.stream.paymentorder.worker.delete-payment-order` | `false` | Delete payment orders during ingestion. |
| `backbase.stream.events.publish-entitled-arrangements` | `true` | Cursor publishers emit an event for each arrangement the logged-in user is entitled to. |

### Limits, contacts and loans

See [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans).

| Property | Default | Description |
|---|---|---|
| `backbase.stream.limits.worker.enabled` | `true` | Limits worker switch. |
| `backbase.stream.limits.worker.continue-on-error` | `false` | Continue after a failure. |
| `backbase.stream.contact.worker.continue-on-error` | `false` | Continue after a failure. |
| `backbase.stream.contact.worker.sequential-contacts-bulk` | `true` | Run bulk contact calls one at a time, guarded by a semaphore. `false` allows concurrent calls. |
| `backbase.stream.contact.worker.semaphore-permits-count` | `1` | Permits of that semaphore. |
| `backbase.stream.loans.worker.continue-on-error` | `false` | Continue after a failure. |

### Portfolio and investment

See [Portfolio Ingestion](Portfolio-Ingestion) and [Investment Ingestion](Investment-Ingestion). The portfolio saga has only the worker properties above. Investment uses these prefixes:

| Prefix | Class | Notes |
|---|---|---|
| `backbase.bootstrap.ingestions.investment` | `InvestmentIngestionConfigurationProperties` | `content-enabled`, `asset-universe-enabled`, `wealth-enabled` (all default `true`) and a nested `config` block. |
| `backbase.communication.services.investment` | `InvestmentClientConfig` | Investment service client. |
| `backbase.communication.services.investment.http-client` | `InvestmentWebClientProperties` | Connection pool and timeout settings of the investment client. |
| `backbase.investment.communication.integration` | `InvestmentRestServiceApiConfiguration` | `service-id` (default `investment`) and `service-url`. |

The investment configuration is active only when `backbase.bootstrap.ingestions.investment.enabled` is `true`.

## Composition services

The composition services are deployable Spring Boot apps. Each has its own `backbase.stream.compositions.*` properties, and clients to other compositions and integration services under `backbase.communication.services.stream.*`. They also use the DBS client properties on this page. See [Stream Compositions](Stream-Compositions) for the full property list and [Bootstrap Task](Bootstrap-Task) for the `bootstrap.*` properties.

| Client segment (`backbase.communication.services.stream.`) | Declared in |
|---|---|
| `legal-entity.integration` | Legal entity composition |
| `product.composition` | Legal entity composition |
| `product.integration` | Product composition |
| `transaction.composition` | Product composition |
| `payment-order.composition` | Product composition |
| `transaction.integration` | Transaction composition |
| `transaction.cursor` | Transaction composition |
| `payment-order.integration` | Payment order composition |
| `product-catalog.integration` | Product catalog composition |

Each of these supports `direct-uri`, as the DBS clients do.

## Example

A local setup that calls DBS services directly, without service discovery. It follows the repository's `application-local.yml` files.

```yaml
spring:
  cloud:
    loadbalancer:
      enabled: false

backbase:
  communication:
    http:
      client-id: bb-client
      client-secret: ${CLIENT_SECRET}
      access-token-uri: http://localhost:7779/oauth/token
      default-service-port: 8080
    services:
      usermanager:
        direct-uri: http://localhost:8060
      access-control:
        direct-uri: http://localhost:8040
      arrangement:
        manager:
          direct-uri: http://localhost:8050
  stream:
    client:
      additional-headers:
        x-tid: t1
    legalentity:
      sink:
        use-identity-integration: false
        task-executors: 2
```

For background, see [Architecture](Architecture) and [Ingestion Sagas](Sagas). To run a service, see [Getting Started](Getting-Started).
