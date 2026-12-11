# Release and Versioning

This page explains how Stream Services is versioned, built and released, and what consumers must do when they upgrade. Contributors will find the branching, PR and CI rules. Integrators will find the [upgrade notes](#upgrade-notes) per major version and per breaking change.

Sources: [build.yml](https://github.com/Backbase/stream-services/blob/master/.github/workflows/build.yml), [CONTRIBUTING.md](https://github.com/Backbase/stream-services/blob/master/CONTRIBUTING.md) and [CHANGELOG.md](https://github.com/Backbase/stream-services/blob/master/CHANGELOG.md).

## Version rules

The version has the form `MAJOR.MINOR.PATCH`. The [Build Stream Services workflow](https://github.com/Backbase/stream-services/blob/master/.github/workflows/build.yml) reads the current version from the POM and computes the next one. You never edit the version by hand for a normal change.

| Trigger | Result | Example |
|---|---|---|
| Merge to `master` | `MINOR` + 1, `PATCH` set to `0` | 2.45.0 -> 2.46.0 |
| Merge to `master` whose commit message contains `hotfix/` | `PATCH` + 1 | 2.46.0 -> 2.46.1 |
| Merge to `support/<M>.<m>.x` whose commit message contains `hotfix/` | `PATCH` + 1 | 2.45.0 -> 2.45.1 |
| POM `PATCH` is a `-SNAPSHOT` value, merge to `master` | Release version is `MAJOR.MINOR.<patch without -SNAPSHOT>` | |
| Pull request | `MAJOR.MINOR.PATCH-PR-<n>`, where `<n>` is the PR number (build only, never released) | 11.9.0-PR-123 |

No workflow step increments `MAJOR`. Major upgrades are listed in the [upgrade notes](#upgrade-notes).

When a new version applies (including PR builds), the workflow runs `mvn versions:set` to write it into all modules, then runs `mvn verify` plus the SonarCloud scan. On `master` and `support/**` it then:

1. Commits the change as `[skip bump] version bump`, tags it with the new version and pushes the commit and tag.
2. Deploys artifacts and Docker images.

```mermaid
flowchart LR
    PR[Pull request] -->|build as x.y.z-PR-n| CI1[verify + Sonar]
    PR -->|merge| M[master]
    M -->|no hotfix/ in commit message| MINOR[MINOR + 1]
    M -->|commit has hotfix/| PATCH[PATCH + 1]
    S[support/M.m.x] -->|hotfix/ PR merged| PATCH
    MINOR --> TAG[commit + tag + deploy]
    PATCH --> TAG
```

## Branches

| Branch | Purpose |
|---|---|
| `master` | Default branch. Every merged PR produces a new MINOR release. |
| `hotfix/<name>` | Prefix for PRs that must bump `PATCH` instead of `MINOR`. |
| `support/<M>.<m>.x` | Maintenance line for an older release, for example `support/2.45.x`. |
| `develop` | A push builds and uploads a snapshot (see [Docker tags](#docker-images)). |
| `nobump/<name>` | Prefix for changes that must not trigger a release (see [Skipping a release](#skipping-a-release)). |

Rules from [CONTRIBUTING.md](https://github.com/Backbase/stream-services/blob/master/CONTRIBUTING.md):

- Use `hotfix/` for small fixes and patches.
- Always use `hotfix/` branches for PRs into `support/` branches.
- Make one change or feature per pull request.
- Submit an updated `CHANGELOG.md` in the PR, using the next desired version as reference.

### Support branch example

Create the support branch from a release tag:

```bash
# checkout tag 2.45.0
git checkout tags/2.45.0

# create new support branch from the above tag
git checkout -b support/2.45.x

# set upstream branch
git push --set-upstream origin support/2.45.x

# push support branch
git push
```

Create a hotfix branch for the support branch, make your changes, and open a pull request `hotfix/<hotfix-branch-name> -> support/2.45.x`:

```bash
git checkout support/2.45.x
git checkout -b hotfix/<hotfix-branch-name>
```

> **Warning: the `.x` is literal.**
> The `.x` in `support/2.45.x` is not a documentation placeholder. Do not replace it with a patch version. The branch receives several patches, so keep `.x` in its name.

The diagram shows the branching flow. On `master`, any branch other than `hotfix/*` releases a new MINOR version, and a `hotfix/*` branch releases a new PATCH version of the latest release. A support branch starts from a release tag, so an older release can get patches through `hotfix/*` pull requests. If the fix also applies to `master`, open a separate pull request for it there.

```mermaid
%%{init: {'gitGraph': {'mainBranchName': 'master'}}}%%
gitGraph
  commit id: "2.81.0" tag: "2.81.0"
  branch support/2.81.x
  checkout master
  branch feature/x
  commit id: "feature work"
  checkout master
  merge feature/x id: "2.82.0" tag: "2.82.0"
  branch hotfix/y
  commit id: "fix on master"
  checkout master
  merge hotfix/y id: "2.82.1" tag: "2.82.1"
  checkout support/2.81.x
  branch hotfix/z
  commit id: "fix on 2.81"
  checkout support/2.81.x
  merge hotfix/z id: "2.81.1" tag: "2.81.1"
```

For background, see the GitVersion [support branches](https://gitversion.net/docs/learn/branching-strategies/gitflow/examples#support-branches) guide.

## Skipping a release

Two mechanisms avoid a build and release.

**By commit message.** On pushes, the `changes` job does not run when the head commit message contains `[skip bump]` or `nobump/`. The `main` job depends on it, so it is skipped too. Put the string in the commit message of the merge or squash commit. Pull request events have no head commit message, so this check never skips a PR build. The workflow's own version-bump commit uses `[skip bump]`, which prevents a build loop.

**By changed paths.** The `changes` job diffs the base against the head. It sets `source=false`, and the build is skipped, when the diff touches only these paths:

| Ignored path |
|---|
| `*.md` |
| `docs` |
| `LICENSE.txt` |
| `.github` |
| `e2e-tests` |
| `helm` |

Any other path, including a new top-level folder, triggers the build. A change to `.github/workflows/build.yml` also triggers it. If the base commit is unknown (new branch, force push), the build runs.

The workflow always starts and the `main` job reports as skipped. GitHub counts a skipped required check as passing. Changes skipped this way ship with the next release.

## Where releases go

| What | Where |
|---|---|
| Maven artifacts | `https://repo.backbase.com/backbase-stream-releases/` (the `-DaltDeploymentRepository` of the deploy step) |
| Dependency resolution during the build | `https://repo.backbase.com/repo` |
| Docker images | `repo.backbase.com/backbase-stream-images/<module>:<version>` |
| Git tag | `<version>` (for example `2.46.0`), pushed by the workflow |

The deploy step runs on pushes to `master`, `support/**` and `develop`. It uses `-Dmaven.test.skip=true`.

### Docker images

The deploy step activates the Maven profiles `docker-image` and `no-latest-tag`. Jib builds the images. The tag comes from `-Ddocker.default.tag`:

| Situation | Tag |
|---|---|
| Release from `master` or `support/**` | The new version, for example `2.85.0` |
| `develop` with a `-SNAPSHOT` patch | `MAJOR.MINOR.<patch>-rc<GITHUB_RUN_NUMBER>` |

Example image: `repo.backbase.com/backbase-stream-images/legal-entity-bootstrap-task:2.85.0`. The CHANGELOG records this registry for 2.85.0.

The `local-client` profile in `stream-sdk/stream-starter/pom.xml` sets the Jib goal to `dockerBuild`, to build to the local Docker daemon. Combine it with `docker-image`.

The repository [Makefile](https://github.com/Backbase/stream-services/blob/master/Makefile) holds older `push-*` targets with placeholder variables (`DOCKER_REGISTRY`, `MAVEN_REPO`). The CI workflow does not use it.

## Pull request process

### Checklist

The [PR template](https://github.com/Backbase/stream-services/blob/master/.github/pull_request_template.md) has a description section and this checklist:

- I read `CONTRIBUTING.md` and used the right branch prefix.
- I updated `CHANGELOG.md`.
- I updated this wiki (only for a new Stream module or architecture changes).
- My changes are adequately tested.
- All SonarCloud Quality Gates pass.

Mark a checklist item as not relevant by writing `N/A` after it, for example `[ ] My changes are adequately tested ~ N/A`.

### PR body validation

The [Pull Request Body Validation](https://github.com/Backbase/stream-services/blob/master/.github/workflows/pull-request-body-validation.yml) workflow runs when a PR is opened, reopened, edited or updated. It fails if the PR body still contains the template placeholder text `A few sentences describing the overall goals of the pull request's commits`. Replace that sentence with your own description.

### Build and quality gate

The `Build Stream Services` workflow runs on every PR, using JDK 25, and executes `mvn -B verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar`. The scan uploads to [SonarCloud](https://sonarcloud.io/dashboard?id=com.backbase.stream%3Astream-services) (organization `backbase`). The PR checklist requires the SonarCloud Quality Gate to pass.

Contributors need permission to push to the repository. CONTRIBUTING.md asks you to set your public (non-EMU) GitHub username in BambooHR.

## CHANGELOG format

`CHANGELOG.md` starts with a `# Changelog` heading. Each release has an entry, newest first:

```markdown
## [11.9.0]
### Added
- Approvals: policies can define an `expression` ...
### Changed
- ...
### Fixed
- ...
### Deprecated
- ...
```

Rules observed in the file:

- The heading is `## [<version>]`. Older entries link to a GitHub compare URL.
- Sub-headings used are `Added`, `Changed`, `Fixed` and `Deprecated`.
- Breaking changes start with `**Breaking:**` (older entries use `**Breaking Change**:`).
- Use the version your PR will release as the heading. A merged PR normally becomes the next MINOR.

## Upgrade notes

The list covers every MAJOR version in `CHANGELOG.md` and every entry marked **Breaking** since 9.0.0. There is no `6.0.0` or `10.0.0` heading in the CHANGELOG, so the notes use the first release of that line (6.1.0 and 10.1.0). Versions below are releases of Stream Services. Check the dependency versions in the root `pom.xml` for your target release.

### Summary

| Version | Main change |
|---|---|
| 11.4.0 | Transaction Manager client moves to service-api v4. `sequenceNumber` required. |
| 11.0.0 | SSDK 22.0.0, Spring Boot 4.1.1, Backbase BOM 2026.09.2-LTS. |
| 10.1.0 | Spring Boot and Spring Cloud follow Service SDK 21.0.1 (first release recorded for the 10.x line). |
| 9.0.0 | Backbase BOM 2025.10.2. |
| 8.0.0 | access-control service-api v3 removed. Date format change in the legal entity API. |
| 7.0.0 | BOM 2025.04, SSDK 19.0.0. |
| 6.1.0 | BOM 2024.10, plan-manager v1 (first release recorded for the 6.x line). |
| 5.0.0 | SSDK 17.0.0, Banking Services clients 2024.04. |
| 4.0.0 | SSDK 16.0.1 (Spring Boot 3), clients 2023.12. |
| 3.0.0 | Introduces Stream Compositions. |

### Breaking changes in 11.x

#### 11.4.0 - Transaction Manager v4 and `sequenceNumber`

- **Breaking:** The Transaction Manager client moves from service-api v3 to v4. The CHANGELOG states that v3 is removed in 2026.10. The composition OpenAPI `$ref`s pin `transaction-manager-service-api-v4.3.0`. The `stream-dbs-clients` code generation uses `transaction-manager-service-api-v4*.yaml`.
- **Breaking:** `sequenceNumber` is required on the composition push API. A missing or invalid value returns HTTP 400. It is also required on the Stream transaction event schema.
- For the event, pull and bootstrap ingest paths that map into DBS models, Stream defaults a blank or invalid `sequenceNumber` to a numeric `externalId` (20 characters or fewer) or `"0"`.

What to do: make sure your Backbase platform exposes Transaction Manager service-api v4. Send `sequenceNumber` on every transaction you push to the composition API or publish as an event. Code that used generated v3 Transaction Manager classes must use the v4 classes.

#### 11.0.0 - Major upgrade

- Upgrade to SSDK 22.0.0 (Spring Boot 4.1.1), boat-maven-plugin 0.19.1 and Backbase BOM 2026.09.2-LTS, "in preparation for the 2026.10 breaking release".
- Spring Cloud moves to 2025.1.3. `spring-cloud-contract-dependencies` 5.0.3 is imported explicitly.
- FixtureMonkey moves to 1.2.3.
- **Breaking:** `UserProfileService.updateUserProfile` and `UserProfileMapper.toUpdate` now use `GetUserProfile`. `ReplaceUserProfile` was removed from the user-profile-manager spec.
- Composition specs reference payment-order-service-api v3.23.0.

What to do: align your own build with SSDK 22.0.0 and Spring Boot 4. Replace `ReplaceUserProfile` with `GetUserProfile` in any code that calls `UserProfileService.updateUserProfile` or `UserProfileMapper.toUpdate`.

#### Deprecation to plan for (11.9.0)

`Policy.items`, `Policy.logicalItems`, `PolicyItem` and `PolicyLogicalItem` are deprecated in favour of `Policy.expression` and "will be removed in a future major version". Policies with an `expression` use the Approval Management Service API v1. Policies without one keep using Service API v2.

### 10.x

There is no `10.0.0` entry. The 10.x entries record these upgrades:

- 10.1.0: Spring Boot and Spring Cloud versions align with the Service SDK 21.0.1 managed stack. The local Spring metadata plugin and Azure Service Bus version overrides are removed in favour of the SDK-managed dependencies.
- 10.3.0: `investment-service-api` moves from 1.4.1 to 1.6.0. Clients are regenerated.
- 10.4.0: `customer-profile-api` moves from 1.17.1 to 2.6.0.
- 10.11.0: the contact account model gains `accountHolderType` and `verificationBehaviour`. The BOM moves to 2026.07.

What to do: upgrade your project to Service SDK 21.0.1 before moving to 10.1.0 or later. No 10.x entry is marked **Breaking**.

### 9.0.0

Upgrade to Backbase BOM 2025.10.2. No other change is listed. What to do: align your platform and BOM with 2025.10.2. Later 9.x entries are not marked **Breaking**.

### 8.0.0

- Usages of the deprecated access-control service-api v3 are removed. Stream migrates to access-control service-api v1 and integration-api v1.
- Date and time format changed in `api/stream-legal-entity/openapi.yaml`. Dates are now full ISO-8601 with time and timezone, for example `"2023-10-02T14:48:00.000Z"`.

What to do: make sure your platform provides access-control service-api v1 and integration-api v1. Send dates to the legal entity API in the full ISO-8601 format with time and timezone.

### 7.0.0

- Backbase BOM 2025.04.
- Service SDK 19.0.0.
- boat-maven-plugin 0.17.62.

What to do: move your own services to SSDK 19.0.0 and BOM 2025.04.

### 6.x

There is no `6.0.0` entry. The 6.1.0 entry updates to the 2024.10 Backbase BOM and plan-manager v1. What to do: align your BOM with 2024.10 and use plan-manager v1.

### 5.0.0

- Service SDK 17.0.0.
- Banking Services clients 2024.04.

What to do: align your SSDK and platform versions. Later notes in the 5.x line: 5.6.0 removed `service-sdk-starter-reactive` and added `stream-starter` with the same dependencies, so depend on `stream-starter` instead. 5.14.0 moved arrangement-manager from service-api v2 to v3.

### 4.0.0

- Service SDK 16.0.1. The CHANGELOG states that this brought multiple breaking changes: the Spring Boot 3 upgrade, Micrometer replacing Spring Sleuth, and a new module structure for the Composition Events.
- Banking Services clients 2023.12.
- Multi-tenancy support improves. The concurrency limitation from 3.70.0 is removed, using the reactor context propagation.

What to do: follow the Service SDK 16 upgrade steps for Spring Boot 3, replace Sleuth with Micrometer, and update imports for the Composition Events modules.

### 3.0.0

Introduces [Stream Compositions](Stream-Compositions). No removal is listed. Two changes from 3.70.0 that affect consumers of the 3.x line:

- **Breaking Change:** the property `backbase.stream.client.headersToForward` is replaced by `backbase.stream.context.headersToForward`.
- **Breaking Change:** Stream Composition services' async chains use SSDK message broker events instead of reactive subscriptions.

What to do: rename the property and verify your composition services have a message broker configured. See [Configuration](Configuration) and [Stream Compositions](Stream-Compositions).

## Related pages

- [Home](Home)
- [Architecture](Architecture)
- [Getting Started](Getting-Started)
- [Extending Stream](Extending-Stream)
- [Troubleshooting](Troubleshooting)
