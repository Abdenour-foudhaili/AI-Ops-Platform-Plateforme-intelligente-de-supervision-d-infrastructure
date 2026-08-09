# Deployment Architecture

## Future Deployment Flow

```mermaid
flowchart TB
  Dev[Developer]
  GH[GitHub]
  JN[Jenkins]
  DI[Docker Images]
  REG[Container Registry]
  K8S[Kubernetes]
  MS[IntelliOps Microservices]

  Dev --> GH --> JN --> DI --> REG --> K8S --> MS
```

## Deployment Principles

- Build each service as an independent container image.
- Keep environment-specific configuration outside the image.
- Store secrets in Kubernetes secrets or an external secret manager, never in Git.
- Use ConfigMaps or equivalent for non-sensitive configuration.
- Deploy services independently so one domain can evolve without redeploying the entire platform.

## Kubernetes Layout

The future Kubernetes deployment should include:

- separate namespaces for application, observability, and supporting services,
- Deployments for each microservice,
- Services for internal discovery,
- Ingress for external traffic,
- readiness and liveness probes,
- resource requests and limits,
- horizontal scaling where appropriate,
- network policies when the cluster baseline is ready.

## Monitoring And Logging In Deployment

- Prometheus scrapes metrics from applications and exporters.
- Grafana reads from Prometheus and supports dashboards and alert views.
- Loki or ELK receives logs from collectors inside the cluster.
- OpenTelemetry can later standardize traces, metrics, and logs without changing the service boundaries.

## Configuration And Secrets

### Configurations

- service endpoints,
- Keycloak issuer and audience values,
- database URLs,
- Redis endpoints,
- Kafka bootstrap settings,
- Prometheus and Loki endpoints,
- feature flags.

### Secrets

- database credentials,
- Keycloak client secrets where needed,
- Kafka credentials if secured,
- notification provider tokens,
- external integration credentials.

## CI/CD Direction

Jenkins should orchestrate:

1. source checkout,
2. build and test,
3. quality analysis with SonarQube,
4. Docker image creation,
5. image publication,
6. deployment to Kubernetes.

The pipeline should keep application code, infrastructure code, and deployment secrets separated.
