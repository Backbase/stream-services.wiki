# Getting Started

This page shows how to build Stream Services and how to start using them. It is for developers who want to use a saga in their own Spring Boot application (Option A), run a composition service locally (Option B), or bootstrap a legal entity hierarchy (Option C). For the design behind the sagas, read [Architecture](Architecture) and [Sagas](Sagas).

## Choose a path

| I want to... | Go to |
|---|---|
| Call a saga from my own Spring Boot application | [Option A](#option-a-use-a-saga-as-a-library) |
| Run a deployable composition service on my machine | [Option B](#option-b-run-a-composition-service-locally) |
| Create the root legal entity, job roles and admin users once | [Option C](#option-c-run-the-bootstrap-task) |
| Try the services in a Docker Compose environment | [End-to-end environment](#end-to-end-docker-compose-environment) |

## Prerequisites

| Requirement | Detail |
|---|---|
| JDK | 25. The root [pom.xml](https://github.com/Backbase/stream-services/blob/master/pom.xml) sets `java.version` to `25`, and CI builds with Temurin 25. |
| Maven | A Maven installation. The repository has no Maven wrapper. |
| Backbase Maven repository | Read access to `https://repo.backbase.com/repo`. The parent POM (`com.backbase.buildingblocks:backbase-parent`) and the Backbase BOM are not on Maven Central. |

### Maven settings

The build resolves artifacts and Maven plugins from `repo.backbase.com`. The CI workflow ([build.yml](https://github.com/Backbase/stream-services/blob/master/.github/workflows/build.yml)) generates a `settings.xml` with two repositories and two matching server entries. Use the same ids locally:

| Id | Used for | URL |
|---|---|---|
| `backbase` | Artifact repository | `https://repo.backbase.com/repo` |
| `backbase-plugins` | Plugin repository | `https://repo.backbase.com/repo` |

Add the credentials of your Backbase repository account to `~/.m2/settings.xml`. Read them from environment variables so that no secret is stored in the file:

```xml
<settings>
  <servers>
    <server>
      <id>backbase</id>
      <username>${env.REPO_USERNAME}</username>
      <password>${env.REPO_PASSWORD}</password>
    </server>
    <server>
      <id>backbase-plugins</id>
      <username>${env.REPO_USERNAME}</username>
      <password>${env.REPO_PASSWORD}</password>
    </server>
  </servers>
  <!-- Define the repository and pluginRepository entries for the two ids above in a profile. -->
</settings>
```

## Build

Clone the repository and run Maven from the root.

```bash
# Full build without compiling or running tests
mvn clean install -Dmaven.test.skip=true

# One module and the modules it depends on
mvn clean install -pl stream-legal-entity/legal-entity-core -am

# Full build with tests
mvn clean install
```

### Test flags

| Property | Effect | Defined in |
|---|---|---|
| `-Dmaven.test.skip=true` | Skips compiling and running all tests. | Maven |
| `-Dskip.unit.tests=true` | Skips unit tests (Surefire). | `stream-sdk/stream-starter/pom.xml` |
| `-Dskip.integration.tests=true` | Skips integration tests (Failsafe). | `stream-sdk/stream-starter/pom.xml`, `stream-compositions/pom.xml` |

The root POM sets `maven.test.failure.ignore=true`. A failing test does not fail the build, so check the Surefire and Failsafe reports or the log output. Use `-Dmaven.test.failure.ignore=false` to make failures fail the build.

Do not edit files under `target/generated-sources/`. The API clients and models are generated from OpenAPI specs; change the spec instead.

## Option A: Use a saga as a library

Each ingestion domain is a Maven module with a saga class. You add the module as a dependency, import its configuration class and call the saga. The saga calls the Backbase Digital Banking Services (DBS) APIs for you.

### 1. Add the dependency

All modules use the group id `com.backbase.stream`. The version is the repository version (see [Release and Versioning](Release-and-Versioning)). For the legal entity saga:

```xml
<dependency>
  <groupId>com.backbase.stream</groupId>
  <artifactId>legal-entity-core</artifactId>
  <version>${stream-services.version}</version>
</dependency>
```

`legal-entity-core` brings the DBS clients (`stream-dbs-clients`) and the product, limits, contacts, loans, audiences and customer profile modules it uses. Other sagas live in their own modules, for example `stream-product`, `stream-transactions` and `stream-payment-order`. See [Sagas](Sagas) for the full list.

Your application also needs the Spring Boot version that matches the Backbase BOM and the Backbase parent POM. Use `com.backbase.buildingblocks:backbase-parent` as your parent, as this repository does.

### 2. Import the configuration

Stream does not use component scanning. Import the saga configuration class explicitly:

```java
@SpringBootApplication
@Import(LegalEntitySagaConfiguration.class)
public class MyIngestionApplication {

    public static void main(String[] args) {
        SpringApplication.run(MyIngestionApplication.class, args);
    }
}
```

`LegalEntitySagaConfiguration` (package `com.backbase.stream.configuration`) registers the `LegalEntitySaga` bean. It imports the product, access control, limits, contacts, loans, audiences, plan and customer profile configurations.

The DBS clients are registered by `DbsApiClientsAutoConfiguration` through `spring.factories` in `stream-dbs-clients`. You do not import it yourself.

### 3. Configure DBS connectivity

Each DBS client reads its settings from `backbase.communication.services.<name>`. The client classes extend `CompositeApiClientConfig`, which adds a `direct-uri` property. Use `direct-uri` when you call services without service discovery, and set `spring.cloud.loadbalancer.enabled` to `false` so that the direct URI is used.

Example `application.yml` for the legal entity saga. The `direct-uri` and `sink` values come from the local profile of the legal entity composition service:

```yaml
spring:
  cloud:
    config:
      enabled: false
    loadbalancer:
      enabled: false

backbase:
  communication:
    http:
      client-id: <your-client-id>         # OAuth client credentials used to call DBS
      client-secret: <your-client-secret>
      access-token-uri: http://localhost:7779/oauth/token
    services:
      usermanager:
        direct-uri: http://localhost:8060
      access-control:
        direct-uri: http://localhost:8040
      arrangement:
        manager:
          direct-uri: http://localhost:8050
      user:
        profile:
          direct-uri: http://localhost:8061
      identity:
        integration:
          direct-uri: http://localhost:8070

  stream:
    client:
      additional-headers:
        x-tid: t1                         # tenant id, only in multi-tenant environments
    legalentity:
      sink:
        useIdentityIntegration: true
        userProfileEnabled: true
```

The hostnames and ports above are local examples. Replace them with your own. Add a `direct-uri` for every DBS service your saga calls. The property prefixes are defined in the client classes under [stream-dbs-clients](https://github.com/Backbase/stream-services/tree/master/stream-dbs-clients/src/main/java/com/backbase/stream/clients/config), for example `backbase.communication.services.access-control` in `AccessControlClientConfig`.

Authentication uses OAuth 2.0 client credentials through the Backbase Service SDK. Take the client id, secret and token URI from your environment. Never commit them. The web client module also supports the standard Spring registration `spring.security.oauth2.client.registration.bb.*` with `spring.security.oauth2.client.provider.bb.token-uri`.

`backbase.stream.client.additional-headers` adds headers to every DBS request. Use it for `x-tid` in multi-tenant setups.

### 4. Call the saga

Build a `LegalEntityTask` from a `LegalEntity` and pass it to `executeTask`. The method returns a `Mono`, so subscribe or chain it. Nothing runs until you subscribe.

```java
@Service
@RequiredArgsConstructor
public class LegalEntityIngestionService {

    private final LegalEntitySaga legalEntitySaga;

    public Mono<LegalEntityTask> ingest() {
        LegalEntity legalEntity = new LegalEntity()
            .externalId("model-bank")
            .name("Bank")
            .realmName("backbase")
            .legalEntityType(LegalEntityType.BANK);

        return legalEntitySaga.executeTask(new LegalEntityTask(legalEntity));
    }
}
```

The returned task holds the result. `task.getHistory()` lists each step with its entity, operation and result. On failure the saga emits a `StreamTaskException` that carries the task. See [Legal Entity Ingestion](Legal-Entity-Ingestion) for the full model and steps.

To process many tasks with batching and a unit-of-work repository, use `LegalEntityUnitOfWorkExecutor`. Its settings come from `backbase.stream.legalentity.sink` (class `LegalEntitySagaConfigurationProperties`):

| Property | Default | Purpose |
|---|---|---|
| `useIdentityIntegration` | `true` | Use the identity integration service. |
| `userProfileEnabled` | `false` | Create user profiles. |
| `serviceAgreementUpdateEnabled` | `false` | Update service agreements. |
| `serviceAgreementPurposes` | none | Set of service agreement purposes. |
| `concurrency` | `1` | Concurrency for job role creation and assignment (minimum 1). |

See [Configuration](Configuration) for all properties.

## Option B: Run a composition service locally

The composition services in [stream-compositions/services](https://github.com/Backbase/stream-services/tree/master/stream-compositions/services) are deployable Spring Boot applications. Each has an `application-local.yml` with local defaults. See [Stream Compositions](Stream-Compositions) for what each service does.

```bash
cd stream-compositions/services/legal-entity-composition-service
mvn spring-boot:run -Dspring-boot.run.profiles=local
```

| Service | Local port |
|---|---|
| `legal-entity-composition-service` | 9001 |
| `product-catalog-composition-service` | 9002 |
| `product-composition-service` | 9003 |
| `transaction-composition-service` | 9004 |
| `payment-order-composition-service` | 9005 |

### Infrastructure the local profile expects

The `local` profile of `legal-entity-composition-service` points to these endpoints on `localhost`:

| Dependency | Setting | Local value |
|---|---|---|
| ActiveMQ | `spring.activemq.broker-url` | `tcp://localhost:61616` |
| Eureka registry | `eureka.client.serviceUrl.defaultZone` | `http://localhost:8761/eureka/` |
| Token converter (OAuth token endpoint) | `backbase.communication.http.access-token-uri` | `http://localhost:7779/oauth/token` |
| User Manager | `backbase.communication.services.usermanager.direct-uri` | `http://localhost:8060` |
| Access Control | `backbase.communication.services.access-control.direct-uri` | `http://localhost:8040` |
| Arrangement Manager | `backbase.communication.services.arrangement.manager.direct-uri` | `http://localhost:8050` |
| User Profile Manager | `backbase.communication.services.user.profile.direct-uri` | `http://localhost:8061` |
| Identity integration service | `backbase.communication.services.identity.integration.direct-uri` | `http://localhost:8070` |
| Legal entity integration service | `backbase.communication.services.stream.legal-entity.integration.direct-uri` | `http://localhost:7001` |
| Product composition service | `backbase.communication.services.stream.product.composition.direct-uri` | `http://localhost:9003` |

The profile also sets `backbase.communication.http.client-secret` (a placeholder value) and `backbase.stream.client.additional-headers.x-tid` to `t1`. The service needs a running DBS stack or stubs for the services you use. If you start only this service, calls to missing dependencies fail at runtime. Disable what you do not need, for example `backbase.stream.compositions.legal-entity.chains.product-composition.enabled: false`, which the local profile already sets.

Override any value with Spring Boot mechanisms: a custom profile, environment variables or `-D` arguments.

## Option C: Run the bootstrap task

The bootstrap task creates the root legal entity, its subsidiaries, reference job roles, administrators and product groups from configuration. It runs once and exits. It is a Spring Cloud Task (`legal-entity-bootstrap-task`) that calls `LegalEntitySaga` with the `bootstrap.legalEntity` configuration.

The module is in [stream-legal-entity/legal-entity-bootstrap-task](https://github.com/Backbase/stream-services/tree/master/stream-legal-entity/legal-entity-bootstrap-task). See [Bootstrap Task](Bootstrap-Task) for the configuration model and options.

The composition service can also run the same bootstrap on start when you set `bootstrap.enabled: true`. The local profile defaults to `false`.

## End-to-end Docker Compose environment

The [e2e-tests](https://github.com/Backbase/stream-services/tree/master/e2e-tests) folder has a `docker-compose.yaml` for a minimal multi-tenant setup. It starts MySQL, ActiveMQ, WireMock, the registry, token converter, identity, access control, user manager, identity integration service, arrangement manager, transaction manager and audit service. It then runs two Stream components. The compose services `product-catalog-task` and `product-composition` are in the `accounts` profile, and `edge` and `business-app` are in the `web` profile, so they do not start by default.

| Compose service | Component | Tenant |
|---|---|---|
| `legal-entity-bootstrap-task` | `legal-entity-bootstrap-task` | `tmt` |
| `legal-entity-composition` | `legal-entity-composition-service` | `tbb` |

The versions and the image registry come from [e2e-tests/.env](https://github.com/Backbase/stream-services/blob/master/e2e-tests/.env) (`BB_VERSION`, `STREAM_VERSION`, `STREAM_REGISTRY`). The images come from `repo.backbase.com`, so you must be logged in to that Docker registry.

```bash
cd e2e-tests
docker compose up -d

# Check the result of each Stream component
docker compose ps legal-entity-bootstrap-task
docker compose ps legal-entity-composition
```

The tests are not automated. You validate by checking that the bootstrap task exits successfully and that the composition service is healthy. See the [e2e-tests README](https://github.com/Backbase/stream-services/blob/master/e2e-tests/README.md).

## Next steps

- [Architecture](Architecture): modules and the saga model.
- [Legal Entity Ingestion](Legal-Entity-Ingestion) and [Product Ingestion](Product-Ingestion): the most common ingestion flows.
- [Configuration](Configuration): all configuration properties.
- [Extending Stream](Extending-Stream): add your own saga or customize an existing one.
- [Troubleshooting](Troubleshooting): common build and runtime problems.
