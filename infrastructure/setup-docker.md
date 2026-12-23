---
name: setup-docker
description: Add a production Dockerfile and a docker-compose.yml that serves the app through the existing Traefik reverse proxy. Use when containerizing a project for deployment.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root to containerize.
    required: true
  - name: DOMAIN
    description: Public domain the app is served at (e.g., xxx.example.com).
    required: true
  - name: SERVICE_NAME
    description: Short container/service name (e.g., myapp).
    required: true
  - name: ROUTER_NAME
    description: Unique Traefik router label key (e.g., myapp).
    required: true
  - name: INTERNAL_PORT
    description: Port the app listens on inside the container (e.g., 80).
    required: true
---

# Dockerize an Application

## Goal
Create a root `Dockerfile` and `docker-compose.yml` so that `docker compose up -d --build` runs a minimal production image, reachable at `https://<DOMAIN>` through Traefik.

## Rules
### Preserve
- The app's existing build process and runtime behavior. Containerize it; do not change it.

### Do
#### Dockerfile
- Use a multi-stage build: build in one stage, then copy only the artifact into a minimal runtime image.
- Copy in only what the build and runtime need.
- Pass build-time config and secrets as build args.
- `EXPOSE <INTERNAL_PORT>`.
- Add a `HEALTHCHECK` that probes the running app.

#### docker-compose.yml
- Define one service that builds from the `Dockerfile` and passes any required build args.
- Set `container_name: <SERVICE_NAME>` and `restart: unless-stopped`.
- Join the external `traefik` network (`external: true`) and do not publish ports.
- Add Traefik labels: enable Traefik, set a `Host(<DOMAIN>)` router rule, enable TLS with the `lets-encrypt` resolver, and point the load balancer at `<INTERNAL_PORT>`.

Reference shape:
```yaml
networks:
  traefik:
    external: true

services:
  <SERVICE_NAME>:
    container_name: <SERVICE_NAME>
    build:
      context: .
      args:
        # build-time config/secrets, if any
    restart: unless-stopped
    networks:
      - traefik
    labels:
      - traefik.enable=true
      - traefik.http.routers.<ROUTER_NAME>.rule=Host(`<DOMAIN>`)
      - traefik.http.routers.<ROUTER_NAME>.tls=true
      - traefik.http.routers.<ROUTER_NAME>.tls.certresolver=lets-encrypt
      - traefik.http.services.<ROUTER_NAME>.loadbalancer.server.port=<INTERNAL_PORT>
```

### Do Not
- Hardcode secrets in the image or the compose file.
- Publish host ports. Traefik reaches the container over the shared network.
- Leave extraneous comments. One-line comments are allowed only for non-obvious concepts.

## Workflow
1. **Inspect:** Identify the language, build command, artifact, runtime start command, listening port, and required env vars/secrets.
2. **Plan:** Choose the build and runtime base images and list the build args. Confirm that all placeholder inputs are provided.
3. **Execute:** Write the `Dockerfile`, then `docker-compose.yml`, then a `.dockerignore` if the build context needs trimming.
4. **Verify:** Run `docker compose config --quiet` and `docker build .`. If Docker is available, start the container and confirm that the healthcheck reports healthy.

## Output
- New or updated files: `Dockerfile`, `docker-compose.yml`, and `.dockerignore` if one was needed.
- Pass/fail result of each verification command.
- The build args and env vars a deployer must supply.
- **Stop** and ask if any placeholder input is missing or the app's port/start command cannot be determined.
