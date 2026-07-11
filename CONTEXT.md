# Project context

This file is a living summary of the project for AI assistants and new contributors.
Keep it up to date whenever the architecture, conventions or tooling change.

## Overview

- Name: employee-manager
- Role: backend REST API for managing employee records.
- Status: in progress. Employee entity defined; repository and service layers scaffolded.

## Tech stack

- Java 21
- Spring Boot 4.1.0 (spring-boot-starter-webmvc, spring-boot-starter-data-jpa, spring-boot-starter-actuator)
- MariaDB (mariadb-java-client, runtime scope) — driver: org.mariadb.jdbc.Driver
- Docker Compose for local database (mariadb:11.2)
- Maven with wrapper (./mvnw)
- Base package: io.github.elkinrodriguez03.employee_manager

## Project layout

- src/main/java/io/github/elkinrodriguez03/employee_manager/ - application code. Entry point: EmployeeManagerApplication.
  - model/Employee.java - Employee entity (id, name, email, jobTitle, phone, imageUrl, employeeCode).
  - repo/EmployeeRepo.java - JPA repository (extends JpaRepository<Employee, Long>); custom finders: findEmployeeById, deleteEmployeeById.
  - service/EmployeeService.java - business logic: addEmployee (generates UUID employeeCode), findAllEmployees, updateEmployee, findEmployeeById, deleteEmployee.
- src/main/resources/application.yaml - datasource (MariaDB), JPA/Hibernate settings.
- src/test/resources/application-test.yaml - H2 in-memory datasource for tests.
- docker-compose.yml - MariaDB 11.2 container (port 3306, healthcheck included).
- src/test/java/... - tests. Currently only EmployeeManagerApplicationTests (context load test).
- .githooks/ - local git hooks (pre-commit, commit-msg, pre-push).

## Conventions

- Formatting: Spotless Maven plugin with Google Java Format. Check with ./mvnw spotless:check, fix with ./mvnw spotless:apply.
- Commits: Conventional Commits format enforced by the commit-msg hook. Types: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
- Hooks are enabled with: git config core.hooksPath .githooks

## Pending / next steps

- Implement the REST controller (EmployeeController) exposing CRUD endpoints.
- Add validation (spring-boot-starter-validation) when DTOs are introduced.
- Add unit tests for EmployeeService.
- Add integration tests (consider Testcontainers for MariaDB).

## Changelog of this file

- 2026-07-01: initial version. Tooling set up: Spotless, git hooks, README.
- 2026-07-08: switched DB from MySQL to MariaDB; added Docker Compose with healthcheck; added Spring Boot Actuator; defined Employee entity, EmployeeRepo, EmployeeService.
