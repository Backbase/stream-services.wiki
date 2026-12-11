# Backbase Stream Services

Stream Services is an open-source set of reactive Java libraries and Spring Boot services that load data into Backbase Digital Banking Services (DBS). This wiki is for developers and integrators who build ingestion from a core banking system into DBS. This page explains what Stream is, how you can use it, which versions work together and where to read next.

## What Stream does

DBS exposes many fine-grained APIs. Ingesting one retail customer takes calls to several of them, in the right order, with retries and error handling. Stream wraps those calls in one model per domain, for example a legal entity with its users, products and limits. You send the aggregate to Stream. Stream calls DBS.

Every ingestion domain uses the same pattern:

- A `StreamTask` subclass wraps the aggregate data.
- A saga class implements `StreamTaskExecutor<T>`. Its `executeTask(T)` method returns `Mono<T>`.
- The saga chains steps with `.flatMap()`. Each step receives the task and returns it.
- Each step records what it did in the task history (`task.info(...)`) or why it failed (`task.error(...)`).

The code is fully reactive, built on Spring and Project Reactor.

```mermaid
flowchart LR
    A[Aggregate data] --> B[StreamTask]
    B --> C[Saga executeTask]
    C --> D[Step 1]
    D --> E[Step 2]
    E --> F[Step n]
    F --> G[DBS APIs]
    C -. task history .-> H[info / error entries]
```

See [Architecture](Architecture) for the module layout and [Sagas](Sagas) for the saga pattern in detail.

## Three ways to use Stream

| Mode | What you do | Typical use |
|---|---|---|
| Library | Add a core module (for example `legal-entity-core`) to your own application and call the saga. | You already have an ingestion service and want a simple interface to DBS. |
| Ingestion service | Run an HTTP module such as `legal-entity-http` and send aggregates to its REST API. | You want a ready-made endpoint for your own integration code. |
| Composition service | Run a service from `stream-compositions/services`. It fetches data from your core banking system through an integration service and ingests it into DBS. | You want Stream to pull data and schedule or trigger ingestion. |

```mermaid
flowchart LR
    subgraph Core[Core banking]
        S[Source systems]
    end
    subgraph Stream
        L[Library in your app]
        H[Ingestion service - REST]
        C[Composition service]
    end
    S --> L
    S --> H
    S --> C
    L --> D[DBS]
    H --> D
    C --> D
```

See [Stream Compositions](Stream-Compositions) for the third mode.

## Where to start

| Page | Read it to |
|---|---|
| [Getting Started](Getting-Started) | Build the project and run a first ingestion. |
| [Architecture](Architecture) | Understand modules and how they fit together. |
| [Ingestion Sagas](Sagas) | Learn the saga pattern and the list of sagas. |
| [Legal Entity Ingestion](Legal-Entity-Ingestion) | Ingest legal entities, users and permissions. |
| [Product Ingestion](Product-Ingestion) | Ingest product groups and arrangements. |
| [Transactions and Payment Orders](Transactions-and-Payment-Orders) | Ingest transactions and payment orders. |
| [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans) | Ingest limits, approval policies, contacts and loans. |
| [Portfolio Ingestion](Portfolio-Ingestion) | Ingest portfolios. |
| [Investment Ingestion](Investment-Ingestion) | Ingest investment data. |
| [Stream Compositions](Stream-Compositions) | Run services that pull data from a core system. |
| [Configuration](Configuration) | Set properties for DBS clients and services. |
| [Bootstrap Task](Bootstrap-Task) | Load static data at start-up. |
| [Extending Stream](Extending-Stream) | Add a saga or customize an existing one. |
| [Release and Versioning](Release-and-Versioning) | Understand version numbers and the release process. |
| [Troubleshooting](Troubleshooting) | Fix common problems. |

## Compatibility matrix

Pick the Stream version that matches your Backbase Banking Services release. The table lists the recent ranges. For older ranges, see the [README](https://github.com/Backbase/stream-services/blob/master/README.md#compatibility-matrix).

| Stream version | Banking Services (BOM) | SSDK | Java | Spring Boot |
|---|---|---|---|---|
| 11.0.0 and later | 2026.09.2-LTS | 22.0.0 | 25 | 4.1.1 |
| 10.11.0 to 10.17.1 | 2026.07 | 21.0.1 | 25 | Managed by SSDK 21.0.1 |
| 10.1.0 to 10.10.0 | 2026.03-LTS | 21.0.1 | 25 | Managed by SSDK 21.0.1 |
| 9.13.0 to 9.18.0 | 2026.03-LTS | 20.1.0 | 21 | 3.5.11 |
| 9.11.0 to 9.12.0 | 2025.10.2 | 20.0.0 | 21 | 3.5.6 |
| 8.3.0 to 9.10.0 | 2025.10 | 20.0.0 | 21 | 3.5.6 |

SSDK is the Backbase Service SDK. The BOM and SSDK versions are set in the root [pom.xml](https://github.com/Backbase/stream-services/blob/master/pom.xml).

## Project links

| Resource | Link |
|---|---|
| Release notes | [CHANGELOG.md](https://github.com/Backbase/stream-services/blob/master/CHANGELOG.md) |
| Contributing | [CONTRIBUTING.md](https://github.com/Backbase/stream-services/blob/master/CONTRIBUTING.md) |
| Releases | [GitHub releases](https://github.com/Backbase/stream-services/releases) |
| License | [LICENSE.txt](https://github.com/Backbase/stream-services/blob/master/LICENSE.txt) |

## API documentation

Redoc pages for the Stream OpenAPI specs:

| Service | OpenAPI spec | Redoc |
|---|---|---|
| stream-legal-entity | [openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-legal-entity/openapi.yaml) | [Ingest Legal Entity API](https://engineering.backbase.com/stream-services/api/stream-legal-entity/index.html) |
| stream-audit | [openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-audit/openapi.yaml) | [Audit](https://engineering.backbase.com/stream-services/api/stream-audit/index.html) |
| stream-approvals | [openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-approvals/openapi.yaml) | [Ingest Approval API](https://engineering.backbase.com/stream-services/api/stream-approvals/index.html) |
| stream-product-catalog | [openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-product-catalog/openapi.yaml) | [Product Catalog API](https://engineering.backbase.com/stream-services/api/stream-product-catalog/index.html) |
| stream-portfolio | [openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-portfolio/openapi.yaml) | [Portfolio Ingestion API](https://engineering.backbase.com/stream-services/api/stream-portfolio/index.html) |
| stream-compositions | [specs](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/service-api) | [Stream Compositions](https://engineering.backbase.com/stream-services/stream-compositions/api/service-api/index.html) |
| stream-compositions cursors | [specs](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/cursors-api) | [Stream Compositions - Cursors](https://engineering.backbase.com/stream-services/stream-compositions/api/cursors-api/index.html) |
| stream-compositions integrations | [specs](https://github.com/Backbase/stream-services/tree/master/stream-compositions/api/integrations-api) | [Stream Compositions - Integrations](https://engineering.backbase.com/stream-services/stream-compositions/api/integrations-api/index.html) |
