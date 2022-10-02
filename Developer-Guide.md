# Developer guide

This page provides useful information as well as rules and constraints for anyone who wants to contribute to the project.

## Set up development environment

There is no tool that is absolutely needed to develop new functionality within this project. However, there are some suggestions:
* Git on your development environment
* Java 17 on your development environment
* An IDE like Eclipse or Intellij IDEA
* Either a respective plugin for your IDE or a standalone SQL client like DBeaver
* A MariaDB instance to start the application locally or to run tests that require a database connection. Consider a containerized version.

## Architecture

This project uses a layered architecture. See [this link](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch01.html) for a general introduction.
The _**Presentation Layer**_ is covered in the [frontend part of this project](https://github.com/Tonypsilon/bmm.frontend) (it does not really exist yet). The backend focues on providing RESTful HTTP endpoints that will be used by the frontend that is supposed to become an Angular application.
On the backend side, we use a **_Facade Layer_**, a _**Service Layer**_ and a _**Data Access Layer**_.

This is represented one to one via the package names of the classes (de.tonypsilon.bmm.backend.[component].[facade/service/data].ClassName).

## Technologies

This application uses Java 17 (Eclipse Adoptium), the "Spring Stack" (Spring Boot with the starters "web", "security", "data jpa", "test" and "security test"), guava for certain data types, jackson datatypes for guava for serializing these data types as JSON, MariaDB as database technology (h2 is supported for tests), liquibase as database migration tool and commons validator for validation (for example, of e-mail addresses).

## Rules

The main business logic is part of the service layer. Each entity has a dedicated data access service, which is counted towards the service layer.
