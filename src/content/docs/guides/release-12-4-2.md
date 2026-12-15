---
title: 12.4.2 release and upgrade
description: Upgrade from 12.4.1 to 12.4.2, re-index resolver-stale repositories, upgrade snapshot replicas before their origin, and roll back.
sidebar:
  order: 10
---

NestWeaver 12.4.2 is a patch release on top of [12.4.1](/guides/release-12-4-1/). It resolves JavaScript and TypeScript calls through names destructured from whole-module bindings, treats `App` and `Main` entry files of any case as roots, tightens what repository-restricted callers can see, and throttles failed authentication. This release uses resolver generation 29 (was 28), parsed cache 23 (was 22), and Markdown derivation 6. It keeps LadybugDB 0.23.1 and storage format 53, so 12.4.2 does not change the storage format and needs no storage migration from 12.4.1. A vault does not need to be re-derived from 12.4.1.

Every repository indexed by an earlier release reads as resolver-stale. Until you force-index it, `dead-code` refuses and rankings are disclosed as stale.

## Upgrade from 12.4.1

1. Quit editors and agents that run `nestweaver mcp`. Stop the daemon with the old binary or stop its service. Update any editor or service that still points to the old executable before restarting it.
2. Install 12.4.2 and validate your config with the new binary.

   ```sh
   npm install --global nestweaver@12.4.2
   nestweaver --version
   nestweaver config validate /path/to/instance.toml
   ```

3. Run `stale-check` with the same database and config. Force-index each repository marked `OLD-RESOLVER` or listed under `resolver_stale_repos` in JSON. A plain `index` is not enough, because an incremental index at the same Git commit can leave older edges in place.

   ```sh
   nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver index --repo /path/to/repo --db /path/to/nestweaver.lbug --config /path/to/instance.toml --force
   ```

4. If you run read-only snapshot replicas, upgrade every replica before its origin, or together with it. Once an upgraded origin force-indexes a repository, the snapshots it builds carry generation 29. An older replica refuses them and stops at its next restart.
5. On macOS, `daemon start` now writes `NESTWEAVER_INDEX_TIMEOUT_SECS` into the launch agent when the value is valid in its shell. Re-run `daemon start` or `daemon restart` after you change it.
6. Restart editors and agents, confirm the daemon and client versions match, and [verify MCP](/integrations/verification/) with a known symbol and, if applicable, a known vault note.

### Upgrading from 12.3.x or earlier

A format-49 database upgrades to format 53 at the first writable checkpoint, and NestWeaver 12.3.1 and earlier cannot open it afterward. Before installing, save a backup with the version you are upgrading from and keep that binary for rollback.

```sh
nestweaver backup save /path/to/pre-12-4-2.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
```

Then follow the steps above. The [12.4.1 guide](/guides/release-12-4-1/#upgrade-an-existing-database) covers the backup and restore steps in full.

## Restricted callers

Under an enabled `[authz]` policy, `HealthCheck` no longer sends the database path, path fingerprint, or instance ID to repository-restricted callers. Restricted tokens no longer receive URL credentials or host checkout paths. Failed authentication is throttled per peer on every server listener: after 30 failures in a minute, the server answers 429 with `Retry-After` (gRPC `RESOURCE_EXHAUSTED`). No client action is needed.

## Scripts that parse output

Remedy text now spells options as `--repo=<path> --db=<path>`. Update scripts that match the printed remedy. In `brain status --json` and MCP `brain_status`, `skipped_notes.count` no longer counts notes still owed a watcher replay, and `skipped_notes` gains `rows`.

## Roll back to 12.4.1

The storage format is unchanged, so the 12.4.1 binary opens the database directly. Stop the 12.4.2 daemon, install 12.4.1, and restart your clients. Repositories force-indexed at generation 29 read as resolver-stale to 12.4.1, because compatibility is an exact match. Run `nestweaver index --repo /path/to/repo --force` again with 12.4.1 for each one.

If you upgraded from a format-49 database, use the pre-upgrade archive and the binary that created it for a supported downgrade, as described in the [12.4.1 guide](/guides/release-12-4-1/#roll-back).

For the previous release, see the [12.4.1 upgrade guide](/guides/release-12-4-1/). See [GitHub release notes](https://github.com/Kehl-io/nestweaver/releases/tag/v12.4.2) for all changes and checksummed archives.
