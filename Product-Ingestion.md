# Product Ingestion

This page explains how Stream ingests products (called arrangements in DBS), data groups and user permissions, and how it loads the product catalog (product kinds and product types). It is for developers who run, configure or extend the product sagas. For the parent flow, see [Legal Entity Ingestion](Legal-Entity-Ingestion). For the deployable services that wrap these sagas, see [Stream Compositions](Stream-Compositions).

## Modules

| Module | Purpose |
|---|---|
| [`stream-product/product-core`](https://github.com/Backbase/stream-services/tree/master/stream-product/product-core) | `ArrangementService` (arrangement API calls), `ProductMapper` (MapStruct), task classes (`ProductGroupTask`, `BatchProductGroupTask`, `BatchProductIngestionMode`), `StreamUtils` |
| [`stream-product/product-ingestion-saga`](https://github.com/Backbase/stream-services/tree/master/stream-product/product-ingestion-saga) | `ProductIngestionSaga`, `BatchProductIngestionSaga`, `ProductIngestionSagaConfiguration` and its properties |
| [`stream-product-catalog/product-catalog-core`](https://github.com/Backbase/stream-services/tree/master/stream-product-catalog/product-catalog-core) | `ReactiveProductCatalogService` and its blocking wrapper `ProductCatalogService` |
| [`stream-product-catalog/product-catalog-task`](https://github.com/Backbase/stream-services/tree/master/stream-product-catalog/product-catalog-task) | Spring Cloud Task that loads a catalog from `bootstrap.product-catalog` properties |
| [`stream-product-catalog/product-catalog-http`](https://github.com/Backbase/stream-services/tree/master/stream-product-catalog/product-catalog-http) | REST service that reads and sets up the catalog |

The access control calls (data groups, function groups, permissions) live in `AccessGroupService` in [`stream-access-control`](https://github.com/Backbase/stream-services/tree/master/stream-access-control/access-control-core). The product sagas call it.

## Input model

Both sagas take a product group from the legal entity model (spec: [`api/stream-legal-entity/openapi.yaml`](https://github.com/Backbase/stream-services/blob/master/api/stream-legal-entity/openapi.yaml)).

| Model | Wrapped by | Content |
|---|---|---|
| `ProductGroup` | `ProductGroupTask` | One product group plus its `serviceAgreement` |
| `BatchProductGroup` | `BatchProductGroupTask` | One `serviceAgreement` and a list of `BaseProductGroup` |

A product group (`BaseProductGroup`) holds these fields:

| Field | Notes |
|---|---|
| `name`, `description` | `name` identifies the data group |
| `productGroupType` | Data group type. Values: `ARRANGEMENTS`, `JOURNEYS`, `REPOSITORIES`, `CUSTOMERS`, `CUSTOM`, `TASK_INSTANCE`, `TASK_DEFINITION`, `CASE_DEFINITION`, `CASE_INSTANCE`, `PROCESS_DEFINITION`, `PROCESS_INSTANCE`. The saga sets `ARRANGEMENTS` when the type is missing and the group contains products |
| `users` | List of `JobProfileUser`: the user, a legal entity reference, and function groups |
| `customDataGroupItems` | Data group items that are not arrangements. Require `productGroupType` |
| Product lists | See [Product kinds](#product-kinds) |

### Product kinds

Each list below maps to an arrangement through `ProductMapper`.

| Field on the group | Java type |
|---|---|
| `currentAccounts` | `CurrentAccount` |
| `savingAccounts` | `SavingsAccount` |
| `debitCards` | `DebitCard` |
| `creditCards` | `CreditCard` |
| `loans` | `Loan` |
| `termDeposits` | `TermDeposit` |
| `investmentAccounts` | `InvestmentAccount` |
| `investmentPortfolios` | `Product` |
| `customProducts` | `Product` |

`StreamUtils.getAllProducts()` flattens all nine lists. The sagas use it for validation, ID collection and data group updates.

## ProductIngestionSaga and BatchProductIngestionSaga

`BatchProductIngestionSaga` extends `ProductIngestionSaga`. Both are beans in `ProductIngestionSagaConfiguration`.

| | `ProductIngestionSaga` | `BatchProductIngestionSaga` |
|---|---|---|
| Task | `ProductGroupTask` (one group) | `BatchProductGroupTask` (many groups, one service agreement) |
| Arrangement calls | One lookup and one create or update call per arrangement | `postBatchUpsertArrangements`, 50 arrangements per call |
| Data groups | Finds a group by name and updates it, or creates it | Loads all data groups of the service agreement once, creates missing ones, adds or removes items in one batch call |
| Permissions | One `putUserPermissions` call per user | Builds a user to function group to data group map. Calls the batch update API in partitions of 1000 users |
| Ingestion mode | None. Upsert only | `UPSERT` or `REPLACE` per resource ([see below](#ingestion-modes)) |
| Loans | Not handled in `process` | Calls `LoansSaga` for loans in the groups |
| Subscriptions | Not handled | Adds arrangement subscriptions |
| Batch response validation | None | Yes, see [Atomic batch response validation](#atomic-batch-response-validation) |

### Which saga is used

Production code uses only `BatchProductIngestionSaga`:

* `LegalEntitySaga` and `ServiceAgreementSagaV2` take a `BatchProductIngestionSaga` in their constructor and call `process(ProductGroupTask)` for each product group. `LegalEntitySagaConfiguration` injects the bean. No property switches between the two sagas.
* The product composition service builds a `BatchProductGroupTask` and calls `BatchProductIngestionSaga.process` with the mode from its configuration.
* `BatchProductIngestionSaga.process(ProductGroupTask)` wraps the single group in a `BatchProductGroupTask`, runs the batch flow with the default `UPSERT` mode, and copies the task history back to the original task.

`ProductIngestionSaga` stays available as a bean. Use it only if you call it directly from your own code.

## Steps

### BatchProductIngestionSaga

`process(BatchProductGroupTask)` runs these steps in order. Each step receives and returns the task.

```mermaid
flowchart TD
    A[BatchProductGroupTask] --> B[validateBatchProductGroup]
    B --> C[upsertArrangementsBatch]
    C --> D[setupProductGroupsBatch]
    D --> E[setupBusinessFunctionsAndPermissionsBatch]
    E --> F[setupLoans]
    F --> G[setupSubscriptions]
    G --> H[Task returned]
    B -. rejected .-> X[StreamTaskException]
    C --> C1{arrangements mode = REPLACE?}
    C1 -- yes --> C2[Delete arrangements of the service agreement not in the request]
    C1 -- no --> D
    C2 --> D
```

| Step | What it does |
|---|---|
| `validateBatchProductGroup` | Rejects the task when the group list is empty, when a group has no `users`, or when a group has `customDataGroupItems` but no `productGroupType`. Sets `productGroupType` to `ARRANGEMENTS` when the group has products and no type |
| `upsertArrangementsBatch` | Maps all products of all groups to `ArrangementPost` and adds the legal entities of the group users to each one. Removes duplicates, sorts by `parentExternalId` (parents first), and sends batches of 50 to the batch upsert API. Writes the returned arrangement IDs into the products. In `REPLACE` mode, deletes arrangements of the service agreement that the request did not return |
| `setupProductGroupsBatch` | Loads the existing data groups of the service agreement and sets `internalId` on the matching ones. Creates the missing data groups. Then calls `updateExistingDataGroupsBatch` to add or remove items |
| `setupBusinessFunctionsAndPermissionsBatch` | Collects the function groups of all users, creates or updates them on the service agreement, upserts the users, and assigns permissions in batch |
| `setupLoans` | Collects loans from all groups. If any exist, calls `LoansSaga.executeTask` |
| `setupSubscriptions` | For each product, calls `ArrangementService.addSubscriptionForArrangement` with the identifiers in `product.getSubscriptions()`. Failures are logged and skipped |

### ProductIngestionSaga

`process(ProductGroupTask)` runs these steps.

```mermaid
flowchart TD
    A[ProductGroupTask] --> B[validateProductGroup]
    B --> C[upsertArrangements]
    C --> D["AccessGroupService.setupProductGroups"]
    D --> E[setupBusinessFunctionsAndPermissions]
    E --> F[Task returned]
    C --> C1[Per product kind: sort, then lookup by external ID]
    C1 --> C2{Exists in DBS?}
    C2 -- yes --> C3[PUT arrangement]
    C2 -- no --> C4[POST arrangement]
```

## Arrangement upsert

### Single upsert (`ProductIngestionSaga`)

1. `ArrangementService.getArrangementInternalId` searches arrangements by external ID.
2. If found, `updateArrangement` sends a `PUT` with an `ArrangementPutItem`. Null `debitCards` become an empty list.
3. If not found, `createArrangement` sends a `POST` with the `ArrangementPost`.
4. Products are sorted by `parentExternalId` (nulls first) so a parent exists before its children.
5. Failures raise `ArrangementUpdateException` or `ArrangementCreationException`. The saga records them in the task history and wraps them in a `StreamTaskException`.

### Batch upsert (`BatchProductIngestionSaga`)

`ArrangementService.upsertBatchArrangements` calls the integration API `postBatchUpsertArrangements`. DBS decides per item whether to create or update. If any item has a status other than `HTTP_STATUS_OK`, the method raises an `IllegalStateException` with the external ID and error list, and the whole saga fails. A `WebClientResponseException` becomes an `ArrangementUpdateException`. The message lists the product name and the last four characters of its BBAN or external ID.

The saga removes duplicate items before the call. Two items are the same when external ID, legal entity external IDs, product type external ID, state external ID and `additions` are all equal.

## Data groups

* The batch saga matches the groups in the request to existing DBS data groups with `AccessGroupService.isEquals`.
* A group that does not exist is created with `createArrangementDataAccessGroup`.
* For existing groups, `updateExistingDataGroupsBatch` compares the group items with the arrangement IDs in the request. It sends `ADD` and `REMOVE` actions to the data group integration API. If nothing changed, it logs `All Product Groups are up to date.`
* In `DataGroupsMode.REPLACE`, arrangements already in the existing groups are also checked. Items missing from the request are removed from the group.
* The single saga calls `AccessGroupService.setupProductGroups`. It finds a group of the same type on the service agreement by name and updates it with the arrangement IDs, or creates it.

## Function groups and permissions

1. Each `JobProfileUser` can carry `businessFunctionGroups` and `referenceJobRoleNames`. The saga resolves each reference job role name against the function groups of the service agreement (`getFunctionGroupsForServiceAgreement`) and adds them to the user.
2. `AccessGroupService.setupFunctionGroups` creates the function groups that do not exist on the service agreement and updates the ones that do.
3. `processUser` upserts the user. If `backbase.stream.product.sink.identity-enabled` is `true` and the user's `identityLinkStrategy` is not `IDENTITY_AGNOSTIC`, it also creates or imports the identity user. Otherwise it only upserts the DBS user.
4. The saga builds the assignment for each user and function group. The data groups in it are the groups whose users list contains that function group.
5. `AccessGroupService.assignPermissionsBatch` sends the permissions:
   * `FunctionGroupsMode.REPLACE`: the request replaces the permissions of the users.
   * `FunctionGroupsMode.UPSERT`: the service reads the current permissions of each user, drops system function groups (they cannot be changed), and merges the requested data groups into them.
   * The result goes to the batch update API in partitions of 1000 users.

## Ingestion modes

`BatchProductIngestionMode` holds one mode for each of three resources. Each mode is `UPSERT` or `REPLACE`.

| Resource | `REPLACE` effect |
|---|---|
| Function groups (`functionGroupsMode`) | Requested permissions replace the assigned permissions of the users |
| Data groups (`dataGroupIngestionMode`) | Items not in the request are removed from the data groups |
| Arrangements (`arrangementsMode`) | Arrangements of the service agreement not in the request are deleted from DBS |

Presets: `BatchProductIngestionMode.UPSERT` and `BatchProductIngestionMode.REPLACE` set all three modes. `BatchProductGroupTask` uses `UPSERT` unless you pass another mode to the constructor.

`REPLACE` for arrangements deletes data. Use it only when the request holds the full state of the service agreement.

The legal entity and product composition services read the mode from properties:

| Property | Default |
|---|---|
| `backbase.stream.compositions.product.ingestion-mode.function-groups` | `UPSERT` |
| `backbase.stream.compositions.product.ingestion-mode.data-groups` | `UPSERT` |
| `backbase.stream.compositions.product.ingestion-mode.arrangements` | `UPSERT` |

The legal entity composition service has the same three keys under `backbase.stream.compositions.legal-entity.ingestion-mode`.

## Atomic batch response validation

DBS batch APIs return one status per item. `BatchResponseUtils.checkBatchResponseItem` inspects each item. If the status is not 2xx, it either fails or logs, depending on a property:

| Property | Default | Effect |
|---|---|---|
| `backbase.stream.dbs.batch.validate-atomic-response` | `true` | `true`: a failed item throws a `WebClientResponseException` with the status, operation, resource ID and errors, and the saga fails. `false`: Stream logs `Inconsistent batch response item` at error level and continues |

`AccessGroupService` and `LegalEntityService` use it for these operations: `Permissions Update`, `Product Groups Update`, `Function Group Removal`, `Delete Admin` and `Remove Legal Entity`. The bean is defined in `AccessControlConfiguration`. Set the property to `false` only if you accept partial success in a batch.

The arrangement batch upsert has its own check in `ArrangementService.upsertBatchArrangements`. It always fails on a non-OK item and ignores this property.

## Configuration

### Product saga

Class: `ProductIngestionSagaConfigurationProperties`, prefix `backbase.stream.product.sink`.

| Property | Type | Default | Description |
|---|---|---|---|
| `backbase.stream.product.sink.identity-enabled` | boolean | `false` | Create or import users in the identity provider during permission setup |
| `backbase.stream.product.sink.unit-of-work-executors` | int | `1` | Declared on the class. The product sagas do not read it |
| `backbase.stream.product.sink.task-executors` | int | `3` | Declared on the class. The product sagas do not read it |

### Other properties that affect product ingestion

| Property | Default | Description |
|---|---|---|
| `backbase.stream.dbs.batch.validate-atomic-response` | `true` | See [Atomic batch response validation](#atomic-batch-response-validation) |
| `backbase.stream.compositions.product.ingestion-mode.*` | `UPSERT` | See [Ingestion modes](#ingestion-modes) |
| `backbase.stream.compositions.legal-entity.ingestion-mode.*` | `UPSERT` | Same keys, used by the legal entity composition service |

DBS client URLs and credentials are covered in [Configuration](Configuration).

### Product catalog task

Class: `ProductCatalogConfigurationProperties`, prefix `bootstrap`. The property is required.

| Property | Type | Description |
|---|---|---|
| `bootstrap.product-catalog.productTypes[]` | list of `ProductType` | Product types to create. The example profile sets `externalProductId`, `externalProductKindId`, `productKindName`, `productTypeName` and `typeName` |

## Product catalog ingestion

The catalog holds product kinds and product types in DBS. Every arrangement refers to a product type, and every product type refers to a product kind. Load the catalog before you ingest arrangements.

* **Product kinds** group product types (Current Account, Savings Account and so on). The API spec lists these Backbase kinds: `Current Account`, `Credit Card`, `Debit Card`, `Loan`, `Savings Account`, `Investment Account`, `Term Deposit`, `Custom`. You can also define a custom kind with `externalKindId`, `kindName` and `kindUri`. Stream reads kinds with `getProductKinds` and never creates them. The code comment says kinds are static and managed through a YAML settings file.
* **Product types** are created and updated through the DBS products API.

`ReactiveProductCatalogService` offers these methods:

| Method | Behaviour |
|---|---|
| `getProductCatalog()` | Reads all product kinds and product types from DBS |
| `setupProductCatalog(catalog)` | Creates the product types whose `externalProductId` does not exist yet. Existing types are not changed |
| `updateExistingProductCatalog(catalog)` | Updates (`PUT`) the types that already exist |
| `upsertProductCatalog(catalog)` | Runs update, then setup |
| `getProductTypeByExternalId(id)` | Returns one product type or empty when it is not found |
| `createProductType`, `updateProductType` | Single product type calls |

When a product type has no embedded `productKind`, the service finds the kind by `externalProductKindId`. It fails with a `NullPointerException` if no kind matches.

`ProductCatalogService` is the blocking wrapper. It calls `.block()`, so use it only in tasks and tests.

### Run as a task

`product-catalog-task` is a Spring Cloud Task (`SetupProductCatalogApplication`, no web server). A `CommandLineRunner` reads `bootstrap.product-catalog` and calls `setupProductCatalog`. The module ships a `moustache-bank` profile that creates two types as an example:

```yaml
bootstrap:
  product-catalog:
    productTypes:
      - productKindName: "currentAccount"
        productTypeName: "current-account"
        typeName: "Current Account"
        externalProductKindId: "kind1"
        externalProductId: "current-account"
```

Copy this layout and set your own kinds and types. See also [Bootstrap Task](Bootstrap-Task).

### Run as a REST service

`product-catalog-http` exposes the catalog (spec: [`api/stream-product-catalog/openapi.yaml`](https://github.com/Backbase/stream-services/blob/master/api/stream-product-catalog/openapi.yaml)):

| Method | Path | Behaviour |
|---|---|---|
| `GET` | `/product-catalog` | Returns the catalog from DBS |
| `POST` | `/product-catalog` | Calls `setupProductCatalog` and returns the catalog |

The module readme lists `backbase.stream.dbs.account-presentation-base-url` and the `DBS_CLIENT_ID`, `DBS_CLIENT_SECRET` and `DBS_TOKEN_URI` environment variables as required.

For the composition-level catalog service (`product-catalog-composition-service`, with pull and push event handlers), see [Stream Compositions](Stream-Compositions).

## Errors and task history

Both sagas record each step on the task with `info`, `warn` or `error`. Validation failures use the status `rejected` and stop the task with a `StreamTaskException`. Arrangement failures use the status `failed`. To read the history of a failed run, see [Troubleshooting](Troubleshooting).

## Related pages

* [Legal Entity Ingestion](Legal-Entity-Ingestion): the saga that calls the batch product saga for each product group
* [Stream Compositions](Stream-Compositions): product and product catalog composition services
* [Ingestion Sagas](Sagas): the saga and task pattern
* [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans): `LoansSaga`, called by the batch saga
