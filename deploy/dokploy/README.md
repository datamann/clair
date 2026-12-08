# Clair 4.9.0 on Dokploy using Quay

This deployment runs Clair in combo mode using your existing PostgreSQL service
in Dokploy (`clair-postgresql-spebet`). It pulls a prebuilt Clair image from your Quay registry; Dokploy does
not compile Clair. The existing root `docker-compose.yaml` remains the upstream
development setup. Deploy `compose.dokploy.yaml` instead.

## Images

| Purpose | Original image | Preparation |
| --- | --- | --- |
| Go build stage | `quay.io/projectquay/golang:1.24` | Already on public Quay; mirror if using only your own registry |
| Clair runtime base | `registry.access.redhat.com/ubi8/ubi-minimal` | Mirror into your Quay registry before building |
| Dockerfile frontend (build only) | `docker.io/docker/dockerfile:1.7` | Mirror if the build host must pull exclusively from Quay |
| Clair application | Your Quay `clair:4.9.0` repository | Build from this branch and push |

PostgreSQL is managed separately in Dokploy. This Compose file neither starts a
database nor creates a database volume. Prefer immutable tags or digests for the
Clair image in production after validating your selected image.

## Prepare images

Run these commands in **PowerShell** on a machine with Docker and Buildx installed,
from the repository root. Replace the registry and organization first. Create the
repositories in Quay and log in with an account or robot with push permission.
For hosted Quay, set `$quayRegistry = 'quay.io'`.

```powershell
$quayRegistry = 'registry.example.no'
$quayOrganization = 'team'
$quayPrefix = "$quayRegistry/$quayOrganization"
$imagePlatform = 'linux/amd64'
docker login $quayRegistry
if ($LASTEXITCODE -ne 0) { throw 'Registry login failed' }

# Copy one platform without rebuilding the base images.
$mirrors = @{
    'registry.access.redhat.com/ubi8/ubi-minimal:latest' = "${quayPrefix}/ubi8-minimal:clair-4.9.0"
    'quay.io/projectquay/golang:1.24' = "${quayPrefix}/golang:1.24"
    'docker.io/docker/dockerfile:1.7' = "${quayPrefix}/dockerfile:1.7"
}
foreach ($sourceImage in $mirrors.Keys) {
    docker pull --platform $imagePlatform $sourceImage
    if ($LASTEXITCODE -ne 0) { throw "Pull failed: $sourceImage" }
    docker tag $sourceImage $mirrors[$sourceImage]
    if ($LASTEXITCODE -ne 0) { throw "Tag failed: $sourceImage" }
    docker push $mirrors[$sourceImage]
    if ($LASTEXITCODE -ne 0) { throw "Push failed: $sourceImage" }
}

# Select the Dokploy server's architecture: linux/amd64 or linux/arm64.
# The custom Dockerfile frontend override avoids a Docker Hub pull during build.
docker buildx build --platform $imagePlatform --build-arg "BUILD_IMAGE=${quayPrefix}/golang:1.24" --build-arg "RUNTIME_IMAGE=${quayPrefix}/ubi8-minimal:clair-4.9.0" --build-arg "BUILDKIT_SYNTAX=${quayPrefix}/dockerfile:1.7" --build-arg CLAIR_VERSION=v4.9.0 --target final --tag "${quayPrefix}/clair:4.9.0" --push .
```

This example assumes an amd64 Linux builder and deployment server (Docker Desktop
must use Linux containers). For arm64, change the platform before copying and
building. When cross-compiling between architectures, the Go and Dockerfile
frontend mirrors also need the builder's native platform. Use separate mirror
tags or an all-platform copy tool such as Skopeo for that case.

Mirroring requires access to the source registries and permission to push to the
destination. The Go build also downloads modules from the internet. Running Clair
requires access to vulnerability feeds and the registry containing scanned image
layers. Using Quay for images alone does not make this an offline deployment.

## Dokploy setup

1. Create a **Docker Compose** service (not Docker Stack), using
   `datamann/clair`, branch `release/4.9.0-dokploy`.
