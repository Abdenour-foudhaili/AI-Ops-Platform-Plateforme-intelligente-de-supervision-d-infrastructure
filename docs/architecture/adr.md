# Architecture Decision Records

| Decision | Choice | Reason | Alternative |
|---|---|---|---|
| Frontend framework | Angular | Strong structure for enterprise dashboards, routing, forms, and modular UI development | React or Vue |
| Backend framework | Spring Boot | Mature ecosystem, good microservice support, strong integration with security and observability | Quarkus or Node.js |
| Service architecture | Spring Cloud microservices | Clear support for gateway, config, resilience, and service composition | Modular monolith |
| Edge routing | Spring Cloud Gateway | Fits the Java stack and supports auth-aware routing and filtering | Nginx or a custom gateway |
| Identity provider | Keycloak | Open-source OIDC/OAuth2 provider with RBAC support and good enterprise fit | Auth0 or custom auth |
| Primary operational database | PostgreSQL | Reliable relational store for service-owned transactional metadata | MySQL or SQL Server |
| Cache | Redis | Good for short-lived state, session-related helper data, and rate-limiting support | In-memory only or Memcached |
| Event streaming | Kafka | Best fit for domain events and future AI pipeline integration | RabbitMQ or synchronous-only design |
| Metrics backend | Prometheus | Native fit for time-series scraping and alerting inputs | Cloud monitoring vendor |
| Visualization | Grafana | Industry standard for operational dashboards and Prometheus integration | Custom dashboard UI |
| Logging backend | Loki or ELK | Loki for simpler Kubernetes-native logging; ELK when stronger full-text search is needed | Plain files or database logging |
| AI runtime | Python / FastAPI | Lightweight, fast to develop, and well-suited to ML endpoints | Java-based ML services |
| LLM orchestration | Spring AI | Integrates well with Spring services when generative features are added later | Direct vendor SDK usage everywhere |
| Orchestration platform | Kubernetes | Supports independent deployment, scaling, and service isolation | Docker Compose or VMs only |

## Decision Notes

- Angular and Spring Boot keep the main platform in a consistent enterprise stack.
- Kafka is included for domain events and future AI, not for every service call.
- Loki is the better MVP logging choice if the team wants lower operational overhead; ELK remains a valid alternative if search demands become heavier.
- Spring AI is intentionally deferred until there is a concrete use case for LLM assistance.
