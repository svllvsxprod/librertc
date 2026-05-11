# LibreRTC

LibreRTC is a client/server RTC tunneling suite focused on a simple self-hosted deployment flow.

This repository contains roadmap, architecture notes, and deployment documentation.

## Repositories

- `svllvsxprod/librertc-core` - core runtime.
- `svllvsxprod/librertc-node` - server node and admin panel.
- `svllvsxprod/librertc-client` - planned later, after the server node MVP is stable.

## Current Focus

The first milestone is the server-side MVP:

- audit the current server-side codebases;
- add server health/API/install flow;
- prepare safe Docker/VPS deployment without interfering with existing services.

Client development is intentionally deferred until the server node API and deployment model are stable.

## VPS Safety

LibreRTC deployments must not assume a clean VPS.

Default deployment rules:

- use explicit project prefixes for Docker resources: `librertc-*`;
- avoid host network mode by default;
- bind management services to `127.0.0.1` unless explicitly exposed;
- make host ports configurable;
- do not modify global reverse proxy/firewall rules without an explicit operator action;
- keep volumes isolated from other projects.
