# devsecops-starter

A small, self-contained example of secure delivery defaults.

- **CI:** Trivy scans source, secrets, config and the built image. High and critical findings fail the build.
- **Supply chain:** GitHub Actions are pinned to commit SHAs, with a read-only token.
- **Container:** small base image, non-root user, health check.
- **Kubernetes:** restricted security context, resource limits, probes and a NetworkPolicy.

## Run it

```bash
docker build -t demo app
docker run --rm -p 8080:8080 --read-only demo
curl http://localhost:8080/healthz
```

The manifest refers to `ghcr.io/abduallahii/demo:0.1.0`. Publish that image before `kubectl apply -f k8s/`.
