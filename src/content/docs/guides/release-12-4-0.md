---
title: 12.4.0 release and upgrade
description: Back up with the old binary, upgrade to LadybugDB format 53, re-index stale repositories, and verify rollback.
sidebar:
  order: 8
---

NestWeaver 12.4.0 uses LadybugDB 0.23.1. Its first writable checkpoint upgrades an existing format-49 database to format 53. NestWeaver 12.3.1 and earlier cannot open the upgraded database. The release also moves to resolver generation 26, parsed cache 20, and Markdown derivation 6.

## Upgrade an existing database

1. Quit editors and agents that run `nestweaver mcp`. Stop the daemon with the old binary or stop its service. Update any editor or service that still points to the old executable before restarting it.
2. Save a backup with the version you are upgrading from. Keep the archive outside the database directory and retain that binary for rollback.

   ```sh
   nestweaver backup save /path/to/pre-12-4-0.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

3. Install 12.4.0 and validate your config with the new binary.

   ```sh
   npm install --global nestweaver@12.4.0
   nestweaver --version
   nestweaver config validate /path/to/instance.toml
   ```

4. Run `stale-check` with the same database and config. Force-index each repository marked `OLD-RESOLVER` (`outdated_resolver` in JSON). An incremental index at the same Git commit can leave older edges in place.

   ```sh
   nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver index --repo /path/to/repo --db /path/to/nestweaver.lbug --config /path/to/instance.toml --force
   ```

5. The daemon re-derives eligible vaults. Use `brain status` to check progress. If a vault still needs refresh, run `nestweaver brain refresh /path/to/vault` with the same database and config.
6. Restart editors and agents, confirm the daemon and client versions match, and [verify MCP](/integrations/verification/) with a known symbol and, if applicable, a known vault note.

## Roll back

Stop the 12.4.0 daemon. Use the version that created the pre-upgrade archive to restore into a fresh data directory.

```sh
nestweaver backup restore /path/to/pre-12-4-0.nwsnap.zst --data-dir /path/to/restored-data
```

Check the restored database with the old binary before switching client paths. The archive restores the state as of the backup. NestWeaver also attempts to keep a pre-format-53 engine recovery copy and reports it as `storage_upgrade_snapshot` in `brain status`. Use the archive for a supported downgrade. See the [storage and rollback reference](https://github.com/Kehl-io/nestweaver/blob/v12.4.0/docs/guide/publication-rebuild.md#ladybugdb-023-upgrade).

For an earlier storage boundary, see the [publication rebuild guide](https://github.com/Kehl-io/nestweaver/blob/v12.4.0/docs/guide/publication-rebuild.md) and the [historical 12.3.0 guide](/guides/release-12-3-0/). See [GitHub release notes](https://github.com/Kehl-io/nestweaver/releases/tag/v12.4.0) for all changes and checksummed archives.
