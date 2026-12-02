# ci-tools

Shared CI/CD building blocks for every Volontariapp repository: reusable GitHub Actions workflows, composite actions, validation scripts and the Docker Compose stack used for local development and end-to-end tests.

## Overview

- Service, runner, mobile and NPM package repositories call the reusable workflows of this repository instead of duplicating their pipelines.
- Each consuming repository embeds `ci-tools` as a Git submodule (scripts are called as `./ci-tools/scripts/...`). `sync-all.yml` bumps that submodule in every repository on each push to `main`.
- `docker-compose.yml` starts the whole platform from prebuilt GHCR images, for local work and for the E2E job.

---

## Reusable workflows (`.github/workflows/`)

Unless stated otherwise, a workflow is called with `uses: Volontariapp/ci-tools/.github/workflows/<file>@main`.

### Microservices
- **`service-ci.yml`**: build, database migrations, unit and integration tests, security scan, and checks that `package.json` does not depend on temporary (snapshot) versions.
- **`service-docker-smoke.yml`**: builds the Docker image, starts it with its dependencies and checks its health endpoint before running the service tests.
- **`service-docker-build-push.yml`**: builds the production image (and the optional E2E image) and pushes it to the GitHub Container Registry (GHCR). On pull requests it requires the `docker-and-e2e` label.

### Runners
- **`runner-pipeline.yml`**: CI/CD for the runner repositories (`outbox-runners`, `workers-runners`, `post-processors-runner`): detects which sub-services changed, lints, builds, runs integration tests, builds the images and, on `main`, updates the image references in the `deploy` repository (`update-deploy` action).

### Mobile app
- **`nativapp-ci.yml`**: Expo CI for `nativapp`: lint, tests, React Doctor, type check, Expo prebuild and EAS build dry run.

### End-to-end tests
An E2E run tests one branch of a service against the branches listed in its `e2e-matrix.json` (normally `main` for every other service).
- **`e2e-orchestrator.yml`**: requires the `docker-and-e2e` label on pull requests, generates certificates, resolves image tags, pulls the images, runs every migration, starts the `e2e` profile and runs the `api-gateway-e2e` test suite. When a step fails, it collects diagnostics and uploads them as the `e2e-diagnostics` artifact (kept 7 days).
- **`e2e-matrix-checker.yml`**: fails if `e2e-matrix.json` points any other service to a branch other than `main`, so that a pull request cannot be merged against feature images.

### NPM packages (`npm-packages`)
The shared packages monorepo uses Changesets. `npm-packages-pipeline.yml` is the entry point and chains the following jobs:
- **`npm-packages-changelog.yml`**: changelog compliance (`scripts/check-changelogs.sh` in `npm-packages`).
- **`npm-packages-orchestrate.yml`**: computes the CI plan (changed packages, build matrix, topological publish order, snapshot suffix).
- **`npm-packages-test-build.yml`**: builds and tests each changed package in a matrix, with a test database and MinIO.
- **`npm-packages-snap-release.yml`**: on pull requests, publishes snapshot versions (`<version>-snap-<short sha>`) to npm and comments them on the PR.
- **`npm-packages-release.yml`**: on `main`, publishes the definitive versions to npm.

