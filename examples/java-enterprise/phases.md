# Example: Java Enterprise (Spring Boot / Gradle)

This example shows how to customize the onboarding blueprint for a Java enterprise
application using Spring Boot, Gradle (or Maven), and typical enterprise infrastructure.

---

## Stack Profile

| Aspect         | Technology                           |
| -------------- | ------------------------------------ |
| Language       | Java 21 / Kotlin                     |
| Build System   | Gradle / Maven                       |
| Framework      | Spring Boot / Micronaut / Quarkus    |
| Infrastructure | AWS CDK (Java) / Terraform           |
| Database       | PostgreSQL / MySQL / Oracle          |
| Messaging      | Kafka / RabbitMQ / SQS               |
| Testing        | JUnit 5 / Mockito / TestContainers   |
| CI/CD          | GitHub Actions / Jenkins / GitLab CI |

---

## Phase Customizations

### Phase 1: Prerequisites

**Version Managers:**

| Tool   | Manager        | Install Command               |
| ------ | -------------- | ----------------------------- |
| Java   | SDKMAN / asdf  | `sdk install java 21-tem`     |
| Gradle | Gradle wrapper | Already in repo (`./gradlew`) |
| Maven  | Maven wrapper  | Already in repo (`./mvnw`)    |

**Detection Commands:**

```bash
# Java version
java -version                     # Expected: OpenJDK 21.x
echo $JAVA_HOME                   # Must be set

# Gradle (via wrapper — no global install needed)
./gradlew --version

# Maven (alternative)
./mvnw --version

# SDKMAN
sdk version
sdk list java | grep installed

# Docker (needed for TestContainers)
docker --version
docker ps                         # Must be running
```

### Phase 2: Environment Setup

```bash
# Clone and build
git clone git@github.com:org/repo.git
cd repo

# SDKMAN auto-env (if .sdkmanrc exists)
sdk env install

# Gradle build
./gradlew build                   # Build all modules
./gradlew bootRun --args='--spring.profiles.active=local'  # Run app

# Maven build
./mvnw clean install              # Build all modules
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

**Known Issues:**

- Gradle daemon may hang — kill with `./gradlew --stop`
- First build downloads 500MB+ of dependencies
- TestContainers requires Docker running — `docker compose up` for local services
- Check `gradle.properties` for proxy settings if behind corporate firewall

### Phase 3: Configuration

**Credential Files:**

| File                             | Purpose                 | Content Pattern                    |
| -------------------------------- | ----------------------- | ---------------------------------- |
| `gradle.properties`              | Private Maven repo auth | `gpr.user=...` / `gpr.key=TOKEN`   |
| `settings.xml`                   | Maven repo credentials  | `<server><username>...</username>` |
| `.env` / `application-local.yml` | Local config overrides  | `spring.datasource.url=...`        |

**Local Services:**

```bash
# Start local database and other dependencies
docker compose up -d              # PostgreSQL, Redis, Kafka, etc.

# Verify services
docker compose ps                 # All should be "running"
psql -h localhost -U dev -d app   # Connect to local DB
```

### Phase 4: Verification

```bash
# Full build + tests
./gradlew build                   # Compile, test, lint

# Unit tests only
./gradlew test

# Integration tests (requires Docker)
./gradlew integrationTest

# Specific module
./gradlew :service-api:test       # Gradle submodule
./mvnw test -pl service-api       # Maven module

# Code quality
./gradlew spotlessCheck           # Formatting
./gradlew checkstyleMain          # Style lint
./gradlew spotbugsMain            # Bug detection

# Run the application
./gradlew bootRun --args='--spring.profiles.active=local'
# Test: curl http://localhost:8080/actuator/health
```

### Phase 5: Orientation

**Key Directories:**

```
repo/
├── service-api/
│   └── src/
│       ├── main/
│       │   ├── java/com/org/api/      # Controllers, services
│       │   └── resources/
│       │       ├── application.yml     # Default config
│       │       └── application-local.yml # Local overrides
│       └── test/java/                  # Unit tests
├── service-worker/                     # Background processing
├── lib-domain/                         # Domain models, business logic
├── lib-persistence/                    # JPA repositories, database
├── lib-messaging/                      # Kafka/SQS producers/consumers
├── infrastructure/
│   ├── cdk/                            # AWS CDK stacks
│   └── docker/                         # Docker Compose for local dev
├── build.gradle.kts                    # Root build file
├── settings.gradle.kts                 # Module definitions
├── gradle.properties                   # Build properties
└── docker-compose.yml                  # Local services
```

**Spring Boot Navigation Tips:**

```
Controller (HTTP) → Service (business logic) → Repository (database)
                  → MessageProducer (Kafka/SQS)

Configuration:
  application.yml        → base config
  application-local.yml  → local overrides (gitignored)
  application-dev.yml    → dev environment
  application-prod.yml   → production
```

**Gradle Commands:**

```bash
# List all modules
./gradlew projects

# List available tasks
./gradlew tasks

# Dependency tree
./gradlew :service-api:dependencies

# Build without tests (fast check)
./gradlew build -x test
```

### Phase 12: First Feature

**Typical Spring Boot Feature Workflow:**

1. Create Jira ticket
2. Create branch: `feature/JIRA-123-add-endpoint`
3. Write failing test: `service-api/src/test/java/.../NewEndpointTest.java`
4. Create DTO: `lib-domain/src/main/java/.../NewDto.java`
5. Create entity + migration:
   - Entity: `lib-persistence/src/main/java/.../NewEntity.java`
   - Migration: `lib-persistence/src/main/resources/db/migration/V202X__add_new_table.sql`
6. Create repository: `lib-persistence/src/main/java/.../NewRepository.java`
7. Create service: `service-api/src/main/java/.../NewService.java`
8. Create controller: `service-api/src/main/java/.../NewController.java`
9. Run tests: `./gradlew test`
10. Create PR with commit: `[JIRA-123] Add new endpoint`

---

## MCP Servers

```json
{
  "inputs": [
    {
      "id": "GITHUB_PAT",
      "description": "GitHub PAT",
      "password": true,
      "type": "promptString"
    }
  ],
  "servers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${input:GITHUB_PAT}" }
    },
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    }
  }
}
```

---

## Timeline Estimate

| Phase        | Duration       |
| ------------ | -------------- |
| Phases 1-4   | ~1.5 hours     |
| Phase 5      | ~30 minutes    |
| Phase 6      | ~30 minutes    |
| Phases 7-9   | ~30 minutes    |
| Phase 10     | ~30 minutes    |
| Phases 11-12 | ~3-5 hours     |
| **Total**    | **~7-9 hours** |

> Java projects typically take longer for first build (dependency download)
> and the first feature (more files per feature due to layered architecture).
