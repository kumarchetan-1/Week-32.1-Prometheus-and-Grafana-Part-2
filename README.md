
## Prometheus + Grafana + Node.js Metrics Demo

**Stack**: Node.js (Express) + Prometheus + Grafana  
**Use case**: Observe HTTP traffic with live metrics for **throughput**, **concurrency**, and **latency**.

The app exposes:
- **Sample REST API** → `/user` (GET/POST)
- **Prometheus metrics endpoint** → `/metrics`

Prometheus scrapes the app, and Grafana visualizes those metrics via Prometheus as a data source.

---

## Quick Start (TL;DR)

From `week-26-prom/`:

- **Run full stack with Docker Compose** (app + Prometheus + Grafana):

```bash
docker-compose up --build
```

Then open:
- **App**: `http://localhost:3000`
- **Prometheus**: `http://localhost:9090`
- **Grafana**: `http://localhost:3001` (user: `admin`, password: `admin`)

- **Run only the Node app natively** (no Prometheus/Grafana yet):

```bash
npm install
npm run start
```

App will be at `http://localhost:3000`. See `/metrics` for Prometheus metrics.

---

## Project Structure

```txt
week-26-prom/
├─ src/
│  ├─ index.ts          # Express app entrypoint (routes + /metrics)
│  ├─ middleware.ts     # General middleware
│  └─ metrics/          # Prometheus metric definitions + middleware
│     ├─ activeRequests.ts
│     ├─ requestCount.ts
│     └─ requestTime.ts
├─ prometheus.yml       # Prometheus scrape configuration
├─ docker-compose.yml   # Node app + Prometheus + Grafana stack
├─ Dockerfile           # Node app container image
└─ dist/                # Compiled JS output (from TypeScript)
```

---

## Prerequisites

To run **natively**:
- **Node.js** (v18+ recommended)
- **npm**

To run with **Docker Compose**:
- **Docker**
- **Docker Compose** (v2+; usually bundled with modern Docker Desktop)

---

## Getting Started

You can run this project in two ways:

1. Using **Docker Compose** (runs app + Prometheus + Grafana together)
2. Using **native Node.js commands** (run app locally, optionally use Docker for Prometheus/Grafana)

Both options are described below.

---

## Option 1: Run Everything with Docker Compose

This is the easiest way to get the full stack (**Node app + Prometheus + Grafana**) running.

From the `week-26-prom` directory:

```bash
docker-compose up --build
```

This will:
- Build and start the **`node-app`** service (Express API on port `3000`)
- Start **`prometheus`** (Prometheus UI on port `9090`)
- Start **`grafana`** (Grafana UI on port `3001`, mapped to `3000` inside the container)

### Service URLs

Once `docker-compose` is up:

- **Node app (API)**: `http://localhost:3000`
  - `GET /user`
  - `POST /user`
  - `GET /metrics`

- **Prometheus UI**: `http://localhost:9090`
  - Status → Targets: should show the `nodejs-app` scrape target (`node-app:3000`)

- **Grafana UI**: `http://localhost:3001`
  - Default credentials:
    - Username: `admin`
    - Password: `admin` (from `GF_SECURITY_ADMIN_PASSWORD=admin` in `docker-compose.yml`)

To stop the stack:

```bash
docker-compose down
```

---

## Option 2: Run the Node App Natively

You can run just the Node.js app directly with **Node + npm**.

From the `week-26-prom` directory:

```bash
npm install
npm run start
```

This will:
- Compile **TypeScript** to `dist/`
- Start the compiled app with `node dist/index.js`

By default, the app listens on:

- **Node app (API)**: `http://localhost:3000`

### Using Prometheus & Grafana with a Native App

You have two main options:

1. **Run only Prometheus + Grafana via Docker Compose** and point Prometheus at your locally running app.
2. **Run Prometheus and Grafana some other way** (e.g., installed locally) and configure a scrape target for `http://localhost:3000/metrics`.

If you want to reuse this repo’s Prometheus + Grafana setup with a natively running app:

- Ensure your app is listening on `localhost:3000`.
- In `prometheus.yml`, the default target is:

```yaml
scrape_configs:
  - job_name: 'nodejs-app'
    static_configs:
      - targets: ['node-app:3000']
```

