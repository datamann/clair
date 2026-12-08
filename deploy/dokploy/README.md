# Clair 4.9.0 on Dokploy using Quay

Dokploy builds Clair from this branch's `Dockerfile` and runs it in combo mode
using your existing PostgreSQL service (`clair-postgresql-spebet`). The output
image does not need to exist in Quay before deployment. The existing root
`docker-compose.yaml` is the upstream development setup; deploy
`compose.dokploy.yaml` instead.

`pull_policy: build` makes Compose build the application instead of pulling the
Clair output image. `image` assigns the result a tag; it does not upload the image.
The registry hostname is **quay.lab.sbsivertsen.no** (not `sbsivertssen.no`). Update
any old `CLAIR_IMAGE` value in Dokploy's Environment tab too.

## Images

| Purpose | Original image | Preparation |
| --- | --- | --- |
| Go build stage | `quay.io/projectquay/golang:1.24` | Already on public Quay; mirror if using only your own registry |
| Clair runtime base | `registry.access.redhat.com/ubi8/ubi-minimal` | Mirror into your Quay registry before building |
| Dockerfile frontend (build only) | `docker.io/docker/dockerfile:1.7` | Mirror into Quay before deployment |
| Clair application | `quay.lab.sbsivertsen.no/quayadmin/clair:4.9.0` | Built locally by Dokploy; upload is optional |

PostgreSQL is managed separately in Dokploy. This Compose file neither starts a
database nor creates a database volume. Prefer immutable tags or digests for the
Clair image in production after validating your selected image.

## Prepare base images (one time)

Run these commands in **PowerShell** on a machine with Docker installed,
from the repository root. Replace the registry and organization first. Create the
repositories in Quay and log in with an account or robot with push permission.
For hosted Quay, set `$quayRegistry = 'quay.io'`.

```powershell
$quayRegistry = 'quay.lab.sbsivertsen.no'
$quayOrganization = 'quayadmin'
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

```

This example copies amd64 images. For an arm64 Dokploy server, change the platform
before copying. For mixed architectures, use separate mirror tags or an
all-platform copy tool such as Skopeo. The Go mirror is optional: the default
`CLAIR_BUILD_IMAGE` is already hosted on public Quay. Set it to
`quay.lab.sbsivertsen.no/quayadmin/golang:1.24` to use your own mirror too.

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
   server and builder. Use a robot account with read access to the UBI and
   Dockerfile frontend mirrors (and the Go mirror, if selected). The build host
   needs DNS and HTTPS access to `quay.lab.sbsivertsen.no`.
4. Paste the variables from `deploy/dokploy/env.example` into **Environment** and
   use the correct registry hostname for the image tag and build input images.
   Copy the database name, user and password from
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
7. Deploy. Dokploy's `docker compose ... up -d --build` now compiles Clair with
   BuildKit using the root Dockerfile. Inspect the build log first, then the
   Clair logs for successful database migrations, service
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
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml build clair
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml up -d
docker compose --env-file C:/private/clair.env -f compose.dokploy.yaml logs --tail 100 clair
```

Use `config --quiet` to avoid printing interpolated secrets. For local testing,
access the API over the Docker network or temporarily add a loopback-only port
mapping. The Compose file is designed for Dokploy's domain routing.

## Upload the built Clair image to Quay (optional)

Building on Dokploy creates a local image. To also upload that image, run the
following in the deployed repository directory on the Docker host after a
successful build. The account needs push access to `quayadmin/clair`.

```bash
docker login quay.lab.sbsivertsen.no
docker compose --env-file .env -f compose.dokploy.yaml push clair
```

References: [Dokploy Compose](https://docs.dokploy.com/docs/core/docker-compose),
[Docker configs](https://docs.docker.com/reference/compose-file/configs/),
[Dockerfile frontend override](https://docs.docker.com/build/buildkit/frontend/),
[Dokploy database connections](https://docs.dokploy.com/docs/core/databases/connection),
[Dokploy networks](https://docs.dokploy.com/docs/core/networks),
[Quay Clair configuration](https://docs.redhat.com/en/documentation/red_hat_quay/3.15/html/configure_red_hat_quay/config-fields-optional-intro).
