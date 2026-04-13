---
weight: 1
title: "Ingest Service"
description: "Watches a folder for new photos, resizes them, and uploads both versions to object storage."
icon: "photo_camera"
date: "2026-04-13"
lastmod: "2026-04-13"
draft: false
toc: true
---

`ingest-svc` is a .NET 8 Worker Service that runs continuously on the stand. It monitors a local directory for new `.jpg` files, generates a low-resolution copy, and uploads both the original and the resized version to a MinIO bucket.

## Role in the architecture

```mermaid
flowchart LR
    folder["Watch folder\n*.jpg"]
    ingestsvc["ingest-svc\n(Worker Service)"]
    storage["Object storage\nMinIO"]
    fullres["photos/full/xxx.jpg"]
    lowres["photos/low/xxx.jpg"]

    folder -->|file added| ingestsvc
    ingestsvc -->|upload original| fullres
    ingestsvc -->|upload resized| lowres
    fullres --> storage
    lowres --> storage
```

## Key behaviors

- Detects new files via `FileSystemWatcher`, with a periodic directory sweep every 30 seconds to catch any missed events
- Waits for each file to be fully written before processing (stable file size check)
- Generates a collision-free key for each photo: `{StandId}-{UUID}.jpg`
- Runs up to 4 uploads concurrently
- Moves each file to a `processed/` or `failed/` folder after processing
- Reconnects to MinIO automatically using exponential backoff if the connection is lost
- Waits for all ongoing uploads to finish before shutting down (graceful shutdown)
- Emits structured logs at every significant step
