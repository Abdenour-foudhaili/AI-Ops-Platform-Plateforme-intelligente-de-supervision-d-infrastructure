# Communication Architecture

## Communication Rules

- Use REST for user-driven reads and commands that need an immediate response.
- Use synchronous service-to-service calls only when the caller must know the result before continuing.
- Use Kafka for domain events that should decouple producers from consumers.
- Use asynchronous events for alerting, incident creation, notification fan-out, and future AI pipelines.
- Use WebSocket only for live UI updates where polling would be wasteful.

## Communication Matrix

| From | To | Pattern | Data exchanged | Why this method |
|---|---|---|---|---|
| Angular | API Gateway | REST | UI commands, filters, dashboard requests, login callback handling | Simple and direct for browser-to-platform interaction |
| Angular | API Gateway / Incident Service | WebSocket | Live incident status, notification badges, live metric tiles | Push updates to the UI without aggressive polling |
| API Gateway | Microservices | REST / HTTP routing | Authenticated requests and normalized API calls | Keeps the gateway thin and predictable |
| API Gateway | Keycloak | Redirect / OIDC flow | Authorization code, login session, token exchange | Standard OAuth2 / OIDC browser login flow |
| Monitoring Service | Prometheus | Synchronous HTTP query | Metric queries, rule checks, label filters | Prometheus already exposes an efficient read API |
| Log Service | Loki or ELK | Synchronous query | Log search parameters, time ranges, filters, correlation IDs | Best fit for search and retrieval of log data |
| Alert Service | Incident Service | Kafka or event bus | Alert raised, alert updated, alert deduplicated | Incidents should react to alert events without tight coupling |
| Alert Service | Notification Service | Kafka or event bus | Notification request, target audience, severity, context | Fan-out is naturally asynchronous |
| Incident Service | Notification Service | Kafka or event bus | Incident opened, assigned, resolved, closed | Notification delivery should not block incident workflow |
| Infrastructure Service | Monitoring Service | REST | Asset inventory, topology, tags, ownership | Monitoring needs the inventory context for enrichment |
| Monitoring Service | Alert Service | REST or event | Threshold breach summary, KPI violation context | Use synchronous calls for direct rule evaluation in MVP; switch to events where needed later |
| Log Service | Incident Service | REST or event | Correlated log references, suspected incident evidence | Incident triage benefits from linked logs but should not depend on the log store schema |

## Why Kafka Should Not Be Used Everywhere

Kafka is ideal for domain events, streaming correlations, and future AI pipelines, but it is not a good default for all interactions. CRUD operations, simple queries, and immediate user actions are better served by REST because they are easier to reason about and simpler to operate in the MVP.

## Event Examples

- `AlertRaised`: emitted when an alert becomes actionable.
- `IncidentCreated`: emitted when an incident is opened.
- `IncidentAssigned`: emitted when ownership changes.
- `NotificationRequested`: emitted when a delivery must happen.
- `AssetUpdated`: emitted when the inventory changes enough to affect monitoring or incident correlation.

## WebSocket Usage

Use WebSocket for:

- live incident board updates,
- notification badges,
- rapidly changing dashboard widgets,
- correlation timelines while a user is actively investigating.

Do not use WebSocket for stable CRUD screens or historical searches.
