---
title: 12.4.5 release and upgrade
description: Upgrade to NestWeaver 12.4.5, verify existing indexes and vaults, and restore a pre-upgrade backup if needed.
sidebar:
  order: 10
---

NestWeaver 12.4.5 lets automatic reindexing recover when local Git metadata is slow, preserves daemon diagnostics and macOS launch agents when the database location is unavailable, and fixes symbol lookup and caller counts in VS Code chat impact queries.

An up-to-date 12.4.4 installation needs no reindex or vault refresh for this patch. LadybugDB stays at 0.23.1, storage format at **53**, resolver generation at **31**, parsed cache at **25**, and Markdown derivation at **7**. An existing format-49 database still upgrades at its first writable checkpoint. NestWeaver 12.3.1 and earlier cannot open the upgraded database.

## Upgrade

1. Quit editors and agents that use NestWeaver. Keep the old binary, use it to stop its daemon or stop the service, and use it to back up before installing. Put the archive outside the database directory and keep your repository checkouts and vault notes.

   ```sh
   nestweaver daemon --db /path/to/nestweaver.lbug stop
   nestweaver backup save /path/to/pre-12-4-5.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

2. If your origin is moving from an older resolver generation, upgrade read-only snapshot replicas before the origin, or together with it before rebuilding indexes. Install 12.4.5 and validate your configuration. Update the executable paths used by editors, services, and agents.

   ```sh
   npm install --global nestweaver@12.4.5
   nestweaver --version
   nestweaver config validate /path/to/instance.toml
   ```

3. Run the checks below with your normal database and configuration bindings. Force-index repositories that report `OLD-RESOLVER` (`outdated_resolver` in JSON), and refresh vaults that still need it after startup. The [12.4.4 guide](/guides/release-12-4-4/#upgrade) has the commands for those rebuilds. Compare the daemon and CLI versions, then [verify MCP tool discovery and a known-symbol query](/integrations/verification/).

   ```sh
   nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver brain status --db /path/to/nestweaver.lbug --config /path/to/instance.toml --json
   nestweaver daemon --db /path/to/nestweaver.lbug status
   ```

## Roll back

Stop clients and stop the 12.4.5 daemon with its matching binary before switching executables. Restore the pre-upgrade archive into a fresh data directory with the binary that created it.

```sh
/path/to/old/nestweaver backup restore /path/to/pre-12-4-5.nwsnap.zst --data-dir /path/to/restored-data
```

Verify the restored database with the old binary before repointing services or clients. The backup restores the graph as of the backup time. Re-index any source changes made afterward.

See the [GitHub release notes](https://github.com/Kehl-io/nestweaver/releases/tag/v12.4.5) for changes and checksummed archives.
