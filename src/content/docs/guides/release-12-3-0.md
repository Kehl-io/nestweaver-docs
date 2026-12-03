---
title: 12.3.0 release and upgrade
description: Quit MCP clients and stop the old daemon, back up before installing, force-index every repository for resolver generation 25, and know how to roll back.
sidebar:
  order: 9
---

NestWeaver 12.3.0 changes parser and resolver output, so every existing graph needs one forced repository re-index. Resolver generation moves from 24 to **25**, parsed cache from 18 to **19**, and Markdown derivation from 4 to **5**. LadybugDB stays at **0.22.3** (storage format **49**), so there is no storage migration from 12.2.9.

## Upgrade an existing database

Run the steps in this order. Quit editors and stop the old daemon first, because an open MCP session from 12.2.9 holds that daemon up, and make the backup with the previous binary.

1. Quit every editor and agent that runs `nestweaver mcp` (or stop their `nestweaver mcp` processes). An MCP session from 12.2.9 or earlier keeps a 12.2.9 daemon from exiting, so `daemon stop` and the upgrade's automatic daemon replacement would wait for it. Also update or remove anything that could launch the old binary: an editor MCP configuration pinned to an old path, a second npm install or a source build, or an MCP server you started yourself. An older client replaces a newer running daemon with its own version. Then stop the old daemon with the previous binary. If a service manager runs the daemon, stop the service instead, and start it again with the new binary after installing.

   ```sh
   nestweaver daemon --db /path/to/nestweaver.lbug stop
   ```

2. With the 12.2.9 binary, save a backup outside the database and publication directories, and keep that binary for rollback.

   ```sh
   nestweaver backup save /path/to/backup-before-12-3-0.nwsnap.zst --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

3. Install 12.3.0 and verify the version. The first command after installing replaces a 12.2.9 daemon that is still running. If a command waits right after `version mismatch — requesting graceful daemon restart`, the old daemon was not stopped or an editor or agent running an older `nestweaver mcp` is still open: close it, or stop its `nestweaver mcp` process, and the command finishes. Without that, the wait can last about eleven minutes and then fail. `nestweaver daemon --db /path/to/nestweaver.lbug stop --force` also ends the wait, at the cost of any write still in flight.

   ```sh
   npm install --global nestweaver@12.3.0
   nestweaver --version
   ```

4. Validate the instance config with the **new** binary, before the first command that starts a daemon.

   ```sh
   nestweaver config validate /path/to/instance.toml
   ```

   Running `config validate` with 12.2.9 is not a reliable check. 12.3.0 refuses two `[[repos]]` entries that name the same directory, even when one is spelled through `..`, `.`, a trailing slash or a symlink, and the 12.3.0 daemon also refuses to start, or to restart, with a negative or non-finite `[embedding]` weight. If you skip this step, every daemon-backed command exits 1 with a long error, because the daemon reuses the persisted `--config` path. Edit the file the error names and rerun any command. Do not follow a message's `--reset`: it discards the persisted configuration. `--config` must point at a regular file; process substitution and `/dev/stdin` are no longer read.

5. Force-index **every** repository once. This release requires it: until you do, `stale-check` exits 2 with `outdated_resolver`, `dead-code` refuses, and some rankings are disclosed as stale. A plain incremental index does nothing for a repository already at Git HEAD.

   ```sh
   nestweaver index --repo /path/to/repo --force --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   nestweaver stale-check --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

