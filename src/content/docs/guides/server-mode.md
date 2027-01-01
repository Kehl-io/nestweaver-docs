---
title: Server Mode
description: Run NestWeaver as a centralized team server — index repos once and serve queries to AI agents over gRPC and MCP-over-HTTP, with two-tier org-wide impact analysis.
sidebar:
  order: 5
---

NestWeaver can run as a centralized server that indexes repositories for an entire team and serves queries to AI agents over gRPC and MCP-over-HTTP. Clients keep their fast local graph and transparently augment it with org-wide results from the server.

## Start a server

The server is the daemon run with `--server`. TLS is required for `grpcs://` clients:

```bash
nestweaver daemon --db ./brain.lbug run \
  --server \
  --bind 0.0.0.0:9378 \
  --tls-cert ./tls/server.pem \
  --tls-key ./tls/server-key.pem \
  --auth-token "$NESTWEAVER_AUTH_TOKEN"
```

### Ports

| Port | Protocol | Purpose                                                                                 |
| ---- | -------- | --------------------------------------------------------------------------------------- |
| 9378 | gRPC     | Query API (TCP + TLS)                                                                   |
| 9379 | HTTP     | MCP-over-HTTP for AI agents, plus `/webhook`, `/admin/api/*`, and Prometheus `/metrics` |
| 3000 | HTTP     | Web UI (optional, `nestweaver ui`; 9377 in the macOS `.app`)                            |

The MCP-over-HTTP and metrics port is always the gRPC port + 1 (9379), inheriting the `--bind` IP.

### Docker

```bash
docker compose up -d
```

## Connect a client

Point a local NestWeaver at the server, either per-invocation or via the environment:

```bash
# Explicit
nestweaver connect grpcs://nestweaver.internal:9378 --token "$NESTWEAVER_AUTH_TOKEN"

# Or via environment variable
export NESTWEAVER_UPSTREAM=grpcs://nestweaver.example.com:9378
```

Once an upstream is configured, local queries are automatically augmented with server-side results.

## Two-tier results

When an upstream is available, results distinguish what's local from what's org-wide:

- **`blast_radius`** returns two tiers — `local_impact` (your working copy) and `org_wide_impact` (everything the server has indexed) — so you see downstream effects in repositories you don't have checked out.
- Every response carries **`_meta.sources`** indicating which data sources contributed (local, upstream, or both).
- **`brain_status`** reports `server_mode`, `indexing_active`, `indexing_repo`, and `queue_depth` so a client can tell when the server is mid-index.

:::note
On a server that indexes from bare clones, `read_symbols` may return empty bodies with a `server_note` explaining the limitation — the symbol metadata and relationships are present, but the source span isn't materialized. `regex_search` is trigram-accelerated over the graph store and behaves identically locally and on the server.
:::

## Authentication

The server authenticates clients with a bearer token supplied via `--auth-token` (server) and `--token` / the connect flow (client). Keep the token in an environment variable or secret store; never commit it. TLS is mandatory for `grpcs://` — generate a certificate and key for `--tls-cert` / `--tls-key`.

### Restricted callers, projects, and vaults

When either `[authz.rules]` or `[authz.project_rules]` is enabled, restricted callers can list the repositories granted to them. Repository rules match repository URLs or UIDs. Project rules grant project metadata by exact, instance-qualified UID, such as `proj:default:0123456789ab`. Copy the actual UID from an admin’s `nestweaver list-projects --json` output. In a listed project, each member repository still requires a separate repository grant. Unknown tokens see no repositories or project metadata.

Vault content stays restricted to the administrator. Vault tools, their RPCs, and vault listings are refused for restricted callers. `brain_search` returns only code symbols to those callers. The health check withholds watcher detail. A hybrid client with a restricted upstream token sees vault results from its local graph.

Starting with 12.4.4, when repository or project authorization rules are active, operational `/metrics` are available only to the admin token. Configure the scraper to authenticate with that token. Authorization changes require restarting the server. See the [instance configuration reference](https://github.com/Kehl-io/nestweaver/blob/v12.4.6/docs/guide/instance-config.md#authz--repository-project-metadata-and-vault-authorization) for the rules, validation, and tool scope.

### Loopback Web UI

Starting with 12.4.6, `nestweaver ui` and the daemon's UI launcher refuse to start by default when either authorization rule table has entries. The loopback Web UI serves requests without a caller identity. Use an authorized CLI or MCP client to access an instance under its configured rules.

On a trusted machine where all loopback clients may access every repository, project, and vault served by the UI, set `allow_unrestricted_loopback_ui = true` under `[authz]` in the instance config and restart the daemon. The setting applies to the Web UI. RPC and MCP requests continue to enforce the configured rules.
