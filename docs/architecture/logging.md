# Logging Architecture

## Logging Flow

```mermaid
flowchart LR
  A[Application / Container Logs]
  B[Log Collector<br/>Promtail / Fluent Bit / Filebeat]
  C[Loki or ELK]
  D[Log Service]
  E[Angular]

  A --> B
  B --> C
  C --> D
  D --> E
```

## Design Goals

- Keep raw log storage out of the application databases.
- Make log search fast and useful for incident response.
- Preserve enough metadata to correlate logs with incidents, alerts, services, and assets.

## Ingestion

- Applications and containers write structured logs to stdout/stderr.
- A collector agent forwards logs to Loki or ELK.
- Standard labels or fields should include service name, environment, host, cluster, namespace, pod, severity, trace ID, and incident ID when available.

## Indexing

### Loki

Loki is a strong MVP choice because it indexes labels rather than full log bodies, which keeps operational overhead lower.

### ELK

ELK is appropriate if the project later needs heavier full-text search, advanced parsing, and log analytics at larger scale.

## Log Service Responsibility

The Log Service should not store raw logs. It should:

- expose search and filtering APIs,
- normalize queries,
- manage saved filters,
- maintain log-to-incident correlation references,
- provide a stable product-facing abstraction over the log backend.

## Searching And Filtering

- Search by service, time range, severity, trace ID, pod, host, or incident ID.
- Filter by environment, team, cluster, and asset ownership.
- Use the Log Service to add domain-aware filters that the raw log platform does not understand.

## Retention

- Keep raw logs in Loki or ELK according to operational retention policy.
- Keep only correlation metadata and saved queries in PostgreSQL.
- Retention should be adjustable per environment or log class.

## Correlation With Incidents

When alerts or incidents are created, the platform should store correlation metadata such as:

- service name,
- asset ID,
- trace ID,
- alert ID,
- incident ID,
- time window.

That correlation allows operators to jump directly from an incident to the relevant logs.
