# IntelliOps API Gateway

Minimal reactive API Gateway for the IntelliOps platform. It acts as the future single entry point for backend microservices and is prepared for later routing, security, and observability work.

- Technology: Java 17
- Spring Boot 3.5.x
- Spring Cloud 2025.0.x
- Spring Cloud Gateway
- Port: 8080

Run the project with:

```bash
mvn clean verify
```

```bash
mvn spring-boot:run
```

Health endpoint:

`/actuator/health`