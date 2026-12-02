# Feature Flag Development Example

A Spring Boot API reads a feature flag from a Kubernetes ConfigMap.
`POST /submit-build` returns `PENDING` when `useNewBuild` is true, or
`SUCCESS` when it is false. When deployed, a Spring Cloud Kubernetes
Configuration Watcher notifies the API to refresh its configuration without
restarting the pod. The repository also contains a React/Vite frontend and a
Rust CLI.

## Prerequisites

Run `mise install` to install Java 27, Node.js 26, Rust, Helm, Helmfile, and
kubectl. Docker and a Kubernetes cluster must be set up separately.
For Helmfile, install the Helm diff plugin:

```sh
helm plugin install https://github.com/databus23/helm-diff
```

## Build and test

```sh
cd api && ./gradlew build
cd ../cli && cargo test && cargo build
cd ../frontend && npm ci && npm test && npm run build
cd .. && make build
```

`make build` builds the API, frontend, and configuration watcher Docker
images plus the CLI. The frontend can be run locally with
`cd frontend && npm start` on port 5173. The `watcher/Dockerfile` checks
out the upstream `v5.1.0` release tag and verifies its pinned commit before
building the executable JAR. Build only that image with `make build-watcher`.

## Kubernetes deployment

Upstream no longer publishes watcher images. The chart instead uses the
locally built `eldermael/ff-configuration-watcher:5.1.0` image. Build it
before deploying; Docker Desktop Kubernetes can use the local Docker image
with `IfNotPresent` pull policy. For other clusters, publish the image to
a registry they can access and override `watcher.image.repository` and
`watcher.image.tag` in `ff/values.yaml`. Also make sure the cluster can
access the locally built API image. Check your kubeconfig context before
running `make deploy` or `helmfile apply`. The chart uses ingress-nginx
4.15.1 and serves the API at `eldermael.local`. The frontend image is not
currently deployed by Helmfile.

The `ff/` chart defaults to `useNewBuild: false`. Both ConfigMap entries in
`ff/templates/configmap.yaml` must agree when changing the flag. The watcher
uses the API's internal management port 8081; the ingress exposes only the
API's application port 8080.
