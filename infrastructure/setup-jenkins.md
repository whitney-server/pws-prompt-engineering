---
name: setup-jenkins
description: Add a declarative Jenkinsfile that lints, tests, deploys, health-checks, and smoke-tests the project with Docker, then posts the result to Discord. Use when setting up production CI on our containerized Jenkins.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root to add the Jenkinsfile to.
    required: true
---

# Configure a Production CI Pipeline (Jenkins)

## Goal
Create a root `Jenkinsfile` that tests the exact image that ships, deploys it, proves it is live, and reports to Discord. It must run correctly on a Jenkins that itself runs in a container and drives the host's Docker daemon.

## Rules
### Preserve
- Persistent runtime state in named volumes. It must survive every deploy.
- Existing Dockerfile runtime behavior. Only add the `test` stage layout described below.

### Do
#### Pipeline Basics
- Use a declarative `pipeline { ... }`.
- Declare every env var and secret in one top-level `environment {}` block so it is easy to audit.
- Read secrets with `credentials('<id>')`.
- Set `DOCKER_BUILDKIT = '1'` and a fixed `COMPOSE_PROJECT_NAME` in `environment {}`.
- Make each stage fail fast with a clear error message.
- Quote every path in shell steps, because job names may contain spaces.

#### Execution Environment (Jenkins in a container)
- Get sources into containers through the build context (`docker build`, `docker compose build`). Never use bind mounts.
- Bake static config into images with `COPY`. Keep runtime state in named volumes.

#### Stages
| # | Stage | Purpose |
|---|-------|---------|
| 1 | **Checkout** | Pull the source for the commit being built. |
| 2 | **Preflight** | Cheap checks only: secrets are non-empty, tools exist (docker, compose plugin, daemon reachable), required files exist, and `docker compose config --quiet` passes. Do not install anything or start containers. |
| 3 | **Lint & Test** | Build each service's `test` target (see below). Run independent services in `parallel`. |
| 4 | **Teardown** | Stop and remove the previous deployment. Keep named volumes. |
| 5 | **Build & Deploy** | Build the release images (with build args/secrets) and start them. This reuses the tested layers. |
| 6 | **Health Check** | Wait for the app to report live. Fail fast on a crash or timeout. |
| 7 | **Smoke Test** | Make a real request and assert the expected response. |

#### Lint & Test: Dockerfile Layout (one per service)
```dockerfile
FROM <runtime base image> AS base
WORKDIR /app
COPY <dependency manifest(s)> .
RUN --mount=type=cache,target=<package manager cache> <install runtime deps>
COPY <source> .
COPY <static config> .
CMD [...]

FROM base AS test
COPY <dev dependency manifest(s)> .
RUN --mount=type=cache,target=<package manager cache> <install dev deps incl. pinned linter>
COPY <tests and test config> .
RUN <lint> && <type/compile check> && <tests>

FROM base
```
Pipeline step per service:
```sh
docker build --pull --progress=plain --target test -f <service>/Dockerfile <context>
```
- Order layers from least to most frequently changed: install from the manifests before you copy the source.
- Use BuildKit cache mounts for package manager caches (`/root/.cache/pip`, `/root/.npm`, `/root/.cache/go-build`, `/usr/local/cargo/registry`, ...).
- `test` extends `base`, and the final stage is `FROM base`, so the checks run against the deployed image.
- Use `--pull` on both the test build and the deploy build so they share the base image digest and the cache.
- Pin linter and tool versions in the project's dev dependency manifest, not in the Jenkinsfile.
- Add a `.dockerignore` that excludes `.git`, virtualenvs, `node_modules`, and data directories.
- If tests need a path that is different inside the image, read it from the same env var the app uses, set via `ENV` in `base`.

#### Post Actions
| Condition | Behavior |
|-----------|----------|
| **always** | Send the Discord notification (spec below). |
| **failure** | Capture diagnostics: container state and recent logs. |

#### Discord Notification
Use the Discord Notifier plugin inside `post { always { ... } }`:
```groovy
discordSend(
  webhookURL: env.DISCORD_WEBHOOK,
  title: "📦 Build Alert: ${env.JOB_NAME} [Build #${env.BUILD_NUMBER}]",
  link: "${env.BUILD_URL}",
  result: "${currentBuild.currentResult}",
  description: discordDescription
)
```
- `DISCORD_WEBHOOK` comes from the Jenkins credential `discord-pws-builds-channel-webhook`.
- `discordDescription` uses this format:
  ```
  **Status:** <emoji> <RESULT>
  **Branch:** `<branch name, or "Main/Manual" if unavailable>`
  **Duration:** :stopwatch: <human-readable build duration>

  **Commits:**
  <commit lines, or "No recent changes detected.">
  ```
- **Emoji:** `SUCCESS` → `:green_circle:`, `FAILURE` → `:red_circle:`, anything else → `:yellow_circle:`.
- **Duration:** Use the human-readable build duration with `" and no weeks"` and `" and counting"` stripped out.
- **Commits:** Write one line per commit, `> <message> (by *<author display name>*)`, joined by newlines. If there are none, use `No recent changes detected.`

### Do Not
- Bind-mount workspace or relative host paths (`-v "$WORKSPACE:..."`, `./config:/app/config`). They resolve on the host, where the workspace does not exist, so Docker silently mounts an empty directory.
- Run tests in a throwaway container (`docker run -v "$WORKSPACE:/src" <image> sh -c 'install && test'`). This reinstalls every dependency on every build and tests an image that is not the one you deploy.
- Run `docker compose down -v`. It deletes persistent state.
- Hardcode secrets or leave extraneous comments. One-line comments are allowed only for non-obvious concepts.

## Workflow
1. **Inspect:** Identify the services, Dockerfiles, compose file, build-time secrets, health endpoint, and a smoke-test request with a known response.
2. **Plan:** List the `environment {}` entries and credential IDs. Note which Dockerfiles need the `base`/`test` layout and which need a `.dockerignore`.
3. **Execute:** Restructure the Dockerfiles, then write the `Jenkinsfile` stages in order, then the post actions.
4. **Verify:** Lint the `Jenkinsfile` if a linter is available. Run `docker compose config --quiet`. Build each `--target test` locally. Confirm there are no bind mounts and no `down -v`.

## Output
- New or updated files: `Jenkinsfile`, plus any changed Dockerfiles and `.dockerignore`.
- The Jenkins credential IDs that must exist before the first run.
- Pass/fail result of each local verification command.
- **Stop** and ask if the health endpoint, smoke-test expectation, or required secrets cannot be determined from the repo.
