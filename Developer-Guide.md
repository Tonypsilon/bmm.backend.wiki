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
The presentation layer is covered in the [frontend part of this project](https://github.com/Tonypsilon/bmm.frontend) (it does not really exist yet). The backend focues on providing RESTful HTTP endpoints that will be used by the frontend that is supposed to become an Angular application.
