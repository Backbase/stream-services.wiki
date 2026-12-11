# Portfolio Ingestion

This page describes the `stream-portfolio` module: the `PortfolioSaga`, the Backbase Dynamic Business Services (DBS) Portfolio APIs it calls, the input data model, the HTTP API, the bootstrap task and the configuration. It is for engineers who load wealth data (regions, asset classes, instruments, portfolios, positions) into the DBS Portfolio service. For the general saga model, see [Ingestion Sagas](Sagas). For the other wealth module, see [Investment Ingestion](Investment-Ingestion).

## Modules

Source: [stream-portfolio](https://github.com/Backbase/stream-services/tree/master/stream-portfolio)

| Module | Type | Purpose |
|---|---|---|
| [portfolio-core](https://github.com/Backbase/stream-services/tree/master/stream-portfolio/portfolio-core) | Library | `PortfolioSaga`, `PortfolioTask`, the integration services that call DBS, MapStruct mappers and Spring configuration. |
| [portfolio-http](https://github.com/Backbase/stream-services/tree/master/stream-portfolio/portfolio-http) | Spring Boot app (reactive web) | Exposes the ingestion API under `/portfolios`. `PortfoliosController` implements the generated `PortfoliosApi`. |
| [portfolio-bootstrap-task](https://github.com/Backbase/stream-services/tree/master/stream-portfolio/portfolio-bootstrap-task) | Spring Boot app (no web server) | Reads `bootstrap.wealthBundles` from configuration, runs the saga once, then exits. See [Bootstrap Task](Bootstrap-Task). |

The ingestion API contract is [api/stream-portfolio/openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-portfolio/openapi.yaml). The models are generated from it. Do not edit the generated Java.

## Portfolio versus Investment

Stream has two wealth modules. They target different Backbase services.

| | `stream-portfolio` (this page) | `stream-investment` |
|---|---|---|
| Target service | DBS Portfolio service (`portfolio` service id) | Investment service |
| Clients | `com.backbase.portfolio.integration.api.service.v1` and `com.backbase.portfolio.instrument.integration.api.service.v1` | Investment service REST clients |
| Data | Regions, countries, asset classes, instruments, portfolios, sub-portfolios, allocations, positions, transactions, valuations | See [Investment Ingestion](Investment-Ingestion) |
| Modules | `portfolio-core`, `portfolio-http`, `portfolio-bootstrap-task` | `investment-core` |

## Saga flow

`PortfolioSaga` implements `StreamTaskExecutor<PortfolioTask>`. A `PortfolioTask` wraps one `WealthBundle` (`getData()`). The saga chains six steps with `flatMap`, in this order:

```mermaid
flowchart TD
    A[PortfolioTask with WealthBundle] --> R[1. upsertRegions]
    R --> AC[2. upsertAssetClasses]
    AC --> I[3. upsertInstruments]
    I --> P[4. upsertPortfolios]
    P --> POS[5. upsertPositions]
    POS --> AG[6. upsertAggregatePortfolios]
    AG --> Z[PortfolioTask returned]
```

Each step writes an info entry to the task history with operation `upsert`. The entity names are `REGION_ENTITY`, `ASSET_CLASS_ENTITY`, `INSTRUMENT_ENTITY` and `PORTFOLIO_ENTITY`. The positions step logs under `INSTRUMENT_ENTITY` and the aggregate portfolios step under `PORTFOLIO_ENTITY`. The order matters: instruments need sub-asset classes and countries, and positions need portfolios and instruments.

An empty or missing list in the `WealthBundle` is treated as an empty stream, so the step does nothing.

### Steps

| # | Step | What it does | DBS client (service) |
|---|---|---|---|
| 1 | `upsertRegions` | Loads all existing regions. For each `RegionBundle`, creates the region or updates its name if it differs, then does the same for its countries. | `InstrumentRegionManagementApi`, `InstrumentCountryManagementApi` |
| 2 | `upsertAssetClasses` | Loads all existing asset classes. For each `AssetClassBundle`, creates the asset class or updates its name if it differs, then does the same for its sub-asset classes. | `InstrumentAssetClassManagementApi` |
| 3 | `upsertInstruments` | For each `InstrumentBundle`: GET by `instrument.id`, PUT if found, POST if not. Then replaces the history prices if the bundle has any. | `InstrumentManagementApi`, `InstrumentPriceManagementApi` |
| 4 | `upsertPortfolios` | For each `PortfolioBundle`: GET by `portfolio.code`, PUT if found, POST if not. Then runs the sub-steps below. | `PortfolioManagementApi` and the clients below |
| 5 | `upsertPositions` | For each `PositionBundle`: GET by `position.externalId`, PUT if found, POST if not. Then upserts the transaction categories and the transactions. | `PositionManagementApi`, `TransactionCategoryManagementApi`, `TransactionManagementApi` |
| 6 | `upsertAggregatePortfolios` | For each `AggregatePortfolio`: POST. On `409 Conflict`, PUT by `id`. | `AggregatePortfolioManagementApi` |

Steps 1 to 3 run inside `InstrumentIntegrationService`. Steps 4 to 6 run inside `PortfolioIntegrationService`. Both live in `portfolio-core/.../service`.

### Portfolio sub-steps (step 4)

After the portfolio itself is created or updated, `PortfolioIntegrationService.upsertPortfolio` runs these in sequence for the same bundle:

| Order | Sub-step | Behaviour | Client |
|---|---|---|---|
| 1 | Sub-portfolios | For each item: GET by portfolio code and sub-portfolio code, PUT if found, POST if not. | `SubPortfolioManagementApi` |
| 2 | Allocations | Writes the portfolio allocations (`allocations` in the bundle). | `PortfolioManagementApi` |
| 3 | Hierarchies | Writes the position hierarchies. | `PortfolioPositionsHierarchyManagementApi` |
| 4 | Cumulative performances | Writes the cumulative performance data. | `PortfolioCumulativePerformanceManagementApi` |
| 5 | Benchmark | Only if the bundle has a `benchmark`. Lists benchmarks, matches by name (case-insensitive), then PUT if found or POST if not. | `PortfolioBenchmarksManagementApi` |
| 6 | Valuations | Deletes the existing valuations for every granularity, then PUTs the new list. | `PortfolioValuationManagementApi` |

Valuations are replaced, not merged. If a bundle has no valuations, the existing ones are still deleted.

### Upsert semantics

Portfolios, instruments, positions and sub-portfolios follow one pattern: GET the entity, treat `404 Not Found` as "does not exist", then PUT if it exists and POST if it does not. Exceptions:

- Regions, countries, asset classes and sub-asset classes: load the existing list, then POST new items and PUT items whose name changed.
- Transaction categories: load the existing list, then PUT if the key exists and POST if not.
- Portfolios: a `409 Conflict` on POST is ignored.
- Aggregate portfolios: POST first, then PUT on `409 Conflict`.
- Transactions: PUT first, then POST on `400 Bad Request`.
- Benchmarks and valuations: see the sub-steps above.

### Error handling

This saga differs from the usual saga error pattern: it wraps DBS errors in its own exception first.

- The integration services log the request method, URI and response body, then wrap a `WebClientResponseException` in a `PortfolioBundleException`.
- Instruments, portfolios and their cumulative performances and benchmarks are re-thrown as `PortfolioBundleException`. The instrument and portfolio steps catch it, write `task.error(entity, operation, "failed", ...)` and return a `StreamTaskException`. That stops the saga for that task.
- The region and asset class steps do not catch it. The `PortfolioBundleException` propagates out of the saga as it is.
- Some calls log the error and continue instead: positions (the bundle is returned), aggregate portfolios (the input is returned), allocations, hierarchies, valuation PUTs, transaction categories and transaction writes (the item is skipped). A failure in these does not fail the task.

`rollBack` is a no-op. It returns the task unchanged, so a partial ingestion is not undone.

## Data model

The input is a `WealthBundle`, defined in the OpenAPI file. All lists are optional. Four JSON property names are hyphenated: `aggregate-portfolios`, `history-prices`, `cumulative-performances` and `transaction-categories`.

```mermaid
classDiagram
    class WealthBundle {
        regions: RegionBundle[]
        assetClasses: AssetClassBundle[]
        instruments: InstrumentBundle[]
        portfolios: PortfolioBundle[]
        positions: PositionBundle[]
        aggregate-portfolios: AggregatePortfolio[]
    }
    class RegionBundle { region, countries[] }
    class AssetClassBundle { assetClass, subAssetClasses[] }
    class InstrumentBundle { instrument, history-prices[] }
    class PortfolioBundle { portfolio, subPortfolios[], allocations[], hierarchies[], cumulative-performances[], benchmark, valuations[] }
    class PositionBundle { portfolioId, subPortfolioId, position, transaction-categories[], transactions[] }
    WealthBundle --> RegionBundle
    WealthBundle --> AssetClassBundle
    WealthBundle --> InstrumentBundle
    WealthBundle --> PortfolioBundle
    WealthBundle --> PositionBundle
```

| Bundle | Fields | Business key used for the upsert |
|---|---|---|
| `RegionBundle` | `region`, `countries` | Region `code`, country `code` |
| `AssetClassBundle` | `assetClass`, `subAssetClasses` | Asset class `code`, sub-asset class `code` |
| `InstrumentBundle` | `instrument`, `history-prices` | `instrument.id` |
| `PortfolioBundle` | `portfolio`, `subPortfolios`, `allocations`, `hierarchies`, `cumulative-performances`, `benchmark`, `valuations` | `portfolio.code` |
| `PositionBundle` | `portfolioId`, `subPortfolioId`, `position`, `transaction-categories`, `transactions` | `position.externalId` |
| `AggregatePortfolio` | See `schemas/v1/aggregate-portfolio.yaml` | `id` |

The leaf schemas (`portfolio`, `position`, `instrument`, `allocation`, `portfolio-valuation` and others) are in [api/stream-portfolio/schemas/v1](https://github.com/Backbase/stream-services/tree/master/api/stream-portfolio/schemas/v1).

## HTTP API (portfolio-http)

`portfolio-http` accepts JSON arrays and returns the ingested items. Each endpoint is a `POST`.

| Endpoint | Request body items | Runs |
|---|---|---|
| `/portfolios` | `WealthBundle` | The full `PortfolioSaga`, one task per bundle. |
| `/portfolios/regions/batch` | `RegionBundle` | Region and country upsert only. |
| `/portfolios/asset-classes/batch` | `AssetClassBundle` | Asset class upsert only. |
| `/portfolios/instruments/batch` | `InstrumentBundle` | Instrument upsert only. |
| `/portfolios/batch` | `Portfolio` | Portfolio upsert only. |
| `/portfolios/sub-portfolios/batch` | `SubPortfolioBundle` | Sub-portfolios of a portfolio code. |
| `/portfolios/allocations/batch` | `AllocationBundle` | Allocations of a portfolio code. |
| `/portfolios/valuations/batch` | `ValuationsBundle` | Valuations of a portfolio code. |
| `/portfolios/transaction-categories/batch` | `TransactionCategory` | Transaction category upsert only. |
| `/portfolios/hierarchies/batch` | `HierarchyBundle` | Position hierarchies of a portfolio code. |
| `/portfolios/positions/batch` | `Position` | Position upsert only. |
| `/portfolios/transactions/batch` | `TransactionBundle` | Transactions of a portfolio code. |

Only `/portfolios` goes through `PortfolioSaga` (`PortfolioReactiveService`). The `/batch` endpoints call `PortfolioIngestionReactiveService` and `InstrumentIngestionReactiveService`, which call the integration services directly. They do not create a `StreamTask`, so there is no task history for them.

`/portfolios` processes bundles with `backbase.stream.portfolio.sink.task-executors` concurrent tasks. `PortfolioHttpConfiguration` permits all exchanges and disables CSRF. Secure the service at the network or gateway level.

## Bootstrap task

`portfolio-bootstrap-task` runs `SetupPortfolioHierarchyConfiguration` as a Spring Cloud Task. At startup it reads `bootstrap.wealthBundles`, wraps each bundle in a `PortfolioTask`, runs `PortfolioSaga.executeTask` for each, waits for all of them and exits. The structure of each list entry is the same `WealthBundle` as in the API.

```yaml
bootstrap:
  wealthBundles:
    - regions:
        - region:
            name: Europe
            code: "150"
          countries:
            - name: Belgium
              code: BE
      assetClasses:
        - assetClass:
            name: Equity
            code: equity
          subAssetClasses:
            - name: Technology
              code: technology
      instruments:
        - instrument:
            id: externalId
            name: Apple
            code: US0378331005
            subAssetClassCode: technology
            country: BE
            ticker: AAPL
            exchange: NASDAQ
            price:
              amount: 123.24
              currencyCode: USD
```

Check field names against the schemas in [api/stream-portfolio/schemas/v1](https://github.com/Backbase/stream-services/tree/master/api/stream-portfolio/schemas/v1) before you rely on an example. The module's [readme](https://github.com/Backbase/stream-services/blob/master/stream-portfolio/readme.md) has a longer sample.

## Configuration

### Saga properties

`PortfolioSagaProperties` binds `backbase.stream.portfolio.sink` and extends `StreamWorkerConfiguration`. Defaults come from that class.

| Property | Default | Used by this module |
|---|---|---|
| `backbase.stream.portfolio.sink.task-executors` | `1` | Yes. Concurrency of `ingestWealthBundles` (`/portfolios`). |
| `backbase.stream.portfolio.sink.max-retries` | `3` | Inherited. `portfolio-core` does not read it. |
| `backbase.stream.portfolio.sink.buffer-size` | `10` | Inherited. Not read. |
| `backbase.stream.portfolio.sink.buffer-max-time` | `100ms` | Inherited. Not read. |
| `backbase.stream.portfolio.sink.retry-duration` | `1m` | Inherited. Not read. |
| `backbase.stream.portfolio.sink.rate-limit` | `-1` | Inherited. Not read. |

### DBS clients

`PortfolioSagaConfiguration` imports `DbsApiClientsAutoConfiguration`. Two client configurations are used. Both use the service id `portfolio`, so the default service name in the URL is `portfolio`. Each exposes the standard `CompositeApiClientConfig` settings. See [Configuration](Configuration) for those.

| Prefix | Class | Clients |
|---|---|---|
| `backbase.communication.services.portfolio` | `PortfolioApiConfiguration` | Portfolio, sub-portfolio, position, transaction, transaction category, hierarchy, cumulative performance, benchmark, valuation, aggregate portfolio |
| `backbase.communication.services.instrument` | `InstrumentApiConfiguration` | Region, country, asset class, instrument, instrument price |

Example:

```yaml
backbase:
  communication:
    services:
      portfolio:
        scheme: http
        host: portfolio-service
        port: 8080
      instrument:
        scheme: http
        host: portfolio-service
        port: 8080
```

The host name above is a placeholder. Use your own service host. Both prefixes usually point to the same Portfolio service.

### Application settings

| Module | Setting | Value |
|---|---|---|
| `portfolio-http` | `spring.main.web-application-type` | `reactive` |
| `portfolio-http` | `server.shutdown` | `graceful` |
| `portfolio-bootstrap-task` | `spring.application.name` | `portfolio-bootstrap-task` |
| `portfolio-bootstrap-task` | `spring.cloud.task.events.enabled` | `false` |
| `portfolio-bootstrap-task` | `bootstrap.wealthBundles` | List of `WealthBundle`. Unset means no work. |

## Run locally

```bash
# Build the module and its dependencies
mvn clean install -pl stream-portfolio/portfolio-http -am -Dmaven.test.skip=true

# Start the HTTP service
cd stream-portfolio/portfolio-http
mvn spring-boot:run
```

Set the `backbase.communication.services.*` properties and authentication for your environment first. See [Getting Started](Getting-Started).

## Related pages

- [Ingestion Sagas](Sagas)
- [Investment Ingestion](Investment-Ingestion)
- [Bootstrap Task](Bootstrap-Task)
- [Configuration](Configuration)
