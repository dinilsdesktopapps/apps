# ATAX / ATAVERSE Remote — Desktop Downloads

Public binary-only downloads portal for **ATAX Remote Desktop** and **ATAVERSE Remote Desktop** (macOS and Linux / CLI).

> This repository distributes compiled release archives, installers, and update manifests only. Application source code remains in private platform repositories.

## ATAX Remote

Existing ATAX Remote feeds remain unchanged.

### macOS
- Latest release metadata: [macos-latest.json](./macos-latest.json)
- Release assets: [GitHub Releases](https://github.com/dinilsdesktopapps/apps/releases)

### Linux / CLI
- Latest release metadata: [linux-latest.json](./linux-latest.json)
- Release assets: [GitHub Releases](https://github.com/dinilsdesktopapps/apps/releases)

## ATAVERSE Remote

ATAVERSE binaries are published from the private `ataverse-remote-macos` and `ataverse-remote-linux` repositories into this same public repository. ATAVERSE uses its own release tags and manifests so it cannot overwrite ATAX Remote's update feeds.

### macOS (Intel x86_64)
- Latest release metadata: [ataverse-macos-latest.json](./ataverse-macos-latest.json)
- Release assets: [GitHub Releases](https://github.com/dinilsdesktopapps/apps/releases)

### Linux / CLI (x86_64 / arm64)
- Latest release metadata: [ataverse-linux-latest.json](./ataverse-linux-latest.json)
- Release assets: [GitHub Releases](https://github.com/dinilsdesktopapps/apps/releases)

## Release manifest policy

| Product | Manifest | Release tag namespace |
|---|---|---|
| ATAX macOS | `macos-latest.json` | `macos-v*` |
| ATAX Linux | `linux-latest.json` | `linux-v*` |
| ATAVERSE macOS | `ataverse-macos-latest.json` | `ataverse-macos-v*` |
| ATAVERSE Linux | `ataverse-linux-latest.json` | `ataverse-linux-v*` |

Each manifest records version information, release/download URLs, publication time, and SHA-256 checksums. The manifests are updated only when their corresponding private source repository publishes a release.
