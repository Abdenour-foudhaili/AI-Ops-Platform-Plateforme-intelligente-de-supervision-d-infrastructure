# Monitoring Architecture

## Monitoring Flow

```mermaid
flowchart LR
  subgraph ExternalInfra[External Infrastructure Being Monitored]
    S1[Servers]
    S2[Applications]
    S3[Containers]
    S4[Kubernetes Clusters]
  end

  subgraph Collectors[Exporters / Agents]
    E1[Node Exporter]
    E2[JVM Exporter / App Metrics]
    E3[Container Metrics Collector]
    E4[Kubernetes Metrics Collector]
  end

  PROM[Prometheus]
  MS[Monitoring Service]
  GRAF[Grafana]
  PG[(PostgreSQL)]

  S1 --> E1
  S2 --> E2
  S3 --> E3
  S4 --> E4
  E1 --> PROM
  E2 --> PROM
  E3 --> PROM
  E4 --> PROM
  PROM --> MS
  PROM --> GRAF
  MS --> PG
  GRAF --> PROM
```

## Metrics To Collect

- CPU usage
- RAM usage
- Disk usage and IO
- Network throughput and errors
- JVM heap, GC, threads, and latency
- Application response times and error rates
- Kubernetes node, pod, deployment, and namespace metrics
- Container resource usage and lifecycle state

## Responsibility Split

### Prometheus

Prometheus stores raw time-series metrics, short- to medium-term retention, and scraping state. It is the operational metric engine and should not be used as the system of record for business data.

### Monitoring Service

The Monitoring Service stores metric definitions, dashboard metadata, service-to-inventory mappings, KPI thresholds, saved views, and business-level monitoring state. It can query Prometheus for live values and transform them into product-level views.

### Grafana

Grafana remains the main visualization layer for time-series analysis and dashboards. IntelliOps can either deep-link to Grafana or embed selected views later.

### PostgreSQL

Use PostgreSQL for durable monitoring metadata, not for high-volume metric samples. Store:

- monitored asset mappings,
- dashboard metadata,
- alerting and KPI configuration,
- saved views,
- historical summaries that matter to the product,
- references that tie metrics to incidents or teams.

Do not store raw time-series metric data in PostgreSQL.

## Collection Strategy

- Servers expose node metrics through exporters.
- JVM applications expose JVM and application metrics through Micrometer or compatible exporters later.
- Containers expose resource metrics through the container runtime or a metrics collector.
- Kubernetes exposes cluster metrics through cluster exporters and scrape targets.

## MVP vs Future

In the MVP, IntelliOps should focus on metric ingestion, asset mapping, threshold awareness, and dashboard visibility. Advanced forecasting, anomaly detection, and auto-remediation belong to the AI phase.