Called separately:
- **`npm-packages-emergency-release.yml`**: publishes, for every package, versions that are missing from the registry, outside the normal cycle.
- **`maintenance-changelog-checker.yml`**: called by [changelog-checker](https://github.com/Volontariapp/changelog-checker). Tests the CLI and, on `main`, commits its binaries to `npm-packages/tools/`.

### Protobuf contracts
- **`proto-sync.yml`**: called by `proto-registry`. Lints the `.proto` files, regenerates the TypeScript contracts and opens a version bump PR in `npm-packages`.
- **`proto-reset.yml`**: emergency full regeneration, triggered by the `reset` label on a `proto-registry` pull request.

### Cross-cutting
- **`security-scan.yml`**: Trivy filesystem scan (vulnerabilities, secrets, misconfigurations).
- **`pr-ready-notify.yml`**: sends one Discord message per pull request once its CI is green and it has no merge conflict (Dependabot PRs, or PRs labelled `notify-discord`). See the header of the file for the caller snippet.

### Workflows that run in this repository
- **`sync-all.yml`** (push to `main`): updates the `ci-tools` submodule in every repository and pushes the bump to their `main`.
- **`sync-dependabot.yml`**: renders `templates/dependabot/` with `scripts/render-dependabot.py` and opens one PR per repository.
- **`ghcr-cleanup.yml`** (weekly, Sunday 03:00 UTC, or manual): deletes old GHCR images.
- **`security.yml`**: runs `security-scan.yml` on this repository.
- **`validate-compose.yml`**: runs `docker compose config` on both compose files and their profiles.

---

## Composite actions (`.github/actions/`)

| Action | Purpose |
| --- | --- |
| `setup-node-yarn` | Enables Corepack and sets up Node.js (default `24.14.0`), with optional cache settings |
| `setup-git` | Configures Git for the `github-actions[bot]` user |
| `docker-build-push` | Builds and pushes an image to GHCR, with an optional E2E image |
| `update-deploy` | Updates the submodule and, optionally, the image references in the `deploy` repository |
| `create-bump-pr` | Bumps versions, updates changelogs and opens a PR for modified packages |
| `domain-package-ci` | Builds and tests a domain package with its database migrations |
| `validate-package-versions` | Enforces the versioning rules of `package.json` |

Example from another repository:
```yaml
- name: Setup Node & Yarn
  uses: Volontariapp/ci-tools/.github/actions/setup-node-yarn@main
  with:
    node-version: 24.14.0
```

---

## Scripts (`scripts/`)

| Script | Purpose |
| --- | --- |
| `e2e-matrix-parsing.sh` | Reads `e2e-matrix.json` and writes one `<SERVICE>_TAG` variable per service to `.env` (and `$GITHUB_ENV`): `main` becomes `latest`, `feat/auth` becomes `feat-auth`. The current repository always uses its own branch and must not appear in the matrix. |
| `validate-matrix-main.sh` | Fails when a service of `e2e-matrix.json` (other than the current one) does not point to `main`. Used by `e2e-matrix-checker.yml`. |
| `e2e-services.txt` | List of services allowed in `e2e-matrix.json`, shared by the two scripts above. |
| `e2e-collect-diagnostics.sh` | Collects container logs, outbox tables and Redis stream lengths after a failed E2E run. |
| `generate-certs.sh` | Generates the certificates mounted into the containers (`./certs`). |
| `init-buckets.sh` | Creates the MinIO buckets (run by `minio-init`). |
| `nuke-db.sh` | Wipes local data: truncates the main tables of `ms_event`, `ms_user` and `ms_post` and deletes every Neo4j node. |
| `render-dependabot.py` | Renders a `dependabot.yml` from `templates/dependabot/`. |

---

## Docker Compose stack (`docker-compose.yml`)

All containers share the `volontariapp-network` network. No source code is built by default: application images are pulled from GHCR, with a tag chosen by an environment variable (default `latest`).

| Variable | Images |
| --- | --- |
| `API_GATEWAY_TAG` | `api-gateway`, `api-gateway-e2e` |
| `MS_USER_TAG`, `MS_POST_TAG`, `MS_EVENT_TAG`, `MS_SOCIAL_TAG`, `MS_STORAGE_TAG`, `MS_RANKING_TAG` | the matching `ms-*` service and its migration job |
| `WS_SERVICE_TAG` | `ws-service` |
| `OUTBOX_RUNNERS_TAG` | `outbox-*` runners |
| `POST_PROCESSORS_RUNNER_TAG` | `post-processor-*` runners |
| `WORKERS_RUNNERS_TAG` | `worker-*` runners |

### Profiles

| Profile | Services |
| --- | --- |
| (none) | PostgreSQL databases (one per domain, PostGIS for events), Neo4j, two Redis instances, ClamAV, MinIO and Toxiproxy. `api-gateway` and every `ms-*` service are added when `docker-compose.yml` is passed alone with `-f` (as the E2E job does); a plain `docker compose` also loads `docker-compose.override.yml`, which moves them behind profiles |
| `e2e` | adds `ws-service`, the outbox, worker and post-processor runners, and `api-gateway-e2e` (the runners are kept out of the default profile so that a local `docker compose up` does not start a second consumer next to runners started on the host) |
| `migrations` | one `*-migration` job per database, and `minio-init` |
| `monitoring` | OpenTelemetry Collector, Jaeger and the Datadog agent |

`docker-compose.override.yml` is loaded automatically by a plain `docker compose` in this directory. It moves `api-gateway` under the `local-api-gateway` and `e2e` profiles and each `ms-*` service under a `local-<service>` profile (for example `local-ms-user`), where the image is replaced by a local build (`Dockerfile` of the current directory).

```bash
# Infrastructure only (databases, Redis, MinIO, ClamAV, Toxiproxy)
docker compose up -d

# Infrastructure, api-gateway and the ms-* services from GHCR images
docker compose -f docker-compose.yml up -d

# Full stack for end-to-end tests (what the E2E job starts)
docker compose -f docker-compose.yml --profile e2e up -d

# Replace the remote ms-user image by a local build
docker compose -f docker-compose.yml -f docker-compose.override.yml --profile local-ms-user up -d --build
```

`testing/docker-compose.yml` is a smaller stack for integration tests: PostGIS (`postgres`) and Neo4j by default, plus `test-db` (PostgreSQL) and `redis` in the `test` profile.

### Fault injection (Toxiproxy)

To test what happens when a link between two services goes down or slows down, a TCP relay ([Toxiproxy](https://github.com/Shopify/toxiproxy)) sits between the caller and the callee. While the relay is enabled, it is transparent.

- `toxiproxy/proxies.json` declares the relays, each named `<caller>__<callee>` with its own listen port (one relay per caller/callee pair: cutting `ms-post` to `ms-storage` does not affect `ms-event` to `ms-storage`). Toxiproxy creates them at startup (`-config`).
- The caller's address variable points to the relay instead of the callee. Today: `MS_STORAGE_URL` of `ms-post` (`toxiproxy:17001`) and of `ms-event` (`toxiproxy:17002`). `ms-user` and `api-gateway` call `ms-storage` directly.
- `api-gateway-e2e` receives `TOXIPROXY_URL` (`http://toxiproxy:8474`), the Toxiproxy HTTP API, internal to the compose network.

To add a link: add an entry to `toxiproxy/proxies.json` with a new port, then point the caller's address variable (in its `environment` block) to `toxiproxy:<port>`.

```bash
# Cut a link, then restore it
curl -X POST -H 'Content-Type: application/json' http://toxiproxy:8474/proxies/ms-post__ms-storage -d '{"enabled": false}'
curl -X POST -H 'Content-Type: application/json' http://toxiproxy:8474/proxies/ms-post__ms-storage -d '{"enabled": true}'

# Simulate a callee that stops answering (data held back, the caller reaches its deadline)
curl -X POST -H 'Content-Type: application/json' http://toxiproxy:8474/proxies/ms-post__ms-storage/toxics \
  -d '{"name": "hold", "type": "timeout", "stream": "downstream", "toxicity": 1.0, "attributes": {"timeout": 0}}'
curl -X DELETE http://toxiproxy:8474/proxies/ms-post__ms-storage/toxics/hold
```

Caveats:
- A cut link is cut for **every** test running at the same time: run the fault suites alone, after the others.
- After a restore, the gRPC client reconnects after about 1 s (measured with a plain `@grpc/grpc-js` client): wait with `eventually`, never with an immediate call.
- While the link is cut, a gRPC client sees `UNAVAILABLE` within a few milliseconds; with the `timeout` toxic above, it sees `DEADLINE_EXCEEDED` when the call deadline expires.

---

## Git hooks

`.githooks/pre-commit` runs the skill check of the Volontariapp meta workspace when this repository is cloned inside it, and does nothing otherwise.

## License

[MIT](LICENSE)

## Related repositories

- [deploy](https://github.com/Volontariapp/deploy): Kubernetes manifests updated by the runner pipeline
- [npm-packages](https://github.com/Volontariapp/npm-packages): shared packages built by the NPM workflows
- [proto-registry](https://github.com/Volontariapp/proto-registry): gRPC contracts synced by `proto-sync.yml`
- [changelog-checker](https://github.com/Volontariapp/changelog-checker)
- [Volontariapp organization](https://github.com/Volontariapp)
