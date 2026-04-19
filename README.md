# laravel-default-setup

**Template repo — not a runnable application.** Copy these files into a fresh Laravel project to get a Dockerized stack with Horizon (queues), Reverb (WebSockets), Meilisearch (search), Postgres, and Redis. Ships with a dev compose file, a build-on-server prod file, and a registry-based prod variant with a GitHub Actions CI/CD workflow template.

## How to use this template

```bash
# 1. Create a new Laravel project
composer create-project laravel/laravel my-app
cd my-app

# 2. Copy the Docker setup into it
cp -r /path/to/laravel-default-setup/docker .
cp /path/to/laravel-default-setup/compose.*.yaml .
cp /path/to/laravel-default-setup/templates/github/build-and-push.yml .github/workflows/

# 3. Install the Laravel packages the stack expects
composer require laravel/horizon laravel/reverb laravel/scout meilisearch/meilisearch-php
php artisan horizon:install
php artisan reverb:install

# 4. Start dev
docker compose -f compose.dev.yaml up -d --build
```

## Stack

| Service | Purpose | Dev port | Notes |
|---|---|---|---|
| `web` | Nginx → PHP-FPM | `8080` | Prod builds Vite assets into the image |
| `php-fpm` | PHP 8.4 application server | — | Internal only |
| `workspace` | CLI container (composer, npm, artisan) | `5173` (Vite) | Dev only |
| `horizon` | Queue supervisor (replaces raw `queue:work`) | — | Requires `laravel/horizon` |
| `reverb` | WebSocket server | `9090` | Requires `laravel/reverb` |
| `scheduler` | Runs `schedule:work` | — | |
| `postgres` | Database | `5432` | |
| `redis` | Cache + queue + broadcasting | `6379` | |
| `meilisearch` | Full-text search | `7700` | Requires `laravel/scout` |
| `adminer` | DB UI | `9091` | Dev only |

## Requirements

- Docker 24+ with Compose v2
- A Laravel application (scaffolded via `composer create-project laravel/laravel` — see [How to use this template](#how-to-use-this-template))

---

**The sections below describe how the stack behaves inside a derived project — i.e. after you've copied these files into a Laravel app.**

## Development

```bash
cp .env.example .env
docker compose -f compose.dev.yaml up -d --build
docker compose -f compose.dev.yaml exec workspace php artisan key:generate
docker compose -f compose.dev.yaml exec workspace php artisan migrate
```

Open:
- App → http://localhost:8080
- Horizon dashboard → http://localhost:8080/horizon
- Adminer → http://localhost:9091
- Meilisearch → http://localhost:7700
- Vite dev server → http://localhost:5173

### Common dev commands

```bash
# Shell into the toolchain
docker compose -f compose.dev.yaml exec workspace bash

# Tail queues
docker compose -f compose.dev.yaml logs -f horizon

# Restart queues after deploying code
docker compose -f compose.dev.yaml exec horizon php artisan horizon:terminate
```

## Environment variables

Beyond the standard Laravel `.env`, this setup reads:

```env
# Ports (all have sensible defaults)
NGINX_PORT=8080
VITE_PORT=5173
POSTGRES_PORT=5432
REDIS_PORT=6379
ADMINER_PORT=9091
REVERB_PORT=9090
MEILISEARCH_PORT=7700

# User mapping (prevents root-owned files from the container)
UID=1000
GID=1000

# Xdebug (dev)
XDEBUG_ENABLED=true
XDEBUG_HOST=host.docker.internal
XDEBUG_IDE_KEY=DOCKER

# Queues + broadcasting + search
QUEUE_CONNECTION=redis
BROADCAST_CONNECTION=reverb
REVERB_HOST=reverb
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://meilisearch:7700
MEILISEARCH_KEY=masterKey
```

## Production — Option A: build on server

Simple but slow. Server pulls your derived project's repo and builds images locally.

```bash
# On the server:
git clone <your-project-repo> /opt/example && cd /opt/example
cp .env.production .env
docker compose -f compose.prod.yaml up -d --build
```

## Production — Option B: registry + CI (recommended)

Images built by GitHub Actions, pushed to GHCR, pulled on the server. Files: [compose.prod.registry.yaml](compose.prod.registry.yaml) + [templates/github/build-and-push.yml](templates/github/build-and-push.yml) (copy this into `.github/workflows/` in your derived project).

### One-time server setup

```bash
# DigitalOcean droplet (or any Linux host) with Docker installed:
adduser deploy && usermod -aG sudo,docker deploy
mkdir -p /opt/example && chown deploy:deploy /opt/example

# As deploy user — authenticate to GHCR (PAT with read:packages):
echo "ghp_xxx" | docker login ghcr.io -u YOUR_GITHUB_USER --password-stdin

# Copy compose + env from your machine:
scp compose.prod.registry.yaml .env deploy@SERVER:/opt/example/
```

Edit [compose.prod.registry.yaml](compose.prod.registry.yaml) and replace `yourorg` with your GitHub org/user.

### GitHub repo secrets

Settings → Secrets and variables → Actions:

| Secret | Value |
|---|---|
| `DEPLOY_HOST` | server IP or hostname |
| `DEPLOY_USER` | `deploy` |
| `DEPLOY_SSH_KEY` | private SSH key with access to the server |
| `DEPLOY_PATH` | `/opt/example` |

### Workflow behavior

Push to `main` → builds `example-php` + `example-nginx` → pushes to GHCR with tags `latest`, `sha-<short>`, `main` → SSHs to server → `docker compose pull && up -d`.

Tags like `v1.2.3` additionally publish semver tags.

### Rollback

```bash
ssh deploy@SERVER
cd /opt/example
APP_VERSION=sha-abc1234 docker compose -f compose.prod.registry.yaml up -d
```

## Operational notes

- **Migrations** run automatically on `php-fpm` container start (see [docker/production/php-fpm/entrypoint.sh](docker/production/php-fpm/entrypoint.sh)). `horizon`, `reverb`, and `scheduler` wait on `php-fpm: service_healthy` so migrations run exactly once.
- **Storage volume** is initialized from the image on first boot and shared read-write with all PHP services, read-only with `web`.
- **Horizon** handles graceful shutdown via `SIGTERM` + 60s grace period — in-flight jobs finish before the container dies.
- **Meilisearch data** is persisted to a named volume. Destroying the droplet destroys the index — re-run `php artisan scout:import` after restore.
- **For real production data**, use managed Postgres (e.g. DO Managed Databases) instead of the bundled container. Droplet failure = data loss otherwise.

## Files

- [compose.dev.yaml](compose.dev.yaml) — local development
- [compose.prod.yaml](compose.prod.yaml) — production, build on server
- [compose.prod.registry.yaml](compose.prod.registry.yaml) — production, pre-built images
- [templates/github/build-and-push.yml](templates/github/build-and-push.yml) — CI/CD workflow (copy to `.github/workflows/` in your derived project)
- [docker/common/php-fpm/Dockerfile](docker/common/php-fpm/Dockerfile) — multi-stage PHP image (dev/prod)
- [docker/development/workspace/Dockerfile](docker/development/workspace/Dockerfile) — CLI container with Node + Composer
- [docker/production/nginx/Dockerfile](docker/production/nginx/Dockerfile) — Nginx + compiled Vite assets
