---
title: Indexing & Watch
description: Index your codebase into NestWeaver's knowledge graph and keep it updated with file watching.
sidebar:
  order: 2
---

Indexing is the first step to building your knowledge graph. NestWeaver parses source files across 32 languages, resolves cross-file references with confidence scoring, computes PageRank for symbol importance, and stores everything in a LadybugDB graph database. The `index` command auto-detects the repo root from `.git` and supports incremental re-indexing on subsequent runs — only changed files are re-parsed.

## Command reference

| Command       | Description                                             | Key Flags                                                                                                                          |
| ------------- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `index`       | Parse and index a repository                            | `--repo`, `--name`, `--db`, `--force`, `--with-trigrams`, `--with-git-activity`, `--config`, `--json`, `--fail-on-skip`, `--setup` |
| `watch`       | Live re-indexing via filesystem watcher                 | positional repo path, `--db`, `--instance`, `--config`, `--refresh-wiki-hours`, `--force`                                          |
| `watch-stop`  | Stop the daemon's active file watcher                   | `--db`                                                                                                                             |
| `list-repos`  | List all indexed repositories                           | `--instance`, `--json`, `--db`, `--config`                                                                                         |
| `remove-repo` | Remove a repo and all its data from the graph           | positional target, `--db`                                                                                                          |
| `prune-stale` | Remove repos/vaults whose source paths no longer exist  | `--db`, `--json`                                                                                                                   |
| `stale-check` | Compare each repo's indexed SHA and resolver generation | `--json`, `--db`, `--config`                                                                                                       |

## Indexing a repository

```bash
# Index the current directory (auto-detects .git)
nestweaver index

# Index a specific path with a custom name
nestweaver index --repo ./my-project --name my-project

# Full re-index, bypassing incremental detection
nestweaver index --repo ./my-project --force

# Index with git activity data for recency-based ranking
nestweaver index --repo ./my-project --with-git-activity --config ./instance.toml

# Index with trigram tables for faster regex search
nestweaver index --repo ./my-project --with-trigrams
```

Use `--name` to avoid basename collisions when multiple repos share generic names like "client" or "server". Without it, NestWeaver derives the name from the directory basename, which can clash.

`--with-git-activity` mines git history to write a recency sidecar that demotes dormant code at rank time. This is useful for large repos where recently active files should surface higher in query results.

`--with-trigrams` builds a trigram posting table that accelerates `regex-search`. The trigram index adds some time to the initial build but makes subsequent regex queries significantly faster.

## What indexing skips and discloses

Indexing reports what it could not read instead of failing silently or failing the whole run. `--json` lists each skip under `skipped_files` with a reason code, and `coverage_status` reads `"degraded"` whenever a skip is not a deliberate exclusion. `--fail-on-skip` exits 1 in that case, which is the gate to use in CI.

- **Unreadable files and directories.** An unreadable source in a language that cannot define an API contract is skipped and disclosed. An unreadable JavaScript, TypeScript, Java or Kotlin source fails the index instead, because it might be a route handler and skipping it would publish an incomplete contract set. An unreadable directory gets one disclosure, not one per file.
- **Files that vanish mid-scan**, for example during a checkout or rebase, are indexed as deletions.
- **Binary files** with a source extension (an MPEG transport stream named `.ts`) are skipped as one `binary` row.
- **Ignored files.** `.gitignore`, `.ignore` and `.git/info/exclude` are honoured, including for tracked files. The watcher reconciles edits to those files: newly hidden sources leave the graph and newly visible ones are indexed.
- **A malformed OpenAPI spec** is skipped and disclosed as degraded coverage rather than failing every index. Pathologically nested specs are refused quickly.
- **Unsafe roots.** System pseudo-filesystems such as `/proc`, `/sys` and `/dev`, and other system roots, are refused as repo or vault roots.

Indexing never runs programs from the repository it reads. Git is called with the repository's hooks, fsmonitor, credential helpers, filter, textconv and external-diff drivers, pager and askpass programs disabled, and Git metadata that points into another repository (a forged `commondir` or gitfile) is refused. Working-tree `status` and `diff` calls also pass `--ignore-submodules=dirty`, so a submodule's own filter programs never run; a submodule whose recorded commit moved still shows as changed. Submodule contents are not indexed.

