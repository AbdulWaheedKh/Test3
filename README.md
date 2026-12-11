# Eureka Service Registry Demo

A minimal Netflix Eureka Server application for service registration and discovery in a Spring Cloud microservices environment.

## Technology

- Java 17
- Spring Boot 2.7.0
- Spring Cloud Netflix Eureka Server
- Maven

## Configuration

- Default port: `8761`
- `register-with-eureka=false`
- `fetch-registry=false`

These settings configure the application as a standalone registry rather than a Eureka client.

## Run locally

1. Install JDK 17 and Maven.
2. Run `mvn spring-boot:run`.
3. Open [http://localhost:8761](http://localhost:8761) to view the Eureka dashboard.

## Learning objectives

- Understand service registration and discovery.
- Run a standalone Eureka registry.
- Connect Spring Cloud services to a registry.

## Status

Learning/demo project. Review Spring Boot and Spring Cloud version compatibility before using it as the basis for a new system.