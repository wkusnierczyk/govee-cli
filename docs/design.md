# `govee-cli` — Design Document

`govee-cli` is a command-line interface for controlling Govee smart lighting devices. It is a thin
binary crate wrapping the `govee` library — it owns no protocol logic, no device state, and no
backend selection strategy. All of that lives in `govee`.




## Table of Contents

- [1. Goals](#1-goals)
- [2. Command structure](#2-command-structure)
  - [2.1 `govee devices`](#21-govee-devices)
  - [2.2 `govee light`](#22-govee-light)
  - [2.3 `govee scene`](#23-govee-scene)
  - [2.4 `govee run`](#24-govee-run)
  - [2.5 `govee backend`](#25-govee-backend)
  - [2.6 `govee config`](#26-govee-config)
- [3. Output format](#3-output-format)
- [4. Configuration](#4-configuration)
- [5. Design discussions](#5-design-discussions)
  - [5.1 Binary name: `govee` vs `govee-cli`](#51-binary-name-govee-vs-govee-cli)
  - [5.2 `--name` vs positional argument](#52-name-vs-positional-argument)
  - [5.3 Workflow `run` path vs `--workflow`](#53-workflow-run-path-vs-workflow)
  - [5.4 Output: tables vs plain text](#54-output-tables-vs-plain-text)
- [6. Dependencies](#6-dependencies)
- [7. Distribution](#7-distribution)

---

## 1. Goals
<sub>[↑ TOC](#table-of-contents) · [2. Command structure →](#2-command-structure)</sub>


- Full access to all `govee` library functionality from a shell
- Human-friendly output by default: names not MACs, readable state, colour-coded tables
- Machine-friendly output via `--json` for scripting and `jq` pipelines
- YAML workflow execution via `govee run` (stub in v1, real engine later)
- Single statically linked binary, installable via `cargo install govee-cli`

---

## 2. Command structure
<sub>[↑ TOC](#table-of-contents) · [← 1. Goals](#1-goals) · [2.1 `govee devices` →](#21-govee-devices)</sub>


```
govee [OPTIONS] <COMMAND>

Global options:
  --config <PATH>              Override config file path
  --backend <auto|cloud|local> Override backend selection for this invocation
  --json                       Output as newline-delimited JSON
  -v, --verbose                Increase log verbosity (repeatable)
  -h, --help
  -V, --version

Commands:
  devices    List and inspect devices
  light      Control individual devices or groups
  scene      List and apply scenes
  run        Execute a YAML workflow
  backend    Inspect backend status and trigger rediscovery
  config     Show resolved configuration (merged file + env + flags)
```

### 2.1 `govee devices`
<sub>[↑ TOC](#table-of-contents) · [← 2. Command structure](#2-command-structure) · [2.2 `govee light` →](#22-govee-light)</sub>


```
govee devices list
govee devices state --name <NAME>
```

`list` prints a table: name, model, backend, on/off, brightness, colour swatch (hex).
`state` prints full state for one named device including stale flag.

### 2.2 `govee light`
<sub>[↑ TOC](#table-of-contents) · [← 2.1 `govee devices`](#21-govee-devices) · [2.3 `govee scene` →](#23-govee-scene)</sub>


```
govee light on  --name <NAME|GROUP|all>
govee light off --name <NAME|GROUP|all>
govee light set --name <NAME|GROUP|all>
               [--brightness <0-100>]
               [--color <RRGGBB>]
               [--color-temp <KELVIN>]
```

`--name` accepts a device name, alias, group name, or the literal `all`.
`set` applies only the flags provided — omitted properties are left unchanged on the device.
`--color` and `--color-temp` are mutually exclusive.

### 2.3 `govee scene`
<sub>[↑ TOC](#table-of-contents) · [← 2.2 `govee light`](#22-govee-light) · [2.4 `govee run` →](#24-govee-run)</sub>


```
govee scene list
govee scene apply --scene <NAME> [--name <NAME|GROUP|all>]
```

`list` prints all scenes (built-in and user-defined) with their colour and brightness.
`apply` without `--name` targets all devices.

### 2.4 `govee run`
<sub>[↑ TOC](#table-of-contents) · [← 2.3 `govee scene`](#23-govee-scene) · [2.5 `govee backend` →](#25-govee-backend)</sub>


```
govee run <PATH>
          [--dry-run]
```

Executes a YAML workflow file via `govee::run_workflow()`. In v1 this exits with a clear
not-yet-implemented message. `--dry-run` parses and validates without executing — available from
v1 as a no-op that at least confirms the file is valid YAML.

### 2.5 `govee backend`
<sub>[↑ TOC](#table-of-contents) · [← 2.4 `govee run`](#24-govee-run) · [2.6 `govee config` →](#26-govee-config)</sub>


```
govee backend status
govee backend rediscover
```

`status` prints which backend (cloud/local) is active per device and UDP port availability.
`rediscover` triggers a fresh LAN discovery scan and updates the registry.

### 2.6 `govee config`
<sub>[↑ TOC](#table-of-contents) · [← 2.5 `govee backend`](#25-govee-backend) · [3. Output format →](#3-output-format)</sub>


```
govee config show
```

Prints the resolved configuration: file path used, effective values after env var and flag
overrides, and which keys came from which source. Useful for debugging.

---

## 3. Output format
<sub>[↑ TOC](#table-of-contents) · [← 2.6 `govee config`](#26-govee-config) · [4. Configuration →](#4-configuration)</sub>


**Human mode (default):** tables for lists, key-value for single items. Colour is shown as a hex
swatch if the terminal supports it. Backend is shown as `cloud` or `local`.

**JSON mode (`--json`):** newline-delimited JSON, one object per device or result. Field names
match the `govee` library types exactly, making the output stable and predictable for scripting.
Error objects have the shape `{"error": "<message>", "code": "<kind>"}`.

**Errors:** always written to stderr. Exit codes:

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | User error (device not found, bad arguments, missing config) |
| 2 | Backend error (network failure, rate limit, discovery timeout) |

---

## 4. Configuration
<sub>[↑ TOC](#table-of-contents) · [← 3. Output format](#3-output-format) · [5. Design discussions →](#5-design-discussions)</sub>


`govee-cli` reads `~/.config/govee/config.toml` — the same file as the `govee` library. CLI flags
layer on top with highest priority. Priority order, lowest to highest:

1. Config file (`~/.config/govee/config.toml`)
2. Environment variables (`GOVEE_API_KEY`, `GOVEE_BACKEND`)
3. CLI flags (`--backend`, `--config`)

The `--config` flag can redirect to a different file entirely, useful for testing or multiple
device sets.

---

## 5. Design discussions
<sub>[↑ TOC](#table-of-contents) · [← 4. Configuration](#4-configuration) · [5.1 Binary name: `govee` vs `govee-cli` →](#51-binary-name-govee-vs-govee-cli)</sub>


### 5.1 Binary name: `govee` vs `govee-cli`
<sub>[↑ TOC](#table-of-contents) · [← 5. Design discussions](#5-design-discussions) · [5.2 `--name` vs positional argument →](#52-name-vs-positional-argument)</sub>


The crate is named `govee-cli` (to avoid collision on crates.io, where `govee` is the library).
The installed binary is named `govee`. This follows the same pattern as `ripgrep` (crate) / `rg`
(binary) and is specified in `Cargo.toml` via `[[bin]] name = "govee"`.

### 5.2 `--name` vs positional argument
<sub>[↑ TOC](#table-of-contents) · [← 5.1 Binary name: `govee` vs `govee-cli`](#51-binary-name-govee-vs-govee-cli) · [5.3 Workflow `run` path vs `--workflow` →](#53-workflow-run-path-vs-workflow)</sub>


Positional arguments are terser but ambiguous when names contain spaces. `--name` is explicit and
consistent across all subcommands. Power users can alias `govee light on --name bedroom` to a
shell function.

### 5.3 Workflow `run` path vs `--workflow`
<sub>[↑ TOC](#table-of-contents) · [← 5.2 `--name` vs positional argument](#52-name-vs-positional-argument) · [5.4 Output: tables vs plain text →](#54-output-tables-vs-plain-text)</sub>


`govee run <PATH>` (positional) rather than `govee run --workflow <PATH>` because the path is the
only required argument and positional is more natural for file-taking commands (`cat`, `less`,
`vim`). The `--dry-run` flag is the only modifier.

### 5.4 Output: tables vs plain text
<sub>[↑ TOC](#table-of-contents) · [← 5.3 Workflow `run` path vs `--workflow`](#53-workflow-run-path-vs-workflow) · [6. Dependencies →](#6-dependencies)</sub>


`comfy-table` gives well-aligned tables that degrade gracefully on narrow terminals. Plain text
output (one item per line) is available by combining `--json` with `jq`. There is no separate
`--plain` flag — the two modes (human table / JSON) cover the use cases.

---

## 6. Dependencies
<sub>[↑ TOC](#table-of-contents) · [← 5.4 Output: tables vs plain text](#54-output-tables-vs-plain-text) · [7. Distribution →](#7-distribution)</sub>


| Crate | Role |
|---|---|
| `govee` | All device control logic |
| `clap` | Argument parsing (`features = ["derive", "env"]`) |
| `tokio` | Async runtime |
| `anyhow` | Error reporting at binary boundary |
| `serde_json` | JSON output mode |
| `tracing-subscriber` | Log output to stderr |
| `comfy-table` | Human-readable table formatting |

---

## 7. Distribution
<sub>[↑ TOC](#table-of-contents) · [← 6. Dependencies](#6-dependencies)</sub>


Published to crates.io as `govee-cli`. Binary name: `govee`. GitHub releases provide pre-built
binaries for Linux x86_64, Linux aarch64, and macOS arm64, built with `cargo zigbuild` for broad
glibc compatibility on Linux. Installation options:

```
cargo install govee-cli          # from crates.io
brew install wkusnierczyk/tap/govee  # Homebrew tap (future)
```
