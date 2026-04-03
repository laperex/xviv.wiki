# IP Packaging

`xviv` manages the full IP packaging lifecycle - scaffolding, source injection, interface inference, and parameter GUI setup - all driven from a hook TCL file you control.

---

## Workflow

```
ip-config  ->  edit hook file  ->  create-ip
                                     ↓
                                  edit-ip   (for future changes)
```

---

## Step 1 - Define the IP in project.toml

```toml
[[ip]]
name    = "my_ip"
vendor  = "user.org"
library = "user"
version = "1.0"
top     = "my_ip"
hooks   = "scripts/ip/my_ip_1.0.tcl"
```

---

## Step 2 - Generate the Hook File

```bash
xviv ip-config --ip my_ip
```

Creates `scripts/ip/my_ip_1.0.tcl` with stubs for all hook procs. The file will not be overwritten if it already exists.

---

## Step 3 - Edit the Hook File

The hook file exposes five procs called in order during `create-ip`:

| Proc | When it runs | What to put here |
|---|---|---|
| `ipx_add_files` | After the IP project opens | Add your RTL sources |
| `ipx_merge_changes` | After `ipx::merge_project_changes` | Post-merge fixups |
| `ipx_infer_bus_interfaces` | After standard AXI inference | Infer non-AXI bus standards |
| `ipx_add_params` | After HDL params are added to GUI | Reorder, group, add display conditions |
| `ipx_add_memory_map` | After bus interfaces are set up | Custom memory maps |

A minimal hook for an AXI-Stream IP:

```tcl
proc ipx_add_files {} {
    add_files [glob -nocomplain ./srcs/rtl/*.sv]
}

proc ipx_merge_changes      {} {}
proc ipx_infer_bus_interfaces {} {}
proc ipx_add_params         {} {}
proc ipx_add_memory_map     {} {}
```

AXI-Stream and AXI-MM interfaces are inferred automatically - you only need `ipx_infer_bus_interfaces` for other bus standards.

---

## Step 4 - Package the IP

```bash
xviv create-ip --ip my_ip
```

This runs Vivado in batch mode and:

1. Scaffolds the IP skeleton in `build/ip/my_ip_1_0/`
2. Strips the default AXI-Lite scaffold
3. Calls your hook procs in order
4. Infers AXI-Stream and AXI-MM bus interfaces
5. Exposes HDL parameters in the IP GUI
6. Saves the packaged IP (`component.xml`)

The IP is now available in the IP repository (`build/ip`) and can be used in Block Designs.

---

## Step 5 - Edit an Existing IP

To reopen an already-packaged IP in the Vivado GUI:

```bash
xviv edit-ip --ip my_ip
```

To fully re-package from scratch, edit the hook file and re-run `create-ip`.

---

## Using xviv_wrap_top with IP Packaging

If your IP uses SystemVerilog interface ports, Vivado cannot use them as the IP top directly. Use `xviv_wrap_top` to flatten the interfaces first, then set the wrapper as the IP top:

```toml
[[ip]]
name = "my_ip"
top  = "my_ip_wrapper"     # point to the generated wrapper
```

See the [xviv_wrap_top](xviv_wrap_top) page for details.