Go files marked `//go:build ignore` (or the legacy `// +build ignore`) are left out of package resolution and build variants, as `go build` leaves them out.

## Upgrading to 12.4.6

[Back up with the previous binary before installing](/guides/release-12-4-6/#upgrade). Resolver generation advances to **33** and parsed cache to **26**. Storage format **53** and Markdown derivation **7** stay the same. Run `stale-check` with your usual database and config and force-index each repository reported as `outdated_resolver`, including indexes built with 12.4.5. Refresh any vault still flagged for refresh after startup. Upgrade read-only snapshot replicas before their origin or alongside it, before rebuilding the origin's indexes.

## Upgrading to 12.4.5

Storage format **53**, resolver generation **31**, parsed cache **25**, and Markdown derivation **7** match 12.4.4. Run `stale-check` with your usual database and config. An up-to-date 12.4.4 index can continue as-is. Force-index repositories reported as `outdated_resolver` and refresh vaults still flagged for refresh. See the [12.4.5 upgrade guide](/guides/release-12-4-5/) for backup, client and daemon checks, and rollback.

## Upgrading to 12.4.4

[Back up with the previous binary before installing](/guides/release-12-4-4/#upgrade). Resolver generation is **31**, parsed cache is **25**, and Markdown derivation is **7**. Storage format 53 is unchanged from 12.4.3. Force-index every repository reported as `outdated_resolver` by `stale-check`, preserving the usual database and config bindings. The daemon re-derives eligible vaults automatically. Refresh any vault that still needs it after startup. Upgrade read-only snapshot replicas before their origin and verify the client and daemon versions before trusting results. See the [12.4.4 guide](/guides/release-12-4-4/) for config validation and rollback.

## Upgrading to 12.4.2

Resolver generation is **29**, parsed cache is **23**, and Markdown derivation stays **6**. Storage format 53 is unchanged from 12.4.1, so there is no storage migration and no vault re-derive. Run `nestweaver stale-check` with your usual database and config and force-index each repository marked `OLD-RESOLVER` or listed under `resolver_stale_repos` in JSON. Upgrade read-only snapshot replicas before their origin. See the [12.4.2 guide](/guides/release-12-4-2/) for config validation and rollback.

## Upgrading to 12.4.1

[Quit MCP clients, stop the old daemon and back up with the previous binary before installing](/guides/release-12-4-1/#upgrade-an-existing-database). An existing format-49 database moves to storage format 53 at the first writable checkpoint. Resolver generation is **28**, parsed cache is **22**, and Markdown derivation is **6**.

Run `nestweaver stale-check` with your usual database and config. Force-index each repository marked `OLD-RESOLVER` or listed under `resolver_stale_repos` in JSON, including repositories indexed by 12.4.0. Refresh any vault that still needs it after startup. See the [12.4.1 guide](/guides/release-12-4-1/) for config validation and rollback.

## Upgrading to 12.2.5

Before running the new version against an existing database, [stop the old daemon and back up with the previous binary](/guides/release-12-2-5/#upgrade-an-existing-database). The new engine can migrate storage format 47 to 49; downgrading after migration requires that backup. Force re-index each repository once for resolver generation **21** and parsed cache version **15**, keeping your normal database and config bindings.

## Upgrading to 12.2.4

12.2.4 uses resolver generation **19**, parsed cache **13** and Markdown derivation
**3**. Compared with 12.2.3 (generation 17 / cache 11), Scala cached declarations
and PHP namespace/alias resolution changed. Force-index every repository, then
refresh each registered vault for encoded and absolute in-vault note links:

```sh
nestweaver index --repo /path/to/repo --db /path/to/nestweaver.lbug --force
nestweaver brain refresh /path/to/vault --db /path/to/nestweaver.lbug
nestweaver stale-check --db /path/to/nestweaver.lbug
```

Preserve the installation's `--config` binding as well. A plain incremental run
may keep old edges. See [12.2.4 release and upgrade](/guides/release-12-2-4/) and
[verify agent activation](/integrations/verification/). Earlier instructions below
remain historical upgrade guidance.

## Upgrading to 12.2.3

12.2.3 includes the release-hardening fixes since 12.2.2. The resolver generation
moves from 12 to **17**, and parsed cache from 8 to **11**. Existing graphs can
retain missing Go call edges even when their sources are unchanged. Rebuild each
repository once, then refresh each registered vault against the rebuilt graph:

```bash
nestweaver stale-check --db /path/to/nestweaver.lbug
nestweaver index --repo /path/to/my-project --db /path/to/nestweaver.lbug --force
nestweaver brain refresh /path/to/my-vault --db /path/to/nestweaver.lbug
```

Repeat the index for every repository and the refresh for every vault. Preserve
your usual `--config` binding too. A plain `index` at HEAD can leave the old
resolver generation unchanged. `stale-check` exits 2 for a mismatched generation;
`dead-code` refuses instead of returning results from stale edges.

This release repairs Go slice-range receiver ownership, factory-call receivers,
package-member recreation and if/switch/case binding lifetimes. See the
[12.2.3 release notes](/guides/release-12-2-3/) for the other fixes and upgrade checks.
New databases need no resolver migration. An incompatible LadybugDB storage
format requires the [publication rebuild procedure](https://github.com/Kehl-io/nestweaver/blob/main/docs/guide/publication-rebuild.md#storage-engine-upgrade-ladybugdb-021-rebuild-required), rather than only a forced index.

## Upgrading to 12.2.2

12.2.2 changes how calls and imports resolve (resolver generation 12, parsed cache 8) and how vault links are derived. After upgrading, run both steps once:

```bash
# Once per repository: a full re-index, not an incremental one
nestweaver index --repo ./my-project --db ./nestweaver.lbug --force

# Once per vault: re-derive notes and links
nestweaver brain refresh ./my-vault --db ./nestweaver.lbug
```

Until a repository is re-indexed, `stale-check` exits 2 for it, `dead-code` refuses, and `blast-radius` misses the new edges. The vault refresh is not automatic in this release, because the Markdown derivation version did not change; without it, `[[wikilink]]` values in frontmatter relationships and `[[Note#^id]]` block references keep their old, unresolved state.

## Upgrading: re-index with `--force`

Every graph records the resolver generation that built it, and compatibility is an exact match. When a release changes how calls and imports resolve, `nestweaver stale-check` reports the repo as `outdated_resolver` and exits 2, `dead-code` refuses, and rankings are marked stale. Re-index once per repo with `--force`:

```bash
nestweaver stale-check --db ./nestweaver.lbug
nestweaver index --repo ./my-project --db ./nestweaver.lbug --force
```

Use `--force` even if the repository is already at Git HEAD. An incremental index can leave its old generation in place. In 12.4.6 the resolver generation is 33. Every repository recorded at an earlier generation needs one forced re-index. Use the release-specific notes above for vault refresh instructions.

An index that is killed part-way is recorded as incomplete: `stale-check` reports the repo as `incomplete`, and the next `index` rebuilds it in full.

## Live re-indexing

```bash
# Watch for changes and re-index incrementally
nestweaver watch

# Watch a specific repo
nestweaver watch ./my-project
```

The watcher monitors for creates, modifies, and deletes of supported source files. Changes are debounced into 2-second windows, and each batch triggers an incremental re-index. This keeps the graph current as you code without manual re-runs. A watcher batch resolves against the whole repository the same way a full index does, so re-exports and type-aware member calls into unchanged files keep their edges; a file the batch cannot re-parse keeps its existing edges. Press Ctrl-C to stop cleanly.

The watcher runs inside the daemon. If a `watch` was killed without a clean shutdown, `nestweaver watch-stop` releases the watcher slot (it does not start a daemon), or `watch --force` replaces the old watcher. A watcher that cannot publish a batch is reported by `nestweaver brain status`.

## Managing indexed repos

```bash
# List all indexed repos
nestweaver list-repos --json

# Remove a repo by name, path, or UID
nestweaver remove-repo my-project

# Clean up repos whose directories were deleted or moved
nestweaver prune-stale
```

`remove-repo` accepts a repo name, remote URL, filesystem path, `file://` URL, or UID, including the exact `URL:` and UID lines `list-repos` prints. A name several repos share is ambiguous: the command exits 3 and lists them, so pass the UID. It cascade-deletes all symbols, files, services, and contracts belonging to that repo. On-disk files are not touched.

`prune-stale` scans every indexed repo and vault, checks whether its source path still exists on disk, and removes those whose path is not found. A path that cannot be checked (for example, an unreadable parent directory) is kept and reported as a warning. Run it after reorganizing or deleting project directories to keep the graph clean.
