---
name: container-build
description: Build and run the container image with Podman or Docker. Use when changing the Containerfile, the dependencies, or checking the server runs in a container.
---

# Container build

Build from the repository root; the same commands work with `docker`:

```sh
podman build -t steelfeed -f Containerfile .
podman run --rm --env-file .env -p 127.0.0.1:8080:8080 steelfeed
```

The image has no authentication of its own: never publish its port beyond
localhost; expose it only through a reverse proxy that authenticates, see
[docs/deployment.md](../../../docs/deployment.md).
