# ATAX Remote — Desktop Downloads

Public binary-only downloads portal for **ATAX Remote Desktop** (macOS Universal and Linux / CLI).

> **Note:** This repository distributes compiled release archives, installers, and update manifests only. The application source code is maintained in private repositories.

## macOS (Universal: Apple Silicon `arm64` + Intel `x86_64`)

1. Check [`macos-latest.json`](./macos-latest.json) or visit the [GitHub Releases](https://github.com/dinilsdesktopapps/apps/releases) page to download the latest macOS release archive (`ATAX-Remote-macOS-universal.zip` or `.dmg`).
2. Verify the SHA-256 checksum against the `sha256` field in `macos-latest.json`:
   ```bash
   shasum -a 256 ATAX-Remote-macOS-universal.zip
   ```
3. Unzip the archive and drag `ATAX Remote.app` into `/Applications`, then launch **ATAX Remote** to pair your Mac from the menu bar.

## Linux / CLI (`x86_64` / `arm64`)

1. Check [`linux-latest.json`](./linux-latest.json) or visit the [GitHub Releases](https://github.com/dinilsdesktopapps/apps/releases) page to download `atax-remote-linux.tar.gz` or `install-atax-remote.sh`.
2. Verify the SHA-256 checksum against the `sha256` field in `linux-latest.json`:
   ```bash
   sha256sum atax-remote-linux.tar.gz
   ```
3. Extract and run the installer:
   ```bash
   tar -xzf atax-remote-linux.tar.gz
   ./install-atax-remote.sh
   ```

## Release Manifests

- **macOS**: [`macos-latest.json`](./macos-latest.json) (`version`, `versionCode`, `releaseTag`, `downloadUrl`, `sha256`, `releaseNotes`, `publishedAt`, `arch`)
- **Linux / CLI**: [`linux-latest.json`](./linux-latest.json) (`version`, `versionCode`, `releaseTag`, `downloadUrl`, `sha256`, `releaseNotes`, `publishedAt`, `arch`)
