# IntelliOps Architecture Overview

## Purpose

IntelliOps is an AI Ops platform for infrastructure supervision, anomaly detection, incident analysis, and intelligent recommendations. The target architecture is a modular microservices system with strict separation between the product application, monitoring infrastructure, and externally monitored systems.

## Design Goals

- Keep the MVP simple and operable.
- Avoid a distributed monolith by keeping service boundaries small and ownership explicit.
- Use synchronous calls for queries and commands, and asynchronous events only where loose coupling matters.
- Keep AI capabilities isolated so they can evolve independently.
- Make observability and security first-class concerns from the start.

## Global Architecture

```mermaid
flowchart TB
  subgraph Users[Users]
    U1[Admin]
    U2[DevOps Engineer]
    U3[SRE]
    U4[Developer]
  end

  Angular[Angular Frontend]
  Keycloak[Keycloak Identity Provider]
  Gateway[Spring Cloud Gateway]

  subgraph AppServices[IntelliOps Application Services]
    US[User Service]
    IS[Infrastructure Service]
    MS[Monitoring Service]
    LS[Log Service]
    AS[Alert Service]
    ICS[Incident Service]
    NS[Notification Service]
  end

  subgraph AppData[Application Data Stores]
    PG1[(PostgreSQL per service)]
    REDIS[(Redis)]
    KAFKA[(Kafka)]
  end

  subgraph MonitorInfra[Monitoring Infrastructure]
    PROM[Prometheus]
    GRAF[Grafana]
    LOGS[Loki or ELK]
  end

  subgraph ExternalInfra[External Infrastructure Being Monitored]
    K8S[Kubernetes Clusters]
    SERVERS[Servers / VMs]
    APPS[Applications / Containers]
    EXPORTERS[Exporters / Agents]
  end

  U1 --> Angular
  U2 --> Angular
  U3 --> Angular
  U4 --> Angular
  Angular --> Keycloak
  Angular --> Gateway
  Gateway --> AppServices
  AppServices --> AppData
  PROM --> GRAF
  EXPORTERS --> PROM
  APPS --> EXPORTERS
  SERVERS --> EXPORTERS
  K8S --> EXPORTERS
  AppServices --> PROM
  AppServices --> LOGS
  AppServices --> KAFKA
  AppServices --> REDIS
```

## MVP Scope

The MVP should include authentication, infrastructure inventory, metric visualization, log search, alerting, incident lifecycle management, and notification dispatch. AI capabilities stay as design-time boundaries only.

## Future Scope

AI work will later plug into the existing event and API boundaries through Kafka, service APIs, and curated domain data. No structural changes to the repository are required for anomaly detection, prediction, RAG, root-cause analysis, recommendation generation, or guarded auto-remediation.

## Document Map

- [Microservices](microservices.md)
- [Communication](communication.md)
- [Security](security.md)
- [Monitoring](monitoring.md)
- [Logging](logging.md)
- [Data architecture](data-architecture.md)
- [Deployment](deployment.md)
- [ADR](adr.md)
