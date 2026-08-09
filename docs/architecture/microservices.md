# Microservices Architecture

## Service Boundaries

| Service | Responsibility | Owns Database | Why it exists |
|---|---|---:|---|
| API Gateway | Entry point for Angular, routing, auth token enforcement, request shaping, rate limiting, and protocol adaptation | No | Centralizes edge concerns without mixing domain logic into the UI |
| User Service | User profile projection, teams, internal roles, permissions mapping, and ownership of platform identities as a domain model | Yes | Keeps platform-specific identity data separate from Keycloak and from operational data |
| Infrastructure Service | Inventory of monitored assets such as servers, applications, services, containers, clusters, tags, and ownership metadata | Yes | Owns the asset catalog and prevents infrastructure topology from leaking into other domains |
| Monitoring Service | Metric catalog, dashboard metadata, KPI definitions, metric aggregation views, and time-series query orchestration | Yes | Separates monitoring UX and metadata from raw metric storage in Prometheus |
| Log Service | Log search orchestration, saved queries, log references, correlation metadata, and links to incidents | Yes | Keeps log access and correlation logic independent from raw log storage |
| Alert Service | Alert rules, alert normalization, deduplication, severity mapping, alert state, and alert-to-incident triggers | Yes | Isolates alert management from incident workflow and metric collection |
| Incident Service | Incident lifecycle, assignment, history, priority, severity, status transitions, and incident correlation | Yes | Owns the operational response process and avoids coupling with alert generation |
| Notification Service | Delivery of notifications across email, chat, webhook, or future channels, plus delivery audit and retry state | Yes | Keeps outbound communication concerns isolated and extensible |

## Why These Services Are Enough for the MVP

This set covers the complete operational loop without over-splitting the system. It separates identity, inventory, metrics, logs, alerts, incidents, and notifications into clear bounded contexts while avoiding tiny services that would create a distributed monolith.

## Recommended Ownership Model

- User Service owns users, team membership, and application-level roles.
- Infrastructure Service owns monitored asset inventory and relationships.
- Monitoring Service owns metric metadata and visualization metadata.
- Log Service owns searchable log views and log correlation metadata.
- Alert Service owns alert rules and alert state.
- Incident Service owns incident workflow and history.
- Notification Service owns notification dispatch and delivery audit.

## Database Guidance

Each service should use its own PostgreSQL database or schema boundary, but never a shared schema across services. That rule protects service autonomy, simplifies evolution, and prevents cross-service write coupling.

### Services That Definitely Need Their Own Database

- User Service: stores platform users, teams, memberships, and access mapping.
- Infrastructure Service: stores the asset catalog and inventory snapshots.
- Monitoring Service: stores KPI definitions, dashboards, metric references, and UI state.
- Log Service: stores saved searches, correlations, and log reference metadata.
- Alert Service: stores rules, alert instances, and deduplication state.
- Incident Service: stores incidents, assignments, and history.
- Notification Service: stores delivery attempts and audit records.

### What Does Not Belong in PostgreSQL

- Raw metrics belong in Prometheus.
- Raw logs belong in Loki or ELK.
- Short-lived distributed coordination data belongs in Redis if needed.
- Domain events and future AI streams belong in Kafka.

## Architectural Guardrails

- No service may query another service's database.
- Cross-service data is exchanged by APIs or events, never by shared tables.
- If a service only needs read access to remote data, it should consume a projection or a published event, not directly read the source store.
- Keep each service stateless at the API layer and store state in its own data store.