For a fully native setup, change the target to:

```yaml
      - targets: ['host.docker.internal:3000']
```

when Prometheus runs in Docker on macOS/Windows and the app runs on the host.  
Alternatively, if Prometheus also runs on the host, use:

```yaml
      - targets: ['localhost:3000']
```

After updating `prometheus.yml`, restart Prometheus (or run `docker-compose up` again if using Docker).

---

## HTTP Endpoints

The app defines the following routes (see `src/index.ts`):

```http
GET  /user     # Simulates 1s work, returns a sample user
POST /user     # Echoes back JSON body with an added `id`
GET  /metrics  # Prometheus metrics in text format
```

Example response for `GET /user`:

```json
{
  "name": "John Doe",
  "age": 25
}
```

All requests pass through the **metrics middleware**, which tracks:
- Request **count**
- **Active** in-flight requests
- Request **duration**

---

## Metrics Collected

The metrics are defined under `src/metrics/` and wired via `metricsMiddleware` in `src/metrics/index.ts`.

**Key metrics:**

- **Request Counter** (`requestCounter` from `requestCount.ts`)
  - **Type**: Counter  
  - **Labels**: `method`, `route`, `status_code`  
  - Increments for every completed HTTP request.

- **Active Requests Gauge** (`activeRequestsGauge` from `activeRequests.ts`)
  - **Type**: Gauge  
  - Tracks how many requests are currently in-flight.

- **Request Duration** (`httpRequestDurationMicroseconds` from `requestTime.ts`)
  - **Type**: Histogram/Summary (depending on implementation)  
  - **Labels**: `method`, `route`, `code`  
  - Observes the time taken by each request.

All of these are exported on the `/metrics` endpoint via `prom-client`:

- `GET /metrics` → Prometheus text format

---

## Prometheus Configuration

Prometheus is configured via `prometheus.yml`:

- **Global scrape interval**: `15s`
- **Single job**: `nodejs-app`

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'nodejs-app'
    static_configs:
      - targets: ['node-app:3000']
```

When using Docker Compose:
- Prometheus reaches the app via the Docker network using the service name `node-app` and port `3000`.

If you run the app natively, adjust the `targets` as described in the **Option 2** section so Prometheus can access `http://localhost:3000/metrics` (or `host.docker.internal:3000` when appropriate).

---

## Grafana Usage

Grafana runs on `http://localhost:3001` (mapped from container port `3000`).

**Basic setup steps:**

1. Log in to Grafana (`admin` / `admin`).
2. Add a data source:
   - **Type**: Prometheus
   - **URL**:
     - `http://prometheus:9090` (from within Docker)
     - `http://localhost:9090` (if Grafana is running on the host)
3. Save & test the data source.
4. Create a dashboard and add panels using PromQL, for example:

```promql
# Request count (per method/route/status)
sum by (method, route, status_code) (rate(http_requests_total[1m]))
```

```promql
# Active requests right now
active_requests
```

```promql
# 95th percentile request duration over 5 minutes
histogram_quantile(
  0.95,
  sum(rate(http_request_duration_microseconds_bucket[5m])) by (le, route)
)
```

You can customize panels, legends, and alerts as needed.

---

## Troubleshooting

- **Ports already in use**
  - Make sure nothing else is running on ports `3000`, `3001`, or `9090`.
  - Stop conflicting services or change ports in `docker-compose.yml`.

- **Prometheus cannot scrape the app**
  - Check Prometheus UI → Status → Targets.
  - Ensure the target is `UP`.
  - Verify `targets` in `prometheus.yml` match how/where the app is running.

- **Grafana cannot connect to Prometheus**
  - Verify Prometheus is reachable from Grafana:
    - If both run in Docker via `docker-compose.yml`, use `http://prometheus:9090`.
    - If Grafana runs on host, use `http://localhost:9090`.

- **Metrics endpoint returns error**
  - Confirm the app is running:

```bash
curl http://localhost:3000/metrics
```

  - Check container logs:

```bash
docker-compose logs node-app
```

---

## Reference

 - [Lecture Notes on classX.100x.com](https://projects.100xdevs.com/tracks/prom-graf-1/Prometheus-and-Grafana-1)
