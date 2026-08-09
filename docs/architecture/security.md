# Security Architecture

## Identity Flow

Angular authenticates against Keycloak using OAuth2 / OpenID Connect with JWT access tokens. The API Gateway validates the token before routing requests to microservices. Each microservice also validates the JWT as a resource server so that internal trust does not rely only on the gateway.

## Authentication

- Browser login uses OIDC authorization code flow with PKCE.
- Keycloak is the identity provider.
- JWT is the primary token used across the platform.
- Refresh tokens should remain bounded to the browser session and Keycloak policy.

## Authorization

Authorization should be role-based and claim-based.

### Initial Roles

| Role | Intended users | Main privileges |
|---|---|---|
| Admin | Platform administrators | Full access to users, roles, system settings, and operational configuration |
| DevOps Engineer | Day-to-day operators | Manage infrastructure inventory, watch metrics, handle alerts, and coordinate incidents |
| SRE | Reliability engineers | Advanced observability access, incident workflow control, alert tuning, and post-incident analysis |
| Developer | Application developers | View their services, inspect logs, receive incident context, and collaborate on fixes |

## Permission Model

Permissions should be expressed as fine-grained capabilities such as:

- `user.read`, `user.manage`
- `inventory.read`, `inventory.manage`
- `metrics.read`
- `logs.read`
- `alerts.read`, `alerts.manage`
- `incidents.read`, `incidents.manage`, `incidents.assign`
- `notifications.read`, `notifications.manage`

Roles map to permissions, but services should still check resource ownership or team scope where relevant.

## Token Validation

- The Gateway validates signature, issuer, audience, expiry, and scopes.
- Microservices validate the same token again before executing business rules.
- Service-specific authorization should use claims plus domain context, for example team membership or asset ownership.

## Service-to-Service Security

- Internal communication should use HTTPS from the start.
- Service-to-service requests should use dedicated client credentials or service tokens where internal calls are required.
- Propagate the user identity only when it is needed for auditability and access control.
- Do not trust a downstream service just because the gateway already checked the token.

## RBAC Guidance

- Admin can manage all platform settings.
- DevOps Engineer can operate inventory, alerts, and incidents.
- SRE can tune reliability rules and review observability data.
- Developer can see application-specific telemetry and incidents tied to their services.

## Security Boundaries

- Keycloak remains the only identity system.
- Application services must never store passwords.
- Secrets for technical integrations belong in the deployment layer, not in the code repository.
- Audit-sensitive actions should generate immutable history in the owning service.
