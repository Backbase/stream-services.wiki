# Limits, Approvals, Contacts and Loans

This page covers four small ingestion modules: `stream-limits`, `stream-approvals`, `stream-contacts` and `stream-loans`. It is for integrators who configure these modules and for contributors who change them. For the general saga model see [Ingestion Sagas](Sagas). For the Legal Entity and Product sagas that call these modules see [Legal Entity Ingestion](Legal-Entity-Ingestion) and [Product Ingestion](Product-Ingestion).

## Overview

| Module | Saga | Task data | Called by | Backbase service |
|---|---|---|---|---|
| [stream-limits](https://github.com/Backbase/stream-services/tree/master/stream-limits) | `LimitsSaga` | `CreateLimitRequestBody` | `LegalEntitySaga`, `LegalEntitySagaV2`, `ServiceAgreementSagaV2` | Limits (`LimitsServiceApi` v2) |
| [stream-approvals](https://github.com/Backbase/stream-services/tree/master/stream-approvals) | `ApprovalSaga` | `Approval` | Approvals bootstrap task | Approval service (Service API v2 and Management Service API v1) |
| [stream-contacts](https://github.com/Backbase/stream-services/tree/master/stream-contacts) | `ContactsSaga` | `ContactsBulkPostRequestBody` | `LegalEntitySaga`, `LegalEntitySagaV2`, `ServiceAgreementSagaV2` | Contact manager (`ContactsApi` v2) |
| [stream-loans](https://github.com/Backbase/stream-services/tree/master/stream-loans) | `LoansSaga` | `List<Loan>` | `BatchProductIngestionSaga` | Loans inbound API (`LoansApi` v2) |

All four sagas implement `StreamTaskExecutor<T>` and follow the pattern in [Ingestion Sagas](Sagas). Limits, contacts and loans are library modules without their own application. Approvals also ships a Spring Cloud Task, `approvals-bootstrap-task`.

Limits, contacts and loans register an in-memory `UnitOfWorkRepository` when `backbase.stream.persistence` is `memory` or unset. Each of these three has a `*WorkerConfigurationProperties` class that extends `StreamWorkerConfiguration`. Approvals has neither. Those inherited properties are listed once under [Shared worker properties](#shared-worker-properties).

## Limits

### What it ingests

`LimitsSaga` (`com.backbase.stream.limit`) creates or updates one limit record in the Limits service. A limit record is identified by a set of entity references (`etype` and `eref`) plus an optional user and a `shadow` flag. It holds a transactional bound and periodic bounds (daily, weekly, monthly, quarterly, yearly) and a currency.

The Legal Entity sagas build the tasks. They create one `LimitsTask` for:

- a legal entity limit (entity `LE`);
- a service agreement limit (entity `SA`);
- a business function and privilege limit, one task per privilege (entities for the legal entity or service agreement, the function and the privilege).

The task is skipped, with an info entry in the task history, when the limit has no bound at all.

### Steps

```mermaid
flowchart TD
    A[executeTask] --> B{worker.enabled?}
    B -- false --> Z[Return task unchanged]
    B -- true --> C[postLimitsRetrieval with entities, userBBID, shadow]
    C --> D{Any limit found?}
    D -- no --> E[postLimits: create]
    D -- yes --> F[putLimitByUuid on first result with a uuid: update]
    E --> G[task.info success]
    F --> G
```

1. If `backbase.stream.limits.worker.enabled` is `false`, the saga logs a message and returns the task untouched.
2. It retrieves existing limits with `LimitsServiceApi.postLimitsRetrieval`. A retrieval failure is recorded with `task.error` and raised as `StreamTaskException`.
3. If the retrieval returns nothing, it calls `postLimits` and stores the response in the task.
4. Otherwise it calls `putLimitByUuid` with the uuid of the first result that has one, and sends the new values.
5. It records `Limit created successfully` or `Limit updated successfully` in the task history.

### Idempotency

Idempotent. The saga looks up the limit by its entity keys first and updates it when it exists. Running it twice with the same input leaves one limit with the latest values.

### Properties

| Property | Default | Description |
|---|---|---|
| `backbase.stream.limits.worker.enabled` | `true` | Feature flag. When `false`, limits are not ingested and the saga returns without error. |
| `backbase.stream.limits.worker.continue-on-error` | `false` | Declared on the properties class. `LimitsSaga` does not read it. |

### Known limitations

- `continue-on-error` has no effect. A failed limit always raises `StreamTaskException`.
- The update path uses the first retrieved limit that has a uuid. It does not compare the result with the request key.
- `rollBack` returns `null`. There is no compensation.
- `LimitsService.createUserLimits` is a Flux entry point. It contains a user lookup that is not applied to the returned item, and its UUID check uses a regular expression with `/` delimiters that cannot match. Do not rely on it. The Legal Entity sagas call `LimitsSaga.executeTask` directly.
- `LimitsUnitOfWorkExecutor.prepareUnitOfWork(List)` discards the result of `mergeWith`, so it returns an empty `Flux`. The unit-of-work path of this module therefore does not process items. `ContactsUnitOfWorkExecutor` has the same code.

## Approvals

### What it ingests

`ApprovalSaga` (`com.backbase.stream`) takes an `Approval` aggregate and creates approval types, policies, policy assignments and approval type assignments in the Approval service. The model is defined in [api/stream-approvals/openapi.yaml](https://github.com/Backbase/stream-services/blob/master/api/stream-approvals/openapi.yaml). Edit that file, not the generated Java.

`ApprovalsIntegrationService` talks to the Approval service. It is wired by `ApprovalsServiceConfiguration`.

The module is run by [`approvals-bootstrap-task`](https://github.com/Backbase/stream-services/tree/master/stream-approvals/approvals-bootstrap-task) (`SetupApprovalsHierarchyTaskApplication`). The task reads the list `bootstrap.approvals` and runs `ApprovalSaga.executeTask` for each entry. `bootstrap.approvals` is required. See [Bootstrap Task](Bootstrap-Task) for how bootstrap tasks run.

### Steps

```mermaid
flowchart LR
    A[Upsert approval types] --> B[Upsert policies]
    B --> C[Assign policies]
    C --> D[Assign approval type levels]
```

1. **Upsert approval types.** For each approval type it calls `postScopedApprovalType`. If the type has a `serviceAgreementId`, the saga first resolves the external service agreement id to the internal id. It keeps a map of approval type name to internal id.
2. **Upsert policies.** It copies the new approval type ids into the policy items, logical items and expression, then creates each policy (see [Routing between API versions](#routing-between-api-versions)). It keeps a map of policy name to internal id.
3. **Assign policies.** It fills in `policyId` from the policy name in each assignment bound, then calls `postCreatesBulkPolicyAssignments`.
4. **Assign approval type levels.** It resolves the service agreement, loads its function groups, and maps `approvalTypeName` and `jobProfileName` to ids. It then calls `ApprovalTypeAssignmentsApi.postBulk`. Assignments without approval type assignments are skipped.

Bootstrap example:

```yaml
bootstrap:
  approvals:
    - name: 4 eye approval policy
      approvalTypes:
        - name: Supervisor
          description: Supervisor approval level
          rank: 1
        - name: HelpDesk
          description: Digital helpdesk and Operations User
          rank: 2
      policies:
        - name: 4 eye policy
          description: Policy that requires approval from supervisor
          expression:
            operator: or
            operands:
              - approvalTypeName: Supervisor
                count: 1
              - approvalTypeName: HelpDesk
                count: 2
      policyAssignments:
        - externalServiceAgreementId: sa_coutts-bank
          policyAssignmentItems:
            - functions:
                - Assign Permissions
              bounds:
                - policyName: 4 eye policy
          approvalTypeAssignments:
            - approvalTypeName: Supervisor
              jobProfileName: SUUS
            - approvalTypeName: HelpDesk
              jobProfileName: Digital helpdesk and Operations User
```

### Routing between API versions

Version 11.9.0 added policy expressions and a second Approval service API. `ApprovalsIntegrationService.createPolicy` chooses the API per policy:

| Policy | API used | Client |
|---|---|---|
| Has an `expression` | Approval Management Service API v1, `POST /service-api/v1/approvals/management/policies` | `com.backbase.dbs.approval.api.management.service.v1.PoliciesApi` |
| No `expression` (uses `items` and `logicalItems`, or neither) | Approval Service API v2, `postScopedPolicy` | `com.backbase.dbs.approval.api.service.v2.PoliciesApi` |

Approval types, policy assignments and approval type assignments always use Service API v2.

Both clients point at the same service. `ApprovalClientConfig` registers them under `backbase.communication.services.approval` with service id `approval-service`. If the Management client bean is missing, `ApprovalsServiceConfiguration` logs a warning and the saga rejects every policy with an `expression`.

An `expression` is a tree. Each node is either an operator node (`operator` of `and`, `or` or `then`, with at least two `operands`) or a unit node (`approvalTypeName` or `approvalTypeId`, plus `count` of at least 1). `then` means sequential approval: the first operand approves before the next. `items` and `logicalItems` can express only an OR of AND groups, so they cannot express `then`.

```yaml
policies:
  - name: Supervisor or HelpDesk, then Manager
    description: Supervisor or HelpDesk approves first, then Manager
    expression:
      operator: then
      operands:
        - operator: or
          operands:
            - approvalTypeName: Supervisor
              count: 1
            - approvalTypeName: HelpDesk
              count: 1
        - approvalTypeName: Manager
          count: 1
```

Stream rejects these policies before it makes a remote call. The failure is a `PolicyException`:

- an `expression` together with non-empty `items` or `logicalItems`;
- an empty node, a node with both an operator and an approval type, or a node with neither;
- an operator with fewer than two operands, or with a `count`;
- a unit with `operands`, without `count`, or with `count` below 1;
- a `scope` other than `SYSTEM` or `LOCAL`, or `LOCAL` without a `serviceAgreementId`. Without `scope`, a policy with a `serviceAgreementId` is `LOCAL` and any other policy is `SYSTEM`.

The Approval service validates the rest. Two differences matter when you convert old policies:

- The Management API rejects an `expression` that is equivalent to an existing policy in the same scope. Service API v2 allows it.
- Sequential policies need the Approval service to enable them. `backbase.approvals.sequential.enabled` and `backbase.approvals.sequential.business-functions` are Approval service properties, not Stream properties. The defaults depend on the Approval service version, so check its documentation.

`Policy.items`, `Policy.logicalItems`, `PolicyItem` and `PolicyLogicalItem` are deprecated in favour of `Policy.expression`. They keep working through Service API v2 until a future major version removes them. A policy with no `expression`, `items` or `logicalItems` requires no approvals.

### Idempotency

Still not idempotent. The saga never reads existing approval types, policies or assignments. Each run posts all of them again. The method names say "upsert", but the code calls create endpoints only. The original reason, no Service API to look things up, is recorded in the module's [readme](https://github.com/Backbase/stream-services/blob/master/stream-approvals/readme.md).

What happens on a second run depends on the Approval service. Expect duplicate or conflict errors. Run the approvals bootstrap once per environment, or remove existing objects first.

### Error handling

- Steps 1 to 3 use `onErrorContinue`. A failed approval type, policy or assignment is recorded with `task.error` and the saga carries on with the rest. Later steps then lack the ids of the failed objects.
- Step 4 ignores errors without recording them in the task history.
- Failures of the Approval service surface as `ApprovalTypeException`, `PolicyException` or `PolicyAssignmentException`. The integration service logs the request and the response body.
- `rollBack` does nothing.

### Properties

The saga has no worker properties of its own. The bootstrap task uses:

| Property | Default | Description |
|---|---|---|
| `bootstrap.approvals` | none, required | List of `Approval` objects to ingest. |
| `backbase.communication.services.approval.*` | see [Configuration](Configuration) | Connection settings of the Approval service client (`ApprovalClientConfig`). |

### Tests for contributors

`ApprovalSagaServiceApiV2GoldenTest` runs the saga over `approvals-core/src/test/resources/golden/legacy-approvals.json` and compares every Service API v2 request with the recorded `legacy-approvals.v2-requests.json`. It guards against changes to the legacy request shape. Run it with `-Dgolden.update=true` to re-record, and review the diff before you commit it. `ApprovalSagaSequentialPolicyTest` covers the expression path against `expected-management-policy-request.json`.

## Contacts

### What it ingests

`ContactsSaga` (`com.backbase.stream.contact`) sends one bulk request of external contacts to the contact manager with `ContactsApi.postContactsBulk`. The request has an access context and a list of contacts.

The Legal Entity sagas build the task with `ingestMode` set to `UPSERT`. The access context scope is one of:

| Scope | Source of contacts |
|---|---|
| `LE` | Contacts of a legal entity |
| `SA` | Contacts of a service agreement |
| `USER` | Contacts of a user |

For the `LE` scope in `LegalEntitySagaV2`, the saga uses the external id of the first user of the legal entity. If the legal entity has no user, contacts are skipped and the history records that.

### Steps

1. Log the access context scope.
2. Call `postContactsBulk`. By default calls run one at a time, guarded by a `Semaphore` that is acquired on the `boundedElastic` scheduler.
3. On success, store the response and record `Contact created successfully`.
4. On failure, log the status and response body. With `continue-on-error` the saga records a warning and returns the task. Without it, the saga records an error and returns an empty `Mono`.

### Idempotency

Depends on the contact manager. Stream always sends the whole request. The `UPSERT` ingest mode asks the service to update contacts that already exist. Stream does no lookup of its own.

### Properties

| Property | Default | Description |
|---|---|---|
| `backbase.stream.contact.worker.continue-on-error` | `false` | When `true`, a failed bulk call is logged as a warning and the task continues. |
| `backbase.stream.contact.worker.sequential` | `true` | Read by `ContactsSaga` through `@Value`. When `true`, bulk calls run one at a time. |
| `backbase.stream.contact.worker.semaphorePermitsCount` | `1` | Read by `ContactsSaga` through `@Value`. See the limitations below. |
| `backbase.stream.contact.worker.sequential-contacts-bulk` | `true` | Declared on `ContactsWorkerConfigurationProperties`. The saga does not read it. |
| `backbase.stream.contact.worker.semaphore-permits-count` | `1` | Declared on `ContactsWorkerConfigurationProperties`. The saga does not read it. |

### Known limitations

- The saga reads `sequential` and `semaphorePermitsCount` from `@Value` expressions, not from the properties class. To turn off sequential calls, set `backbase.stream.contact.worker.sequential=false`. Setting `sequential-contacts-bulk` has no effect.
- The semaphore is created with one permit when the saga is constructed. Changing `semaphorePermitsCount` does not change the number of permits.
- Without `continue-on-error`, a failure returns an empty `Mono` after it records the error. The error is not raised as `StreamTaskException`. Callers that use `.flatMap` on the result skip the rest of their step.
- `ContactsUnitOfWorkExecutor.prepareUnitOfWork(List)` returns an empty `Flux` (see the Limits note), so `ContactsService.createBulkContacts` returns no results. Use `ContactsSaga.executeTask`.
- `rollBack` returns `null`.

## Loans

### What it ingests

`LoansSaga` (`com.backbase.stream.loan`) sends loans to the Loans inbound API. The task data is a list of `Loan` objects from the Stream legal entity model. `LoanMapper` (MapStruct) converts each one to an `InboundIntegrationLoan`. It maps arrangement attributes, debt, interest, overdue and payment attributes, dates, the default settlement account, and the payment and interest frequencies. The amortization schedule is not mapped.

Loans come from the `loans` list of a product group. `BatchProductIngestionSaga` calls the Loans saga after arrangements are created, because a loan needs its arrangement.

### Steps

1. Map every `Loan` to an `InboundIntegrationLoan`.
2. Log the external arrangement ids.
3. Split the loans into batches of 50.
4. For each batch, call `LoansApi.postBatchUpsertLoans`, one batch after another.
5. For each response item, store it in the task and record `upsert is successful` with the resource id and the arrangement id.

### Idempotency

Idempotent by design. The endpoint is a batch upsert, and each loan carries its arrangement identifiers (`arrangementAttributes.externalId` and `internalId`). Matching is done by the Loans service.

### Properties

| Property | Default | Description |
|---|---|---|
| `backbase.stream.loans.worker.continue-on-error` | `false` | Declared on the properties class. `LoansSaga` does not read it. |

### Known limitations

- The batch size of 50 is fixed in code.
- `LoansSaga` has no error handling. A failing batch error propagates to the caller, and nothing is recorded with `task.error`.
- In `BatchProductIngestionSaga.setupLoans`, the call is `Mono.just(loansTask).map(loansSaga::executeTask).thenReturn(...)`. `map` produces a `Mono<Mono<LoansTask>>` that nothing subscribes to, so as written the batch saga does not trigger the loan upsert. Check this before you rely on loan ingestion through `BatchProductIngestionSaga`, and track the fix in the repository.
- `rollBack` returns `null`.

## Shared worker properties

The three `*WorkerConfigurationProperties` classes extend `StreamWorkerConfiguration`. The prefixes are `backbase.stream.limits.worker`, `backbase.stream.contact.worker` and `backbase.stream.loans.worker`. The Approvals saga has no worker properties class. These settings control the `UnitOfWorkExecutor` that wraps each saga.

| Property suffix | Default | Description |
|---|---|---|
| `task-executors` | `1` | Size of the parallel scheduler that runs tasks. |
| `max-retries` | `3` | Retries of a failed unit of work. After that the state is `FAILED_RETRIES_EXHAUSTED`. |
| `buffer-size` | `10` | Number of items grouped into one unit of work by `prepareUnitOfWork(Flux)`. |
| `buffer-max-time` | `100ms` | Declared on the base class. The executors of these three modules do not read it. |
| `retry-duration` | `1m` | Delay before the next attempt of a failed unit of work. |
| `rate-limit` | `-1` | Declared on the base class. The executors of these three modules do not read it. |

For connection settings of the Backbase services see [Configuration](Configuration).

## Related pages

- [Ingestion Sagas](Sagas) for the saga and unit-of-work model.
- [Legal Entity Ingestion](Legal-Entity-Ingestion) for the limit and contact definitions in the legal entity model.
- [Product Ingestion](Product-Ingestion) for loans inside product groups.
- [Bootstrap Task](Bootstrap-Task) for running the approvals bootstrap task.
- [Troubleshooting](Troubleshooting) for common errors.