6. Check vaults. Vaults re-derive for Markdown derivation 5 (heading-path wikilink anchors, unique duplicate-heading slugs, no tags from wikilink text, and block ids inside code are no longer block references). Eligible vaults re-derive when the daemon starts. Refresh one that still reports that it needs refreshing.

   ```sh
   nestweaver brain status --db /path/to/nestweaver.lbug --config /path/to/instance.toml --json
   nestweaver brain refresh /path/to/vault --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

   After a vault is re-derived, a 12.2.9 binary can no longer refresh it. See [Rollback](#rollback).

7. Refresh the generated skill and rules. Plain `nestweaver setup` reports "already exists (not overwritten)" for existing files, so agents keep reading the old text. In each project, run the command below with the database your editors use. `--force` also rewrites the `--db` (and `--config`) of an existing NestWeaver MCP registration that names a different database, so pass the one you use. For a tool configured globally (for example Windsurf), run `nestweaver setup <tool> --force --db /path/to/nestweaver.lbug` instead.

   ```sh
   nestweaver setup --force --db /path/to/nestweaver.lbug
   ```

   `setup` only configures tools it detects. If your tools are not detected in a project, add `--all`.

8. Devin only: Devin reads `.devin/mcp_config.json`. The project-root `devin.json` was never read by Devin and can be deleted. `nestweaver setup devin` refuses when it detects neither a `.devin/` directory nor a `devin` binary on `PATH`, so run:

   ```sh
   nestweaver setup devin --all
   ```

9. Cluster ids are renumbered once (by size, then lowest member). Run `nestweaver clusters` once so `cluster <id>`, `hubs` and `bridges` use the new ids; an existing clusters sidecar keeps its old ids until you do.

   ```sh
   nestweaver clusters --db /path/to/nestweaver.lbug --config /path/to/instance.toml
   ```

10. Restart your editors and agents and check that the daemon runs the new version:

    ```sh
    nestweaver daemon --db /path/to/nestweaver.lbug status
    ```

    It should print `Version: 12.3.0 (client 12.3.0)`. If the version shown is older than the client (for example `Version: 12.2.9 (client 12.3.0)`), quit or update whatever launched the old one and run a daemon-backed command with the new binary, for example `nestweaver stale-check`, to move the daemon forward.

11. [Verify tool discovery and a known-symbol query](/integrations/verification/).

## What changes for server operators

An `[authz]` rule now withholds all vault content from restricted callers. This is a security fix: before 12.3.0, a restricted token could read every vault.

- Who is affected: the query token and unauthenticated callers on a server where any `[authz]` rule exists. The admin token, local socket and stdio use, and installs without `[authz]` rules are unchanged.
- What they lose: vault tools and their RPCs, and the vault and project listings, are refused. `brain_search` returns code symbols only, with no notes, tags, alias expansion or note totals. The health check withholds watcher detail. Responses carry `_meta.index_compatibility.vault_scope: "withheld"`.
- Per-vault grants do not exist yet. A restricted caller that needs vault content needs a separate server instance without `[authz]` rules. A hybrid client whose upstream token is restricted gets local vault results only.

## Rollback

To roll back, quit editors and agents that run `nestweaver mcp`, stop the 12.3.0 daemon with the 12.3.0 binary, then reinstall 12.2.9 **and** restore the pre-upgrade backup with it. `--force` is needed because the data directory already holds the upgraded database; it replaces that database with the backup. Never point the old binary at the upgraded database.

```sh
nestweaver daemon --db /path/to/nestweaver.lbug stop
npm install --global nestweaver@12.2.9
nestweaver backup restore /path/to/backup-before-12-3-0.nwsnap.zst --data-dir /path/to/data-dir --force
```

If you cannot restore the backup, expect this from a 12.2.9 binary on a database 12.3.0 has opened: the 12.2.9 binary meets a vault that 12.3.0 already re-derived. Its `brain refresh` and `brain add` can fail after doing their work with `Markdown derivation version 5 is newer than this reader`, and `brain status` keeps reporting vaults that need a full refresh. 12.2.9 also labels repositories at resolver generation 25 as `OLD-RESOLVER`. Keep the original source notes alongside your backup so restored vaults can still serve note bodies and links.

## Behaviour changes worth knowing

- `daemon stop`, `daemon restart` and the automatic replacement after an upgrade no longer hang while an editor or agent has an MCP session open. See [daemon shutdown](/concepts/daemon/#lifecycle). The hang you can still meet during this upgrade comes from the old 12.2.9 proxy, which is why step 1 comes first.
- `project_context` can report `truncated_by: "output_cap"`. See the [`project_context` reference](/mcp-tools/context/#project_context).
- `brain refresh --fail-on-skip` fails only for a real coverage loss. See [Brain Commands](/cli/brain/).
- MCP stdio clients must complete a valid `initialize` before `tools/list` or `tools/call`.

## Known issues

- An older client replaces a newer running daemon with its own version, because clients compare versions for inequality, not order. This is why step 1 asks you to update or remove anything that could launch the old binary, and step 10 checks the daemon version.
- A change to a file under a symlinked directory whose target is outside the vault stops the vault watcher with `watched note escapes vault`; `brain status` reports it. Restart `brain watch` after moving the target into the vault or removing the link. 12.2.9 behaves the same.
- On Linux, reaching the inotify watch limit while a watcher is running leaves newly created directories unwatched, with only a `notify error` warning in the log. Raise `fs.inotify.max_user_watches` and restart the watcher.
- Scripts that read a stale-resolver disclosure should not rely on it everywhere. `hubs`, `bridges`, `repo-map`, `ranking rank` and `summary --level hub` disclose it, `dead-code` and `affected-tests` refuse and `blast-radius` degrades; `context`, `symbol`, `clusters`, `cluster <id>`, `summary --level file`, `summary --level cluster` and the text output of `flow-trace` do not. Force-index before trusting their output.

[GitHub release notes](https://github.com/Kehl-io/nestweaver/releases/tag/v12.3.0)
