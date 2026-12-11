# Legal Entity Ingestion

This page describes how Stream onboards customers and banks into Backbase DBS. It covers the `stream-legal-entity` modules and the supporting modules they call: `stream-access-control`, `stream-customer-profile`, `stream-audiences` and `stream-plan-manager`. It is for engineers who ingest legal entities, run the bootstrap task or extend the sagas. For the general saga pattern, read [Ingestion Sagas](Sagas) first. For shared settings, see [Configuration](Configuration).

## Modules

| Module | Purpose |
|---|---|
| [`stream-legal-entity/legal-entity-core`](https://github.com/Backbase/stream-services/tree/master/stream-legal-entity/legal-entity-core) | The sagas, tasks, unit-of-work executors and `LegalEntitySagaConfigurationProperties`. |
| [`stream-legal-entity/legal-entity-http`](https://github.com/Backbase/stream-services/tree/master/stream-legal-entity/legal-entity-http) | Spring WebFlux service that exposes `LegalEntitySaga` and `UpdatedServiceAgreementSaga` over REST. |
| [`stream-legal-entity/legal-entity-bootstrap-task`](https://github.com/Backbase/stream-services/tree/master/stream-legal-entity/legal-entity-bootstrap-task) | Spring Cloud Task that ingests one legal entity hierarchy from configuration. See [Bootstrap Task](Bootstrap-Task). |
| [`stream-access-control`](https://github.com/Backbase/stream-services/tree/master/stream-access-control) | `LegalEntityService`, `UserService`, `AccessGroupService`, `CustomerAccessGroupService`, `FunctionGroupUtils`. Wraps the Access Control, User Manager, Identity and User Profile clients. |
| [`stream-customer-profile`](https://github.com/Backbase/stream-services/tree/master/stream-customer-profile) | `CustomerProfileService`: upserts parties in Customer Profile. |
| [`stream-audiences`](https://github.com/Backbase/stream-services/tree/master/stream-audiences) | `UserKindSegmentationSaga`: reports onboarded customers to Audiences. |
| [`stream-plan-manager`](https://github.com/Backbase/stream-services/tree/master/stream-plan-manager) | `PlansService`: assigns plans to users. |
| [`stream-models/legal-entity-model`](https://github.com/Backbase/stream-services/tree/master/stream-models/legal-entity-model) | Java model generated from [`api/stream-legal-entity/openapi.yaml`](https://github.com/Backbase/stream-services/blob/master/api/stream-legal-entity/openapi.yaml). Edit the YAML, not the generated classes. |

Products, arrangements and data groups are not created here. `LegalEntitySaga` hands product groups to `BatchProductIngestionSaga`. See [Product Ingestion](Product-Ingestion). Limits and contacts use `LimitsSaga` and `ContactsSaga`. See [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans).

## Sagas at a glance

| Saga | Task | Input model | Use it for |
|---|---|---|---|
| `LegalEntitySaga` | `LegalEntityTask` | `LegalEntity` (V1) | Full onboarding in one call: legal entity, users, service agreement, job roles, permissions, limits, products, contacts and subsidiaries. Used by the HTTP service and the bootstrap task. |
| `LegalEntitySagaV2` | `LegalEntityTaskV2` | `LegalEntityV2` | Legal entity, users and parties only. Service agreements are ingested separately. Adds customer access groups. |
| `ServiceAgreementSagaV2` | `ServiceAgreementTaskV2` | `ServiceAgreementV2` | Service agreement, job roles, job profile users, limits, products, contacts, plans and customer access groups. |
| `UpdatedServiceAgreementSaga` | `UpdatedServiceAgreementTask` | `UpdatedServiceAgreement` | Change users, admins, products and permissions of an existing service agreement. |
| `CustomerAccessGroupSaga` | `CustomerAccessGroupTask` | `CustomerAccessGroupItem` | Create or update customer access groups (CAGs). Also assigns CAGs to legal entities and job roles for the V2 sagas. |
| `UserKindSegmentationSaga` | `UserKindSegmentationTask` | `CustomerOnboardedRequest` | Tell Audiences that a user is a retail or SME customer. Called by both legal entity sagas. |

`LegalEntitySaga`, `LegalEntitySagaV2` and `ServiceAgreementSagaV2` are registered in [`LegalEntitySagaConfiguration`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/configuration/LegalEntitySagaConfiguration.java). `UpdatedServiceAgreementSaga` is registered in [`UpdatedServiceAgreementSagaConfiguration`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/configuration/UpdatedServiceAgreementSagaConfiguration.java). The V2 sagas and `CustomerAccessGroupSaga` are not exposed by `legal-entity-http`. Use them as a library from your own service.

## Key model concepts

The ingestion model aggregates everything needed to onboard one customer. It differs from the DBS APIs: you use external IDs, and Stream resolves the internal IDs.

| Concept | Meaning |
|---|---|
| Legal entity | A bank or a customer. `legalEntityType` is `CUSTOMER` or `BANK`. Identified by `externalId`. Stream sets `internalId` after upsert. |
| Subsidiaries | Child legal entities in `subsidiaries`. Stream sets `parentExternalId` on each child and ingests it with the same saga, after the parent. The nesting can be as deep as you need. |
| Realm | `realmName` links the legal entity to an Identity realm. Stream creates the realm if it does not exist. |
| Customer category | `customerCategory`: `RETAIL` or `BUSINESS`. Drives audience segmentation. |
| Administrators | `administrators`: users who administer the master service agreement. Stream creates them before the service agreement. They get no permissions unless you also list them under `users` with job roles. |
| Users | V1: `users` is a list of `JobProfileUser`. Each holds a `user`, optional `referenceJobRoleNames`, inline `businessFunctionGroups`, `contacts` and optional `planName`. V2: `LegalEntityV2.users` is a plain list of `User`. Job profile users sit on `ServiceAgreementV2.jobProfileUsers`. |
| Identity link strategy | `User.identityLinkStrategy`. See [Identity link strategy](#identity-link-strategy). |
| User profile | `User.userProfile`: written to User Profile Manager only when `user-profile-enabled` is `true`. |
| Parties | `parties`: customer profile parties, upserted through Customer Profile. |
| Service agreement | The contract that links legal entities, users and data. A legal entity has one master service agreement (`masterServiceAgreement`). Use `customServiceAgreement` (V1) for a non-master agreement. Stream picks one as the active agreement for all later steps. |
| Participants | `LegalEntityParticipant` on a service agreement: `externalId`, `sharingUsers`, `sharingAccounts`, `admins`, `users`, optional `limit` and `action` (`ADD` or `REMOVE`). |
| Reference job roles | Job roles stored as `REFERENCE` function groups on the master service agreement. Other service agreements inherit them. Declared in `LegalEntity.referenceJobRoles` (V1) or `ServiceAgreementV2.referenceJobRoles`. |
| Local job roles | Job roles owned by one service agreement (type `CUSTOM` in Access Control). Declared in `ServiceAgreement.jobRoles`. |
| Product groups | `productGroups`: arrangements grouped into a data group. Handled by the product saga. If a group has no name, Stream names it `Default data group`. |
| Limits | `Limit` with `transactional`, `daily`, `weekly`, `monthly`, `quarterly`, `yearly` and `currencyCode`, plus `businessFunctionLimits` for per-function and per-privilege limits. Can sit on a legal entity, a service agreement, a participant, a user or a job role. |
| Contacts | `ExternalContact` lists on the legal entity, the service agreement and each job profile user. |
| Customer access groups | V2 only. `LegalEntityV2.customerAccessGroupNames` and `JobProfileUser.jobRoleNameToCustomerAccessGroupNames`. |

### Identity link strategy

`IdentityUserLinkStrategy` controls how a user relates to Identity. The enum value for import is spelled `IMPORT_FROM_IDENTIY` in the model. Use that spelling.

| Value | Behaviour |
|---|---|
| `CREATE_IN_IDENTITY` | Stream creates the identity. `fullName`, `emailAddress.address` and `mobileNumber.number` are required. A missing value fails the task. |
| `IMPORT_FROM_IDENTIY` | Stream imports an identity that already exists. After import, it updates the identity when `backbase.stream.user.management.update-identity` is `true` and the user has `attributes` or `additions`. |
| `IDENTITY_AGNOSTIC` | Stream creates or updates the user in User Manager only. It does not call Identity. |

Stream also uses the agnostic path for every user when `use-identity-integration` is `false`.

## LegalEntitySaga step by step

`LegalEntitySaga.executeTask` runs these steps in order. Each step passes the same `LegalEntityTask` to the next. An error in a step fails the task and stops the chain. Steps marked "skips" log and continue.

```java
return upsertLegalEntity(streamTask)
    .flatMap(this::linkLegalEntityToRealm)
    .flatMap(this::setupParties)
    .flatMap(this::setupAdministrators)
    .flatMap(this::setupUsers)
    .flatMap(this::processAudiencesSegmentation)
    .flatMap(this::setupServiceAgreement)
    .flatMap(this::createJobRoles)
    .flatMap(this::processJobProfiles)
    .flatMap(this::setupAdministratorPermissions)
    .flatMap(this::setupLimits)
    .flatMap(this::processProducts)
    .flatMap(this::postContacts)
    .flatMap(this::processSubsidiaries);
```

```mermaid
flowchart TD
    A[upsertLegalEntity] --> B{use-identity-integration?}
    B -- true --> B1[linkLegalEntityToRealm<br/>create realm if missing, assign LE]
    B -- false --> C
    B1 --> C[setupParties<br/>Customer Profile]
    C --> D[setupAdministrators<br/>upsert users]
    D --> E[setupUsers<br/>upsert users and user profiles]
    E --> F{user-kind segmentation enabled<br/>and type CUSTOMER?}
    F -- yes --> F1[processAudiencesSegmentation]
    F -- no --> G
    F1 --> G[setupServiceAgreement<br/>custom or master]
    G --> H[createJobRoles<br/>reference and local]
    H --> I[processJobProfiles<br/>function groups and permissions]
    I --> J[setupAdministratorPermissions]
    J --> K[setupLimits<br/>LE, SA, participant, job role]
    K --> L[processProducts<br/>BatchProductIngestionSaga]
    L --> M[postContacts<br/>LE, SA, user]
    M --> N[processSubsidiaries<br/>recursive executeTask]
```

### Steps and what they create in DBS

| # | Step | What it does | DBS objects |
|---|---|---|---|
| 1 | `upsertLegalEntity` | Looks up the legal entity by `externalId`. If found, it copies the internal and parent IDs and updates it with PUT. If not found, it creates it. | Legal entity (Access Control). |
| 2 | `linkLegalEntityToRealm` | Skips when `use-identity-integration` is `false`. Otherwise creates the realm named in `realmName` if it is missing, then assigns the legal entity to it. If `realmName` is empty, it logs a warning and does not link. | Identity realm and realm assignment. |
| 3 | `setupParties` | Upserts each entry in `parties`. Skips when the list is empty. A failed party is recorded as an error in the task history, and the saga carries on with the next party. Stream sets `legalEntityId` on the party only when the party has `isCustomer` set. | Parties (Customer Profile). |
| 4 | `setupAdministrators` | Upserts each administrator. See [User upsert](#user-upsert). | Users, identities. |
| 5 | `setupUsers` | Upserts each job profile user the same way. If `user-profile-enabled` is `true` and the user has a `userProfile`, it also upserts the user profile. | Users, identities, user profiles. |
| 6 | `processAudiencesSegmentation` | See [Audiences segmentation](#userkind-segmentation-audiences). | Customer-onboarded events (Audiences). |
| 7 | `setupServiceAgreement` | See [Service agreement selection](#service-agreement-selection). | Service agreement, its participants and admins. |
| 8 | `createJobRoles` | Skips when there are no reference job roles on the legal entity and no job roles on the active service agreement. Otherwise it sets up each job role: creates it if no function group with that name is visible to the agreement, or updates it. | Function groups (job roles). |
| 9 | `processJobProfiles` | For each user, builds the list of business function groups from `referenceJobRoleNames` plus the inline `businessFunctionGroups`. Creates or updates the function groups on the service agreement, then assigns them to the user. Skips with a warning when the legal entity has no `users`. | Function groups, user permissions. |
| 10 | `setupAdministratorPermissions` | Assigns the function groups collected in step 9 again in `UPSERT` mode, for every user that has some. It resolves a missing user internal ID from the administrators. Skips when no user has function groups. | User permissions. |
| 11 | `setupLimits` | See [Limits](#limits). | Limits (Limits Manager). |
| 12 | `processProducts` | One `ProductGroupTask` per product group, run one after the other through `BatchProductIngestionSaga`. Stream fills in defaults first. See [Product group defaults](#product-group-defaults). Skips when there are no product groups. | Arrangements, data groups, permissions. See [Product Ingestion](Product-Ingestion). |
| 13 | `postContacts` | Posts contacts in `UPSERT` mode in three scopes: legal entity (`LE`), service agreement (`SA`) and user (`USER`). Each scope is skipped when it has no contacts. The `LE` scope also needs at least one user. | Contacts (Contacts service). |
| 14 | `processSubsidiaries` | Sets `parentExternalId` on each subsidiary and runs `executeTask` for it. Subsidiaries run in parallel and their history is added to the parent task. | The whole chain again for each child. |

Steps that find nothing to do write an entry to the task history, often with result `failed` and severity info. This is not an error. Read the history with the unit of work response.

### User upsert

`upsertUser` picks one of two paths for each user:

1. If `use-identity-integration` is `true` and the user's `identityLinkStrategy` is not `IDENTITY_AGNOSTIC`:
   - If the user exists in User Manager, Stream updates the identity (`updateIdentity`). The call is skipped when `backbase.stream.user.management.update-identity` is `false`.
   - If not, Stream creates or imports the identity, then sets the user state for the realm.
2. Otherwise, Stream updates the user if it exists, or creates it in User Manager.

### Service agreement selection

`setupServiceAgreement` checks these cases in order:

1. **`customServiceAgreement` is set.** `externalId` is required. If the agreement exists, Stream updates its associations. It also updates the agreement item when `service-agreement-update-enabled` is `true`. If it does not exist, Stream creates it and adds all users of the legal entity as regular users.
2. **No master service agreement, or it has no `internalId`.**
   1. Stream looks for the existing master agreement of the legal entity and reuses it. It overwrites `limit` and `participants` with your values, and `jobRoles` when you supply them.
   2. If none exists and `service-agreement-purposes` is not empty, Stream looks for a custom agreement with one of those purposes. It checks the user contexts of the legal entity's only user. It does nothing if the legal entity has more than one user, and fails the task if it has none.
   3. If still none, Stream creates a master agreement. This only happens when `activateSingleServiceAgreement` is unset or `true`. If you did not supply a `masterServiceAgreement`, Stream uses these defaults: `externalId` is `sa_<legal entity externalId>`, `name` is the legal entity name, `status` is `ENABLED`. If the agreement has no participants, Stream adds the legal entity as the only participant, with `sharingUsers` and `sharingAccounts` set to `true` and the administrators as `admins`. When `activateSingleServiceAgreement` is `false` and no agreement exists, no agreement is created and the saga ends for this legal entity without running the later steps.
3. **The master service agreement already has an `internalId`.** Stream uses it as is.

From here on, "the service agreement" means the custom agreement if set, otherwise the master agreement.

### Job-role resolution rules

Access Control keeps names unique only within one service agreement. A service agreement sees its own local job roles and the reference job roles it inherits. A local copy of a reference job role (for example made in the UI) can therefore share its name.

Stream resolves names with `FunctionGroupUtils.functionGroupsByName` (since 11.3.0):

- If one function group has the name, Stream uses it.
- If several have the name, Stream uses the `REFERENCE` one and logs a warning that lists all candidates.
- If none is `REFERENCE`, it uses the first one.

Since 11.5.0, `AccessGroupService.setupFunctionGroups` sets the ID of each business function group like this. It always sets the service agreement ID together with the ID.

1. If the group already has an `id` that matches a visible function group with the same name, keep it.
2. Otherwise, if the group has type `DEFAULT` (a local job role), use the function group with that name owned by the current service agreement.
3. Otherwise, use the result of `functionGroupsByName`, which prefers `REFERENCE`.

Where the rules apply:

| Place | Rule |
|---|---|
| `LegalEntitySaga` (resolving `referenceJobRoleNames`), `ServiceAgreementSagaV2`, `UpdatedServiceAgreementSaga`, `CustomerAccessGroupSaga`, `AccessGroupService.setupJobRoleForSa` | `functionGroupsByName`: `REFERENCE` wins on a name clash. |
| `AccessGroupService.setupFunctionGroups` | Rules above, including the `DEFAULT` rule. |
| `AccessGroupService.setupJobRole` (used by `LegalEntitySaga.createJobRoles`) | Looks for an exact name match. If several function groups match, it fails with `More than one same job role`. |

When Stream creates a job role, it takes the type from the first function group of the job role: `TEMPLATE` becomes a `REFERENCE` job role, `DEFAULT` or no type becomes a local (`CUSTOM`) job role. Any other type fails with `IllegalArgumentException`. A job role without function groups also fails.

### Limits

`setupLimits` runs six steps in order. Most of them skip with a history entry when their input is empty.

| Order | Limit | Entities sent to Limits Manager |
|---|---|---|
| 1 | Legal entity limit (`LegalEntity.limit`) | `LE` |
| 2 | Legal entity business function limits (`limit.businessFunctionLimits`, one request per privilege) | `LE`, `FUN`, `PRV` |
| 3 | Service agreement limit | `SA` |
| 4 | Participant limits (`participants[].limit`) | `SA`, and `LE` set to the participant's ID |
| 5 | User internal IDs for limited users (users with `supportsLimit` set in product group users) | none, lookup only |
| 6 | Job role limits, from reference and local job roles. Limits defined on a privilege need a `currencyCode` and at least one limit value. | `SA`, `FAG`, `FUN`, `PRV`. Adds the user ID for users with `supportsLimit` who have that job role in `referenceJobRoleNames`. |

A legal entity limit is only sent if at least one of `transactional`, `daily`, `weekly`, `monthly`, `quarterly` or `yearly` is set.

### Product group defaults

Before it calls the product saga, `LegalEntitySaga` changes each product group:

- If the group has no `users`, it takes the legal entity's `users`.
- It sets the legal entity reference on each user that has none.
- Missing `name` becomes `Default data group`, and missing `description` becomes `Default data group description`.
- It sets the active service agreement on the group.
- It adds the legal entity to every product that does not list it in `legalEntities`.

The `LegalEntityTask` ingestion mode is `UPSERT` by default. It is passed to the permission assignment for job profile users.

### UserKind segmentation (Audiences)

`processAudiencesSegmentation` does nothing unless all of these hold:

- `backbase.stream.audiences.segmentation.user-kind.enabled` is `true`.
- `legalEntityType` is `CUSTOMER`.
- The customer category maps to a user kind: `RETAIL` becomes `RETAIL_CUSTOMER`, `BUSINESS` becomes `SME`.

If `customerCategory` is empty, Stream uses `default-customer-category`. If that is also empty, the task fails. An unsupported category is skipped with a log message.

For each user in `users`, V1 builds a `CustomerOnboardedRequest` (internal user ID and user kind) and runs `UserKindSegmentationSaga`. The saga adds the `LINE_OF_BUSINESS` header (`RETAIL` or `BUSINESS`) and calls the Audiences collector `customerOnboarded` endpoint. A failed call fails the task. Administrators are not reported.

## V2 sagas

### When to use V2

V1 puts everything in one aggregate. `LegalEntity` holds the service agreement, job roles, job profile users and product groups, so one call ingests the whole customer. V2 splits the model:

| | V1 | V2 |
|---|---|---|
| Legal entity model | `LegalEntity` | `LegalEntityV2` |
| Service agreement | Inside the legal entity (`masterServiceAgreement`, `customServiceAgreement`) | `ServiceAgreementV2`, ingested on its own. It lists `participants`, so one agreement can span several legal entities. |
| Job roles and job profile users | `LegalEntity.referenceJobRoles`, `LegalEntity.users` | `ServiceAgreementV2.referenceJobRoles`, `jobRoles` and `jobProfileUsers` |
| Product groups | `LegalEntity.productGroups` | `ServiceAgreementV2.productGroups` |
| Customer access groups | Not supported | `LegalEntityV2.customerAccessGroupNames`, `JobProfileUser.jobRoleNameToCustomerAccessGroupNames`, `CustomerAccessGroupSaga` |
| Plans | Not supported | `JobProfileUser.planName` |
| Entry points | HTTP service, bootstrap task | Library use only |

Use V2 when a service agreement must be ingested separately from its legal entities, when it has several participants, or when you need customer access groups or plans. Use V1 for single-call onboarding or when you want the HTTP service or bootstrap task.

V2 maps its models to V1 internally (`LegalEntityV2toV1Mapper`, `ServiceAgreementV2ToV1Mapper`) and reuses the same services.

### LegalEntitySagaV2

```java
return upsertLegalEntity(streamTask)
    .flatMap(this::linkLegalEntityToRealm)
    .flatMap(this::setupParties)
    .flatMap(this::setupAdministrators)
    .flatMap(this::setupUsers)
    .flatMap(this::processAudiencesSegmentation)
    .flatMap(this::setupLimits)
    .flatMap(this::postLegalEntityContacts)
    .flatMap(this::processSubsidiaries)
    .flatMap(this::processCustomerAccessGroups);
```

Steps 1 to 6 behave as in V1. The differences:

- `setupLimits` only handles legal entity limits and legal entity business function limits.
- `postLegalEntityContacts` only posts legal-entity-scope contacts.
- There is no service agreement, job role, permission or product step.
- `processCustomerAccessGroups` runs last, after the subsidiaries. It skips when `backbase.stream.customer-access-groups.enabled` is `false` or the legal entity has no `customerAccessGroupNames`. Otherwise it fails if a name does not exist, and assigns the groups to the legal entity.
- Audience segmentation reads `LegalEntityV2.users` directly. A category other than `RETAIL` or `BUSINESS` is not possible in V2.

### ServiceAgreementSagaV2

```java
return setupServiceAgreement(streamTask)
    .flatMap(this::createJobRoles)
    .flatMap(this::retrieveUsersInternalIdsForJobProfile)
    .flatMap(this::processJobProfiles)
    .flatMap(this::setupAdministratorPermissions)
    .flatMap(this::setupLimits)
    .flatMap(this::processProducts)
    .flatMap(this::postContacts)
    .flatMap(this::updatePlans)
    .flatMap(this::processCustomerAccessGroups);
```

| Step | Behaviour |
|---|---|
| `setupServiceAgreement` | If `isMaster` is not `true`, treats it as a custom agreement: `externalId` is required, the agreement is created or its associations are updated (and the item too, when `service-agreement-update-enabled` is `true`), and the job profile users are added as regular users. If `isMaster` is `true`, it returns early when `internalId` is set. It skips with a log message when there are no participants. Otherwise it reuses the master agreement of the first participant, or creates one with `sharingAccounts` and `sharingUsers` set on the first participant. |
| `createJobRoles` | Creates or updates local and reference job roles with `setupJobRoleForSa`. Uses the job-role resolution rules above. Parallelism is `access.control.concurrency`. |
| `retrieveUsersInternalIdsForJobProfile` | Looks up the internal user IDs for `jobProfileUsers`. |
| `processJobProfiles` | Same logic as V1, with parallelism `legalentity.sink.concurrency`. |
| `setupAdministratorPermissions` | Assigns the resolved function groups in `UPSERT` mode. |
| `setupLimits` | Service agreement limit, participant limits, user IDs, job role limits. |
| `processProducts` | Product groups through `BatchProductIngestionSaga`. Unlike V1, it does not copy users or legal entities into the group. It skips a group without `users` and fails when a product has no `legalEntities`. |
| `postContacts` | Service agreement and user contacts. |
| `updatePlans` | Skips when `backbase.stream.plans.enabled` is `false`. Otherwise it resolves each plan by name and assigns it to users that set `planName`. Plan updates are started without waiting for them, so a failed plan update does not fail the task. |
| `processCustomerAccessGroups` | Skips when CAGs are disabled or `isMaster` is `false`. Otherwise it assigns CAGs to job roles per user, using `jobRoleNameToCustomerAccessGroupNames`. The job role names must also be in `referenceJobRoleNames`. A job role without CAGs gives access to all customers below in the hierarchy. |

### CustomerAccessGroupSaga

`executeTask(CustomerAccessGroupTask)` creates a customer access group by name, or updates it when one with that name exists. Fields: `name`, `description`, `mandatory`. When `backbase.stream.customer-access-groups.enabled` is `false`, the task returns unchanged. The saga also has two assignment methods that the V2 sagas call: one for legal entities and one for job roles. Create the groups first. Assignment fails when a named group does not exist.

## UpdatedServiceAgreementSaga

Updates an existing service agreement. The HTTP service exposes it at `PUT /service-agreement` and `PUT /async/service-agreement`. The input is `UpdatedServiceAgreement`: a service agreement plus `saUsers`, `saAdmins` (both lists of `ServiceAgreementUserAction` with `ADD` or `REMOVE`) and `productGroups`.

```java
return updateServiceAgreement(streamTask)
    .flatMap(this::retrieveInternalProducts)
    .flatMap(this::retrieveUserInternalIds)
    .flatMap(this::processProducts)
    .flatMap(this::processJobProfiles)
    .flatMap(this::checkFailure);
```

| Step | Behaviour |
|---|---|
| `updateServiceAgreement` | Finds the agreement by `externalId`, then updates its participant and `saUsers` associations. Fails with "was not found" if it does not exist. |
| `retrieveInternalProducts` | Looks up the arrangements in the product groups by external ID. Fails the task if a product is missing. |
| `retrieveUserInternalIds` | Looks up the internal IDs of users in `saUsers` and `saAdmins` that have `referenceJobRoleNames`. Users not found are logged as errors and ignored. |
| `processProducts` | Creates or updates the data groups for each product group. Skips with a history entry if there are none. |
| `processJobProfiles` | Loads the function groups visible to the agreement, resolved with `functionGroupsByName`. Assigns the job roles named in `referenceJobRoleNames` to each user, scoped to the product groups. Skips with a warning when `saUsers` and `saAdmins` are empty. |
| `checkFailure` | Fails the task if any step failed. Otherwise marks it `COMPLETED`. |

## Running the sagas

### HTTP service

`legal-entity-http` is a reactive Spring Boot service. It uses `LegalEntitySaga` and `UpdatedServiceAgreementSaga`. The full contract is in [`api/stream-legal-entity/openapi.yaml`](https://github.com/Backbase/stream-services/blob/master/api/stream-legal-entity/openapi.yaml).

| Method and path | Behaviour |
|---|---|
| `POST /legal-entity` | Ingests an array of legal entities and returns them with internal IDs. The call is synchronous. Parallelism is `task-executors`. |
| `PUT /service-agreement` | Runs `UpdatedServiceAgreementSaga` synchronously. |
| `POST /async/legal-entity` | Registers a unit of work and returns it at once. |
| `PUT /async/service-agreement` | Same for service agreement updates. |
| `GET /async/legal-entity/{unitOfWorkId}` | Returns the state and task history of a unit of work. |
| `GET /async/service-agreement/{unitOfWorkId}` | Same for service agreement updates. |

The async endpoints group incoming items into batches of up to 10, or what arrives in 100 ms. Failed units of work are retried up to `max-retries` times, `retry-duration` apart. By default units of work live in memory (`backbase.stream.persistence=memory`).

### Bootstrap task

`legal-entity-bootstrap-task` reads `bootstrap.legalEntity` from configuration, runs `LegalEntitySaga` once and exits. It is the usual way to create the bank's root legal entity, its reference job roles and its administrators. See [Bootstrap Task](Bootstrap-Task).

### As a library

Add `legal-entity-core` and import `LegalEntitySagaConfiguration`. Wire the sagas by `@Import`, as the repository does not use component scanning. Then call the saga:

```java
Mono<LegalEntityTask> result = legalEntitySaga.executeTask(new LegalEntityTask(legalEntity));
```

## Configuration properties

Set these in `application.yml`. Spring relaxed binding applies, so `use-identity-integration` and `useIdentityIntegration` are equivalent. DBS client URLs and OAuth settings are on the [Configuration](Configuration) page.

### Legal entity saga

Prefix `backbase.stream.legalentity.sink`. Class: `LegalEntitySagaConfigurationProperties`.

| Property | Default | Meaning |
|---|---|---|
| `use-identity-integration` | `true` | Create realms, link legal entities to realms and create or import identities. When `false`, users are created in User Manager only and the realm steps are skipped. |
| `user-profile-enabled` | `false` | Upsert `User.userProfile` in User Profile Manager. |
| `service-agreement-update-enabled` | `false` | Update the item of an existing custom service agreement. Associations are always updated. |
| `service-agreement-purposes` | not set | Set of service agreement purposes. If a legal entity has no master agreement, Stream looks for a custom agreement with one of these purposes before it creates a master agreement. |
| `concurrency` | `1` | Parallelism for job profile processing in `ServiceAgreementSagaV2`. Minimum 1. |
| `task-executors` | `1` | Parallel executors for units of work. Also the parallelism of `POST /legal-entity`. |
| `max-retries` | `3` | Retries of a failed unit of work. |
| `retry-duration` | `1m` | Delay before a retry. |

`StreamWorkerConfiguration` also defines `buffer-size` (`10`), `buffer-max-time` (`100ms`) and `rate-limit` (`-1`). The legal entity modules do not use them.

### Updated service agreement saga

Prefix `backbase.stream.legalentity.serviceagreement.sink`. Class: `UpdatedServiceAgreementSagaConfigurationProperties`. It has no properties of its own and takes `task-executors`, `max-retries` and `retry-duration` with the same defaults as above.

### Access control

| Property | Default | Meaning |
|---|---|---|
| `backbase.stream.access.control.user-context-page-size` | `10` | Page size when reading user contexts. Minimum 1. |
| `backbase.stream.access.control.concurrency` | `1` | Parallelism for creating or updating job roles in `setupJobRoleForSa` (V2). Minimum 1. |
| `backbase.stream.user.management.update-identity` | `true` | Update identities after create, import or when a user exists. Set to `false` to skip identity updates. |
| `backbase.stream.dbs.deletion.function-group-item-type` | `NONE` | What `deleteLegalEntity` removes from function groups. `NONE` skips deletion. `TEMPLATE` deletes the `REFERENCE` function groups owned by the master service agreement. |
| `backbase.stream.customer-access-groups.enabled` | `false` | Enables `CustomerAccessGroupSaga` and the CAG steps of the V2 sagas. |

### Audiences, plans and persistence

| Property | Default | Meaning |
|---|---|---|
| `backbase.stream.audiences.segmentation.user-kind.enabled` | `false` | Report onboarded customers to Audiences. |
| `backbase.stream.audiences.segmentation.user-kind.default-customer-category` | not set | `RETAIL` or `BUSINESS`. Used when the legal entity has no `customerCategory`. |
| `backbase.stream.plans.enabled` | `false` | Load plans at startup and assign plans in `ServiceAgreementSagaV2`. |
| `backbase.stream.persistence` | `memory` | Where units of work are kept. In-memory is the default when the property is missing. |

### Which flags skip which steps

| Flag | Value | Effect on the saga |
|---|---|---|
| `use-identity-integration` | `false` | Skips `linkLegalEntityToRealm`. Users go through User Manager only. |
| `user.management.update-identity` | `false` | Skips identity updates. |
| `user-profile-enabled` | `false` | `setupUsers` does not write user profiles. |
| `audiences...user-kind.enabled` | `false` | Skips `processAudiencesSegmentation`. |
| `service-agreement-update-enabled` | `false` | Existing custom service agreements keep their item data. |
| `service-agreement-purposes` | empty | No lookup for an existing custom service agreement. |
| `customer-access-groups.enabled` | `false` | Skips all CAG steps (V2). |
| `plans.enabled` | `false` | Skips `updatePlans` (V2). |

Other steps have no flag. They skip when the matching part of the model is empty.

## DBS services called

| Service | Used for |
|---|---|
| Access Control | Legal entities, service agreements, function groups (job roles), data groups, user permissions, customer access groups. |
| User Manager | Users and user profile cache. |
| Identity | Realms, realm assignment, identities. |
| User Profile Manager | User profiles. |
| Customer Profile | Parties. |
| Audiences collector | Customer-onboarded events. |
| Plan Manager | Plans and user plans. |
| Limits Manager | Limits. |
| Contacts | Contacts. |

The clients and their `backbase.communication.services.*` settings are generated and assembled in `stream-dbs-clients`. See [Architecture](Architecture).

## See also

- [Ingestion Sagas](Sagas): the saga pattern and an overview of all sagas.
- [Product Ingestion](Product-Ingestion): what happens in `processProducts`.
- [Limits, Approvals, Contacts and Loans](Limits-Approvals-Contacts-Loans)
- [Bootstrap Task](Bootstrap-Task)
- [Configuration](Configuration)
- [Troubleshooting](Troubleshooting)
- [Extending Stream](Extending-Stream)
