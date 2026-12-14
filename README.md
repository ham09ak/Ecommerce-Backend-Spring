# E-commerce Backend

A Java and Spring Boot REST backend for an e-commerce application, using
Spring Web, Spring Data, validation, and MySQL.

## Repository layout

```text
src/main/java/com/example/Ecommerce/
  Controller/      REST controllers
  Implementation/  Service implementations
  Models/          Domain entities
  dao/             Data access interfaces
  dto/             Data transfer objects
  exception/       Application exceptions
  service/         Service interfaces
src/main/resources/  Application configuration
src/test/            Tests
pom.xml              Maven build configuration
```

## Build and test

The project targets Java 19. Run the test suite with the Maven wrapper:

```bash
bash mvnw test
```

Configure a reachable MySQL database in `src/main/resources/application.properties`
before starting the application with `bash mvnw spring-boot:run`.