2. Set the Compose path to `compose.dokploy.yaml`. The server needs Docker Compose
   **2.23.1 or newer**, because the configuration uses inline `configs.content`.
3. Configure registry pull credentials for your Quay registry on the deployment
   server. Use a robot account with read access to the Clair image.
4. Paste the variables from `deploy/dokploy/env.example` into **Environment** and
   set the Clair image address and copy the database name, user and password from
   the PostgreSQL service's **Internal Credentials**. The internal host is
   `clair-postgresql-spebet`; the default internal port is 5432. Use an existing,
   dedicated database for Clair, with a role that owns it and can run migrations.
   The database must already exist; Clair creates its tables, not the database.
5. Set `POSTGRES_NETWORK` to a Docker network shared with the database (default
   `dokploy-network`). Both services must be on the same Dokploy server/network.
   If database network isolation is enabled, attach Clair to the database's
   custom network instead. Generate a separate base64 PSK, for example:

   ```powershell
   # Output: CLAIR_PSK. Use the existing password for POSTGRES_PASSWORD.
   $random = [Security.Cryptography.RandomNumberGenerator]::Create()
   $secretBytes = New-Object byte[] 32
   $random.GetBytes($secretBytes)
   [Convert]::ToBase64String($secretBytes)
   $random.Dispose()
   ```

6. Under **Domains**, route your Clair hostname to service `clair`, container
   port **6060**, with HTTPS. No host ports are published by this Compose file.
7. Deploy and inspect the Clair logs for successful database migrations, service
   initialization and updater activity. Initial vulnerability downloads take time;
   a running process does not mean all feeds have finished loading.
8. Configure backups on the existing PostgreSQL service in Dokploy.

Clair uses the shared database for indexer and matcher tables. Its notifier database
is initialized too, but notification delivery stays disabled until a webhook or
message broker is configured. The diagnostic listener stays on container loopback
at port 8089; it is not routed through the public domain.

All database connection settings are passed through the standard `PGHOST`,
`PGPORT`, `PGDATABASE`, `PGUSER`, `PGPASSWORD` and `PGSSLMODE` variables, which pgx
reads when the connection strings are empty. Changing these variables only changes
Clair's connection settings; it does not change the existing database or role.
`POSTGRES_SSLMODE=disable` is intended for the internal Docker network; configure
TLS and certificate trust if your database requires it. Start the database before
deploying Clair. Clair restarts on failure if the database is temporarily unavailable.

## API authentication and Quay integration

The API expects a signed JWT using the decoded `CLAIR_PSK` key and an issuer of
`quay` or `clairctl`. The base64 key itself is not a bearer token. If using Quay's
security scanner integration, configure Quay's `SECURITY_SCANNER_V4_ENDPOINT` to
the Clair HTTPS URL, enable `FEATURE_SECURITY_SCANNER`, and set
`SECURITY_SCANNER_V4_PSK` to the same base64 key. Registry
credentials for pulling images and this scanner PSK serve different purposes.

## Validate before deployment

On a machine with Docker, create a local environment file outside the repository
containing the database settings, image address and PSK, then run:

```powershell
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml config --quiet
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml pull
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml up -d
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml logs --tail 100 clair
```

Use `config --quiet` to avoid printing interpolated secrets. For local testing,
access the API over the Docker network or temporarily add a loopback-only port
mapping. The Compose file is designed for Dokploy's domain routing.

References: [Dokploy Compose](https://docs.dokploy.com/docs/core/docker-compose),
[Docker configs](https://docs.docker.com/reference/compose-file/configs/),
[Dockerfile frontend override](https://docs.docker.com/build/buildkit/frontend/),
[Dokploy database connections](https://docs.dokploy.com/docs/core/databases/connection),
[Dokploy networks](https://docs.dokploy.com/docs/core/networks),
[Quay Clair configuration](https://docs.redhat.com/en/documentation/red_hat_quay/3.15/html/configure_red_hat_quay/config-fields-optional-intro).
