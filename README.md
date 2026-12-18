# catalog-service

A Spring Boot 3 service that manages a book catalog, built while working through *Cloud Native Spring in Action* (Manning).

- **REST API** for books with validation and `@RestControllerAdvice` error handling.
- **Spring Data JDBC** on PostgreSQL, with the schema managed by **Flyway** migrations.
- Externalized configuration from **Spring Cloud Config** with **Spring Retry**, and **Actuator** endpoints.
- **Tests** at each layer: web slice (`@WebMvcTest`), JSON serialization, data JDBC against a real PostgreSQL in **Testcontainers**, bean validation, and a full integration test.
- **CI** on GitHub Actions: build, unit and integration tests, and vulnerability scanning with Anchore, with results uploaded to GitHub code scanning.

## Running

```sh
./gradlew test                  # needs Docker for Testcontainers
./gradlew bootRun
```

**Stack:** Java 21, Spring Boot 3.5, PostgreSQL, Flyway, Testcontainers, Gradle.
