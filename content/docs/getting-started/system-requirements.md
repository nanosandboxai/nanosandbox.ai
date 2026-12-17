---
title: "System Requirements"
description: "Platform requirements and prerequisites"
order: 3
---

## Platform Support

| Platform                    | Hypervisor        | Status             |
| --------------------------- | ----------------- | ------------------ |
| macOS Apple Silicon (arm64) | HVF               | **Stable**         |
| Linux (x86_64 / arm64)     | KVM               | **Supported** (x86_64 live-verified; arm64 built) |

## macOS Requirements

### Hardware

- Apple Silicon Mac (M1 or later). Intel Macs are not supported.

### Software

- macOS 11 (Big Sur) or later
- Xcode Command Line Tools (for codesigning)

### Runtime Dependencies

Install libkrun via Homebrew:

```bash
brew tap slp/krun
brew install libkrun
```

The [installer script](./installation.md) handles this dependency automatically.

### Source Build Dependencies

If building from source, you also need:

- Rust 1.70 or later (install via [rustup](https://rustup.rs))

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Linux Requirements

Linux support targets KVM-based virtualization. Requirements:

- Linux kernel 5.10+ with KVM enabled
- x86_64 (live-verified) or arm64 architecture
- libkrun built for your distribution

Linux binaries are published with every release. See the [releases page](https://github.com/nanosandboxai/nanosandbox/releases) for the current version.

## Environment Variables

The following environment variables can be used to configure installation and runtime behavior:

| Variable           | Description                                          | Default           |
| ------------------ | ---------------------------------------------------- | ----------------- |
| `NANOSB_VERSION`   | Pin a specific CLI version for the installer script  | `latest`          |
| `NANOSB_HOME`      | Install root (binaries in `bin/`) and runtime state   | `~/.nanosandbox`  |

See [Environment Variables](../cli/environment.md) for the full list, including
`DEPS_VERSION`, `NANOSB_BINARY`, and `NANOSB_EXEC_AGENT`.

### Examples

Install a specific version:

```bash
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install.sh | NANOSB_VERSION=0.3.0 bash
```

Install to a custom directory:

```bash
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install.sh | NANOSB_HOME=/opt/nanosandbox bash
```
