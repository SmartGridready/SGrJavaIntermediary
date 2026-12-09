# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

## What this is

The SmartGridready (SGr) _Intermediary_ is a Spring Boot 4 / Java 25 REST service that exposes SGr-compliant devices (Modbus, REST, MQTT) over HTTP. It lets apps written in languages without an SGr `commhandler` library talk to devices. Each device is described by an **EI-XML** (External Interface XML) file plus device-specific configuration values.

## Commands

Use `./gradlew` on Linux and `.\gradlew.bat` on Windows.

```bash
./gradlew bootRun --args="--spring.profiles.active=dev"   # run locally with in-memory H2, DEBUG logging
./gradlew clean test bootJar                               # what CI runs
./gradlew test --tests "com.smartgridready.intermediary.service.IntermediaryServiceTest"           # one test class
./gradlew test --tests "com.smartgridready.intermediary.service.IntermediaryServiceTest.someMethod" # one test method
./gradlew dependencyUpdates                                # ben-manes versions plugin
./gradlew dependencies --write-locks                       # refresh gradle.lockfile after a dependency change
```

- `bootRun` is the default task. The jar is always named `build/libs/sgr-intermediary.jar`, because the `Dockerfile` copies it by that name. Build the jar before `docker build`.
- `compileClasspath` uses dependency locking (`gradle.lockfile`). Changing versions in `gradle.properties` without updating the lock file fails the build.
- SGr libraries (`sgr-commhandler`, `sgr-driver-*`) come from the SmartGridready Nexus (`nexus.library.smartgridready.ch`), and `mavenLocal()` is checked first. Their versions are set in `gradle.properties`.
- `generate-openapi-html.sh` / `.ps1` builds the Docker image, starts it, and runs openapi-generator to regenerate `openapi/index.html`. Swagger UI runs at `http://localhost:8080/swagger-ui.html`.
- There is no linter or formatter configured.

## Architecture

The layers are the usual ones (`controller` → `service` → `repository`/`entity`, with `dto` + `helper/DtoConverter` for responses). The parts that need several files to understand:

- **`IntermediaryService` is the core.** It holds three in-memory maps keyed by device name:
  - `deviceRegistry`: connected `GenDeviceApi` instances, built with `SGrDeviceBuilder` from the commhandler library.
  - `errorDeviceRegistry`: devices that failed to load, with their error message. These devices are still reported by status and info endpoints.
  - `deviceValueCache`: a `DataPointValueCache` per device.
- **Persistence and runtime state are separate.** JPA entities (`ExternalInterfaceXml`, `Device`, `ConfigurationValue`) live in H2. At startup, `LoadDatabase` (a `CommandLineRunner`) calls `loadDevices()`, which rebuilds and connects every persisted device. `insertOrUpdateDevice` disconnects the old instance, saves the entity, then reconnects. A device whose connection fails is still saved.
- **Shared Modbus.** All devices share one `ModbusGatewayRegistry` bean (`IntermediaryConfiguration`) and `useSharedModbusRtu(true)`, so several devices can use the same serial port or gateway.
- **Subscriptions and the cache.** If a device supports `canSubscribe()` (messaging/MQTT), the service subscribes to every readable data point and pushes values into the cache through `DataPointValueConsumer`. `getVal` serves subscribable data points from the cache, as long as the value is newer than `intermediary.cache-lifetime` (default 60 s). Other data points are read directly from the device.
- **Loading EI-XMLs** (`/eiXml/sgr-library`, `/eiXml/web-resource`, `/eiXml/local-file`; `/eiXml/sgr-github` also exists). `UriLoader` fetches the XML, and the raw XML text is stored in the `ExternalInterfaceXml` entity.
- **Values are JSON.** `/value/{device}/{fp}/{dp}` reads with GET and writes with POST. Values are passed as Jackson `JsonNode` and converted to and from SGr `Value` types by `SGrValueConverter`.
- **Jackson 2 is required.** The commhandler depends on Jackson 2, so the build includes `spring-boot-jackson2` and sets `spring.http.converters.preferred-json-mapper: jackson2`. Use `com.fasterxml.jackson` types, not Jackson 3.
- **Errors.** `ErrorAdvice` maps the not-found exceptions to 404, bad input and IO errors to 400, and `DeviceOperationFailedException` to its own status, all returned as an `ErrorResponseDto`.

## Configuration

`application.yml` sets `prod` as the default profile. In `prod`, H2 is a file DB at `${DB_PATH:~/sgr_intermediary}` and the H2 console is disabled. The `dev` profile uses `jdbc:h2:mem:` with DEBUG logging. Environment variables that can be overridden: `SERVER_PORT`, `SERVER_CONTEXT_PATH`, `DB_PATH`, `LOG_LEVEL`. Hibernate runs `ddl-auto: update`, and there are no migrations.

## Other contents

- `postman/`: a Postman collection with example API calls.
- `examples/`: Docker, Node.js and Python client examples.
- CI (`.github/workflows/intermediary-ci.yaml`) runs `clean test bootJar` on every push. It builds and pushes the `ghcr.io/smartgridready/sgr-intermediary` image only for tags or a manual dispatch with a tag.
