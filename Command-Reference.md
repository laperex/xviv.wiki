# Command Reference

All commands read `project.toml` from the current directory unless `--config` is specified.

---

## Global Options

| Option | Default | Description |
|---|---|---|
| `--config` / `-c` | `project.toml` | Path to the project configuration file |
| `--log-file` | `build/xviv/xviv.log` | Append debug log to file |

---

## IP

### `ip-config`

Generate a starter hook file for an IP. Does nothing if the file already exists.

```bash
xviv ip-config --ip <name>
```

### `create-ip`

Package the IP from scratch using the hook file.

```bash
xviv create-ip --ip <name>
```

### `edit-ip`

Open the existing packaged IP in the Vivado GUI.

```bash
xviv edit-ip --ip <name>
```

---

## Block Design

### `bd-config`

Generate a starter hook file for a Block Design. Does nothing if the file already exists.

```bash
xviv bd-config --bd <name>
```

### `create-bd`

Create the Block Design using the hook file.

```bash
xviv create-bd --bd <name>
```

### `edit-bd`

Open an existing Block Design in the Vivado GUI.

```bash
xviv edit-bd --bd <name>
```

### `generate-bd`

Generate BD output products and copy the wrapper to `wrapper_dir`.

```bash
xviv generate-bd --bd <name>
```

---

## Synthesis & Implementation

### `synth-config`

Generate a starter hook file for synthesis. Does nothing if the file already exists.

```bash
xviv synth-config --top <module>
```

### `synthesis`

Run the full implementation flow: synth -> place -> route -> bitstream -> XSA.

```bash
xviv synthesis --top <module>
```

### `open-dcp`

Open a checkpoint in the Vivado GUI.

```bash
xviv open-dcp --top <module> [--dcp <stem>]
```

| Option | Default | Description |
|---|---|---|
| `--dcp` | `post_synth` | Checkpoint filename stem (without `.dcp`) |

Valid stems: `post_synth`, `post_place`, `post_route`.

---

## Simulation

### `elaborate`

Compile with `xvlog`, elaborate with `xelab`, and optionally run with `xsim`.

```bash
xviv elaborate --top <sim_top> [--run <time>] [--so <lib>] [--dpi-lib <dir>]
```

| Option | Description |
|---|---|
| `--run` | Simulation run time e.g. `1000ns`, `all`. Omit for elaboration only. |
| `--so` | DPI shared library name (no path, no extension) |
| `--dpi-lib` | Directory containing the DPI `.so` file |

### `open-wdb`

Open the waveform database in the xsim GUI.

```bash
xviv open-wdb --top <sim_top>
```

### `reload-wdb`

Hot-reload a new waveform into the already-open xsim window without closing it.

```bash
xviv reload-wdb --top <sim_top>
```

### `open-snapshot`

Open the compiled simulation snapshot in the xsim GUI for interactive simulation.

```bash
xviv open-snapshot --top <sim_top>
```

### `reload-snapshot`

Re-elaborate and reload the snapshot into the open xsim window.

```bash
xviv reload-snapshot --top <sim_top>
```

---

## xviv_wrap_top

Flatten SystemVerilog interface ports into plain Verilog signals.

```bash
xviv_wrap_top --top <module> --wrapper-dir <dir> <source_files...>
```

| Option | Description |
|---|---|
| `--top` / `-t` | Top-level module name to wrap |
| `--wrapper-dir` / `-o` | Directory to write the generated wrapper |
| `--log-file` | Path to log file (default: `./xviv_wrap_top.log`) |
| `--dry-run` | Parse and resolve without writing any files |