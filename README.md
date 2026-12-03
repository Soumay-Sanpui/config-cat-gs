<div align="center">

# config-cat-gs

### Feature-flagged analytics API with usage limits and an event-queue demo

A small Node.js service for exploring **ConfigCat targeting**, **Redis-backed rate limiting**, and **Amazon SQS-compatible messaging**—packaged with Docker Compose and Kubernetes manifests.

[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![ConfigCat](https://img.shields.io/badge/feature%20flags-ConfigCat-35A7FF)](https://configcat.com/)
[![Redis](https://img.shields.io/badge/cache-Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/containers-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

</div>

---

## Overview

`config-cat-gs` is a runnable demo of an analytics API whose behavior is controlled by remote feature flags. It uses mock users so you can try different targeting outcomes without an authentication service or database.

| Capability | Implementation |
| --- | --- |
| Feature flags | ConfigCat Auto Poll (60-second interval) with user attributes for plan, organization, role, country, email, and ID |
| Usage limits | Redis counter with a fixed 24-hour window; the free-tier gate is controlled by a ConfigCat flag |
| Queue integration | AWS SDK for JavaScript SQS client, with LocalStack configured for local development |
| HTTP service | Express 5 API behind Nginx in Docker Compose |
| Deployment examples | Kubernetes manifests for the API, Redis, namespace, and ingress |

> **Demo project:** User identities, analytics results, and PDF download URLs are illustrative. This repository does not implement production authentication, analytics storage, or PDF generation.

## How it fits together

```mermaid
flowchart LR
    C[Client] -->|HTTP :3000| N[Nginx]
    N -->|proxy :8080| A[Express API]
    A --> F[ConfigCat flags]
    A -->|rate-limit counter| R[(Redis)]
    A -->|enqueue event| Q[LocalStack SQS]
    Q -. optional consumer .-> W[Email worker]
```

The API evaluates `v2_analytics_engine`, `export_to_pdf`, and `rate_limit_free_tier` for the selected mock user. The `/query` route applies the rate-limit middleware; the PDF route is protected by the `export_to_pdf` flag. The SQS worker is a separate script and is not started by `docker-compose.yml`.

## Requirements

- Node.js 20 or later and npm, for running the API directly
- Docker Engine and Docker Compose, for the containerized setup
- A ConfigCat SDK key with the flag keys used by this project
- A LocalStack Pro auth token for the Compose configuration as currently written

## Run with Docker Compose

1. Create a `.env` file in the repository root:

   ```dotenv
   CONFIGCAT_SDK_KEY=your-configcat-sdk-key
   LOCALSTACK_AUTH_TOKEN=your-localstack-auth-token
   EMAIL_QUEUE_URL=http://localstack:4566/000000000000/email-queue
   ```

   `EMAIL_QUEUE_URL` is needed for the queue endpoint. Create the `email-queue` SQS queue in LocalStack before sending a message. Keep real credentials out of version control.

2. Start the services:

   ```bash
   docker compose up --build
   ```

3. Try the API through Nginx at `http://localhost:3000`:

   ```bash
   curl http://localhost:3000/health
   curl 'http://localhost:3000/api/analytics/query?user=alice'
   ```

The API container uses `redis` as its default Redis hostname. Compose maps Nginx port `3000` to container port `80`; the API listens on port `8080` internally.

### LocalStack networking note

The SQS clients in `src/services/sqs.service.js` and `src/utils/email.worker.js` currently use `http://localhost:4566` as their endpoint. Inside a container, `localhost` refers to that container, not the Compose `localstack` service. To use the queue integration from the Compose API or worker, configure both clients to use `http://localstack:4566` and set `EMAIL_QUEUE_URL` to the queue URL reachable from that container. The analytics and health endpoints do not depend on SQS.

## Run the API directly

For local development without Docker, install dependencies and provide a `.env` file containing at least `CONFIGCAT_SDK_KEY`:

```bash
npm install
npm run dev
```

The API listens on port `8080` by default. Set `PORT` to override it. Redis-backed usage tracking expects a reachable Redis instance; set `REDIS_HOST` and `REDIS_PORT` if it is not available at the defaults (`redis:6379`). Start the SQS worker separately with `node src/utils/email.worker.js` only after configuring LocalStack, creating the queue, and setting `EMAIL_QUEUE_URL`.

## API reference

All analytics routes are `GET` endpoints under `/api/analytics`. Pass a mock identity with `?user=<name>`; when omitted or unrecognized, requests use `carol`.

| Endpoint | Purpose |
| --- | --- |
| `/` | Service overview and endpoint hints |
| `/health` | Liveness response: `{"ok":true}` |
| `/api/analytics/query?user=alice` | Sample analytics response; may apply the free-tier rate limit |
| `/api/analytics/export/pdf?user=bob` | Demo PDF export, available only when `export_to_pdf` is enabled for the user |
| `/api/analytics/flags?user=alice` | Evaluated flags and user plan/organization |
| `/api/analytics/usage?user=carol` | Usage information for the selected mock user |
| `/api/analytics/usage/all` | Usage counters for all tracked users |
| `/api/analytics/rollout/simulate` | Evaluates `v2_analytics_engine` for 20 generated users and summarizes the results |
| `/api/analytics/queue-message?user=alice` | Enqueues a sample email event in SQS |

Example requests:

```bash
curl 'http://localhost:3000/api/analytics/flags?user=alice'
curl 'http://localhost:3000/api/analytics/export/pdf?user=bob'
curl 'http://localhost:3000/api/analytics/usage?user=carol'
```

### Mock users

| User | Plan | Demonstration profile |
| --- | --- | --- |
| `alice` | Enterprise | Admin; example allow-listed user |
| `bob` | Premium | Admin; example PDF-export user |
| `carol` | Free | Member; default user and rate-limit example |
| `badguy` | Free | Member; example deny-list target |

The actual flag results depend on the rules configured in your ConfigCat project; the descriptions above are intended as targeting examples.

## Configuration

| Variable | Purpose | Default / notes |
| --- | --- | --- |
| `CONFIGCAT_SDK_KEY` | ConfigCat SDK key used to evaluate flags | Required for meaningful remote flag evaluation |
| `PORT` | HTTP port for the API | `8080` |
| `REDIS_HOST` | Redis hostname | `redis` |
| `REDIS_PORT` | Redis port | `6379` |
| `EMAIL_QUEUE_URL` | SQS queue URL used by the producer and worker | Set to the queue URL reachable from the process |
| `LOCALSTACK_AUTH_TOKEN` | LocalStack Pro auth token in Compose | Used by `docker-compose.yml` |

The rate-limit middleware enforces a limit of 100 `/query` calls per 24-hour counter window when `rate_limit_free_tier` is enabled. Counters are stored in Redis under `rate_limit:<user-id>`.

## Feature flags

Create these flag keys in ConfigCat:

- `v2_analytics_engine` — selects the example analytics engine response.
- `export_to_pdf` — gates the PDF export endpoint.
- `rate_limit_free_tier` — enables rate limiting on the analytics query endpoint.

The SDK evaluates flags with a ConfigCat user built from the mock user ID, email, country, plan, organization ID, and role. Configure targeting rules in ConfigCat to match your desired demo behavior.

## Project layout

```text
src/
├── index.js                     # Express app, middleware, health endpoint
├── middleware/
│   ├── featureGate.middleware.js
│   ├── rateLimitGate.middleware.js
│   └── rLogger.js
├── routes/
│   └── analytics.route.js       # Demo API routes and mock identities
├── services/
│   └── sqs.service.js           # SQS message producer
└── utils/
    ├── email.worker.js          # Optional SQS consumer
    ├── flagService.js           # ConfigCat client and user construction
    ├── logger.js
    └── rateLimitTracker.js      # Redis usage counters

k8s/                             # Kubernetes example manifests
Dockerfile
docker-compose.yml
nginx.conf
```

## Kubernetes

The `k8s/` directory contains example manifests for a namespace, API Deployment and Service, Redis StatefulSet and Service, and Ingress. Review the manifests and supply the required image and runtime configuration (including secrets) for your cluster before applying them. The manifests are examples, not a complete managed production deployment.

## Development scripts

```bash
npm run dev     # Start with nodemon
npm start       # Start the API with Node.js
```

There is no test script configured in `package.json` yet.
