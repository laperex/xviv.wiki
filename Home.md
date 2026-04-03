# xviv Wiki

FPGA project controller for Vivado. Drives Xilinx Vivado in non-project mode from a single `project.toml` - no GUI clicks, no `.xpr` files, no state drift.

---

## Pages

- [Installation](Installation)
- [project.toml Reference](project.toml-Reference)
- [IP Packaging](IP-Packaging)
- [Block Design](Block-Design)
- [Synthesis & Implementation](Synthesis)
- [Simulation](Simulation)
- [xviv_wrap_top](xviv_wrap_top)
- [Command Reference](Command-Reference)

---

## Typical Workflow

```
ip-config  ->  create-ip
                  ↓
bd-config  ->  create-bd  ->  edit-bd  ->  generate-bd
                                              ↓
                          synth-config  ->  synthesis
```

For simulation:

```
elaborate  ->  open-wdb
                  ↓
            reload-wdb   (after re-running elaborate)
```