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

This application uses 
* Java 17 (Eclipse Adoptium)
* the "Spring Stack" (Spring 6, Spring Boot 3.0, with the starters "web", "security", "data jpa", "test" and "security test")
* Google Guava for certain data types
* Jackson datatypes for guava for (de-) serializing these data types as JSON
* MariaDB as database technology (h2 is supported for tests)
* Liquibase as database migration tool
* commons validator for validation (for example, of e-mail addresses).

The specific versions can be found in the [pom.xml](https://github.com/Tonypsilon/bmm.backend/blob/main/pom.xml)

## Rules

The main business logic is part of the service layer. 
Each entity is represented by an entity class as well as a Spring Data Repository interface dedicated to this entity.
Moreover, each entity has a dedicated data access service, which is counted towards the service layer. It ensures data consistency. This is the only service that may use the repository of the entity. For now, foreign keys between different components are not used.
