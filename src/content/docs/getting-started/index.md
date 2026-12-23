---
title: Installation
description: How to install NestWeaver — via npm, Cargo, pre-built binaries, or the macOS app.
sidebar:
  order: 1
---

Install the CLI, then [index a repository](/getting-started/quick-start/). If you want the picture first, read [what NestWeaver is](/getting-started/overview/) or the [Web UI tour](/web-ui/).

:::caution[Upgrading an existing database to 12.4.4]
Quit MCP clients, stop the old daemon with its existing binary, and save a backup with that binary before installing. Keep the backup outside the data directory. After upgrading all client paths, force-index repositories reported as resolver-stale (generation 31, parsed cache 25) and check vaults for Markdown derivation 7. Upgrade snapshot replicas before their origin. Storage format 53 is unchanged from 12.4.3, but a format-49 database (12.3.x or earlier) upgrades at the first writable checkpoint. See the [12.4.4 upgrade and rollback steps](/guides/release-12-4-4/).
:::

## npm (recommended)

The quickest way to get started. No Rust toolchain needed.

```bash
npm install --global nestweaver
nestweaver --version
# Expected: nestweaver X.Y.Z
```

The package is [nestweaver on npm](https://www.npmjs.com/package/nestweaver).

## Cargo

There is no published crates.io package. From a source checkout, fetch the pinned Ladybug sources and install the local crate:

```bash
eval "$(scripts/fetch-lbug-source.sh)"
cargo install --locked --path .
nestweaver --version
```

## Pre-built binaries

Download a pre-built binary for your platform from [GitHub Releases](https://github.com/Kehl-io/nestweaver/releases/latest). Binaries are available for:

- **Linux** — x86_64 and aarch64
- **macOS** — x86_64 and aarch64

Download the archive `nestweaver-<tag>-<target>.tar.gz` and its matching `.sha256` file for the release tag you selected, verify it, then extract it into its own directory and link the binary onto your `PATH`:

```bash
ARCHIVE="nestweaver-<tag>-<target>.tar.gz"
shasum -a 256 -c "$ARCHIVE.sha256"
INSTALL_DIR="/opt/nestweaver-<tag>"
sudo mkdir -p "$INSTALL_DIR"
sudo tar -xzf "$ARCHIVE" -C "$INSTALL_DIR"
sudo ln -sfn "$INSTALL_DIR/nestweaver" /usr/local/bin/nestweaver
nestweaver --version
```

Keep the extracted directory intact. Linux archives include a `lib/` directory with the C++ runtime the database engine needs, so copying only the `nestweaver` binary leaves that runtime behind. Linux archives need glibc 2.35 or newer (Ubuntu 22.04, Debian 12); check with `ldd --version` and build from source on older systems.

## macOS app

Build **NestWeaver.app** from source (it bundles Metal-accelerated embeddings and the web UI):

```bash
eval "$(scripts/fetch-lbug-source.sh)"
bash app/build.sh
open target/release/NestWeaver.app
```

Run these from the repository root. `app/build.sh` calls `cargo build` and does not fetch Ladybug itself. Without `LBUG_SOURCE_DIR` from `scripts/fetch-lbug-source.sh`, that Cargo build cannot compile the pinned database crate. The script writes the bundle to `target/release/NestWeaver.app` at the repo root. `cd app` first makes `open target/release/NestWeaver.app` look in the wrong directory.

The `.app` bundle includes a menubar status icon, Metal GPU acceleration for faster embeddings, automatic daemon lifecycle, a web UI on port 9377, and crash recovery.

## Verify installation

Confirm NestWeaver is installed and working:

```bash
nestweaver --version
# Expected: nestweaver X.Y.Z
```

Run `nestweaver --help` to see the full command list. `--json` is per command, not a global flag.

## Next steps

Head to the [Quick Start](/getting-started/quick-start/) to index your first codebase and configure your AI tools.
