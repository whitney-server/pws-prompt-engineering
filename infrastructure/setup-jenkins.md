# Task: Configure a Production CI Pipeline (Jenkins)

## Objective
Configure this project to build for production on our Jenkins instance by adding a declarative pipeline.

## Deliverables
1. Create a `Jenkinsfile` at the repository root.
2. Determine the environment variables and secrets required to build this project for production. Declare them in a single `environment {}` block at the top of the file so they are easy for a human to read and audit.
3. Implement the pipeline stages defined in **Pipeline Stages**.
4. Implement the post actions defined in **Post Actions**.
5. Clean your work to remove extraneous comments. At most, you may include short, one liner comments for complex concepts.

## Conventions
- Use a declarative `pipeline { ... }`.
- Pull all secrets from Jenkins credentials (`credentials('<id>')`); never hardcode secret values.
- Each stage should fail fast and surface a clear error message on failure.
- Keep stage logic language- and stack-agnostic; adapt the concrete commands to whatever this project uses.

## Execution Environment
Jenkins runs **inside a container** and drives the **host's** Docker daemon through its socket. Design for that:
- **Never bind-mount workspace paths.** `docker run -v "$WORKSPACE:..."` and relative host mounts in compose files (`./config:/app/config`) resolve on the host, where the Jenkins workspace does not exist. Docker silently mounts an empty directory instead, so builds fail with confusing errors (e.g. `read-only file system`) or containers start with missing config.
- **Get sources into containers via the build context.** `docker build` and `docker compose build` send the context through the API, so they work regardless of where Jenkins runs.
- **Bake static config into images** (`COPY` in the Dockerfile) and keep persistent runtime state (databases, generated files, history) in **named volumes**, not host paths. Never run `docker compose down -v` in the pipeline, as it deletes that state.
- **Job names may contain spaces** (workspace `/var/jenkins_home/workspace/My Job`). Quote every path in shell steps.
- Set `COMPOSE_PROJECT_NAME` in `environment {}` so container, network and volume names don't depend on the job or directory name.

## Pipeline Stages
| # | Stage | Purpose |
|---|-------|---------|
| 1 | **Checkout** | Pull the latest source for the commit being built. |
| 2 | **Preflight** | Cheap checks on the agent before doing real work: required secrets are non-empty, required tools exist (docker, compose plugin, daemon reachable), required files exist, and orchestration config parses (e.g. `docker compose config --quiet`). Don't install dependencies or start containers here; validating the app's own config belongs in the test stage. Fail fast if not. |
| 3 | **Lint & Test** | Run linting, type/compile checks and the test suite as a `test` stage of each service's Dockerfile (see **Lint & Test Spec**). Run independent services in `parallel`. |
| 4 | **Teardown** | Stop and remove the previous deployment, ensuring no leftover resources block the new one. Keep named volumes. |
| 5 | **Build & Deploy** | Build the release images (injecting any build-time config/secrets) and start the new version. This build reuses the layers the test stage just built. |
| 6 | **Health Check** | Wait for the running app to report itself live; fail fast if it crashes or never becomes ready. |
| 7 | **Smoke Test** | Verify the deployment actually serves correctly by making a real request and asserting the expected response. |

## Lint & Test Spec
Checks run inside the image that ships, not in a separate throwaway container, and rely on Docker layer caching so unchanged work is skipped.

**Dockerfile layout** (one per service, multi-stage):
```dockerfile
FROM <runtime base image> AS base
WORKDIR /app
COPY <dependency manifest(s)> .                                   # e.g. requirements.txt, package.json + lockfile
RUN --mount=type=cache,target=<package manager cache> <install runtime deps>
COPY <source> .
COPY <static config> .
CMD [...]

FROM base AS test
COPY <dev dependency manifest(s)> .
RUN --mount=type=cache,target=<package manager cache> <install dev deps, including the pinned linter>
COPY <tests and test config> .
RUN <lint> && <type/compile check> && <tests>

FROM base                                                         # final stage = the deploy image
```

