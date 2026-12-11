# Extending Stream (Developer Guide)

This page is for contributors to Stream Services and for teams that extend it with their own domains. It explains how to add a saga module, a DBS client, a model change and a composition endpoint, and how to test them. It adds context and examples to the rules in [AGENTS.md](https://github.com/Backbase/stream-services/blob/master/AGENTS.md). When this page and AGENTS.md disagree, AGENTS.md wins.

For the concepts behind this guide, read [Architecture](Architecture) and [Ingestion Sagas](Sagas) first. For branch, changelog and PR rules, see [Release and Versioning](Release-and-Versioning).

## Ground rules in one minute

| Rule | Why |
|---|---|
| Everything returns `Mono` or `Flux`. Never call `.block()` or `.subscribe()` in a saga or service. | The worker runs on a small set of scheduler threads. Blocking stalls every unit of work. |
| Every domain uses a task, a saga and a unit-of-work executor. | The SDK handles retries, state and threading for you. |
| Library modules declare beans with `@Bean` in a `*Configuration` class. No `@Component`, `@Service` or `@ComponentScan`. | Applications choose what to load with `@Import`. Only composition service applications use `@ComponentScan("com.backbase.stream")`. |
| Never edit `target/generated-sources/`. Change the spec and rebuild. | The next build overwrites your edit. |
| Never hardcode versions in a module `pom.xml`. | Versions are root `pom.xml` properties. CI sets the project version. |

Existing code does not always follow these rules. For example, `LimitsSaga.rollBack` returns `null`. Follow AGENTS.md, not the oldest module you find.

## 1. Add a new saga or domain module

The smallest real examples are [`stream-limits`](https://github.com/Backbase/stream-services/tree/master/stream-limits) and [`stream-loans`](https://github.com/Backbase/stream-services/tree/master/stream-loans). The reference saga for style is [`LegalEntitySaga`](https://github.com/Backbase/stream-services/blob/master/stream-legal-entity/legal-entity-core/src/main/java/com/backbase/stream/LegalEntitySaga.java).

```mermaid
flowchart LR
    S[Your service] -->|prepareUnitOfWork| E[UnitOfWorkExecutor]
    E -->|executeUnitOfWork| R[(UnitOfWorkRepository)]
    E -->|executeTask| G[Saga]
    G -->|DBS API calls| C[stream-dbs-clients]
    G -->|task.info / task.error| T[Task history]
```

### Step 1. Create the Maven modules

`stream-limits` has a `pom` parent and one `-core` jar module.

```
stream-<domain>/
  pom.xml                      # packaging pom, parent stream-services, lists <module>
  <domain>-core/
    pom.xml                    # packaging jar
    src/main/java/...
    src/test/java/...
```

Register the new parent in the `<modules>` list of the root `pom.xml`. The `-core` pom depends on `stream-dbs-clients` and `stream-worker`, both with `${project.version}`:

```xml
<dependencies>
    <dependency>
        <groupId>com.backbase.stream</groupId>
        <artifactId>stream-dbs-clients</artifactId>
        <version>${project.version}</version>
    </dependency>
    <dependency>
        <groupId>com.backbase.stream</groupId>
        <artifactId>stream-worker</artifactId>
        <version>${project.version}</version>
    </dependency>
    <dependency>
        <groupId>io.projectreactor</groupId>
        <artifactId>reactor-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

Do not write a `<version>` for the module itself. It is set by CI. The parent `<version>` in the new poms must match the current repository version.

### Step 2. Write the task

The task wraps the aggregate your saga ingests. AGENTS.md requires `super(data.getExternalId())`, a `getData()` accessor, `@Data` and `@EqualsAndHashCode(callSuper = true)`. `getName()` is abstract in `StreamTask`.

```java
@Data
@EqualsAndHashCode(callSuper = true)
public class WidgetTask extends StreamTask {

    private final Widget data;

    public WidgetTask(Widget data) {
        super(data.getExternalId());
        this.data = data;
    }

    @Override
    public String getName() {
        return "widget";
    }
}
```

`LimitsTask` also stores the DBS response in a `response` field. Add fields like this when a caller needs the created ids.

### Step 3. Write the saga

A saga implements `StreamTaskExecutor<T>`. Both methods are mandatory. `rollBack` returns `Mono.just(task)`, never `null`.

```java
@Slf4j
@RequiredArgsConstructor
public class WidgetSaga implements StreamTaskExecutor<WidgetTask> {

    private static final String WIDGET = "WIDGET";
    private static final String UPSERT_WIDGET = "upsert-widget";
    private static final String CREATED = "created";
    private static final String FAILED = "failed";

    private final WidgetServiceApi widgetApi;
    private final WidgetWorkerConfigurationProperties properties;

    @Override
    public Mono<WidgetTask> executeTask(WidgetTask task) {
        if (!properties.isEnabled()) {
            log.info("Widget ingestion is disabled, skipping");
            return Mono.just(task);
        }
        return upsertWidget(task)
            .flatMap(this::nextStep);
    }

    @Override
    public Mono<WidgetTask> rollBack(WidgetTask task) {
        return Mono.just(task);
    }

    private Mono<WidgetTask> upsertWidget(WidgetTask task) {
        String externalId = task.getData().getExternalId();
        return widgetApi.createWidget(/* map task.getData() */)
            .doOnNext(response -> task.info(WIDGET, UPSERT_WIDGET, CREATED, externalId,
                response.getId(), "Widget %s created", externalId))
            .thenReturn(task)
            .onErrorResume(throwable -> {
                if (throwable instanceof WebClientResponseException wce) {
                    task.error(WIDGET, UPSERT_WIDGET, FAILED, externalId, null, wce,
                        wce.getResponseBodyAsString(), "Unexpected Web Client Exception");
                } else {
                    task.error(WIDGET, UPSERT_WIDGET, FAILED, externalId, null, throwable,
                        throwable.getMessage(), "Unexpected Error");
                }
                return Mono.error(new StreamTaskException(task, throwable, "Failed to upsert widget"));
            });
    }

    private Mono<WidgetTask> nextStep(WidgetTask task) {
        return Mono.just(task); // a step with nothing to do returns the task
    }
}
```

Points to keep in mind:

- Each step takes the task and returns `Mono<Task>`. Chain steps with `.flatMap()`.
- Use `String.format` placeholders (`%s`) in `task.info` and `task.error` messages. Do not use `{}`. Pass response bodies as `errorMessage`, not in the message.
- Use `private static final String` constants for entity, operation and result. Entities are `UPPER_SNAKE`, operations are kebab-case. Results are one of `created`, `updated`, `exists`, `failed`, `rejected`, `skipped`.
- Make get-or-create idempotent: `lookup.switchIfEmpty(Mono.defer(() -> create(...)))`. A lookup by external id maps `WebClientResponseException.NotFound` to `Mono.empty()`.
- Keep retries out of the saga. The unit of work retries failed tasks.
- When a saga calls another saga for a child task, merge the history with `parent.addHistory(child.getHistory())` and set the parent to `FAILED` if the child failed. See `UpdatedServiceAgreementSaga.mergeTaskResult`.

### Step 4. Write the unit of work executor

The executor is a thin subclass. It builds units of work from your input. `LimitsUnitOfWorkExecutor` shows the shape:

```java
public class WidgetUnitOfWorkExecutor extends UnitOfWorkExecutor<WidgetTask> {

    public WidgetUnitOfWorkExecutor(UnitOfWorkRepository<WidgetTask, String> repository,
        StreamTaskExecutor<WidgetTask> streamTaskExecutor,
        StreamWorkerConfiguration streamWorkerConfiguration) {
        super(repository, streamTaskExecutor, streamWorkerConfiguration);
    }

    public Flux<UnitOfWork<WidgetTask>> prepareUnitOfWork(List<Widget> items) {
        String unitOfWorkId = "widgets-" + System.currentTimeMillis();
        return Flux.fromIterable(items)
            .map(item -> UnitOfWork.from(unitOfWorkId, new WidgetTask(item)));
    }

    public Flux<UnitOfWork<WidgetTask>> prepareUnitOfWork(Flux<Widget> items) {
        return items.buffer(streamWorkerConfiguration.getBufferSize()).flatMap(this::prepareUnitOfWork);
    }
}
```

The base class sets state (`ACCEPTED`, `IN_PROGRESS`, `COMPLETED`, `FAILED`, `FAILED_RETRIES_EXHAUSTED`), retries failed units up to `maxRetries`, and runs tasks on a scheduler sized by `taskExecutors`. Do not re-implement any of this.

The repository interface is one line:

```java
public interface WidgetUnitOfWorkRepository extends UnitOfWorkRepository<WidgetTask, String> {
}
```

### Step 5. Add worker properties

Worker properties extend `StreamWorkerConfiguration` and use the prefix `backbase.stream.<domain>.worker`.

```java
@ConfigurationProperties(prefix = "backbase.stream.widget.worker")
@Data
public class WidgetWorkerConfigurationProperties extends StreamWorkerConfiguration {
    private boolean continueOnError;
    private boolean enabled = true;
}
```

`StreamWorkerConfiguration` provides these defaults:

| Property | Default |
|---|---|
| `taskExecutors` | `1` |
| `maxRetries` | `3` |
| `bufferSize` | `10` |
| `bufferMaxTime` | `100ms` |
| `retryDuration` | `1m` |
| `rateLimit` | `-1` |

Set defaults as field initializers. Do not rename an existing prefix.

### Step 6. Wire the beans

Declare beans in a `*Configuration` class. Register the properties with `@EnableConfigurationProperties`. Add the in-memory repository behind the `backbase.stream.persistence` condition.

```java
@EnableConfigurationProperties(WidgetWorkerConfigurationProperties.class)
@RequiredArgsConstructor
@Configuration
public class WidgetServiceConfiguration {

    private final WidgetWorkerConfigurationProperties properties;

    @Bean
    public WidgetSaga widgetSaga(WidgetServiceApi widgetServiceApi) {
        return new WidgetSaga(widgetServiceApi, properties);
    }

    public static class InMemoryWidgetUnitOfWorkRepository
        extends InMemoryReactiveUnitOfWorkRepository<WidgetTask> implements WidgetUnitOfWorkRepository {
    }

    @Bean
    @ConditionalOnProperty(name = "backbase.stream.persistence", havingValue = "memory", matchIfMissing = true)
    public WidgetUnitOfWorkRepository widgetUnitOfWorkRepository() {
        return new InMemoryWidgetUnitOfWorkRepository();
    }

    @Bean
    public WidgetUnitOfWorkExecutor widgetUnitOfWorkExecutor(WidgetUnitOfWorkRepository repository,
        WidgetSaga saga, WidgetWorkerConfigurationProperties properties) {
        return new WidgetUnitOfWorkExecutor(repository, saga, properties);
    }
}
```

The `matchIfMissing = true` condition means the in-memory repository is the default. A project that stores units of work elsewhere sets `backbase.stream.persistence` to another value and provides its own repository bean.

Then add the class to the `@Import` list of every aggregator that needs the domain. `LegalEntitySagaConfiguration` already imports `LimitsServiceConfiguration` this way. Library beans should be `@ConditionalOnMissingBean` so applications can override them.

### Step 7. Add a service facade

Expose a small service that applications call. It prepares the units and executes them:

```java
return executor.prepareUnitOfWork(items)
    .flatMap(executor::executeUnitOfWork)
    .flatMap(unit -> Flux.fromIterable(unit.getStreamTasks()));
```

`LimitsService` follows this shape. Do not copy its user-id handling. It subscribes inside a `map`, which breaks the no-`subscribe()` rule.

### Step 8. Test it

See [section 5](#5-testing-conventions). A new module needs a saga test, a mapper test (if you add a MapStruct mapper) and a configuration test.

## 2. Add a new DBS client to `stream-dbs-clients`

DBS API specs are not in the repository. They are Maven `zip` artifacts with the classifier `api`. The module unpacks them and generates reactive `WebClient` wrappers with the boat plugin. The five steps below use the limits client as the example.

### Step 1. Unpack the spec

Add an `artifactItem` to the `unpack` execution of `maven-dependency-plugin` in `stream-dbs-clients/pom.xml`. The `limit` version comes from the Backbase BOM (`backbase-bom.version` in the root `pom.xml`), so the item has no `<version>`.

```xml
<artifactItem>
    <groupId>com.backbase.dbs.limit</groupId>
    <artifactId>limit</artifactId>
    <classifier>api</classifier>
    <type>zip</type>
    <outputDirectory>${project.build.directory}/yaml</outputDirectory>
    <overWrite>true</overWrite>
</artifactItem>
```

### Step 2. Generate the client

Add a `generate-webclient-embedded` execution to the `boat-maven-plugin` in the same pom. The `apiPackage` follows `com.backbase.<service>.api.service.v<N>`.

```xml
<execution>
    <id>generate-limit-client-api-code</id>
    <goals>
        <goal>generate-webclient-embedded</goal>
    </goals>
    <phase>generate-sources</phase>
    <configuration>
        <openapiNormalizer>REFACTOR_ALLOF_WITH_PROPERTIES_ONLY=true</openapiNormalizer>
        <inputSpec>${project.build.directory}/yaml/limit/limit-service-api-v2*.yaml</inputSpec>
        <apiPackage>com.backbase.dbs.limit.api.service.v2</apiPackage>
        <modelPackage>com.backbase.dbs.limit.api.service.v2.model</modelPackage>
        <configOptions>
            <useBeanValidation>false</useBeanValidation>
        </configOptions>
    </configuration>
</execution>
```

### Step 3. Create the client configuration

Create `<Svc>ClientConfig` in `com.backbase.stream.clients.config`. It extends `CompositeApiClientConfig`, declares a `SERVICE_ID` constant and builds the `ApiClient` from `getWebClient()` and `createBasePath()`. Copy `LimitsClientConfig` for one API, or `PortfolioApiConfiguration` for several.

```java
@Configuration
@ConfigurationProperties("backbase.communication.services.limit")
public class LimitsClientConfig extends CompositeApiClientConfig {

    public static final String LIMITS_SERVICE_ID = "limit";

    public LimitsClientConfig() {
        super(LIMITS_SERVICE_ID);
    }

    @Bean
    @ConditionalOnMissingBean
    public ApiClient limitApiClient(ObjectMapper legacyObjectMapper, DateFormat dateFormat) {
        return new ApiClient(getWebClient(), legacyObjectMapper, dateFormat)
            .setBasePath(createBasePath());
    }

    @Bean
    @ConditionalOnMissingBean
    public LimitsServiceApi limitsServiceApi(ApiClient limitApiClient) {
        return new LimitsServiceApi(limitApiClient);
    }
}
```

The service id is the host name used for discovery. It can differ from the property segment (`usermanager` and `user-manager`). Never build a `WebClient` or a base URL by hand, and never forward headers by hand. To change every DBS call, add an `InterServiceWebClientCustomizer` bean.

### Step 4. Register it

Add the class to the `@Import` list of `DbsApiClientsAutoConfiguration`. That class is registered in `META-INF/spring.factories`, not in an `AutoConfiguration.imports` file.

### Step 5. Test it

Add an `ApplicationContextRunner` test. See [`ApprovalClientConfigTest`](https://github.com/Backbase/stream-services/blob/master/stream-dbs-clients/src/test/java/com/backbase/stream/clients/config/ApprovalClientConfigTest.java) and the example in [section 5](#5-testing-conventions).

### Configure the target

Operators set the client address with the property prefix you chose:

```yaml
backbase:
  communication:
    services:
      limit:
        direct-uri: http://limit:8080   # used when client-side load balancing is off
```

See [Configuration](Configuration) for the full client settings.

To change the version of an existing DBS API, change `backbase-bom.version` in the root `pom.xml`, or the explicit `<version>` of the item in `stream-dbs-clients/pom.xml` if it has one. Do not edit generated code.

## 3. Change a stream model or composition API

Models and APIs are defined in OpenAPI specs. You change the spec. The build generates the Java code.

| What | Spec location | Generated into |
|---|---|---|
| Stream models (legal entity, approvals, portfolio, product catalog) | [`api/<domain>/openapi.yaml`](https://github.com/Backbase/stream-services/tree/master/api) | `stream-models/*-model` |
| Composition service API | `stream-compositions/api/service-api/<domain>-composition-api/src/main/resources/service-api-v2.yaml` | The composition service, in its own `pom.xml` |
| Composition integration API (what an integration service implements) | `stream-compositions/api/integrations-api/<domain>-integration-api/src/main/resources/service-api-v2.yaml` | The composition service, as a `WebClient` client |
| Cursor API | `stream-compositions/api/cursors-api/<domain>-cursor-api/src/main/resources/service-api-v2.yaml` | The composition service, as a `WebClient` client |
| Event schemas | `stream-compositions/events/events/<domain>/*.json` | Event classes |

Steps:

1. Edit the spec. Do not edit the generated classes.
2. Rebuild the module that generates the code, with its upstream modules:

   ```bash
   mvn clean install -pl stream-models/legal-entity-model -am
   ```

3. Fix the code that fails to compile. Update the MapStruct mappers, which are interfaces named `<Thing>Mapper` in a `mapper` package.
4. Update tests and `CHANGELOG.md`. Mark an incompatible change with `**Breaking:**`.

### Spec validation

Each composition API module validates its spec with the boat `validate` goal and `failOnWarning=true`. A warning in the spec breaks the build.

```xml
<execution>
    <id>boat-validation</id>
    <phase>generate-sources</phase>
    <goals>
        <goal>validate</goal>
    </goals>
    <configuration>
        <input>src/main/resources/service-api-v2.yaml</input>
        <failOnWarning>true</failOnWarning>
    </configuration>
</execution>
```

To check only the spec, build the API module:

```bash
mvn clean install -pl stream-compositions/api/service-api/transaction-composition-api
```

### Rules for specs

- Never use DBS models in composition API specs or stream models. Define Stream models.
- Keep `openapi.generator.maven.plugin.deduplicateSchemas=false` in `stream-compositions/pom.xml`.
- `boat-maven-plugin.version` is set in the root `pom.xml` and in `stream-compositions/pom.xml`. Change both together.
- Composition APIs are versioned by file name (`service-api-v2.yaml`). A new incompatible version is a new file and a new generated package, not an edit of the old one.

## 4. Add a composition endpoint or integration client

Composition services are the deployable Spring Boot applications under [`stream-compositions/services`](https://github.com/Backbase/stream-services/tree/master/stream-compositions/services). See [Stream Compositions](Stream-Compositions) for what each one does. The package layout, taken from `transaction-composition-service`:

```
com.backbase.stream.compositions.<domain>
  <Domain>CompositionApplication     # @SpringBootApplication + @ComponentScan("com.backbase.stream")
  http/                              # thin controllers
  handlers/                          # event handlers
  core/config                        # properties and client configuration
  core/mapper
  core/model
  core/service, core/service/impl
```

### Add an endpoint

1. Edit the composition API spec (`service-api-v2.yaml`) and add the path and schemas. See [section 3](#3-change-a-stream-model-or-composition-api).
2. Rebuild the composition service. The `generate-spring-boot-embedded` execution in the service `pom.xml` generates a reactive interface, for example `TransactionCompositionApi`.
3. Implement the new method in the controller. The controller only maps the request and delegates to an `*IngestionService`.

   ```java
   @RestController
   @AllArgsConstructor
   public class TransactionController implements TransactionCompositionApi {
       private final TransactionIngestionService transactionIngestionService;
       private final TransactionMapper mapper;

       @Override
       public Mono<ResponseEntity<TransactionIngestionResponse>> pullTransactions(
               Mono<TransactionPullIngestionRequest> request, ServerWebExchange exchange) {
           return request
               .map(this::buildPullRequest)
               .flatMap(transactionIngestionService::ingestPull)
               .map(this::mapIngestionToResponse);
       }
   }
   ```

4. Put the logic in `core/service/impl`. Chaining to other compositions (legal entity to product to transaction or payment order) happens only in the `*PostIngestionServiceImpl` classes, driven by the `chains` properties.
5. Add properties under `backbase.stream.compositions.<domain>` in a `*ConfigurationProperties` class. Event publishing uses `events.enableCompleted` and `events.enableFailed`.
6. Document new properties in `application.yml`. Every service has `application.yml` and `application-local.yml`.

### Add an integration client

An integration service is a separate service that supplies data to a composition. The composition calls it through a generated client. In the service `pom.xml`:

```xml
<execution>
    <id>generate-transaction-integration-client-code</id>
    <phase>generate-sources</phase>
    <goals>
        <goal>generate-webclient-embedded</goal>
    </goals>
    <configuration>
        <inputSpec>${project.basedir}/../../api/integrations-api/transaction-integration-api/src/main/resources/service-api-v2.yaml</inputSpec>
        <apiPackage>com.backbase.stream.compositions.transaction.integration.client</apiPackage>
        <modelPackage>com.backbase.stream.compositions.transaction.integration.client.model</modelPackage>
    </configuration>
</execution>
```

Then add a `core/config/<Target>ClientConfiguration` class. Its beans are `@Primary`:

```java
@Configuration
@ConfigurationProperties("backbase.communication.services.stream.transaction.integration")
public class TransactionIntegrationClientConfiguration extends CompositeApiClientConfig {

    public static final String SERVICE_ID = "transaction-integration";

    public TransactionIntegrationClientConfiguration() {
        super(SERVICE_ID);
    }

    @Bean
    @Primary
    public ApiClient transactionIntegrationClient(ObjectMapper legacyObjectMapper, DateFormat dateFormat) {
        return new ApiClient(getWebClient(), legacyObjectMapper, dateFormat)
            .setBasePath(createBasePath());
    }

    @Bean
    @Primary
    public TransactionIntegrationApi transactionIntegrationApi(ApiClient transactionIntegrationClient) {
        return new TransactionIntegrationApi(transactionIntegrationClient);
    }
}
```

The same pattern applies to cursor clients. Clients for sibling composition services also go in `core/config`.

### Add a new composition service

Create the module under `stream-compositions/services`, add it to the `<modules>` list of `stream-compositions/services/pom.xml`, and add three API modules (service, integration, and cursor if needed) under `stream-compositions/api`, each registered in its aggregator `pom.xml`. Copy the transaction modules as a starting point.

## 5. Testing conventions

| Kind | Name | Runs with | Tools |
|---|---|---|---|
| Unit test | `*Test.java` | Surefire | JUnit 5, Mockito (strict stubs), `StepVerifier` |
| Integration test | `*IT.java` | Failsafe only | `@SpringBootTest`, `@WireMockTest` |
| Configuration test | `*Test.java` | Surefire | `ApplicationContextRunner` |
| Golden test | `*GoldenTest.java` | Surefire | Recorded JSON snapshot |

Surefire excludes `**/*IT.java`. Run the two groups separately with `-Dskip.integration.tests=true` or `-Dskip.unit.tests=true`.

Important: `maven.test.failure.ignore=true` is set in this repository. Failing tests do not fail the build. Read the Surefire and Failsafe output.

### Unit tests for a saga

Mock the DBS API with `@Mock` and stub with `Mono` or `Flux`. Use `@ExtendWith(MockitoExtension.class)`. Do not use `lenient()`, JUnit 4, Hamcrest or `@MockBean` (use `@MockitoBean`).

```java
@ExtendWith(MockitoExtension.class)
class WidgetSagaTest {

    @Mock
    private WidgetServiceApi widgetApi;

    @Mock
    private WidgetWorkerConfigurationProperties properties;

    @InjectMocks
    private WidgetSaga saga;

    @Test
    void shouldRecordCreation() {
        when(properties.isEnabled()).thenReturn(true);
        when(widgetApi.createWidget(any())).thenReturn(Mono.just(new WidgetResponse().id("w-1")));
        WidgetTask task = new WidgetTask(new Widget().externalId("ext-1"));

        StepVerifier.create(saga.executeTask(task))
            .assertNext(result -> assertThat(result.getHistory()).hasSize(1))
            .verifyComplete();
    }

    @Test
    void shouldFailTheTaskOnDbsError() {
        when(properties.isEnabled()).thenReturn(true);
        when(widgetApi.createWidget(any()))
            .thenReturn(WebClientTestUtils.buildWebResponseExceptionMono(
                WebClientResponseException.BadRequest.class, HttpMethod.POST));
        WidgetTask task = new WidgetTask(new Widget().externalId("ext-1"));

        StepVerifier.create(saga.executeTask(task))
            .expectError(StreamTaskException.class)
            .verify();
    }
}
```

- A `StepVerifier` must end with `.verifyComplete()` or `.expectError(X.class).verify()`. Without a terminal call it asserts nothing.
- Use `.block()` only to trigger a flow before you verify mocks.
- `WebClientTestUtils.buildWebResponseExceptionMono` comes from `stream-test-support`.
- `LimitsSagaTest` is a real example with parameterised error cases.

### Integration tests with WireMock

Name the class `*IT`. Start WireMock with `@WireMockTest`, stub the token endpoint and the downstream calls, and call your service with `WebTestClient`. [`PortfolioIT`](https://github.com/Backbase/stream-services/blob/master/stream-portfolio/portfolio-http/src/test/java/com/backbase/stream/portfolio/controller/it/PortfolioIT.java) is the template:

```java
@SpringBootTest
@WireMockTest(httpPort = 10000)
@AutoConfigureWebTestClient(timeout = "20000")
@ActiveProfiles({"it"})
class PortfolioIT {
    // stub POST /oauth/token and the DBS endpoints, call the API,
    // then verify the requests and assert findUnmatchedRequests() is empty
}
```

### Configuration tests

Test Spring wiring without a full application context. Add the web client beans, then your configuration class:

```java
class LimitsClientConfigTest {

    private final ApplicationContextRunner contextRunner = new ApplicationContextRunner()
        .withBean(DbsWebClientConfiguration.class)
        .withBean(WebClientAutoConfiguration.class)        // org.springframework.boot.webclient.autoconfigure
        .withBean(InterServiceWebClientConfiguration.class)
        .withUserConfiguration(LimitsClientConfig.class);

    @Test
    void shouldRegisterTheClient() {
        contextRunner.run(context -> {
            assertThat(context).hasNotFailed();
            assertThat(context).hasSingleBean(LimitsServiceApi.class);
        });
    }
}
```

- Supply missing collaborators with `.withBean(Type.class, () -> mock(Type.class))`.
- For a load-balanced base path, add a mocked `ReactiveLoadBalancer.Factory`.
- For `direct-uri`, set it with `.withPropertyValues(...)` and leave out the factory.

### Golden tests

A golden test runs a saga over a fixed input and compares the requests it sends with a recorded JSON file. It protects against unintended behaviour changes. [`ApprovalSagaServiceApiV2GoldenTest`](https://github.com/Backbase/stream-services/blob/master/stream-approvals/approvals-core/src/test/java/com/backbase/stream/ApprovalSagaServiceApiV2GoldenTest.java) records the Service API v2 requests of the approval saga in `src/test/resources/golden`.

Re-record only for an intended change, then review the diff of the golden files:

```bash
mvn test -pl stream-approvals/approvals-core -Dgolden.update=true
```

### Build commands

```bash
mvn clean install -Dmaven.test.skip=true                      # no tests, no test compilation
mvn clean install -pl stream-limits/limits-core -am           # one module with upstream modules
mvn verify                                                    # what CI runs
mvn verify -Dskip.integration.tests=true                      # unit tests only
```

## 6. Reactive and error-handling rules

### Reactive rules

| Do | Do not |
|---|---|
| Return `Mono` or `Flux` from every service call. | Call `.block()` or `.subscribe()` in a saga or service. Block only at the process edge: bootstrap-task `CommandLineRunner` and `ApplicationRunner` beans, and composition event handlers. |
| Wrap unavoidable blocking work in `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())` and release the resource in `doFinally`. | Create new `Schedulers`. |
| Use `concatMap` for ordered work. Use `flatMap(fn, concurrency)` with the concurrency from a configuration property. | Use an unbounded `flatMap` over a collection that calls DBS. |
| For bulk writes, chunk with `Flux.buffer(n)` and `concatMap` to a batch endpoint. Check every item of the batch response with `BatchResponseUtils.checkBatchResponseItem(...)`. | Assume a `200` batch response means every item succeeded. |
| Retry only transient errors, with `Retry.backoff(...)` and a filter. | Use bare `retry()`. Retries of whole tasks belong to the unit of work. |
| Guard DBS lists with `CollectionUtils.isEmpty`, `StreamUtils.nullableCollectionToStream` or `Objects.requireNonNullElse(x, List.of())`. | Assume a DBS list is not `null`. |

Reuse the helpers that exist: `HelperProcessor` (legal-entity-core), `StreamUtils` (product-core), `FunctionGroupUtils.functionGroupsByName` and `BatchResponseUtils` (access-control-core).

### Error handling in sagas

Catch `WebClientResponseException` specifically. Record the error in the task history, then return a `StreamTaskException`:

```java
.onErrorResume(throwable -> {
    if (throwable instanceof WebClientResponseException wce) {
        task.error(ENTITY, OP, FAILED, extId, null, wce, wce.getResponseBodyAsString(), "Unexpected Web Client Exception");
    } else {
        task.error(ENTITY, OP, FAILED, extId, null, throwable, throwable.getMessage(), "Unexpected Error");
    }
    return Mono.error(new StreamTaskException(task, throwable, MESSAGE));
})
```

Details that matter:

- The message of `WebClientResponseException` does not contain the response body. Always pass `getResponseBodyAsString()` as the `errorMessage`.
- `task.error(...)` records history. It does not set the task state. If the chain must continue but the task must fail, call `task.setState(StreamTask.State.FAILED)`.
- Never put a response body or an unescaped `%` in the `message` argument. It is passed to `String.format`.
- In plain services (not sagas), log the response body and map the exception to a domain exception with `onErrorMap`.
- Log with `@Slf4j` and `{}` placeholders for operators, and record the result with `task.*` for callers. Do both.

## Before you open a pull request

- Run `mvn verify` and read the Surefire and Failsafe output.
- Update `CHANGELOG.md` under the next version heading.
- Do not edit `<version>` in any pom.
- Read [Release and Versioning](Release-and-Versioning) for branch names, commit titles, `[skip bump]` and the PR checklist.
