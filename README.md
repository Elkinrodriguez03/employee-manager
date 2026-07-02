# employee-manager

Backend service for managing employee records. Built with Spring Boot, it exposes a REST API to create, read, update and delete employees, persisting data in a MySQL database through Spring Data JPA.

## Tech stack

- Java 21
- Spring Boot 4.1.0 (Web MVC, Data JPA)
- MySQL
- Maven (wrapper included)

## Requirements

- JDK 21
- A running MySQL instance (connection configured in `src/main/resources/application.yaml`)

## Getting started

Build and run the application:

    ./mvnw spring-boot:run

Run the tests:

    ./mvnw test

## Code formatting

The project uses the Spotless Maven plugin with Google Java Format.

Check formatting:

    ./mvnw spotless:check

Apply formatting:

    ./mvnw spotless:apply

## Git hooks

Local hooks live in the `.githooks` directory:

- pre-commit: runs the Spotless format check.
- commit-msg: enforces the Conventional Commits message format.
- pre-push: runs the full test suite.

Enable them once per clone:

    git config core.hooksPath .githooks
    chmod +x .githooks/*

## Commit message format

Commits must follow Conventional Commits:

    <type>(<optional scope>): <description>

Allowed types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.

Examples:

    feat: add employee CRUD endpoints
    fix(repository): correct query for active employees
    docs: update README with setup instructions