# Temporal Java SDK — Flox Environment

A ready-to-use development environment for the [Temporal Java SDK](https://github.com/temporalio/sdk-java).
One command replaces 6+ manual setup steps.

## Quick Start

```bash
flox activate -r flox/temporalio-java
flox services start
# Dev server running at localhost:7233 | Web UI at localhost:8233
```

## What's Included

| Category | Packages |
|----------|----------|
| **Language** | JDK 21 (LTS) |
| **Build Tools** | Gradle, Maven |
| **Temporal** | temporal-cli (CLI + embedded dev server + Web UI) |
| **Utilities** | git, jq, curl, grpcurl, sqlite, openssl |

## Services

| Service | Description | Ports |
|---------|-------------|-------|
| `temporal-dev` | Temporal dev server with SQLite persistence | gRPC: 7233, UI: 8233 |

```bash
flox services start          # Start dev server
flox services status         # Check status
flox services stop           # Stop dev server
```

## Environment Variables

| Variable | Value |
|----------|-------|
| `TEMPORAL_ADDRESS` | `localhost:7233` |
| `TEMPORAL_UI_PORT` | `8233` |
| `GRADLE_USER_HOME` | `$FLOX_ENV_CACHE/gradle` |
| `MAVEN_OPTS` | `-Dmaven.repo.local=$FLOX_ENV_CACHE/m2/repository` |

## Platforms

aarch64-darwin, x86_64-darwin, x86_64-linux, aarch64-linux
