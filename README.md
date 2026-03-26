# temporalio-java

Flox development environment for the [Temporal Java SDK](https://github.com/temporalio/sdk-java).

## Quick start

```bash
# Clone and activate locally
git clone https://github.com/flox/temporalio-java.git
cd temporalio-java
flox activate

# Start the Temporal dev server (gRPC :7233, Web UI :8233)
flox services start

# Or use remotely without cloning (e.g., inside an existing project)
# flox activate -r flox/temporalio-java
```

## Run a sample workflow

```bash
# In a new terminal inside the activated environment
git clone https://github.com/temporalio/samples-java.git
cd samples-java

# Build
./gradlew build -x test

# Start the worker
./gradlew -q execute -PmainClass=io.temporal.samples.hello.HelloActivity &

# Execute the workflow
temporal workflow execute \
  --task-queue HelloActivityTaskQueue \
  --type GreetingWorkflow \
  --input '"World"'

# Open http://localhost:8233 to see the workflow in the Web UI
```

## What's included

| Category | Packages |
|----------|----------|
| **Language** | JDK 21 (LTS) |
| **Build tools** | Gradle, Maven |
| **Temporal** | temporal-cli 1.6.2 (CLI + embedded dev server + Web UI) |
| **Utilities** | git, jq, curl, grpcurl, sqlite, openssl |

## Services

```bash
flox services start     # Start Temporal dev server
flox services status    # Check status
flox services stop      # Stop dev server
```

The `temporal-dev` service runs `temporal server start-dev` with SQLite persistence at `$FLOX_ENV_CACHE/temporal-dev.db`. Data survives restarts.

## Environment variables

| Variable | Value | Purpose |
|----------|-------|---------|
| `TEMPORAL_ADDRESS` | `localhost:7233` | Default server address for CLI and SDK |
| `TEMPORAL_UI_PORT` | `8233` | Web UI port |
| `GRADLE_USER_HOME` | `$FLOX_ENV_CACHE/gradle` | Gradle cache inside Flox cache |
| `MAVEN_OPTS` | `-Dmaven.repo.local=...` | Maven local repo inside Flox cache |

## Platforms

aarch64-darwin, x86_64-darwin, x86_64-linux, aarch64-linux
