# Repository Guide

This is a feature-flag example with a Spring Boot API (`api/`), a React
frontend (`frontend/`), a Rust CLI (`cli/`), and a Helm chart (`ff/`).

## Tooling

- Run `mise trust` (if prompted), then `mise install` at the repository root.
  `mise.toml` pins Java 27, Node.js 26, Rust, Helm, Helmfile, and kubectl.
- Use the Gradle wrapper (`api/gradlew`); do not install Gradle separately.
  Install frontend dependencies with `npm ci` in `frontend/`.
- Docker and a working Docker daemon are required by the Makefile image
  targets. Deployment additionally requires access to a Kubernetes cluster
  via the active kubeconfig context. Mise does not create either service.
- `helmfile apply` uses the Helm diff plugin. Install it separately with
  `helm plugin install https://github.com/databus23/helm-diff` before deploying.
- Match the kubectl client to the target cluster's supported version skew if
  the pinned version is not suitable for your cluster.

## Build and Test

- API: `cd api && ./gradlew build` (Java 27, Gradle 9.9.3).
- Frontend: `cd frontend && npm ci && npm run build`.
- Frontend tests: `cd frontend && npm test` (Vitest).
- CLI: `cd cli && cargo build && cargo test`.
- Docker images and CLI: `make build` from the repository root. This builds
  the API, frontend, and watcher images plus the Rust CLI. The upstream
  watcher source is pinned to the `v5.1.0` release commit in
  `watcher/Dockerfile`; `make build-watcher` builds only that image.

## Run and Deploy

- Frontend development server: `cd frontend && npm start` (port 5173).
- CLI example: `cd cli && cargo run -- --name example`.
- API: `cd api && ./gradlew bootRun` (port 8080; management on 8081). The API
  reads Kubernetes ConfigMap configuration in the `ff` namespace; local
  operation may need cluster access and appropriate configuration.
- `make deploy` applies `helmfile.yaml` (ingress-nginx and the `ff/` API
  chart), then copies `cli/target/debug/ff` into `~/.local/bin`. Build the
  CLI and watcher image first and check the kubeconfig context before
  applying changes. Docker Desktop Kubernetes can use the local watcher
  image. For other clusters, publish the image to an accessible registry
  and override `watcher.image.repository` and `watcher.image.tag`.
- The chart defaults to image `eldermael/ffapi:latest` and ingress host
  `eldermael.local`. Ensure the cluster can access the built image and that
  the host resolves appropriately. The frontend image is built by the
  Makefile but is not deployed by the current Helmfile.
- The `ff/` chart uses the locally built Spring Cloud Kubernetes
  Configuration Watcher 5.1.0. It watches the labeled `api` ConfigMap in
  the `ff` namespace and refreshes the API via management port 8081.
  That port is not routed through the ingress. The controller uses
  `@RefreshScope`.
- To check live reload, POST `/submit-build` through the ingress with host
  `eldermael.local`. `useNewBuild: false` returns `SUCCESS`; `true` returns
  `PENDING`. Update both keys in `ff/templates/configmap.yaml` when changing
  the default. Direct cluster edits are Helm drift; return the live ConfigMap
  to the chart's value after experiments.

## Working Conventions

- Keep changes scoped to the relevant component and update instructions when
  build or deployment commands change.
- Keep Markdown lines within 80 characters, except tables and links.
- Use conventional commit messages with a short imperative subject when
  creating commits.
