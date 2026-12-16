---
title: "Environment Variables"
description: "Every environment variable nanosb and the SDKs read"
order: 6
---

## Installer (`install.sh`)

| Variable | Default | Description |
|---|---|---|
| `NANOSB_HOME` | `~/.nanosandbox` | Where everything is installed (`bin/`, `libs/`, `guest-bin/`). `NANOSANDBOX_HOME` is still accepted as an alias; when both are set, `NANOSB_HOME` wins. |
| `NANOSB_VERSION` | `latest` | CLI version to install (a tag without the `v`). |
| `DEPS_VERSION` | `latest` | Runtime-deps version (libkrunfw + gvproxy). |
| `NANOSB_BINARY` | *(none)* | Local `nanosb` binary to install instead of downloading. |
| `NANOSB_EXEC_AGENT` | *(none)* | Local `exec-agent` binary to install instead of downloading. |

`uninstall.sh` reads `NANOSB_HOME` (or `NANOSANDBOX_HOME`) the same way, plus
`KEEP_DEPS=1` (keep libkrunfw and gvproxy) and `PURGE_DATA=1` (remove the data
in `NANOSB_HOME` without asking; the desktop app's `desktop/` folder is kept).
Set a variable for `bash`, not for `curl`:

```bash
curl -fsSL https://github.com/nanosandboxai/nanosandbox/releases/latest/download/install.sh | NANOSB_HOME=/opt/nanosandbox bash
```

> Before 0.4.0 the scripts read only `NANOSANDBOX_HOME`. A custom-home install
> made that way is where the runtime does not look: set `NANOSB_HOME` to that
> folder, or install again.

## Desktop installer (`install-desktop.sh`)

| Variable | Default | Description |
|---|---|---|
| `NANOSB_VERSION` | latest release | App version to install, with or without a leading `v`. |
| `NANOSB_DESKTOP_APPS_DIR` | `/Applications`, else `~/Applications` | macOS: folder to install `Nanosandbox.app` into. |
| `NANOSB_DESKTOP_FORMAT` | `appimage` | Linux: `appimage` or `deb`. |

`uninstall-desktop.sh` reads `NANOSB_HOME` (or `NANOSANDBOX_HOME`) and
`PURGE_DESKTOP_DATA` (`1` removes the app's own data in
`$NANOSB_HOME/desktop`, `0` keeps it, without asking). See
[Installation](../getting-started/installation.md#cli-and-desktop-app-side-by-side).

## Desktop app

| Variable | Default | Purpose |
| --- | --- | --- |
| `NANOSB_UPDATE_URL` | the `desktop-stable` release's `latest.json` | Where the app looks for updates (a test manifest). Release builds accept `https://` only, and every download is still checked against the update key built into the app. |

## Runtime and CLI

| Variable | Default | Description |
|---|---|---|
| `NANOSB_HOME` | `~/.nanosandbox` | Runtime state and install root. |
| `NANOSB_LOG` | `warn` | File log level: `debug`, `info`, `trace`, `warn`, or `error`. `--verbose` enables debug on stderr. |
| `NANOSB_BINARY_PATH` | current executable | `nanosb` binary used to spawn the supervisor. |
| `NANOSB_REGISTRY_PATH` | `~/.nanosandbox/registries` | Agents/registry directory; falls back to a sibling `../registries`. |
| `NANOSB_GUEST_BIN_DIR` | `$NANOSB_HOME/guest-bin` | Directory holding the guest `exec-agent`. |
| `NANOSB_RUNTIME_DIR` | *(unset)* | One runtime installation's own folder, with `bin/`, `libs/` and `guest-bin/`. See [Runtime folder](#runtime-folder-nanosb_runtime_dir). |
| `NANOSB_BOOT_ENV` | *(internal)* | JSON boot-env payload set by the deploy planner; do not set. |

### Runtime folder (`NANOSB_RUNTIME_DIR`)

`NANOSB_RUNTIME_DIR` names a folder that holds a complete runtime:
`bin/gvproxy`, `libs/libkrunfw*` with the `libkrunfw.docker-netfilter` marker,
and `guest-bin/exec-agent`. When it is set to an existing absolute folder, the
runtime helper, every sandbox supervisor and `nanosb doctor` take gvproxy,
libkrunfw, the guest exec agent and the netfilter marker **only** from it:
gvproxy is not looked up on `PATH`, libkrunfw is loaded from `<dir>/libs`, and
the exec agent comes from `<dir>/guest-bin` unless `NANOSB_GUEST_BIN_DIR` is
set. Supervisors inherit it from the process that starts them.

When it is unset, the earlier lookups apply (`NANOSB_HOME`, `PATH` and the
system folders). The desktop app sets it to its own runtime folder for its
helper, so it never uses the CLI's files. The `nanosb` CLI, the cloud node
agent and the containerd shim leave it unset; you do not need to set it.

## Admission control

| Variable | Default | Description |
|---|---|---|
| `NANOSB_ADMISSION` | `on` | Set to `off` to disable admission control. |
| `NANOSB_MAX_VMS` | `2 × CPU count` | Maximum concurrent sandboxes. |
| `NANOSB_MEMORY_BUDGET_MB` | `80%` of host RAM | Total memory budget (MiB). |
| `NANOSB_CPU_BUDGET` | `2 × CPU count` | Total vCPU budget. |
| `NANOSB_DISK_BUDGET_MB` | `2048` | Minimum free disk (MiB) required to start a sandbox. |
| `NANOSB_SANDBOX_DISK_MB` | `0` (unlimited) | Default per-sandbox disk cap (MiB). |

See [Resource Management](../architecture/resource-management.md) for the full
admission model.

## SDK runtime provisioning

| Variable | Default | Description |
|---|---|---|
| `NANOSB_RUNTIME_BIN` | *(discovered)* | Path to an existing `nanosb-runtime` helper; skips discovery/download. |
| `NANOSB_HOME` | `~/.nanosandbox` | Runtime bundle install root. |
| `NANOSB_VERSION` | SDK release version | Runtime version to download. |
| `NANOSB_RUNTIME_URL` | GitHub release base URL | Override the release base URL (internal mirror). |
| `NANOSB_RUNTIME_SHA256` | *(none)* | Expected bundle sha256; when set, a mismatch aborts the install. |
| `NANOSB_OFFLINE` | `0` | Set to `1` to never download; fail if the runtime is absent. |
| `NANOSB_PROVISIONER` | *(packaged copy)* | Path to an explicit `ensure-runtime.sh` provisioner. |
| `NANOSB_VERIFY_COSIGN` | `0` | Set to `1` to verify the cosign signature when `cosign` is installed. |

See [SDK Runtime](../sdk/runtime.md) for the provisioning flow.

## Skills registry

| Variable | Default | Description |
|---|---|---|
| `NANOSB_SKILLS_PUBLIC_CATALOG_URL` | `https://openskills.space/api/skills` | Public skills catalog. |
| `NANOSB_SKILLS_LOCAL_CATALOG_URL` | nanosandbox-ai `skills-local.json` | Local skills catalog source. |
| `NANOSB_LOCAL_SKILLS_RAW_BASE_URL` | `https://raw.githubusercontent.com/nanosandboxai/nanosandbox/main/registries` | Raw base URL for local skill files. |
| `NANOSB_SKILLS_HTTP_TIMEOUT_SECS` | `10` | Skills catalog HTTP timeout. |

## Notes

- `NANOSB_HOME` is both the install root and the runtime state root (default
  `~/.nanosandbox`). `NANOSANDBOX_HOME` is only an alias the install scripts
  still accept.
- Provider API keys (for example `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`) are
  passed as sandbox environment variables, not read by nanosb itself. See
  [Agents Overview](../agents/overview.md).
