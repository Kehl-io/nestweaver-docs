---
title: 12.4.4 release and upgrade
description: Back up before installing, update client binaries, force-index resolver-stale repositories, verify vault derivation, and roll back safely.
sidebar:
  order: 9
---

NestWeaver 12.4.4 advances resolver generation from 29 to **31**, parsed cache from 23 to **25**, and Markdown derivation from 6 to **7**. The release resolves additional C/C++ values, C# member references and Scala declarations, and corrects Markdown note-link derivation. LadybugDB remains at 0.23.1 and storage format 53 is unchanged from 12.4.3. An existing format-49 database still upgrades to format 53 at the first writable checkpoint, and NestWeaver 12.3.1 and earlier cannot open the upgraded database.

Force-index repositories built with an earlier resolver and check vault derivation after the upgrade. Until the stale repositories are rebuilt, `stale-check` exits 2, `dead-code` refuses for stale resolver data, and rankings may be reported as stale.

## Upgrade

1. Quit editors and agents that run `nestweaver mcp`. Keep the binary for the version you are upgrading from, stop its daemon with that binary or stop its service, and save a backup **before installing**. Save the archive outside the database directory. Keep the original repository checkouts and vault notes alongside the backup.

   ```sh
   nestweaver daemon --db /path/to/nestweaver.lbug stop
   nestweaver backup save /path/to/pre-12-4-4.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

2. If you operate read-only snapshot replicas, upgrade every replica before the origin, or together with it, before force-indexing on the origin. New snapshots carry the exact resolver generation that built them. An older replica refuses a snapshot built with generation 31 at its next restart.
3. Install 12.4.4, check the version, and validate the instance config with the new binary. Update every editor, service and client binary path before reconnecting. Starting with 12.4.3, a client refuses to replace a newer or unorderable daemon. Older clients lack that guard.

   ```sh
   npm install --global nestweaver@12.4.4
   nestweaver --version
   nestweaver config validate /path/to/instance.toml
   ```

4. Run `stale-check` with the same database and configuration bindings. Force-index every repository reported as `OLD-RESOLVER` (`outdated_resolver` in JSON). A plain incremental index at the same Git commit can leave earlier resolver facts in place.

   ```sh
   nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver index --repo /path/to/repo --db /path/to/nestweaver.lbug --config /path/to/instance.toml --force
   ```

   Inspect repositories reported as `unverifiable`. Restore the intended checkout or, for a deliberately indexed Git-backed subdirectory, verify its identity and explicitly index that path with the same bindings. See the [12.4.3 guide](/guides/release-12-4-3/) for the legacy checkout ownership checks. An incomplete first index can be retried with a plain index.

5. The daemon re-derives eligible vaults automatically for Markdown derivation 7. Check `brain status` and refresh each vault that still needs a refresh, using the same bindings.

   ```sh
   nestweaver brain status --db /path/to/nestweaver.lbug --config /path/to/instance.toml --json
   nestweaver brain refresh /path/to/vault --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

6. Repeat `stale-check` to confirm no repository remains resolver-stale. Confirm that `brain status` reflects the expected repositories and vaults, then compare `nestweaver daemon --db /path/to/nestweaver.lbug status` with `nestweaver --version`. Reconnect editors and agents only after their executable paths point at the intended release. [Verify MCP tool discovery and a known-symbol query](/integrations/verification/), and check a known note and its backlinks if you use vaults.

## Configuration and server changes

- Retrieval weights must be finite and non-negative, with a positive finite sum. NestWeaver normalizes proportional weights to the same ordering. Invalid weights are refused by config validation and query entry points.
- If repository or project authorization rules are enabled, operational `/metrics` require the admin token. Update any scraper using the query token. See [server mode](/guides/server-mode/).
- Configuration rewrites refuse JSON that cannot be preserved losslessly, including duplicate keys or numeric values that would change. Resolve the invalid input before repeating setup.

## Roll back

Stop clients and stop the actual 12.4.4 daemon with its matching binary before switching executables. Use the binary that created your pre-upgrade archive to restore it into a fresh data directory. This returns the graph to the point when the backup was taken, including its original storage, resolver and vault derivation state. Later source changes must be re-indexed.

```sh
/path/to/old/nestweaver backup restore /path/to/pre-12-4-4.nwsnap.zst --data-dir /path/to/restored-data
```

Verify the restored database with the old binary before updating client and service paths to use it. The engine recovery directory next to an upgraded database is intended for manual recovery. Use your pre-upgrade archive for a supported downgrade. See the [storage and rollback reference](https://github.com/Kehl-io/nestweaver/blob/v12.4.0/docs/guide/publication-rebuild.md#ladybugdb-023-upgrade).

For previous upgrade guidance, see the [12.4.3 guide](/guides/release-12-4-3/). [GitHub release notes](https://github.com/Kehl-io/nestweaver/releases/tag/v12.4.4) list the changes and checksummed archives.
