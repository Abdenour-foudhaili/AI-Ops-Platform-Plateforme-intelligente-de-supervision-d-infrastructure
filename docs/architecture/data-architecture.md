# Data Architecture

## Data Ownership Rules

- Each microservice owns its own data.
- Cross-service relationships are expressed through identifiers, not foreign keys across databases.
- Shared concepts are replicated as read-only projections when needed.

## Core Domain Entities

### User Service

| Entity | Identifier | Notes |
|---|---|---|
| User | `userId` (UUID) | Platform identity profile linked to Keycloak subject |
| Role | `roleCode` | Logical application role such as Admin or SRE |
| Team | `teamId` (UUID) | Organizational grouping for ownership and assignment |
| UserTeamMembership | `membershipId` (UUID) | Links users to teams and scopes |

### Infrastructure Service

| Entity | Identifier | Notes |
|---|---|---|
| Infrastructure | `infrastructureId` (UUID) | Monitored estate or environment |
| Server | `serverId` (UUID) | VM or physical host |
| Application | `applicationId` (UUID) | Business application being monitored |
| Service | `serviceId` (UUID) | Deployable or logical service within an application |
| Container | `containerId` (UUID) | Runtime container instance |
| KubernetesCluster | `clusterId` (UUID) | Cluster inventory and ownership |

### Monitoring Service

| Entity | Identifier | Notes |
|---|---|---|
| MetricReference | `metricRefId` (UUID) | Human-friendly metric definition or KPI mapping |
| Dashboard | `dashboardId` (UUID) | Saved monitoring views |
| ThresholdProfile | `thresholdProfileId` (UUID) | Monitoring rules and targets |

### Log Service

| Entity | Identifier | Notes |
|---|---|---|
| LogReference | `logRefId` (UUID) | Searchable reference to log location or query |
| SavedSearch | `savedSearchId` (UUID) | Domain-level log search preset |
| CorrelationLink | `correlationLinkId` (UUID) | Connects logs to incidents or alerts |

### Alert Service

| Entity | Identifier | Notes |
|---|---|---|
| AlertRule | `alertRuleId` (UUID) | Rule definition or threshold policy |
| Alert | `alertId` (UUID) | Alert occurrence or state instance |
| AlertHistory | `alertHistoryId` (UUID) | Alert state changes and deduplication trace |

### Incident Service

| Entity | Identifier | Notes |
|---|---|---|
| Incident | `incidentId` (UUID) | Operational problem record |
| IncidentHistory | `incidentHistoryId` (UUID) | State transitions and audit trail |
| Assignment | `assignmentId` (UUID) | Owner or assignee record |

### Notification Service

| Entity | Identifier | Notes |
|---|---|---|
| Notification | `notificationId` (UUID) | Message sent or queued |
| DeliveryAttempt | `deliveryAttemptId` (UUID) | Retry and audit trail |
| Channel | `channelId` (UUID) | Email, chat, webhook, or future channel |

## Relationships

- A Team owns many Users through memberships.
- An Infrastructure record owns many Servers, Applications, Services, Containers, and Clusters.
- A Service can be linked to multiple MetricReferences and LogReferences.
- An Alert references one or more MetricReferences or LogReferences and one owning asset.
- An Incident can group many Alerts.
- An Assignment points to a User and an Incident.
- A Notification can reference an Incident, Alert, or Assignment as its source context.

## Identifier Strategy

- Use UUIDs for business entities.
- Keep external identifiers such as Keycloak subject, Kubernetes resource names, or Prometheus labels as reference fields.
- Never expose internal database keys as integration contracts.

## Incident And Alert Data Ownership

- Alert Service owns alert state and alert history.
- Incident Service owns incident state, lifecycle history, and assignments.
- Notification Service owns delivery status and audit.
- The Incident Service may store alert references, but it does not own alert state.

## Data Flow By Service

- Infrastructure Service publishes inventory changes.
- Monitoring Service consumes inventory context for dashboards and metric grouping.
- Alert Service consumes metric context and produces alert events.
- Incident Service consumes alert events and produces incident state events.
- Notification Service consumes incident and alert events for outbound delivery.
