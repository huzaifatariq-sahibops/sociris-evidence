# Incident Runbook: Application Unavailable Behind Nginx

This runbook documents a controlled local failure of the SOCIRIS application service and the evidence-based recovery sequence. Run the exercise only in the personal Home/WSL lab—not on company systems.

## Incident summary

The public entry point is Nginx on `127.0.0.1:8080`. The Python application is reachable only through the private Docker network. If the application becomes unavailable, Nginx remains reachable but cannot complete upstream requests.

The October 2026 local verification produced a bounded HTTP `504` while the application was unavailable. A repeated exercise may produce `502` or `504`, depending on whether the upstream connection is refused or times out. Either result should be investigated through service status and logs rather than guessed from the status code alone.

## Safety boundaries

- Confirm this is the personal SOCIRIS lab before running any command.
- Do not use company data, systems, credentials, or networks.
- Do not delete the named volume during diagnosis or recovery.
- Capture only sanitized evidence; remove usernames, hostnames, secrets, and unrelated environment details.
- This is a controlled availability exercise, not a load or security test.

## Preconditions

Start from a healthy stack:

```bash
docker compose up --detach --build
docker compose ps
curl --fail --silent --show-error http://127.0.0.1:8080/health
curl --fail --silent --show-error http://127.0.0.1:8080/api/visits
```

Record the current visit count so persistence can be checked after recovery.

## Reproduce the failure

Stop only the application service:

```bash
docker compose stop app
```

Request the health endpoint through Nginx with a bounded client timeout:

```bash
curl --silent --show-error --output /tmp/sociris-health-response.txt --write-out 'HTTP %{http_code}\n' --max-time 10 http://127.0.0.1:8080/health
```

Expected symptom: a bounded proxy failure such as HTTP `502` or `504`, not an indefinitely hanging request.

## Diagnose before repairing

Collect the minimum useful evidence:

```bash
docker compose ps
docker compose logs --no-color --tail 50 proxy
docker compose logs --no-color --tail 50 app
docker compose config --quiet
```

Interpret the evidence in order:

1. Nginx is still running and owns the host-facing port.
2. The application is stopped or unavailable.
3. Proxy logs contain an upstream connection or timeout error.
4. Application logs show the shutdown path and no continuing requests.
5. Compose configuration still validates, separating a runtime outage from a syntax error.

Do not restart both services blindly. The evidence should identify the application as the failed component.

## Recover the service

Start the application again:

```bash
docker compose up --detach app
docker compose ps
```

Verify recovery through the same public path:

```bash
curl --fail --silent --show-error http://127.0.0.1:8080/health
curl --fail --silent --show-error http://127.0.0.1:8080/api/visits
```

Successful recovery requires all of the following:

- the application returns to a healthy state;
- Nginx again returns HTTP `200` for `/health`;
- `/api/visits` responds successfully; and
- the visit counter continues instead of resetting, proving the named volume remained intact.

## Root cause statement for this exercise

The application service was intentionally stopped while the Nginx proxy remained available. Nginx could accept the client request but could not obtain a valid upstream response. The proxy therefore returned a bounded gateway error. Starting the application restored upstream availability; no data reset was required.

## Existing controls

- The application and proxy have health checks.
- Only Nginx publishes a host port.
- Nginx uses bounded upstream timeouts.
- Docker Compose applies `restart: unless-stopped`.
- SQLite data is stored in a named volume outside the replaceable application container.
- CI builds the stack and verifies `/health` and `/api/visits` for each pull request and push to `main`.

## Prevention and future improvement

The current controls reduce recovery time but do not provide production monitoring. Future work may add centralized logs, uptime checks, alerting, metrics, backup verification, and deployment-specific recovery procedures. These must not be claimed as implemented until they are built and tested.

## Evidence template

Use this structure when recording a future incident:

- **Symptom:** exact user-visible or HTTP failure and time observed
- **Scope:** affected service and confirmed unaffected components
- **Evidence:** bounded status, log, and request excerpts
- **Diagnosis:** failed component and reasoning
- **Repair:** smallest action taken
- **Verification:** health, endpoint, persistence, and service-status results
- **Prevention:** existing control plus one justified improvement

## What this exercise proves

It proves that Huzaifa can reproduce a bounded local upstream outage, separate proxy health from application health, diagnose the failed service through status and logs, recover only the affected component, verify the public path, and preserve local data.

It does not prove production incident ownership, high availability, automated failover, external monitoring, backup restoration, or internet-facing security.
