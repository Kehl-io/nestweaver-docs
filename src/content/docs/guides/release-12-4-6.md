---
title: 12.4.6 release and upgrade
description: Back up before upgrading to NestWeaver 12.4.6, rebuild resolver-stale indexes, and verify clients, vaults, and replicas.
sidebar:
  order: 11
---

NestWeaver 12.4.6 improves automatic reindex retries, resumes vault watching when a root returns, and verifies the selected daemon before the macOS app attaches. Existing repository indexes from 12.4.5 and earlier need one forced reindex for resolver generation **33** and parsed cache **26**.

LadybugDB stays at 0.23.1, storage format at **53**, and Markdown derivation at **7**. An existing format-49 database still upgrades at its first writable checkpoint. NestWeaver 12.3.1 and earlier cannot open the upgraded database.

## Upgrade

1. Quit editors and agents using NestWeaver. Keep the old binary, use it to stop its daemon or stop the service, and use it to back up before installing. Put the archive outside the database directory and keep your repository checkouts and vault notes.

   ```sh
   nestweaver daemon --db /path/to/nestweaver.lbug stop
   nestweaver backup save /path/to/pre-12-4-6.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

2. Upgrade read-only snapshot replicas before their origin or alongside it, before rebuilding the origin's indexes. After the rebuild, snapshots that carry the new resolver generation are incompatible with an older replica. Install 12.4.6 and validate your configuration. Update the executable paths used by editors, services, and agents.

   ```sh
   npm install --global nestweaver@12.4.6
   nestweaver --version
   nestweaver config validate /path/to/instance.toml
   ```

3. Run `stale-check` with your normal database and configuration. Force-index each repository reported as `OLD-RESOLVER` or `outdated_resolver` in JSON. After rebuilding, rerun `stale-check` to confirm the resolver warnings cleared. An incremental index at the same Git commit can leave the old generation in place.

   ```sh
   nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver index --repo /path/to/repo --db /path/to/nestweaver.lbug --config /path/to/instance.toml --force
   ```

4. After the daemon starts, check vault status and refresh only vaults still flagged for refresh. Compare daemon and CLI versions, reconnect editors and agents, and [verify MCP tool discovery and a known-symbol query](/integrations/verification/).

   ```sh
   nestweaver brain status --db /path/to/nestweaver.lbug --config /path/to/instance.toml --json
   nestweaver brain refresh /path/to/vault --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver daemon --db /path/to/nestweaver.lbug status
   ```

If you use authorization rule tables and depend on the loopback Web UI, review the [new startup behavior](/guides/server-mode/#loopback-web-ui). CLI and MCP requests continue to enforce the configured authorization rules.

## Roll back

Stop clients and stop the 12.4.6 daemon with its matching binary before switching executables. Restore the pre-upgrade archive into a fresh data directory with the binary that created it.

```sh
/path/to/old/nestweaver backup restore /path/to/pre-12-4-6.nwsnap.zst --data-dir /path/to/restored-data
```

Verify the restored database with the old binary before repointing services or clients. The backup restores the graph as of the backup time. Re-index any source changes made afterward.

See the [GitHub release notes](https://github.com/Kehl-io/nestweaver/releases/tag/v12.4.6) for changes and checksummed archives.
