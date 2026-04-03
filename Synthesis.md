# Block Design

`xviv` creates and manages Vivado Block Designs from a hook TCL file. The hook lets you build the entire BD programmatically - add IPs, wire connections, configure block properties - or drop into the GUI at any point for interactive work.

---

## Workflow

```
bd-config  ->  edit hook file  ->  create-bd
                                     ↓
                                  edit-bd       (future GUI edits)
                                     ↓
                                  generate-bd   (produces wrapper)
```

---

## Step 1 - Define the BD in project.toml

```toml
[[bd]]
name  = "my_bd"
hooks = "scripts/bd/my_bd_1.0.tcl"
```

---

## Step 2 - Generate the Hook File

```bash
xviv bd-config --bd my_bd
```

Creates `scripts/bd/my_bd_1.0.tcl` with a single hook proc:

```tcl
proc bd_design_config { parentCell } {
    # Add IPs, make connections, configure block properties here
}
```

---

## Step 3 - Edit the Hook File

A typical Zynq PS + custom IP block design:

```tcl
proc bd_design_config { parentCell } {
    # Zynq Processing System
    create_bd_cell -type ip \
        -vlnv xilinx.com:ip:processing_system7:5.5 ps7_0
    apply_bd_automation \
        -rule xilinx.com:bd_rule:processing_system7 \
        -config {make_external "FIXED_IO, DDR"} \
        [get_bd_cells ps7_0]

    # Custom IP from the IP repo
    create_bd_cell -type ip \
        -vlnv user.org:user:my_ip:1.0 my_ip_0

    # Connect clocks, resets, AXI interfaces...

    # Validate and save
    # xviv_refresh_bd_addresses
    # validate_bd_design
    # save_bd_design
    # exit 0
}
```

To open the GUI mid-script for interactive wiring, add `start_gui` inside the proc. Comment out `exit 0` so Vivado stays open after the proc runs.

---

## Step 4 - Create the Block Design

```bash
xviv create-bd --bd my_bd
```

Vivado creates the BD, calls `bd_design_config`, and saves it to `build/bd/my_bd/`.

---

## Step 5 - Edit an Existing BD

```bash
xviv edit-bd --bd my_bd
```

Opens the saved BD file in the Vivado GUI for further editing.

---

## Step 6 - Generate Output Products and Wrapper

Once the BD is finalised:

```bash
xviv generate-bd --bd my_bd
```

This:

1. Upgrades any stale IPs in the BD
2. Generates all output products (synthesis, simulation, implementation)
3. Creates the Verilog wrapper and copies it to `wrapper_dir` (default `srcs/rtl/`)

The wrapper (e.g. `my_bd_wrapper.v`) is now available as the synthesis top module.

---

## Using the BD Wrapper for Synthesis

Add a `[[synthesis]]` entry pointing to the generated wrapper:

```toml
[[synthesis]]
top     = "my_bd_wrapper"
hooks   = "scripts/synth/my_bd_wrapper.tcl"
constrs = ["srcs/constrs/**/*.xdc"]
```

Then run:

```bash
xviv synthesis --top my_bd_wrapper
```