**Pipeline step** (one per service):
```sh
docker build --pull --progress=plain --target test -f <service>/Dockerfile <context>
```

**Caching requirements:**
- **Order layers from least to most frequently changed.** Copy dependency manifests and install them *before* copying source, so a code-only change reuses the cached install layer.
- **Use BuildKit cache mounts** (`RUN --mount=type=cache,target=...`) for the package manager cache (`/root/.cache/pip`, `/root/.npm`, `/root/.cache/go-build`, `/usr/local/cargo/registry`, ...), so changed manifests only download what's new. Set `DOCKER_BUILDKIT = '1'` in `environment {}`.
- **`test` must extend `base`**, and the final stage must be `FROM base`, so **Build & Deploy** reuses the tested layers instead of rebuilding them and the checks run against the exact runtime image.
- **Use `--pull` on both the test build and the deploy build** so they resolve the same base image digest and share cache.
- **Pin linter and tool versions** in the project's dev dependency manifest rather than the Jenkinsfile, so local runs and CI agree.
- Whitelist build contexts with `.dockerignore` (exclude `.git`, local virtualenvs, `node_modules`, data directories) so unrelated files don't bust the cache or bloat the context.
- If tests need a repo path that differs inside the image (e.g. a config file), have them read the same env var or setting the app uses to locate it, set via `ENV` in `base`.

**Avoid:** `docker run -v "$WORKSPACE:/src" <image> sh -c 'install && test'`. It breaks when Jenkins runs in a container, reinstalls every dependency on every build, and tests a different environment from the one deployed.

## Post Actions
| Condition | Behavior |
|-----------|----------|
| **always** | Runs after every build regardless of outcome. Send a Discord notification with the build result (see **Discord Notification Spec**). |
| **failure** | Runs only when the build fails. Capture diagnostics (current state and recent logs) to aid debugging. |

## Discord Notification Spec

**Mechanism:** the Jenkins Discord Notifier plugin's `discordSend` step, inside `post { always { ... } }`. Posts one rich embed to a webhook URL on every build completion.

**Call:**
```groovy
discordSend(
  webhookURL: env.DISCORD_WEBHOOK,
  title: "📦 Build Alert: ${env.JOB_NAME} [Build #${env.BUILD_NUMBER}]",
  link: "${env.BUILD_URL}",
  result: "${currentBuild.currentResult}",
  description: discordDescription
)
```

**Parameters:**
- `webhookURL` — pulled from the secret credential `env.DISCORD_WEBHOOK`, which is in Jenkins as `discord-pws-builds-channel-webhook`.
- `title` — `📦 Build Alert: <JOB_NAME> [Build #<BUILD_NUMBER>]`.
- `link` — `<BUILD_URL>` (makes the embed link back to Jenkins).
- `result` — `<currentBuild.currentResult>` (drives the embed's sidebar color).
- `description` — the message body below.

**Message body (`description`):**
```
**Status:** <emoji> <RESULT>
**Branch:** `<branch name, or "Main/Manual" if unavailable>`
**Duration:** :stopwatch: <human-readable build duration>

**Commits:**
<commit lines, or "No recent changes detected.">
```

**Field rules:**
- **Status emoji** — map from `currentBuild.currentResult`:
  - `SUCCESS` → `:green_circle:` 🟢
  - `FAILURE` → `:red_circle:` 🔴
  - any other result → `:yellow_circle:` 🟡
- **Branch** — the build's branch name; fall back to the literal `Main/Manual` when unavailable.
- **Duration** — the human-readable build duration, with the substrings `" and no weeks"` and `" and counting"` stripped out.
- **Commits** — one line per commit included in the build, formatted as `> <commit message> (by *<author display name>*)`, joined by newlines. If the build has no associated changes, replace the entire list with the literal text `No recent changes detected.`
