---
title: 12.4.3 release and upgrade
description: Upgrade to 12.4.3, verify legacy checkout bindings, and roll back safely.
sidebar:
  order: 9
---

NestWeaver 12.4.3 strengthens checkout ownership checks and preserves newer running daemons. From 12.4.2, storage format 53, resolver generation 29, parsed cache 23, and Markdown derivation 6 are unchanged. There is no global re-index or vault refresh required solely for this upgrade.

## Upgrade

1. Quit MCP clients and stop the old daemon. Keep the old binary and a backup made with it before installing, especially when upgrading from 12.3.x or earlier: format 49 migrates to format 53 at the first writable checkpoint. See the [12.4.2 guide](/guides/release-12-4-2/) for earlier upgrade and snapshot replica steps.

   ```sh
   nestweaver backup save /path/to/pre-12-4-3.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

2. Install the new release, validate the config, and update every editor, service, and client to use the intended executable. Starting with 12.4.3, a client refuses to replace a newer or unorderable daemon. Update all client binary paths before reconnecting; earlier binaries do not have this guard.

   ```sh
   npm install --global nestweaver@12.4.3
   nestweaver --version
   nestweaver config validate /path/to/instance.toml
   ```

3. Legacy registrations of Git-backed subdirectories can lack checkout provenance and fail closed. Confirm the intended repository path and database binding, then explicitly re-index that path:

   ```sh
   nestweaver index --repo=/path/to/repo --db=/path/to/nestweaver.lbug --config=/path/to/instance.toml --force
   ```

   Git roots and legacy non-Git path-bound registrations remain usable. Check for resolver-stale repositories with `nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml`; follow the [12.4.2 guide](/guides/release-12-4-2/) for older upgrades.

4. Restart clients and verify the running daemon and client versions and [MCP access](/integrations/verification/). If a rebuild is refused, use the logical database path reported in its guidance.

## Roll back

Stop clients and stop the actual running newer daemon using its matching binary before switching executables. Install the intended older binary and ensure all services and clients use it. From 12.4.2, the storage format is unchanged.

For a database migrated from format 49, use the binary that created the pre-upgrade archive to restore into a fresh data directory:

```sh
/path/to/old/nestweaver backup restore /path/to/pre-12-4-3.nwsnap.zst --data-dir /path/to/restored-data
```

Check the restored database with the old binary before switching client paths. Restore returns the database to the backup's state, so later changes must be re-indexed. See the [12.4.1 rollback instructions](/guides/release-12-4-1/#roll-back) for further details.
