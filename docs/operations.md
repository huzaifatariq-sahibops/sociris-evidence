# SOCIRIS Operations and Log Guide

This runbook covers the local Docker Compose MVP. It is intended for troubleshooting and portfolio evidence, not for an internet-facing production deployment.

## Start and verify the stack

```bash
docker compose up --detach --build
docker compose ps
curl --fail --silent --show-error http://127.0.0.1:8080/health
curl --fail --silent --show-error http://127.0.0.1:8080/api/visits
```

Expected healthy evidence:

- `app` and `proxy` are running and healthy.
- `/health` returns `{"status": "ok"}`.
- `/api/visits` returns a JSON visit count.
- Only the proxy publishes a host port; the app remains private to Docker.

## Read service logs

Show recent logs from the whole stack:

```bash
docker compose logs --no-color --tail 100
```

Follow new logs from both services:

```bash
docker compose logs --no-color --follow app proxy
```

Inspect one service over a bounded time window:

```bash
docker compose logs --no-color --since 10m app
docker compose logs --no-color --since 10m proxy
```

Press `Ctrl+C` to stop following logs. This stops only the local log display; it does not stop the containers.

## Interpret the evidence

### Application log signals

Healthy signals include:

- `Application running at http://0.0.0.0:8004`
- successful `GET` requests with HTTP `200`
- `Shutdown signal received` followed by `Application stopped gracefully`

Investigate repeated HTTP `404` responses, Python tracebacks, database errors, or an unexpected process exit.

### Proxy log signals

Healthy signals include HTTP `200` responses for `/`, `/health`, and `/api/visits`.

Common failure evidence:

- `502 Bad Gateway`: Nginx could not establish a valid connection to the application.
- `504 Gateway Timeout`: Nginx reached its configured timeout while waiting for the application.
- connection-refused or upstream errors: inspect the application container and its logs first.

The `/health` route intentionally has access logging disabled, so use its HTTP response and container health status as evidence rather than expecting an Nginx access-log line.

## Bounded troubleshooting sequence

Run these checks in order instead of restarting blindly:

```bash
docker compose ps
curl --silent --show-error --output /dev/null --write-out 'HTTP %{http_code}\n' http://127.0.0.1:8080/health
docker compose logs --no-color --tail 50 proxy
docker compose logs --no-color --tail 50 app
docker compose config --quiet
```

Use the evidence to separate the likely fault domain:

1. **No host response:** inspect proxy status and port publication.
2. **HTTP 502/504:** inspect application status and upstream errors.
3. **Application traceback or database error:** inspect the app and named volume; do not delete the volume as a first response.
4. **Configuration validation failure:** correct the Compose or Nginx configuration before restarting.

After a repair, repeat the health and visits requests and confirm both services are healthy.

## Stop safely

```bash
docker compose down
```

This removes the containers and networks but preserves the named data volume. Use `docker compose down --volumes` only for an intentional destructive reset of local test data.

## Evidence and privacy rules

- Capture only the minimum lines needed to prove the symptom, diagnosis, repair, and verification.
- Remove usernames, hostnames, tokens, cookies, secrets, private URLs, and unrelated environment data before sharing evidence.
- Never use company systems or company data for this personal lab.
- Do not claim that local logs prove production monitoring, alerting, security detection, or long-term reliability.

## Current limitations

The project exposes container logs through Docker Compose, but it does not yet provide centralized collection, retention, metrics, alerts, dashboards, or structured JSON application logging. Those remain future improvements and must not be claimed as completed.
