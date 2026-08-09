# IntelliOps

AI Ops platform for infrastructure supervision, anomaly detection, incident analysis, and intelligent recommendations.

## Repository Structure

- `backend/` - Spring Boot microservices, including the API gateway and domain services.
- `frontend/` - Angular application for the operator experience.
- `ai/` - Python/FastAPI services for machine learning workloads, kept independent from the Java backend.
- `infrastructure/` - Docker, Kubernetes, observability, and messaging configuration, separated from application code.
- `docs/` - Architecture, UML, and API documentation stored in the repository.
- `scripts/` - Utility scripts for local development and automation.
