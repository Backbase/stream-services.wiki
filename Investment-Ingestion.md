# Investment Ingestion

This page describes the `stream-investment` module, which ingests wealth-management data into the Backbase Investment service: asset universe, clients, portfolios, risk assessments, allocations, news and documents. It is for developers who operate, configure or extend the investment sagas. For the shared saga model, see [Sagas](Sagas) and [Architecture](Architecture). For all other configuration, see [Configuration](Configuration).

## Overview

The module [`stream-investment`](https://github.com/Backbase/stream-services/tree/master/stream-investment) has one sub-module, `investment-core`. It contains three independent sagas:

| Saga | Task class | Data class | Purpose |
|---|---|---|---|
| `InvestmentSaga` | `InvestmentTask` | `InvestmentData` | Clients, risk questions and assessments, model portfolios, portfolio products, portfolios, trading accounts, deposits, allocations, withdrawals |
| `InvestmentAssetUniverseSaga` | `InvestmentAssetsTask` | `InvestmentAssetData` | Currencies, markets, market special days, asset category types, asset categories, assets, close prices, intraday prices |
| `InvestmentContentSaga` | `InvestmentContentTask` | `InvestmentContentData` | Market news tags, market news entries, document tags, content documents |

All three sagas are idempotent: every step looks up the existing entity and creates or updates it, so you can re-run a saga safely. Each saga has its own feature flag (`wealth-enabled`, `asset-universe-enabled`, `content-enabled`). A disabled saga returns the task unchanged and logs a warning.

| Artifact | Description |
|---|---|
| `stream-investment` | Parent POM (`pom` packaging) |
| `investment-core` | Sagas, services, models and Spring configuration |

The module has no web layer. A host application builds the tasks and calls the sagas.

## Architecture

Like every ingestion module, `stream-investment` uses the Saga + StreamTask pattern:

- A `StreamTask` subclass wraps the aggregate data (`InvestmentTask`, `InvestmentAssetsTask`, `InvestmentContentTask`).
- A saga implements `StreamTaskExecutor<T>`. `executeTask(T)` returns `Mono<T>`.
- Steps chain with `.flatMap()`. Each step receives and returns the task.
- Progress goes to the task history through `task.info(...)` and `task.error(...)`.
- Each saga catches errors at the top level, sets the task state to `FAILED` and returns the task instead of propagating the error.
- `rollBack` is not implemented in any of the three sagas. It logs a warning and returns an empty `Mono`. Clean up through the Investment service API if needed.

```mermaid
flowchart LR
    subgraph Host application
        T1[InvestmentTask]
        T2[InvestmentAssetsTask]
        T3[InvestmentContentTask]
    end
    T1 --> S1[InvestmentSaga]
    T2 --> S2[InvestmentAssetUniverseSaga]
    T3 --> S3[InvestmentContentSaga]
    S1 --> SV[Services]
    S2 --> SV
    S3 --> SV
    SV -->|WebClient: generated reactive clients| INV[(Investment service)]
    SV -->|RestTemplate: multipart uploads| INV
```

The sagas are separate so you can run each concern on its own, for example the asset universe on a schedule without reprocessing clients. `InvestmentData` can reference an `InvestmentAssetData` (`investmentAssetData`), which `InvestmentSaga` uses to generate allocations.

## InvestmentSaga

Task name: `investment-portfolios-clients`. Controlled by `wealth-enabled`.

```mermaid
flowchart TD
    A[loadAssets] --> B[upsertClients]
    B --> C[upsertRiskQuestions]
    C --> D[upsertRiskAssessments]
    D --> E[upsertInvestmentPortfolioModels]
    E --> F[upsertInvestmentProducts]
    F --> G[upsertInvestmentPortfolios]
    G --> H[upsertPortfolioTradingAccounts]
    H --> I[upsertInvestmentPortfolioDeposits]
    I --> J[upsertPortfoliosAllocations]
    J --> K[upsertInvestmentPortfolioWithdrawals]
```

### Steps

| # | Step | Description |
|---|---|---|
| 0 | `loadAssets` | Runs only when `asset-universe-enabled` is `false` and the task carries asset data. Looks up each asset by key in the Investment service and sets its UUID, so later steps can reference the assets. Otherwise a no-op. |
| 1 | `upsertClients` | Creates or updates investment clients for the client users (internal user ID, external user ID, legal entity). Stores the resulting client IDs on the task. |
| 2 | `upsertRiskQuestions` | Creates or updates risk questions taken from the portfolio risk assessment data. |
| 3 | `upsertRiskAssessments` | Creates or updates the risk assessment of each client. An assessment applies to a client when its `userName` is blank or matches the client's external user ID (case-insensitive). |
| 4 | `upsertInvestmentPortfolioModels` | Creates or updates model portfolios (allocation templates). |
| 5 | `upsertInvestmentProducts` | Creates or updates portfolio products for the investment arrangements. Stores the ingested products on the task. |
| 6 | `upsertInvestmentPortfolios` | Creates or updates portfolios. Resolves client UUIDs from the legal entity external IDs of each arrangement. |
| 7 | `upsertPortfolioTradingAccounts` | Creates or updates trading accounts for the portfolios. |
| 8 | `upsertInvestmentPortfolioDeposits` | Creates or updates the seed deposit per portfolio, then creates a deposit allocation for each deposit. |
| 9 | `upsertPortfoliosAllocations` | Waits for the asset price async tasks to finish, then generates allocations per portfolio from the ingested products and asset data. |
| 10 | `upsertInvestmentPortfolioWithdrawals` | Creates or updates a seed withdrawal per portfolio. Portfolios with a zero or missing withdrawal amount are skipped. |

### Data model

```
InvestmentTask
  └── InvestmentData
        ├── clientUsers: List<ClientUser>
        ├── investmentArrangements: List<InvestmentArrangement>
        ├── modelPortfolios: List<ModelPortfolio>
        ├── portfolioProducts: List<ProductPortfolio>          // input definitions
        ├── ingestedPortfolioProducts: List<PortfolioProduct>  // products returned by the service
        ├── portfolios: List<InvestmentPortfolio>
        ├── investmentPortfolioTradingAccounts: List<InvestmentPortfolioTradingAccount>
        ├── portfolioRiskAssessments: List<PortfolioRiskAssessment>
        └── investmentAssetData: InvestmentAssetData           // used for allocations
```

### Error handling

- `executeTask` catches every error at the top level, records it in the task history, sets the state to `FAILED` and returns the task.
- Most steps log the error with context (`taskId`, counts) and record it with `task.error(...)` before rethrowing.
- A failed deposit upsert is logged as a warning and ends deposit processing for the run. The saga continues with the next step.
- A failed withdrawal upsert is logged per portfolio and skipped.
- A failed allocation generation sets the task state to `FAILED`.

## InvestmentAssetUniverseSaga

Task name: `investment-assets`. Controlled by `asset-universe-enabled`.

```mermaid
flowchart TD
    A[upsertCurrencies] --> B[upsertMarkets]
    B --> C[upsertMarketSpecialDays]
    C --> D[upsertAssetCategoryTypes]
    D --> E[upsertAssetCategories]
    E --> F[upsertAssets]
    F --> G[upsertPrices]
    G --> H[createIntradayPrices]
```

| # | Step | Description |
|---|---|---|
| 1 | `upsertCurrencies` | Creates or updates currencies. Skipped when the list is empty. |
| 2 | `upsertMarkets` | Creates or updates markets (exchanges). |
| 3 | `upsertMarketSpecialDays` | Creates or updates market holidays and special trading days. |
| 4 | `upsertAssetCategoryTypes` | Creates or updates asset category type definitions. |
| 5 | `upsertAssetCategories` | Creates or updates asset categories, with optional images. |
| 6 | `upsertAssets` | Creates or updates assets, with optional logo images. |
| 7 | `upsertPrices` | Submits historical close prices through the async bulk API and stores the returned groups in `priceAsyncTasks`. |
| 8 | `createIntradayPrices` | Waits for the close-price async tasks to finish, then ingests intraday prices and stores the groups in `intradayPriceAsyncTasks`. |

### Data model

```
InvestmentAssetsTask
  └── InvestmentAssetData
        ├── currencies: List<Currency>
        ├── markets: List<Market>
        ├── marketSpecialDays: List<MarketSpecialDay>
        ├── assetCategoryTypes: List<AssetCategoryType>
        ├── assetCategories: List<AssetCategoryEntry>
        ├── assets: List<Asset>
        ├── priceAsyncTasks: List<GroupResult>          // close price bulk groups
        └── intradayPriceAsyncTasks: List<GroupResult>  // intraday price bulk groups
```

### Async price ingestion

Close and intraday prices use the bulk-create endpoints, which return async bulk group IDs. `AsyncTaskService` polls these groups through `AsyncBulkGroupsApi`. `InvestmentSaga` also calls `AsyncTaskService` before generating allocations, so allocations never run against prices that are still loading.

## InvestmentContentSaga

Task name: `investment-content`. Controlled by `content-enabled`.

```mermaid
flowchart LR
    A[upsertNewsTags] --> B[upsertNewsContent] --> C[upsertDocumentTags] --> D[upsertContentDocuments]
```

| # | Step | Description |
|---|---|---|
| 1 | `upsertNewsTags` | Creates or updates tags for market news. |
| 2 | `upsertNewsContent` | Creates or updates market news entries, with optional thumbnails. |
| 3 | `upsertDocumentTags` | Creates or updates tags for content documents. |
| 4 | `upsertContentDocuments` | Creates or updates content documents, with file uploads. |

### Data model

```
InvestmentContentTask
  └── InvestmentContentData
        ├── marketNewsTags: List<ContentTag>
        ├── marketNews: List<MarketNewsEntry>
        ├── documentTags: List<ContentTag>
        └── documents: List<ContentDocumentEntry>
```

## Service layer

Sagas delegate all Investment service calls to thin service classes in `com.backbase.stream.investment.service`.

| Service | APIs used | Responsibility |
|---|---|---|
| `InvestmentClientService` | `ClientApi` | Clients: create, list, get, patch, update. Retries 409 and 503 with exponential backoff (up to 3 retries). |
| `InvestmentRiskQuestionaryService` | `RiskAssessmentApi` | Risk questions and questionnaires |
| `InvestmentRiskAssessmentService` | `RiskAssessmentApi` | Risk assessments per client |
| `InvestmentModelPortfolioService` | `FinancialAdviceApi`, `InvestmentRestModelPortfolioService` | Model portfolios |
| `InvestmentPortfolioProductService` | `InvestmentProductsApi`, `InvestmentRestProductPortfolioService`, `InvestmentModelPortfolioService`, `InvestmentPortfolioProductDocumentService` | Portfolio products, including product images |
| `InvestmentPortfolioProductDocumentService` | `InvestmentProductsApi`, sync `ContentApi` | Documents attached to portfolio products |
| `InvestmentPortfolioService` | `PortfolioApi`, `PaymentsApi`, `PortfolioTradingAccountsApi` | Portfolios, trading accounts, deposits, withdrawals |
| `InvestmentPortfolioAllocationService` | `AllocationsApi`, `AssetUniverseApi`, `InvestmentApi` | Allocations, deposit allocations, orders |
| `InvestmentAssetUniverseService` | `AssetUniverseApi`, `InvestmentRestAssetUniverseService` | Markets, special days, category types, categories, assets |
| `InvestmentAssetPriceService` | `AssetUniverseApi` | Close price bulk ingestion |
| `InvestmentIntradayAssetPriceService` | `AssetUniverseApi` | Intraday price bulk ingestion |
| `InvestmentCurrencyService` | `CurrencyApi` | Currencies |
| `AsyncTaskService` | `AsyncBulkGroupsApi` | Polls bulk group status |
| `WorkDayService` | none | Business day calculations |

Two MapStruct mappers live next to the services: `AssetMapper` and, in the `resttemplate` package, `ContentMapper`, `RestTemplateAssetMapper` and `RestTemplateModelPortfolioMapper`.

### RestTemplate services (multipart upload)

The generated reactive clients cannot send `multipart/form-data`. Operations that upload images or files use blocking `RestTemplate`-based services in `com.backbase.stream.investment.service.resttemplate`:

| Service | Purpose |
|---|---|
| `InvestmentRestAssetUniverseService` | Asset and asset category logos and images |
| `InvestmentRestModelPortfolioService` | Model portfolio creation and update |
| `InvestmentRestProductPortfolioService` | Portfolio product images |
| `InvestmentRestNewsContentService` | News entries with thumbnails; news tags |
| `InvestmentRestDocumentContentService` | Content documents with file uploads; document tags |

They share one synchronous `ApiClient` configured in `InvestmentRestServiceApiConfiguration`.

### Upsert pattern

Services follow one pattern:

1. List or get the existing entity.
2. If it exists, patch or update it when the data changed.
3. If it does not exist (404 or empty list), create it.

Some asset-universe and client operations also retry on 409 and 503 with backoff.

## Configuration

All properties are optional except the master switch.

### Master switch and feature flags

`InvestmentServiceConfiguration` loads only when `enabled` is `true`. The three flags default to `true`.

```yaml
backbase:
  bootstrap:
    ingestions:
      investment:
        enabled: true                  # master switch, no default: set it to load any investment bean
        wealth-enabled: true           # InvestmentSaga
        asset-universe-enabled: true   # InvestmentAssetUniverseSaga
        content-enabled: true          # InvestmentContentSaga
```

Bound by `InvestmentIngestionConfigurationProperties`. When `asset-universe-enabled` is `false`, `InvestmentSaga` resolves asset UUIDs itself in its `loadAssets` step.

### Service tuning (`IngestConfigProperties`)

Prefix: `backbase.bootstrap.ingestions.investment.config`.

| Property | Default | Description |
|---|---|---|
| `portfolio.default-currency` | `EUR` | ISO 4217 currency for portfolios without one in the source data |
| `portfolio.activation-past-months` | `1` | How many months back the portfolio activation date is set |
| `portfolio.list-product-page-size` | `50` | Page size when listing portfolio products |
| `portfolio.list-model-page-size` | `50` | Page size when listing model portfolios |
| `portfolio.ingest-images` | `true` | Upload portfolio product images |
| `allocation.model-portfolio-allocation-asset` | `model_portfolio.allocation.asset` | Allocation-asset expansion key used when listing portfolio products |
| `allocation.allocation-concurrency` | `5` | Parallel allocation requests |
| `allocation.default-amount` | `10000.0` | Default amount for allocations |
| `allocation.self-trading-preferred-isin` | `DE000A1EWWW0` | Preferred ISIN when seeding self-trading portfolios without a model. Blank disables the preference. |
| `allocation.savings-plan-underlying-ticker-by-product-name` | `Opportunity Horizon Fund`: `LYQY`, `Balanced Growth Fund`: `VOO`, `Safe Investment Fund`: `EUNH` | Ticker used for BUY orders of savings-plan products that have no investor model |
| `deposit.provider` | `null` | Payment provider ID sent with deposits. Set it outside mock environments. |
| `deposit.default-amount` | `10000.0` | Seed deposit amount |
| `withdrawal.provider` | `null` | Payment provider ID sent with withdrawals |
| `withdrawal.default-amount` | `500.0` | Seed withdrawal amount when the portfolio has none. A zero amount disables the withdrawal. |
| `asset.ingest-images` | `true` | Upload asset and category logos |
| `asset.market-concurrency` | `5` | Parallel market requests |
| `asset.market-special-day-concurrency` | `5` | Parallel special-day requests |
| `asset.asset-category-concurrency` | `5` | Parallel category requests |
| `asset.asset-category-type-concurrency` | `5` | Parallel category-type requests |
| `assessment.risk-questions-page-size` | `100` | Page size when listing risk questions |

### Investment service client

`InvestmentClientConfig` extends `CompositeApiClientConfig` with the prefix `backbase.communication.services.investment`. The service ID is `investment`.

```yaml
backbase:
  communication:
    services:
      investment:
        service-id: investment
        # direct-uri: http://localhost:8080   # bypass service discovery
```

### HTTP client tuning (`InvestmentWebClientProperties`)

Prefix: `backbase.communication.services.investment.http-client`. These settings build the Reactor Netty connection pool and timeouts of the reactive client. The defaults limit connections to avoid 503 responses from the Investment service.

| Property | Default | Description |
|---|---|---|
| `max-connections` | `50` | Maximum open connections |
| `max-idle-time-minutes` | `5` | Idle time before eviction |
| `max-life-time-minutes` | `30` | Maximum connection lifetime |
| `max-pending-acquires` | `-1` | Queue limit for requests waiting for a connection. `-1` means no limit. |
| `pending-acquire-timeout-millis` | `90000` | Maximum wait for a free connection |
| `evict-in-background-seconds` | `120` | Background eviction interval |
| `connect-timeout-seconds` | `10` | TCP connect timeout |
| `read-timeout-seconds` | `30` | Read and response timeout |
| `write-timeout-seconds` | `30` | Write timeout |

### RestTemplate client

The multipart client builds its base path as `<scheme>://<service-id><service-url>`. The scheme comes from `backbase.communication.http.default-scheme` (default `http`).

```yaml
backbase:
  investment:
    communication:
      integration:
        service-id: investment   # default
        service-url: ""          # default
```

## Spring wiring

The module uses `@Configuration` and `@Import` chains, with no component scanning.

```
InvestmentServiceConfiguration                      (entry point; @ConditionalOnProperty ...investment.enabled=true)
  ├── @Import DbsApiClientsAutoConfiguration
  ├── @Import InvestmentClientConfig                (@ConditionalOnBean InvestmentServiceConfiguration)
  │     └── investmentApiClient + 13 generated API beans
  ├── @Import InvestmentWebClientConfiguration      (connection pool, HttpClient, timeouts)
  ├── @Import InvestmentRestServiceApiConfiguration (@ConditionalOnBean InvestmentServiceConfiguration)
  │     └── restInvestmentApiClient, sync ContentApi and AssetUniverseApi, RestTemplate services
  ├── @EnableConfigurationProperties InvestmentIngestionConfigurationProperties, IngestConfigProperties
  ├── Service beans
  └── Saga beans: InvestmentSaga, InvestmentAssetUniverseSaga, InvestmentContentSaga
```

`InvestmentClientConfig` registers `ClientApi`, `InvestmentProductsApi`, `PortfolioApi`, `FinancialAdviceApi`, `AssetUniverseApi`, `AllocationsApi`, `InvestmentApi`, `ContentApi`, `PaymentsApi`, `PortfolioTradingAccountsApi`, `CurrencyApi`, `RiskAssessmentApi` and `AsyncBulkGroupsApi`. Without `backbase.bootstrap.ingestions.investment.enabled=true`, none of these beans load.

## API endpoints used

The module calls the Investment service API under `/service-api/v2/`. It uses 59 unique endpoints (path plus HTTP method) and no Integration API endpoints.

| API area | Endpoints |
|---|---|
| Asset Universe | 17 |
| Client | 5 |
| Investment Products | 4 |
| Portfolio | 3 |
| Portfolio Trading Accounts | 3 |
| Financial Advice (model portfolios) | 3 |
| Allocations | 3 |
| Payments | 2 |
| Broker (orders) | 2 |
| Content (entries, documents, tags) | 12 |
| Currency | 3 |
| Risk Assessment | 9 |
| Async Bulk Groups | 1 |

See [`INVESTMENT_API_ENDPOINTS_USED.md`](https://github.com/Backbase/stream-services/blob/master/stream-investment/INVESTMENT_API_ENDPOINTS_USED.md) for the full list.

## Module structure

```
stream-investment/
├── pom.xml
├── INVESTMENT_API_ENDPOINTS_USED.md
└── investment-core/
    ├── pom.xml                                   # boat-maven-plugin generates the API clients
    └── src/
        ├── main/java/com/backbase/stream/
        │   ├── configuration/
        │   │   ├── InvestmentServiceConfiguration.java
        │   │   ├── InvestmentClientConfig.java
        │   │   ├── InvestmentWebClientConfiguration.java
        │   │   ├── InvestmentWebClientProperties.java
        │   │   ├── InvestmentRestServiceApiConfiguration.java
        │   │   ├── InvestmentIngestionConfigurationProperties.java   # feature flags
        │   │   └── IngestConfigProperties.java                       # service tuning
        │   └── investment/
        │       ├── saga/                         # InvestmentSaga, InvestmentAssetUniverseSaga, InvestmentContentSaga
        │       ├── service/                      # reactive services and AssetMapper
        │       │   └── resttemplate/             # multipart services and mappers
        │       ├── model/                        # InvestmentPortfolio, InvestmentPortfolioTradingAccount, AssetCategoryEntry,
        │       │                                 # ContentDocumentEntry, ContentTag, MarketNewsEntry, RiskQuestion,
        │       │                                 # UserRiskAssessment, QuestionChoice, UpsertPartition, ...
        │       ├── InvestmentTask.java, InvestmentAssetsTask.java, InvestmentContentTask.java
        │       ├── InvestmentData.java, InvestmentAssetData.java, InvestmentContentData.java
        │       ├── InvestmentDataValue.java      # shared interface for data classes
        │       └── ClientUser, InvestmentArrangement, ModelPortfolio, ProductPortfolio, ModelAsset, Allocation,
        │           Asset, AssetKey, AssetPrice, PortfolioRiskAssessment, RandomParam, TranslationsSupport
        └── test/java/com/backbase/stream/        # mirrors the main tree
```

Browse the source: [`investment-core`](https://github.com/Backbase/stream-services/tree/master/stream-investment/investment-core).

## Build and test

```bash
# Build the module with upstream dependencies
mvn clean install -pl stream-investment/investment-core -am

# Build without tests
mvn clean install -pl stream-investment/investment-core -am -Dmaven.test.skip=true

# Run the module tests only
mvn test -pl stream-investment/investment-core
```

The build downloads the `investment-service-api` OpenAPI spec (version set by `investment-service-api.version` in `investment-core/pom.xml`) and runs `boat-maven-plugin` twice. It generates a reactive WebClient client (`com.backbase.investment.api.service.v1`) and a synchronous RestTemplate client (`com.backbase.investment.api.service.sync.v1`). Do not edit anything under `target/generated-sources/`.

### Tests

Tests use JUnit 5, Mockito (`@ExtendWith(MockitoExtension.class)`) and reactor-test. Tests mock the API clients and verify reactive chains with `StepVerifier` or `.block()`.

| Area | Tests |
|---|---|
| Sagas | `InvestmentSagaTest`, `InvestmentAssetUniverseSagaTest`, `InvestmentContentSagaTest` |
| Spring wiring | `InvestmentServiceConfigurationTest`, `InvestmentClientConfigTest`, `InvestmentWebClientConfigurationTest`, `InvestmentRestServiceApiConfigurationTest` |
| Services | Most services have a test, for example `InvestmentClientServiceTest`, `InvestmentPortfolioServiceTest`, `InvestmentPortfolioAllocationServiceTest`, `AsyncTaskServiceTest` |
| RestTemplate services | `InvestmentRestAssetUniverseServiceTest`, `InvestmentRestModelPortfolioServiceTest`, `InvestmentRestProductPortfolioServiceTest`, `InvestmentRestNewsContentServiceTest`, `InvestmentRestDocumentContentServiceTest` |
| Data | `InvestmentAssetDataTest`, `TranslationsSupportTest` |

## Design decisions

1. **Three separate sagas.** Asset universe, client and portfolio, and content concerns are decoupled. You can run asset setup on its own schedule without reprocessing clients.
2. **Async bulk price ingestion.** Prices use the bulk-create endpoints and `AsyncBulkGroupsApi`. The sagas wait for completion before the dependent steps (intraday prices, allocations).
3. **Two client strategies.** The reactive `WebClient` handles standard CRUD. A synchronous `RestTemplate` client handles multipart uploads that the generated reactive clients cannot send.
4. **Idempotent upserts.** Lookup, then patch or create, so any saga can be retried without duplicates.
5. **Concurrency limits.** Per-operation concurrency settings and a bounded connection pool keep the Investment service from returning 503 under load.
6. **Granular feature flags.** Each saga, and image ingestion for portfolios and assets, can be switched off independently.
7. **Best-effort money movements.** Deposit and withdrawal failures are logged and skipped, so one failing portfolio does not block the remaining steps.
