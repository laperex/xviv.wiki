# project.toml Reference

All `xviv` commands read `project.toml` from the current directory, or from the path passed via `--config`.

A full example:

```toml
[vivado]
path        = "/opt/Xilinx/Vivado/2024.1"
max_threads = 20
mode        = "batch"

[fpga]
part        = "xc7z020clg400-1"
board_part  = "tul.com.tw:pynq-z2:part0:1.0"
board_repo  = "/path/to/vivado-boards/new/board_files"

[build]
dir         = "build"
ip_repo     = "build/ip"
bd_dir      = "build/bd"
wrapper_dir = "srcs/rtl"

[sources]
rtl = [
    "srcs/rtl/**/*.sv",
    "srcs/rtl/**/*.v",
]
sim = [
    "srcs/rtl/**/*.sv",
    "srcs/sim/**/*.sv",
]

[[synthesis]]
top     = "my_top"
hooks   = "scripts/synth/my_top.tcl"
constrs = [
    "srcs/constrs/**/*.xdc",
]

[[ip]]
name    = "my_ip"
vendor  = "user.org"
library = "user"
version = "1.0"
top     = "my_ip"
hooks   = "scripts/ip/my_ip_1.0.tcl"

[[bd]]
name  = "my_bd"
hooks = "scripts/bd/my_bd_1.0.tcl"
```

---

## `[vivado]`

| Key | Default | Description |
|---|---|---|
| `path` | `/opt/Xilinx/Vivado/2024.1` | Vivado installation root |
| `max_threads` | `8` | `general.maxThreads` Vivado parameter |
| `mode` | `batch` | `batch` for scripted runs, `tcl` for interactive |

---

## `[fpga]`

| Key | Required | Description |
|---|---|---|
| `part` | yes | FPGA part string e.g. `xc7z020clg400-1` |
| `board_part` | no | Board part string for board presets |
| `board_repo` | no | Path to custom board files directory |

`board_part` and `board_repo` can be omitted entirely if you are not using a board preset.

---

## `[build]`

| Key | Default | Description |
|---|---|---|
| `dir` | `build` | Root build output directory |
| `ip_repo` | `build/ip` | Where packaged IPs are stored |
| `bd_dir` | `build/bd` | Where Block Design outputs land |
| `wrapper_dir` | `srcs/rtl` | Where `generate-bd` copies the BD wrapper |

---

## `[sources]`

| Key | Description |
|---|---|
| `rtl` | Glob list of RTL sources added to synthesis and IP edit projects |
| `sim` | Glob list of sources compiled by `xvlog` for simulation |

Patterns are relative to the project root and support `**` recursive globbing.

---

## `[[ip]]`

One block per IP core. Multiple `[[ip]]` blocks are supported.

| Key | Default | Description |
|---|---|---|
| `name` | required | IP name |
| `vendor` | `user.org` | IP vendor string |
| `library` | `user` | IP library string |
| `version` | `1.0` | IP version string |
| `top` | same as `name` | Top-level HDL module name |
| `hooks` | `scripts/ip/<name>_<version>.tcl` | Path to the hook TCL file |

---

## `[[bd]]`

One block per Block Design. Multiple `[[bd]]` blocks are supported.

| Key | Default | Description |
|---|---|---|
| `name` | required | Block Design name |
| `hooks` | `scripts/bd/<name>_<version>.tcl` | Path to the hook TCL file |

---

## `[[synthesis]]`

One block per synthesis target. Multiple `[[synthesis]]` blocks are supported.

| Key | Description |
|---|---|
| `top` | Top module name |
| `hooks` | Path to the synthesis hook TCL file |
| `constrs` | Glob list of XDC constraint files for this target |