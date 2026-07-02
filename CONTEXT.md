# Project context

This file is a living summary of the project for AI assistants and new contributors.
Keep it up to date whenever the architecture, conventions or tooling change.

## Overview

- Name: employee-manager
- Role: backend REST API for managing employee records.
- Status: initial setup. No domain code yet, only the generated Spring Boot skeleton.

## Tech stack

- Java 21
- Spring Boot 4.1.0 (spring-boot-starter-webmvc, spring-boot-starter-data-jpa)
- MySQL (mysql-connector-j, runtime scope)
- Maven with wrapper (./mvnw)
- Base package: io.github.elkinrodriguez03.employee_manager

## Project layout

- src/main/java/io/github/elkinrodriguez03/employee_manager/ - application code. Entry point: EmployeeManagerApplication.
- src/main/resources/application.yaml - configuration (database connection, etc.).
- src/test/java/... - tests. Currently only EmployeeManagerApplicationTests (context load test).
- .githooks/ - local git hooks (pre-commit, commit-msg, pre-push).

## Conventions

- Formatting: Spotless Maven plugin with Google Java Format. Check with ./mvnw spotless:check, fix with ./mvnw spotless:apply.
- Commits: Conventional Commits format enforced by the commit-msg hook. Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
- Hooks are enabled with: git config core.hooksPath .githooks

## Pending / next steps

- Define the Employee entity, repository, service and controller.
- Configure the MySQL datasource in application.yaml.
- Add validation (spring-boot-starter-validation) when DTOs are introduced.
- Add integration tests (consider Testcontainers for MySQL).

## Changelog of this file

- 2026-07-01: initial version. Tooling set up: Spotless, git hooks, README.
