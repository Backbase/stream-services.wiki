# Troubleshooting

This page lists common Stream Services failures. Each entry gives the symptom, the cause and the fix. It is for operators and developers who run ingestion services or bootstrap tasks. Every item is grounded in code or in the [CHANGELOG](https://github.com/Backbase/stream-services/blob/master/CHANGELOG.md).

For property reference, see [Configuration](Configuration). For saga structure, see [Sagas](Sagas).

## How to find which step failed

Every saga works on a `StreamTask`. The task records one `TaskHistory` entry for each step. Each entry has these fields: `timestamp`, `severity` (`INFO`, `WARN` or `ERROR`), `entity`, `operation`, `result`, `externalId`, `internalId`, `message`, `errorMessage` and `resolution`.

1. Read the task `state`. It is `ACCEPTED`, `IN_PROGRESS`, `FAILED` or `COMPLETED`.
2. If the state is `FAILED`, read the task `error` field.
3. Read the `history` list. The first `ERROR` entry shows the entity, the operation and the external ID that failed. The `errorMessage` field holds the response body of a failed DBS call.
4. Search the service log for the line `Stream Task: <id>`. `StreamTask.logSummary()` prints the state, the error (when failed) and the full history.

Sagas catch `WebClientResponseException`, write the response body into the history, and rethrow a `StreamTaskException` that carries the task. The summary message of the `StreamTaskException` is generic. The history entry has the detail.

```text
<timestamp> [ERROR] [              legalentity] [         create] ext-id-1 - <message>: Error Message: <DBS response body>
```

## Hidden DBS error body

**Symptom.** The log shows only a message such as `400 Bad Request from POST http://...`. The reason for the failure is missing.

**Cause.** Spring `WebClientResponseException.getMessage()` does not contain the response body.

**Fix.** Use one of these options:

- Read the history entry of the task. Sagas copy `wce.getResponseBodyAsString()` into `errorMessage`.
- Enable wiretap logging. `DbsWebClientConfiguration` creates the Reactor Netty `HttpClient` with `wiretap` on the logger named `reactor.netty.http.client.HttpClient`, at level `DEBUG`, in textual format. Set that logger to `DEBUG`:

```yaml
logging:
  level:
    reactor.netty.http.client.HttpClient: DEBUG
```

Wiretap logs full request and response payloads and headers. Do not keep it on in production.

## Base path and service discovery

**Symptom.** A client calls the wrong host, for example `http://user-manager:8080`, even though you set `direct-uri`. Or the client fails with an unknown host or a load balancer error.

**Cause.** All DBS clients extend `CompositeApiClientConfig`. Its `createBasePath()` returns `direct-uri` only when no `ReactiveLoadBalancer.Factory` bean exists in the application context. If Spring Cloud load balancing is active, Stream ignores `direct-uri` and builds the base path from the service ID.

**Fix.** To use `direct-uri`, turn off client-side load balancing:

```yaml
spring:
  cloud:
    loadbalancer:
      enabled: false
backbase:
  communication:
    services:
      usermanager:
        direct-uri: http://localhost:8060
```

The property prefix of each client is `backbase.communication.services.<name>`. Some names have nested keys. For example, `arrangement.manager`, `transaction.manager`, `user.profile` and `payment.order`. See the `*ClientConfig` classes in [`stream-dbs-clients`](https://github.com/Backbase/stream-services/tree/master/stream-dbs-clients/src/main/java/com/backbase/stream/clients/config).

If many services use the same port, set `backbase.communication.http.default-service-port`. It must be a positive number. The client uses it when no service-specific port is set.

## 401 and 403 from DBS

**Symptom.** DBS services return `401 Unauthorized` or `403 Forbidden`.

**Cause.** Stream calls DBS with an OAuth2 client credentials token from the Backbase inter-service web client. Typical causes:

- The client ID, secret or token URI is missing or wrong.
- The token endpoint is not reachable from the service.
- The client has no permission for the API that it calls (`403`).

**Fix.** Check the token settings. The local profiles in the repository use this shape:

```yaml
backbase:
  communication:
    http:
      client-id: bb-client
      client-secret: bb-secret
      access-token-uri: "http://localhost:7779/oauth/token"
```

The values above are local examples. Use the credentials and token URL of your own environment. Older releases used Spring Security `spring.security.oauth2.client.provider.<id>.token-uri`. The [CHANGELOG](https://github.com/Backbase/stream-services/blob/master/CHANGELOG.md) notes that the provider and registration `dbs` were renamed to `bb`. If you upgrade from an old release, update that configuration.

## Tenant header (X-TID) is not propagated

**Symptom.** DBS rejects calls in a multi-tenant environment, or data lands in the wrong tenant.

**Cause.** Stream adds headers in `HeaderForwardingClientFilter` from two sources:

- `backbase.stream.client.additional-headers`: static headers on every DBS call. Use this for single-run tasks such as the bootstrap task.
- Headers from the Reactor subscriber context. They come from the incoming request. `backbase.stream.context.headers-to-forward` lists the header names to forward. The default is `X-TID`. `backbase.stream.context.tenant-http-header-name` sets the tenant header name (default `X-TID`).

Headers from the subscriber context are applied after the static headers and replace them with the same name.

**Fix.** For a task that runs without an incoming request, set the tenant statically:

```yaml
backbase:
  stream:
    client:
      additional-headers:
        X-TID: tenant1
```

For a service that receives requests, make sure the caller sends `X-TID` and that the header name is in `headers-to-forward`. Set the `HeaderForwardingClientFilter` logger to `DEBUG` to see which headers are added to each request.

## Duplicate job role or function group errors

### `Duplicate key ... (attempted merging values class FunctionGroupItem ...)`

**Symptom.** Ingestion fails with this message (fixed in 11.3.0).

**Cause.** A service agreement has a local (CUSTOM) job role with the same name as a reference job role. This happens, for example, after you copy a reference job role in the UI. Older versions built a map of job roles by name and failed on the clash.

**Fix.** Upgrade to 11.3.0 or later. `LegalEntitySaga`, `ServiceAgreementSagaV2`, `ProductIngestionSaga` and `ApprovalSaga` now call `FunctionGroupUtils.functionGroupsByName`. On a name clash it prefers the `REFERENCE` job role and logs a warning: `Found <n> function groups named '<name>' visible to service agreement <id>: ...`. If you see this warning, rename or delete the duplicate local job role to remove the ambiguity.

### `You can not mix the same function group with and without data groups combinations`

**Symptom.** Assigning permissions fails with this message (fixed in 11.5.0).

**Cause.** A reference job role and a same-named local copy were both visible, and Stream resolved the wrong one.

**Fix.** Upgrade to 11.5.0 or later. `AccessGroupService.setupFunctionGroups` now keeps an already resolved job role ID when the name matches. Otherwise it resolves a local (DEFAULT) job role to the one owned by the service agreement, and any other job role to the REFERENCE one. It always sets the service agreement ID with the job role ID. `AccessGroupService.setupJobRoleForSa`, `CustomerAccessGroupSaga` and `UpdatedServiceAgreementSaga` use the same rules.

## Batch response validation failures

**Symptom.** A saga step fails with a `WebClientResponseException` whose message contains `Failed item in the batch for <operation>: status <code> for resource <id>, errors: [...]`.

**Cause.** DBS batch endpoints (for example, in access control) return HTTP 200 for the batch, and a status for each item. `BatchResponseUtils.checkBatchResponseItem` throws when an item status is not 2xx. The check is on by default.

**Fix.** Read the `errors` list in the message, and fix the item named by `<id>`. To log failed items as errors and continue instead of failing the step, set:

```yaml
backbase:
  stream:
    dbs:
      batch:
        validate-atomic-response: false
```

With the check off, the step can finish while some items are not stored. Use this only when partial results are acceptable.

## 503 from the Investment Service

**Symptom.** Investment ingestion logs `503 Service Unavailable` responses, or requests wait for a long time.

**Cause.** The ingestion sends too many parallel requests. The client retries on `409` and `503`, but a heavy load keeps the service overloaded.

**Fix.** Lower the load with these settings:

| Property | Default | Effect |
|---|---|---|
| `backbase.communication.services.investment.http-client.max-connections` | `50` | Maximum open connections to the Investment Service. |
| `backbase.communication.services.investment.http-client.pending-acquire-timeout-millis` | `90000` | Time a request waits for a free connection. |
| `backbase.communication.services.investment.http-client.read-timeout-seconds` | `30` | Read timeout. |
| `backbase.bootstrap.ingestions.investment.config.asset.market-concurrency` | `5` | Parallel market calls. |
| `backbase.bootstrap.ingestions.investment.config.asset.market-special-day-concurrency` | `5` | Parallel market special day calls. |
| `backbase.bootstrap.ingestions.investment.config.asset.asset-category-concurrency` | `5` | Parallel asset category calls. |
| `backbase.bootstrap.ingestions.investment.config.asset.asset-category-type-concurrency` | `5` | Parallel asset category type calls. |
| `backbase.bootstrap.ingestions.investment.config.allocation.allocation-concurrency` | `5` | Parallel allocation calls. |

The same `http-client` block exists for `backbase.communication.services.investment-caboose`. See [Investment Ingestion](Investment-Ingestion) for details.

## Transaction `sequenceNumber` returns 400

**Symptom.** The transaction composition push API returns `HTTP 400` for a transaction.

**Cause.** Since 11.4.0 Stream uses Transaction Manager service-api v4. The `sequenceNumber` field is required on the composition push API and on the Stream transaction event schema. A missing or invalid value gives `400`.

**Fix.** Send a valid `sequenceNumber` with each transaction. For the event, pull and bootstrap paths, Stream fills a blank or invalid value. It uses the `externalId` when this is numeric and at most 20 characters. Otherwise it uses `"0"`. See [Transactions and Payment Orders](Transactions-and-Payment-Orders).

## Other checks

- **Wrong version after upgrade.** Compare your configuration with the "Breaking" entries in the [CHANGELOG](https://github.com/Backbase/stream-services/blob/master/CHANGELOG.md).
- **Generated client mismatch.** Do not edit files under `target/generated-sources/`. Change the OpenAPI spec and rebuild. See [Extending Stream](Extending-Stream).
