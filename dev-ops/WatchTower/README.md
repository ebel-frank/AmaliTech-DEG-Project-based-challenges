# WatchTower

WatchTower is a local observability stack for Reyla Logistics. It monitors the
order, tracking, and notification services with Prometheus and Grafana. The
entire stack runs using Docker Compose.

## Architecture

![WatchTower architecture showing Prometheus scraping the services and Blackbox Exporter, evaluating alert rules, and serving Grafana queries](architecture.png)

The application containers write to stdout and stderr, which Docker captures
with the `json-file` logging driver.

## Start the stack

From `WatchTower/app`, create `.env` from `.env.example` if you do not already
have one. Keep `.env` local and commit only `.env.example`.

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps
```

With the example ports, verify the stack:

- Open [Prometheus Targets](http://localhost:9090/targets). The
  `watchtower-service` job should show three targets **UP**.
- In Prometheus, query `probe_success{job="watchtower-health"}`. A value of `1`
  means the corresponding `/health` endpoint returned HTTP 200.
- Open [Grafana](http://localhost:3000) and select **Dashboards** and click on **Watch Tower**.
  Grafana provisions the dashboard from the JSON file at startup.

## Dashboard walkthrough

![Watch Tower dashboard with request rate, 5xx response rate, and service health panels](dashboard.png)

- **HTTP request rate** shows requests per second for each service over a
  five-minute window. It excludes `/metrics` and `/health` so monitoring
  requests do not inflate application traffic.
- **HTTP 5xx responses per second** shows server errors for each service.
  The captured run had no recorded 5xx responses.
- **Current service health** shows the latest `/health` probe result for each
  service. The screenshot shows all three services healthy.

## Alert testing

Prometheus loads the rules from `app/prometheus/alerts.yml`. Run the commands
below from `WatchTower/app`.

| Alert | Condition | Test and result |
| --- | --- | --- |
| `ServiceDown` | A `/health` probe fails for one minute. Severity is `critical`. | Stopped `order-service`, observed the alert firing in Prometheus, then started the service and confirmed the alert cleared. |
| `HighErrorRate` | More than 5% of requests return HTTP 5xx over five minutes. Severity is `warning`. | Ran the `promtool` rule test. Simulated traffic at 10% triggered the alert, and traffic at 2% stayed below the threshold. The test returned `SUCCESS`. |
| `ServiceNotScraping` | Prometheus cannot scrape a configured service for two minutes. Severity is `warning`. | Stopped `tracking-service` and observed the alert firing after two minutes. `ServiceDown` also fired because `/health` became unreachable. |

**ServiceDown firing for the order service**

![Prometheus showing the critical ServiceDown alert firing for the order service](service-down.png)

**ServiceNotScraping firing for the tracking service**

![Prometheus showing the ServiceNotScraping warning firing for the tracking service](service-not-scraping.png)

Reproduce the error-rate test without changing the application:

```bash
docker compose exec prometheus promtool test rules /etc/prometheus/alerts.test.yml
```

```text
Processing test file: /etc/prometheus/alerts.test.yml
  SUCCESS
```

## Structured logs

Docker Compose uses the `json-file` driver for the three application services.
The driver captures stdout and stderr and rotates the log files.

### Follow all three services

```bash
docker compose logs --follow --tail 20 order-service tracking-service notification-service
```

Excerpt from the local run:

```text
notification-service-1  | {"level":"info","service":"notification-service","msg":"Listening on port 3003"}
order-service-1         | {"level":"info","service":"order-service","msg":"Listening on port 3001"}
tracking-service-1      | {"level":"info","service":"tracking-service","msg":"Listening on port 3002"}
notification-service-1  | {"level":"info","service":"notification-service","event":"notification_sent","recipient":"watchtower-demo@example.invalid","message":"Local metrics test"}
```

### Filter one service for errors

With `jq` installed, run:

```bash
docker compose logs --no-color --no-log-prefix order-service |
  jq -Rc 'fromjson? | select(.level == "error")'
```

In the local run, this command returned to the prompt with no output. There
were no `order-service` JSON log entries marked `"level":"error"` in the
captured logs. Check the Grafana 5xx panel for HTTP server error rates.
