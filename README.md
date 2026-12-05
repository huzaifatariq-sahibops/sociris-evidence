# SOCIRIS Evidence Stack

[![SOCIRIS CI](https://github.com/huzaifatariq-sahibops/sociris-evidence/actions/workflows/ci.yml/badge.svg)](https://github.com/huzaifatariq-sahibops/sociris-evidence/actions/workflows/ci.yml)

A production-style local DevSecOps MVP demonstrating containerization, reverse proxying, health checks, persistent data, least privilege, failure recovery, and automated Compose smoke testing.

## Architecture

Client → `127.0.0.1:8080` → Nginx → private Docker network → Python app on port `8004` → SQLite named volume

Only Nginx publishes a host port. The Python application remains internal to Docker.

![SOCIRIS architecture diagram](docs/architecture-preview.png)

## Features

- Two-service Docker Compose stack
- Nginx reverse proxy
- Python API and HTML frontend
- Persistent SQLite visit counter
- Application and proxy health checks
- Non-root application container
- Read-only application filesystem
- All application Linux capabilities dropped
- `no-new-privileges` enabled
- Graceful `SIGTERM` handling
- Bounded Nginx upstream timeouts
- GitHub Actions Compose validation and endpoint smoke testing

## Endpoints

- `/` — frontend
- `/health` — non-mutating health check
- `/api/visits` — increments and returns the persisted counter

## Run locally

Requirements: Docker Engine and Docker Compose v2.

1. Run `docker compose up --detach --build`.
2. Check `docker compose ps`.
3. Test `curl http://127.0.0.1:8080/health`.
4. Test `curl http://127.0.0.1:8080/api/visits`.
5. Stop with `docker compose down`.

Stopping with `docker compose down` preserves the named volume unless `--volumes` is deliberately supplied.

## Continuous integration

The GitHub Actions workflow:

1. validates the Compose configuration;
2. builds and starts the stack on a fresh Ubuntu runner;
3. waits for service health checks;
4. verifies `/health` and `/api/visits` through Nginx;
5. prints service status and logs on failure; and
6. always removes the ephemeral test stack and volume.

A green workflow proves that this bounded smoke test passed for that commit. It does not prove production readiness, security, monitoring, load tolerance, or long-running reliability.

## Operations and evidence

- [Operations and Log Guide](docs/operations.md) — startup, health checks, bounded log review, troubleshooting sequence, safe shutdown, and privacy rules
- [Application Outage Incident Runbook](docs/incident-app-unavailable.md) — controlled failure, diagnosis, recovery, persistence verification, and claim boundaries
- [Verification Evidence](docs/verification.md) — local persistence, failure, graceful shutdown, and recovery evidence

## Verified behavior

- Healthy Nginx-to-application routing
- No application port published to the host
- SQLite persistence across container replacement
- Bounded gateway failure while the app was unavailable
- Graceful shutdown with exit code `0`
- Successful recovery
- Passing GitHub Actions Compose smoke test

## Status

This is a verified local MVP with automated continuous integration. It is not an internet-facing production deployment. Automated security scanning, HTTPS, remote deployment, centralized monitoring, alerting, and backup automation remain roadmap items.
