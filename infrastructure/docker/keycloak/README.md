# IntelliOps Keycloak

Local Keycloak environment for IntelliOps authentication and authorization development.

## Prerequisites

- Docker Desktop or a compatible Docker Engine with Docker Compose
- Port `8081` available on the host

## Environment Variables

Create a local `.env` file in this folder from `.env.example` and keep it out of Git.

```bash
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=your-local-dev-password
```

The repository already ignores `.env` files, so do not commit real credentials.

## Create .env from .env.example

```bash
copy .env.example .env
```

Then set a temporary local development password in `.env`.

## Start Keycloak

```bash
docker compose up -d
```

## Stop Keycloak

```bash
docker compose down
```

To remove the persisted local data volume as well:

```bash
docker compose down -v
```

## Keycloak URL

- Keycloak: http://localhost:8081
- Admin console: http://localhost:8081/admin/

## Admin Console Access

Use the administrator credentials from your local `.env` file.

## IntelliOps Realm

Create a realm named `intelliops` in the admin console.

Suggested path:

1. Open the admin console.
2. Sign in with the admin account.
3. Select `Create realm`.
4. Set the realm name to `intelliops`.
5. Save.

## Client Setup

Create an OpenID Connect client named `intelliops-web` for the future Angular frontend.

Suggested settings:

1. Client type: `OpenID Connect`
2. Client ID: `intelliops-web`
3. Client authentication: disabled for the public frontend client
4. Standard flow: enabled
5. Valid redirect URIs: add the Angular dev URL later when the frontend is available
6. Web origins: configure later with the Angular origin

## Roles

Create these realm roles only:

- `ADMIN` - Full platform administration.
- `DEVOPS` - Infrastructure monitoring, alert and incident management.
- `SRE` - Reliability, monitoring, incident analysis and infrastructure health.
- `DEVELOPER` - Application and service monitoring, logs and incident visibility.

## Development Users

Create local development users with temporary passwords only:

- `admin`
- `devops`
- `sre`
- `developer`

Recommended approach:

1. Create each user in the `intelliops` realm.
2. Assign a temporary password that is changed only in local development.
3. Map the appropriate realm role to each user.
4. Keep passwords out of Git and out of shared documentation.

## Verify the Container

1. Run `docker compose ps`.
2. Review `docker compose logs --tail=100 keycloak`.
3. Open `http://localhost:8081` in a browser.

## Local Development Notes

- This setup uses the official Keycloak image in development mode.
- Data is persisted in the named Docker volume `keycloak_data`.
- The container restarts automatically with `unless-stopped`.
- The health check is enabled for local startup verification.
- This is not production hardening.

## Security Warning

- Keep `.env` out of Git.
- Never store real passwords or production secrets in this folder.
- Use a secret store for production credentials.