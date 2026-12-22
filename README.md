# Ecommerce Backend (Spring Boot)

A Java/Spring Boot backend for an ecommerce application. The project uses Spring MVC and Spring Data and is built with Maven.

## Requirements

- A JDK compatible with the version configured in `pom.xml`
- Git

The Maven wrapper (`mvnw` / `mvnw.cmd`) is included, so a separate Maven installation is not required.

## Build and run

On macOS or Linux:

```bash
./mvnw test
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead. Review the application's configuration under `src/main/resources` and set any required database or service settings before starting it. Never commit production credentials.

## Project layout

```text
src/main/java/com/example/Ecommerce/
  Controller/       HTTP controllers
  Implementation/   Service implementations
  Models/           Domain and persistence models
  dao/              Data access interfaces
  dto/              Data transfer objects
pom.xml             Maven dependencies and build configuration
HELP.md             Additional project help
```

## Development

Run `./mvnw test` before submitting changes. The controllers define the available API; inspect them and the application configuration for routes and required services.