# Bootstrap Task

Bootstrap tasks are short-lived Spring Boot applications that load initial reference data into a Backbase platform: the root legal entity, job roles, administrators, product types and similar. They run once, write the data through the Stream sagas and exit. This page is for engineers who set up a new environment. It covers the available tasks, how to run them (jar, Docker image, Helm), and the `bootstrap.*` properties with a complete example.

For the ingestion model behind these tasks, see [Legal Entity Ingestion](Legal-Entity-Ingestion). For general settings such as service URLs and Identity integration, see [Configuration](Configuration).

## Available tasks

| Module | Application | What it loads | Property root |
|---|---|---|---|
| [legal-entity-bootstrap-task](https://github.com/Backbase/stream-services/tree/master/stream-legal-entity/legal-entity-bootstrap-task) | `SetupLegalEntityHierarchyTaskApplication` | Root legal entity hierarchy (`LegalEntitySaga`) | `bootstrap.legalEntity` |
| [product-catalog-task](https://github.com/Backbase/stream-services/tree/master/stream-product-catalog/product-catalog-task) | `SetupProductCatalogApplication` | Product catalog (`ProductCatalogService`) | `bootstrap.product-catalog` |
| [approvals-bootstrap-task](https://github.com/Backbase/stream-services/tree/master/stream-approvals/approvals-bootstrap-task) | `SetupApprovalsHierarchyTaskApplication` | Approvals (`ApprovalSaga`) | `bootstrap.approvals` (list) |
| [portfolio-bootstrap-task](https://github.com/Backbase/stream-services/tree/master/stream-portfolio/portfolio-bootstrap-task) | `SetupPortfolioHierarchyTaskApplication` | Wealth bundles (`PortfolioSaga`) | `bootstrap.wealthBundles` (list) |

All four share the same shape:

- They use the `stream-task-starter-parent` and Spring Cloud Task (`@EnableTask`).
- They start without a web server (`WebApplicationType.NONE`).
- A `CommandLineRunner` reads the `bootstrap.*` properties, runs the saga and then the process exits.
- They do no work unless the configuration is present. Configuration normally comes from Spring profiles.

```mermaid
flowchart LR
    A[Spring profile<br/>bootstrap.* properties] --> B[Bootstrap task<br/>CommandLineRunner]
    B --> C[Saga<br/>LegalEntitySaga / ApprovalSaga / ...]
    C --> D[Backbase services<br/>access-control, user-manager,<br/>arrangement-manager, identity]
    B --> E[Process exits]
```

## Run order

On a new environment, load the product catalog before the legal entity, because the legal entity example references product types (`productTypeExternalId`). The Helm example below does this with an init container.

1. `product-catalog-task`
2. `legal-entity-bootstrap-task`

## Legal entity bootstrap task

The task reads `bootstrap.legalEntity`, wraps it in a `LegalEntityTask` and runs `LegalEntitySaga.executeTask`. The saga creates the legal entity, its service agreement, job roles, administrators, users, subsidiaries and product groups, then returns. `bootstrap.legalEntity` is mandatory (`@NotNull`) and binding ignores invalid fields (`ignoreInvalidFields = true`), so a misspelled key is silently ignored. Check the log output after a run.

The module ships with two Spring profiles in its `application.yml`:

| Profile | Content |
|---|---|
| `moustache-bank` | Root bank, job roles (`Entitlements - Manager`, `Retail User - USA`) and an admin user. Sets `backbase.stream.legalentity.sink.useIdentityIntegration: true`. |
| `moustache-bank` and `moustache-bank-subsidiaries` | Adds a subsidiary bank and a customer (`Sara`) with product groups and accounts. |

Use these as a template. Replace the data with your own before using it outside a demo environment.

### Run the jar

```bash
mvn clean install -pl stream-legal-entity/legal-entity-bootstrap-task -am -Dmaven.test.skip=true

java -jar stream-legal-entity/legal-entity-bootstrap-task/target/legal-entity-bootstrap-task-*.jar \
  --spring.profiles.active=moustache-bank,moustache-bank-subsidiaries
```

The jar is built as an executable jar. The task needs reachable Backbase services and a token converter. The `mock` profile (`application-mock.yml`) points the service discovery entries at `http://localhost:10000`.

### Run as a Docker image

The `docker-image` Maven profile builds the image with Jib on a distroless Java base image. Add `local-client` to build into the local Docker daemon instead of pushing.

```bash
mvn clean package -Pdocker-image,local-client -Dmaven.test.skip=true \
  -pl stream-legal-entity/legal-entity-bootstrap-task -am \
  -Ddocker.repo.url=<registry-host>
```

The image name is `${docker.repo.url}/${docker.repo.project}/${project.artifactId}`. `docker.repo.project` defaults to `development`. Without `local-client`, Jib pushes the image to that registry, tagged with the project version and `latest`. Add `no-latest-tag` to skip the `latest` tag. Select the profile at runtime with `SPRING_PROFILES_ACTIVE` or `SPRING_PROFILES_INCLUDE`.

### Properties

`bootstrap.legalEntity` is a `LegalEntity` from the [Legal Entity API](https://github.com/Backbase/stream-services/blob/master/api/stream-legal-entity/openapi.yaml). The main properties are:

| Property | Type | Notes |
|---|---|---|
| `name` | string | Required. Display name. |
| `externalId` | string | Key used for lookups, so reruns update instead of duplicate. |
| `legalEntityType` | `BANK` or `CUSTOMER` | Required. |
| `realmName` | string | Identity realm the legal entity maps to. |
| `parentExternalId` | string | External ID of the parent legal entity. |
| `customerCategory` | enum | Optional customer category. |
| `activateSingleServiceAgreement` | boolean | Optional. |
| `referenceJobRoles` | list of job roles | See [Job roles](#job-roles). |
| `administrators` | list of users | See [Users](#users). |
| `users` | list of job profile users | See [Users](#users). |
| `subsidiaries` | list of legal entities | Same structure, nested to any depth. |
| `productGroups` | list of product groups | See [Product groups](#product-groups). |
| `masterServiceAgreement`, `customServiceAgreement` | service agreement | Optional. |
| `contacts`, `limit`, `additions` | various | Optional. See the OpenAPI schema. |

#### Job roles

`referenceJobRoles` is a list of `JobRole` objects.

| Property | Notes |
|---|---|
| `name` | Required. Referenced by `users[].referenceJobRoleNames`. |
| `description` | Required in the OpenAPI schema. |
| `functionGroups` | List of function groups. |
| `functionGroups[].name`, `.description`, `.type` | `type` is `DEFAULT`, `SYSTEM` or `TEMPLATE`. |
| `functionGroups[].functions[]` | Business functions: `functionId`, `functionCode`, `name`, `resourceName`, `resourceCode`, `privileges`. |
| `functions[].privileges[].privilege` | For example `view`, `create`, `edit`, `delete`, `approve`. Optional `supportsLimit` and `limit`. |

The OpenAPI schema marks `functionId`, `functionCode`, `name`, `resourceName`, `resourceCode` and `privileges` as required on a function. The shipped profiles set `functionId`, `name` and `privileges`, and add `functionCode` for some entries. Use the function ID and code from your Access Control installation.

#### Users

`administrators` is a list of `User` objects. `users` is a list of job profile users that pair a `user` with job roles.

| Property | Notes |
|---|---|
| `user.externalId` | Required. |
| `user.fullName` | Required when the user is created. |
| `user.identityLinkStrategy` | `CREATE_IN_IDENTITY`, `IMPORT_FROM_IDENTIY` (spelled as in the API) or `IDENTITY_AGNOSTIC` (default). |
| `user.emailAddress.address` | Email address. The API also lists `key` and `type` as required. |
| `user.mobileNumber.number` | Phone number. The API also lists `key` and `type` as required. |
| `user.locked`, `user.attributes`, `user.additionalRealmRoles`, `user.additionalGroups`, `user.userProfile` | Optional. |
| `referenceJobRoleNames` | Names from `referenceJobRoles`. |
| `jobRoleNameToCustomerAccessGroupNames` | Optional. Limits a job role to customer access groups. |

In `administrators`, the fields sit directly on the user (no `user:` wrapper). In `users`, they sit under `user:`. An entry in `users` can also refer to an administrator by `externalId` only.

#### Product groups

| Property | Notes |
|---|---|
| `name`, `description` | Name and description of the product group. |
| `productGroupType` | Default `ARRANGEMENTS`. |
| `users` | Job profile users that get access. Defaults to the legal entity's `users` when omitted. |
| `currentAccounts`, `savingAccounts`, `debitCards`, `creditCards`, `loans`, `termDeposits`, `investmentAccounts`, `investmentPortfolios`, `customProducts` | Arrangements by type. Note `savingAccounts` is spelled without the second "s". |
| `customDataGroupItems` | Optional. |

Common product keys: `externalId`, `name`, `productTypeExternalId`, `currency`, `externalTransferAllowed`, `BBAN`, `IBAN`, `bookedBalance` and `availableBalance` (each with `amount` and `currencyCode`). Savings accounts also take `accountInterestRate`, `termUnit` (`Daily`, `Weekly`, `Monthly`, `Quarterly`, `Yearly`) and `termNumber`.

`productTypeExternalId` must match a product type loaded by the [product catalog task](#product-catalog-task).

### Saga settings that affect the task

These are read by `LegalEntitySaga`, not by the bootstrap class. Prefix: `backbase.stream.legalentity.sink`.

| Property | Default | Effect |
|---|---|---|
| `useIdentityIntegration` | `true` | Create and link users in Identity. Set to `false` if no Identity integration is installed. |
| `userProfileEnabled` | `false` | Ingest the user profile. |
| `serviceAgreementUpdateEnabled` | `false` | Update an existing service agreement. |
| `serviceAgreementPurposes` | none | Set of service agreement purposes. |

### Example

This example is based on the `moustache-bank` profiles. It uses only keys that exist in the current model.

```yaml
backbase:
  stream:
    legalentity:
      sink:
        useIdentityIntegration: true

bootstrap:
  legalEntity:
    name: "Moustache Bank"
    realmName: "backbase"
    externalId: "moustache-bank"
    legalEntityType: "BANK"
    referenceJobRoles:
      - name: "Entitlements - Manager"
        description: "Full Entitlements administration."
        functionGroups:
          - name: "Manage Entitlements"
            functions:
              - functionId: "1019"
                name: "Manage Data Groups"
                functionCode: "manage.data.groups"
                privileges:
                  - privilege: "view"
                  - privilege: "create"
                  - privilege: "edit"
                  - privilege: "delete"
                  - privilege: "approve"
              - functionId: "1020"
                name: "Manage Function Groups"
                functionCode: "manage.function.groups"
                privileges:
                  - privilege: "view"
                  - privilege: "create"
                  - privilege: "edit"
                  - privilege: "delete"
                  - privilege: "approve"
      - name: "Retail User - USA"
        description: "Retail User Permissions for USA"
        functionGroups:
          - name: "Products, payments, txn, contacts"
            functions:
              - functionId: "1006"
                name: "Product Summary"
                functionCode: "product.summary"
                privileges:
                  - privilege: "view"
              - functionId: "1003"
                name: "Transactions"
                functionCode: "transactions"
                privileges:
                  - privilege: "view"
                  - privilege: "edit"
              - functionId: "1017"
                name: "US Domestic Wire"
                functionCode: "us.domestic.wire"
                privileges:
                  - privilege: "view"
                  - privilege: "create"
              - functionId: "1018"
                name: "US Foreign Wire"
                functionCode: "us.foreign.wire"
                privileges:
                  - privilege: "view"
                  - privilege: "create"
              - functionId: "1005"
                name: "Contacts"
                functionCode: "contacts"
                privileges:
                  - privilege: "view"
                  - privilege: "create"
                  - privilege: "edit"
                  - privilege: "delete"
    administrators:
      - externalId: "admin"
        fullName: "Backbase Root Admin"
        identityLinkStrategy: "CREATE_IN_IDENTITY"
        emailAddress:
          address: "bbadmin@email.com"
        mobileNumber:
          number: "1234567890"
    users:
      - user:
          externalId: "admin"
          identityLinkStrategy: "CREATE_IN_IDENTITY"
        referenceJobRoleNames:
          - "Entitlements - Manager"
    subsidiaries:
      - name: "Moustache Bank USA"
        realmName: "backbase"
        externalId: "moustache-bank-usa"
        legalEntityType: "BANK"
        subsidiaries:
          - name: "Sara"
            realmName: "backbase"
            externalId: "sara"
            legalEntityType: "CUSTOMER"
            administrators:
              - externalId: "sara"
                fullName: "Sara Jones"
                identityLinkStrategy: "CREATE_IN_IDENTITY"
                emailAddress:
                  address: "sara@email.com"
                mobileNumber:
                  number: "1234567890"
            users:
              - user:
                  externalId: "sara"
                  identityLinkStrategy: "CREATE_IN_IDENTITY"
                referenceJobRoleNames:
                  - "Retail User - USA"
            productGroups:
              - name: "sara-arrangements"
                description: "Product group containing user arrangements"
                currentAccounts:
                  - externalId: "021000021"
                    BBAN: "021000021"
                    name: "Sara's Current Account 1"
                    productTypeExternalId: "current-account"
                    currency: "USD"
                    externalTransferAllowed: true
                    availableBalance:
                      currencyCode: "USD"
                      amount: 1055.5
                    bookedBalance:
                      currencyCode: "USD"
                      amount: 1055.5
                savingAccounts:
                  - externalId: "021000022"
                    BBAN: "021000022"
                    name: "Sara's Savings Account 1"
                    productTypeExternalId: "savings-account"
                    currency: "USD"
                    externalTransferAllowed: false
                    availableBalance:
                      currencyCode: "USD"
                      amount: 3820.2
                    bookedBalance:
                      currencyCode: "USD"
                      amount: 3820.2
                    accountInterestRate: 0.05
                    termUnit: "Quarterly"
                  - externalId: "021000023"
                    BBAN: "021000023"
                    name: "Sara's Savings Account 2"
                    productTypeExternalId: "savings-account"
                    currency: "USD"
                    externalTransferAllowed: false
                    availableBalance:
                      currencyCode: "USD"
                      amount: 155.5
                    bookedBalance:
                      currencyCode: "USD"
                      amount: 155.5
                    accountInterestRate: 0.05
                    termUnit: "Quarterly"
```

## Product catalog task

`product-catalog-task` loads product types so that arrangements can reference them. It reads `bootstrap.product-catalog` (a `ProductCatalog`) and calls `ProductCatalogService.setupProductCatalog`. The property is mandatory (`@NotNull`).

| Property | Notes |
|---|---|
| `productKinds` | Optional list of custom product kinds. |
| `productTypes` | List of product types. |
| `productStates` | Optional list of product states. |
| `productTypes[].productKindName` | Label of the product kind. |
| `productTypes[].externalProductKindId` | ID of the kind. |
| `productTypes[].productTypeName` | Product type name. |
| `productTypes[].typeName` | Label of the type. |
| `productTypes[].externalProductId` | Unique product ID. |
| `productTypes[].externalProductTypeId`, `externalId`, `externalTypeId` | External references. |
| `productTypes[].insuredStatus` | `yes`, `no` or `n/a`. |
| `productTypes[].translations`, `additions` | Optional. |

The `moustache-bank` profile in this module defines two product types:

```yaml
bootstrap:
  product-catalog:
    productTypes:
      - productKindName: "currentAccount"
        productTypeName: "current-account"
        typeName: "Current Account"
        externalProductKindId: "kind1"
        externalProductId: "current-account"
      - productKindName: "savingsAccount"
        productTypeName: "savings-account"
        typeName: "Savings Accounts"
        externalProductKindId: "kind2"
        externalProductId: "savings-account"
```

## Approvals and portfolio tasks

| Task | Property | Behaviour |
|---|---|---|
| `approvals-bootstrap-task` | `bootstrap.approvals` (required list of `Approval`) | Runs `ApprovalSaga` for each entry. See its [readme](https://github.com/Backbase/stream-services/blob/master/stream-approvals/approvals-bootstrap-task/readme.md). |
| `portfolio-bootstrap-task` | `bootstrap.wealthBundles` (list of `WealthBundle`) | Runs `PortfolioSaga` for each entry. An empty list does nothing. |

Neither module ships sample data. Supply it through your own profile or an external config file.

## Bootstrap inside composition services

Two composition services can bootstrap data on startup instead of running a separate task. Both beans implement `ApplicationRunner` and are active only when `bootstrap.enabled` is set. The default in the shipped `application.yml` files is `false`.

| Class | Service | Reads | Behaviour |
|---|---|---|---|
| `RootLegalEntityBootstrapTask` | [legal-entity-composition-service](https://github.com/Backbase/stream-services/tree/master/stream-compositions/services/legal-entity-composition-service) | `bootstrap.legalEntity` | Runs `LegalEntitySaga` and logs the internal ID of the root legal entity. Logs a warning and skips if the property is empty. |
| `ProductCatalogBootstrapTask` | [product-catalog-composition-service](https://github.com/Backbase/stream-services/tree/master/stream-compositions/services/product-catalog-composition-service) | `bootstrap.product-catalog` | Runs `ReactiveProductCatalogService.setupProductCatalog`. Logs a warning and skips if the property is empty. |

Both use `@ConditionalOnProperty(name = "bootstrap.enabled")`, so they run only when the property is set to a value other than `false`. If the property is missing, neither runs. The `local` profile of the product catalog composition service sets `bootstrap.enabled: true`. The same keys under `bootstrap.legalEntity` and `bootstrap.product-catalog` apply as in the standalone tasks. See [Stream Compositions](Stream-Compositions) for the services themselves.

Both runners subscribe asynchronously and do not stop the service on failure. `RootLegalEntityBootstrapTask` logs the error. Check the service logs after startup.

## Run on Kubernetes with Helm

The chart in [helm/stream-bootstrap-task](https://github.com/Backbase/stream-services/tree/master/helm/stream-bootstrap-task) creates a Kubernetes `Job` that runs one bootstrap image. Use it for any of the tasks above. Chart `2.0.1` has `appVersion` `4.0.0`.

### What the chart creates

- A `Job` with one container, `stream-bootstrap-task-job`.
- Optional init containers that wait for dependent services. Each entry in `dependencies` becomes a `<serviceName>-health-check` container that polls the service with `curl` until the response contains the health indicator.
- Optional extra init containers from `initContainers`, for example to run the product catalog task first.
- Optionally, a `ConfigMap` built from `customFiles` and mounted at `customFilesPath`.

### Values

| Value | Default | Description |
|---|---|---|
| `image.registry` | `repo.backbase.com/backbase-stream-images` | Image registry. |
| `image.repository` | empty | Required. For example `legal-entity-bootstrap-task`. |
| `image.tag` | `4.0.0` | Image tag. |
| `image.pullPolicy` | `Always` | Image pull policy. |
| `image.restartPolicy` | `OnFailure` | Pod restart policy. |
| `imagePullSecrets` | `[]` | Pull secrets. |
| `backoffLimit` | `1` | Job retries. |
| `dependencies` | `[]` | Services to wait for. Each entry takes `serviceName` and optional `image` (default `alpine/curl`), `protocol` (`http`), `port` (`8080`), `path` (`/actuator/health/readiness`), `healthIndicator` (`UP`) and `timeout` (`5`). |
| `initContainers` | `[]` | Extra init containers, passed through as written. |
| `resources.limits` | `cpu: 500m`, `memory: 2048Mi` | Resource limits. |
| `resources.requests` | `cpu: 125m`, `memory: 256Mi` | Resource requests. |
| `env` | `JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70.0 -Dspring.cloud.config.enabled=false"` | Environment variables as a key/value map. |
| `customFiles` | `{}` | Map of file name to content. Mounted under `customFilesPath`. Prefer environment variables when possible. |
| `customFilesPath` | `/home/nonroot/customfiles/` | Mount directory for custom files. |

### Example

This `helmfile` release runs the legal entity task after the product catalog task. The init container uses its own `SPRING_PROFILES_INCLUDE`.

```yaml
releases:
  - name: stream-legal-entity-bootstrap
    chart: oci://repo.backbase.com/backbase-stream-images/stream-bootstrap-task
    version: 2.0.1
    values:
      - image:
          repository: legal-entity-bootstrap-task
          tag: 4.0.0
          pullPolicy: IfNotPresent
        dependencies:
          - serviceName: token-converter
          - serviceName: access-control
          - serviceName: user-manager
          - serviceName: arrangement-manager
          - serviceName: identity-integration-service
          - serviceName: backbase-identity
            path: /auth/realms/backbase/.well-known/openid-configuration
            healthIndicator: backbase
        initContainers:
          - name: init-product-catalog
            image: repo.backbase.com/backbase-stream-images/product-catalog-task:4.0.0
            env:
              - name: SPRING_PROFILES_INCLUDE
                value: moustache-bank
        env:
          SPRING_PROFILES_INCLUDE: moustache-bank,moustache-bank-subsidiaries
```

To supply your own data, put a Spring config file in `customFiles` and point Spring at it, or use any other Spring Boot configuration source. The chart does not set `SPRING_CONFIG_ADDITIONAL_LOCATION` for you. Add it to `env` if you use `customFiles`.

### Publish the chart

Chart deployment is manual. See the [helm README](https://github.com/Backbase/stream-services/blob/master/helm/README.md):

```bash
helm package stream-bootstrap-task
helm registry login repo.backbase.com
helm push stream-bootstrap-task-<NEW VERSION>.tgz oci://repo.backbase.com/backbase-stream-images
```

## Related pages

- [Legal Entity Ingestion](Legal-Entity-Ingestion)
- [Product Ingestion](Product-Ingestion)
- [Configuration](Configuration)
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
