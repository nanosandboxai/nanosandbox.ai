---
title: "Installation"
description: "Install the nanosb CLI, the desktop app, or both side by side"
order: 1
---

## Install on macOS or Linux

The fastest way to install the `nanosb` CLI on macOS or Linux is with the official shell installer:

```bash
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install.sh | bash
```

The script detects your platform, downloads the release files, codesigns `nanosb` on macOS (with the hypervisor entitlement), and puts `nanosb` on your `PATH`.

### What Gets Installed

Everything goes under `$NANOSB_HOME` (default `~/.nanosandbox`):

| Component | Path | Description |
| --- | --- | --- |
| **nanosb** | `bin/nanosb` | CLI and TUI for creating and running microVM sandboxes (libkrun is built in) |
| **nanosb-runtime** | `bin/nanosb-runtime` | Runtime helper used by the SDKs |
| **gvproxy** | `bin/gvproxy` | User-space networking proxy (full outbound networking, port forwarding) |
| **libkrunfw** | `libs/` | Guest kernel firmware the microVMs boot |
| **exec-agent** | `guest-bin/exec-agent` | Agent that runs inside each sandbox and carries terminals and commands |

The installer also links `nanosb` and `gvproxy` into `/usr/local/bin` (this asks for your `sudo` password and is skipped without it), and adds `$NANOSB_HOME/bin` to `PATH` in your shell's startup file when it is not on `PATH` yet.

To install somewhere else, set `NANOSB_HOME` for the script (`NANOSANDBOX_HOME` still works as an alias; when both are set, `NANOSB_HOME` wins). Use the same `NANOSB_HOME` when you run `nanosb`:

```bash
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install.sh | NANOSB_HOME=/opt/nanosandbox bash
```

See [Environment Variables](../cli/environment.md#installer-installsh) for every installer variable.

### Verify the Installation

After installing, confirm the CLI is working:

```bash
nanosb --version
nanosb doctor
```

[`nanosb doctor`](../troubleshooting/doctor-command.md) checks this computer and the runtime files, and tells you how to fix anything missing.

## Install the Desktop App

[Nanosandbox Desktop](../desktop/index.md) has its own installer:

```bash
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install-desktop.sh | bash
```

It checks the download against the release's checksums and installs without `sudo`:

- **macOS (Apple Silicon):** `Nanosandbox.app` goes to `/Applications`, or to `~/Applications` when you cannot write to `/Applications`. A download with `curl` is not quarantined, so the app opens with no Gatekeeper prompt.
- **Linux (x86_64):** an AppImage, with the `nanosandbox-desktop` command in `~/.local/bin` and a menu entry. To install the `.deb` instead, run the installer with `NANOSB_DESKTOP_FORMAT=deb` (it runs `sudo apt-get install` and says so first).

You can also download the `.dmg`, `.deb` or `.AppImage` from the [latest release](https://github.com/nanosandboxai/nanosandbox/releases/latest). The app bundles its own runtime, so it needs no other install step. See [Nanosandbox Desktop](../desktop/index.md#install) for the details.

## CLI and Desktop App Side by Side

The `nanosb` CLI (with its TUI) and the desktop app are **separate installations**. You can install either one or both; each is installed, updated and removed without touching the other's files, and they share your data.

| | CLI and TUI | Desktop app |
| --- | --- | --- |
| Installed by | `install.sh` | `install-desktop.sh`, or the `.dmg` / `.deb` / `.AppImage` |
| Runtime files | `$NANOSB_HOME/bin`, `libs`, `guest-bin` | `$NANOSB_HOME/desktop/runtime/<version>/`, one folder per app version, copied from the app on first launch |
| Runtime helper socket | none (`nanosb` supervises its own sandboxes) | `$NANOSB_HOME/desktop/helper.sock` |
| Removed by | `uninstall.sh` | `uninstall-desktop.sh` |

`$NANOSB_HOME` defaults to `~/.nanosandbox`. Neither installation overwrites the other's runtime: the desktop installer writes nothing under `$NANOSB_HOME`, and the app only ever writes and runs the files in its own `desktop/` folder.

Both use the same **sandboxes, images and volumes**, so a sandbox started from the TUI shows up in the app and the other way round.

> Sharing data safely needs both installations at **0.4.0 or later** (older runtimes do not lock the shared image cache). `nanosb doctor` and the app's startup screen warn when one of them is older; update it by running its installer again.

### Uninstalling One of Them

Each uninstaller leaves the other installation alone:

```bash
# CLI and TUI: removes nanosb, libkrunfw and gvproxy
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/uninstall.sh | bash

# Desktop app: removes the app; sandboxes, images and the CLI are kept
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/uninstall-desktop.sh | bash
```

- `uninstall.sh` (`KEEP_DEPS=1` keeps libkrunfw and gvproxy) then asks whether to remove the data in `$NANOSB_HOME` as well (`PURGE_DATA=1` says yes without asking). That data includes the sandboxes and images the desktop app also uses; the app's own folder, `$NANOSB_HOME/desktop`, is always kept.
- `uninstall-desktop.sh` keeps the CLI's files and the shared sandboxes, images and volumes. With `PURGE_DESKTOP_DATA=1` (or *yes* at its prompt) it also removes the app's own data in `$NANOSB_HOME/desktop`: its runtime copy, settings and saved keys.

## Platform Support

Nanosandbox supports macOS Apple Silicon and Linux hosts. See [System Requirements](./system-requirements.md) for full platform details.
