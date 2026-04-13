# stand-docs

Technical documentation for the Stand services, built with [Hugo](https://gohugo.io) and the [Lotus Docs](https://github.com/colinwilson/lotusdocs) theme.

Published at: https://association-ephemere.github.io/stand-docs/

## Requirements

- [Hugo extended](https://gohugo.io/installation/) v0.120+
- Go 1.21+

## Run locally

```bash
hugo server
```

The site is available at `http://localhost:1313`.

## Build

```bash
hugo
```

Output is written to `public/`.

## Contributing

Documentation lives in `content/docs/`. Each service has its own folder:

```
content/docs/
├── ingest-svc/
│   ├── _index.md
│   ├── configuration.md
│   ├── how-it-works.md
│   └── running.md
└── job-svc/
    ├── _index.md
    ├── api.md
    ├── configuration.md
    ├── how-it-works.md
    └── running.md
```

Pages use Hugo front matter. Keep `date` and `lastmod` up to date when editing a page.

Branch naming and commit message conventions follow the same rules as the other Stand repositories (see any `CONTRIBUTING.md`).
