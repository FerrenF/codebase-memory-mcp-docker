# codebase-memory-mcp: local code intelligence for AI agents via MCP

[![Original Repository](https://img.shields.io/github/v/release/DeusData/codebase-memory-mcp?style=flat&color=blue)](https://github.com/DeusData/codebase-memory-mcp)

Please see the above for full documentation.

### Run in Docker with Docker MCP Gateway

This repository fork was designed to create a containerized version of codebase-memory-mcp that will run alongside a [Harbor](https://github.com/av/harbor) stack.
You will need to build the container yourself using the resources below.

Everything Docker-related lives in [`docker/`](docker/).

```bash
cp docker/.env.example docker/.env      # set CBM_WORKSPACE, CBM_UID/GID, PROXY_HOSTS
docker compose -f docker/compose.yaml up -d --build
```

This starts two containers:

| Service | Reachable at | Purpose |
|---------|--------------|---------|
| `cbm` | `http://localhost:${CBM_HTTP_PORT}/mcp` (default 8811) | MCP over streamable HTTP (`/sse` also served), for gateways and HTTP clients |
| `cbm` | `http://localhost:${CBM_UI_PORT}` (default 9749) | CBM Lens, from this machine only |
| `ui-proxy` | `https://<any PROXY_HOSTS entry>:${PROXY_PORT}` (default 8443) | CBM Lens for other machines, behind a self-signed cert generated into `docker/certs/` (optional login: `PROXY_AUTH_USER` / `PROXY_AUTH_PASSWORD`) |


If you need the containers to be accessible from another docker network, set `GATEWAY_NETWORK` in `docker/.env` to its Docker network.
Repositories must sit under `CBM_WORKSPACE`, which is mounted at the same path inside the container, so `repo_path` arguments are the paths you see on the host. 
Stdio clients on the host can use [`cbm-mcp`](cbm-mcp) instead of HTTP.
