# Simulation

`xviv` drives simulation using the standalone Xilinx tools `xvlog`, `xelab`, and `xsim` directly - no Vivado project file required. A named FIFO enables hot-reloading waveforms and snapshots into an already-open xsim window without losing your wave layout.

---

## Workflow

```
elaborate  ──────────────────────────────->  open-wdb
    ↓                                           ↓
(make changes)                           reload-wdb
    ↓
elaborate --run <time>   (headless run)
```

---

## Sources

Simulation sources are taken from the `sim` glob list in `project.toml`:

```toml
[sources]
sim = [
    "srcs/rtl/**/*.sv",
    "srcs/sim/**/*.sv",
]
```

---

## elaborate

Compiles and elaborates the simulation. Optionally runs it headlessly and writes a `.wdb` waveform file.

```bash
# Compile and elaborate only
xviv elaborate --top my_tb

# Elaborate and run for a fixed time
xviv elaborate --top my_tb --run "1000ns"
xviv elaborate --top my_tb --run "all"

# With a DPI shared library
xviv elaborate --top my_tb --so my_dpi_lib --dpi-lib ./build/libs
```

**What happens internally:**

1. `xvlog -sv -incr` compiles all `sim` sources plus Vivado's `glbl.v`
2. `xelab` links the snapshot with `unifast_ver`, `unisims_ver`, `unimacro_ver`, `secureip`
3. If `--run` is given, `xsim` runs headlessly and writes `waveform.wdb`

All artifacts land in `build/xviv/<top>/`.

---

## open-wdb

Opens the waveform database in the xsim GUI after a headless run:

```bash
xviv open-wdb --top my_tb
```

- If a `.wcfg` wave config exists it is loaded automatically
- If not, all signals are added and a new `.wcfg` is saved

A named FIFO is created at `build/xviv/<top>/control.fifo` so subsequent `reload-wdb` calls can send commands to this xsim instance without closing it.

---

## reload-wdb

After re-running `elaborate`, reload the new waveform into the already-open xsim window without closing it or losing your wave layout:

```bash
# Re-run the simulation
xviv elaborate --top my_tb --run "1000ns"

# Hot-reload the new waveform
xviv reload-wdb --top my_tb
```

The current wave config is saved, the new `.wdb` is loaded, and the config is restored. The window stays open throughout.

---

## Snapshots

A snapshot is the compiled simulation binary produced by `xelab`. You can open it directly in xsim for interactive simulation - useful when you want to control `run` manually in the GUI.

```bash
# Open the snapshot in xsim GUI
xviv open-snapshot --top my_tb

# Re-elaborate and reload into the open xsim window
xviv reload-snapshot --top my_tb
```

`reload-snapshot` saves the current wave config, switches xsim to the new snapshot, runs the simulation, and reopens the wave layout.

---

## DPI Libraries

To use a DPI-C shared library:

```bash
xviv elaborate --top my_tb \
    --so    my_dpi_lib \       # library name without path or extension
    --dpi-lib ./build/libs     # directory containing the .so file
```

This passes `--sv_lib my_dpi_lib --sv_root ./build/libs` to `xelab`.

---

## Simulation Artifacts

```
build/xviv/my_tb/
├── xv_work/              # xvlog compiled library
├── my_tb.sim/            # xelab snapshot
├── waveform.wdb          # waveform database (after --run)
├── waveform.wcfg         # wave config (saved by open-wdb)
├── waveform_config.tcl   # TCL config for xsim GUI
└── control.fifo          # named FIFO for hot-reload
```