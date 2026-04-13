---
weight: 3
title: "How it works"
description: "Internal processing pipeline, RabbitMQ messaging, SSE streaming, and the stuck jobs watchdog."
icon: "engineering"
date: "2026-04-13"
lastmod: "2026-04-13"
draft: false
toc: true
---

## Job creation

When the frontend submits a `POST /jobs` request:

```mermaid
flowchart TD
    A[POST /jobs] --> B[Validate request]
    B --> C[Persist job to CockroachDB]
    C --> D[Publish to RabbitMQ print.jobs]
    D --> E[Return 201 with job ID]
```

The job is written to the database before the RabbitMQ publish. If the broker is temporarily unavailable, the job record still exists and the watchdog can requeue it later.

## Job status flow

A job moves through the following states:

```mermaid
stateDiagram-v2
    [*] --> Queued : POST /jobs
    Queued --> Printing : print-svc picks up job
    Printing --> Done : print-svc reports completion
    Printing --> Error : max retries reached
    Printing --> Requeued : watchdog requeues stuck job
    Requeued --> Printing : print-svc picks up again
```

Status values are lowercase strings in the API: `queued`, `printing`, `requeued`, `done`, `error`.

## SSE streaming

The `GET /jobs/{jobId}/stream` endpoint streams job status updates to the client using Server-Sent Events.

The internal pipeline is:

```
RabbitMQ print.status
    --> PrintStatusConsumer
        --> CockroachDB (update job row)
        --> pg_notify('job_status', payload)
            --> JobStatusListener (LISTEN/NOTIFY)
                --> Channel<StatusUpdate>
                    --> SSE endpoint
                        --> client
```

1. `PrintStatusConsumer` receives a `print.status` message from RabbitMQ, updates the job row in the database, and issues a `pg_notify` call in the same transaction.
2. `JobStatusListener` holds a persistent Npgsql connection listening on the `job_status` channel. When a notification arrives it writes a `StatusUpdate` to an in-process `Channel<StatusUpdate>`.
3. Each active SSE connection reads from that channel and forwards updates matching its `jobId` to the HTTP response.

The SSE endpoint sends one initial event with the current job state immediately on connect. The connection closes automatically when the status reaches `done` or `error`.

`JobStatusListener` reconnects automatically with exponential backoff (1 s to 30 s) if the database connection is lost.

## Stuck jobs watchdog

`StuckJobsWatchdog` runs on a configurable interval (default: every 5 minutes). Each run:

1. Queries for jobs with status `printing` whose `updatedAt` is older than `StaleThresholdMinutes`.
2. For each stale job:
   - If `retryCount < MaxRetries`: sets status to `requeued`, increments `retryCount`, and republishes the job to `print.jobs` starting from the last printed index.
   - If `retryCount >= MaxRetries`: sets status to `error` with message `"max retries reached"`.
3. Emits a `pg_notify` for each updated job so connected SSE clients receive the new status immediately.

## Photo listing

`GET /photos` lists all objects under the `low/` prefix in MinIO, applies pagination, and returns a pre-signed URL (valid 1 hour) for each object. The object keys are sorted lexicographically before pagination.

## Logging

All log entries are structured and use named parameters.

Key log points:

| Event | Level |
|-------|-------|
| Database migrations applied | Information |
| Job created and published | Information |
| print.status message processed | Information |
| PrintStatusConsumer started | Information |
| JobStatusListener connected | Information |
| JobStatusListener connection lost | Warning |
| Watchdog found stale jobs | Warning |
| Job requeued by watchdog | Information |
| Job marked as error by watchdog | Warning |
| Invalid or null message received | Warning |
| Processing error (no requeue) | Error |
