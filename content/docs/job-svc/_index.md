---
weight: 2
title: "Job Service"
description: "Manages print jobs: creation, status tracking via SSE, RabbitMQ messaging, and photo listing from MinIO."
icon: "print"
date: "2026-04-13"
lastmod: "2026-04-13"
draft: false
toc: true
---

`job-svc` is a .NET 8 ASP.NET Core Minimal API that sits at the center of the print workflow. It exposes HTTP endpoints consumed by the frontend, persists jobs in CockroachDB, publishes print requests to RabbitMQ, and streams live job status updates to the frontend via Server-Sent Events.

## Role in the architecture

```mermaid
flowchart LR
    frontend["Frontend"]
    jobsvc["job-svc\n(Minimal API)"]
    rabbit["RabbitMQ\nphotostand exchange"]
    crdb["CockroachDB\njobs / job_photos"]
    minio["MinIO\nphotos/low/"]
    printsvc["print-svc"]

    frontend -->|POST /jobs| jobsvc
    frontend -->|GET /jobs/stream SSE| jobsvc
    frontend -->|GET /photos| jobsvc
    jobsvc -->|publish print.jobs| rabbit
    jobsvc -->|read/write| crdb
    jobsvc -->|list + presign| minio
    rabbit -->|print.status| jobsvc
    rabbit --> printsvc
```

## Key behaviors

- Accepts job creation requests and persists them to CockroachDB before publishing to RabbitMQ. The job is never lost even if the broker is temporarily unavailable.
- Streams real-time job status updates to clients over SSE using PostgreSQL `LISTEN/NOTIFY` as the internal pub/sub mechanism
- Consumes `print.status` messages from RabbitMQ to update job state in the database
- Lists low-resolution photos from MinIO and returns pre-signed URLs valid for 1 hour
- Runs a periodic watchdog that detects jobs stuck in `printing` state and either requeues them or marks them as `error` after a configurable number of retries
- Applies database migrations automatically on startup, with exponential backoff retry until CockroachDB is available
- Supports graceful shutdown: in-flight requests complete before the process exits
