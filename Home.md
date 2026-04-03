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

``````mermaid
graph LR
    %% Define the nodes and their connections
    A[ip-config] --> B[create-ip]
    C[bd-config] --> D[create-bd]
    B --> D
    
    D --> E[edit-bd]
    E --> F[generate-bd]
    
    G[synth-config] --> H[synthesis]
    F --> H
    
    %% Optional: Add some styling to make it look like a block design
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:2px;
```

For simulation:

```
elaborate  ->  open-wdb
                  ↓
            reload-wdb   (after re-running elaborate)
```