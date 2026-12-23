---
name: setup-logging
description: Add a central app logger that writes to stdout/stderr for `docker logs` and to rotated files persisted on the host. Use when a containerized app lacks structured, persistent logging.
version: 1.0.0
scope: language-agnostic
inputs:
  - name: target_path
    description: Repository root of the containerized application.
    required: true
---

# Configure Application Logging

## Goal
Route all application logs through one logger, so that they appear in `docker logs` and are also kept as rotated, compressed files in a host-mounted `logs/` folder.

## Rules
### Preserve
- Existing log messages and their levels. Re-route them; do not rewrite them.
- Existing volume mounts and service config in `docker-compose.yml`.

### Do
#### Logger
- Use the language's standard, widely used logging framework.
- Create one central logger module (e.g., `src/utils/logger.py`, `src/utils/logger.js`) and use it in every module.
- Format output as JSON in production and colorized text in local dev.

#### Stream Routing
- Send `DEBUG` and `INFO` to `stdout`.
- Send `WARN`, `ERROR`, and `FATAL` to `stderr`.

#### Files & Rotation
- Write to the directory in `LOG_DIR`, defaulting to `./data/logs`.
- `app-%DATE%.log` holds `INFO` and above. Keep it 14 days.
- `error-%DATE%.log` holds `ERROR` and above. Keep it 30 days.
- Rotate daily at `00:00` or when a file exceeds `10MB`, whichever comes first.
- Compress rotated files (`.gz` or `.zip`).

#### Docker
- Mount a host `logs/` folder to `/app/data/logs`. Put the host folder inside the app's existing data volume (e.g., `/pwspool/software/<app>/logs`).
- Cap the Docker log driver on the app service:
  ```yaml
  logging:
    driver: "json-file"
    options:
      max-size: "10m"
      max-file: "3"
  ```

### Do Not
- Leave stray `print`/`console.log` calls in place of the logger.
- Log secrets, tokens, or credentials.
- Add more than one logging framework.

## Workflow
1. **Inspect:** Identify the language and any existing logging. List direct print/console calls. Find the app's data volume in `docker-compose.yml`.
2. **Plan:** Pick the framework and its rotation add-on (if one is needed). Map existing log calls to levels.
3. **Execute:** Add the logger module, replace ad-hoc logging, set up the file handlers and rotation, then update `docker-compose.yml`.
4. **Verify:** Run the tests. Start the container and confirm that `docker logs` shows INFO on stdout and errors on stderr, and that the files appear in the host `logs/` folder.

## Output
- New or updated files: the logger module, every call site you changed, and `docker-compose.yml`.
- The host log path and the `LOG_DIR` value.
- Pass/fail result of each verification step.
- **Stop** and ask if the app has no data volume to put `logs/` in.
