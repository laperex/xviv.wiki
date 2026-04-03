# xviv_wrap_top

Vivado Block Design does not accept SystemVerilog interface ports. `xviv_wrap_top` solves this by parsing your SV module with `pyslang` and automatically generating a flat Verilog wrapper that expands every interface port into individual `logic`/`wire` signals with `assign` statements wiring them through.

---

## When to Use It

Use `xviv_wrap_top` when your IP has SystemVerilog interface ports (AXI-Stream, AXI-MM, custom interfaces) and you need to:

- Package it as a Vivado IP for use in Block Design
- Instantiate it in a Vivado BD without manually writing a wrapper

---

## Usage

```bash
xviv_wrap_top \
    --top        <module_name> \
    --wrapper-dir <output_dir> \
    <source_files...>
```

All source files needed to resolve the module and its interface definitions must be passed.

**Example:**

```bash
xviv_wrap_top \
    --top        my_ip \
    --wrapper-dir srcs/rtl \
    srcs/rtl/my_ip.sv \
    srcs/rtl/axi_stream_if.sv
```

---

## Example

**Input — `my_ip.sv`:**

```systemverilog
module my_ip (
    input  logic           clk,
    input  logic           rst_n,
    axi_stream_if.slave    s_axis,
    axi_stream_if.master   m_axis
);
```

**Generated — `my_ip_wrapper.sv`:**

```systemverilog
module my_ip_wrapper #(
    // parameters propagated from my_ip
) (
    input  logic        clk,
    input  logic        rst_n,

    // s_axis flattened
    input  logic [7:0]  s_axis_tdata,
    input  logic        s_axis_tvalid,
    output logic        s_axis_tready,
    input  logic        s_axis_tlast,

    // m_axis flattened
    output logic [7:0]  m_axis_tdata,
    output logic        m_axis_tvalid,
    input  logic        m_axis_tready,
    output logic        m_axis_tlast
);

    axi_stream_if s_axis();
    axi_stream_if m_axis();

    assign s_axis.tdata  = s_axis_tdata;
    assign s_axis.tvalid = s_axis_tvalid;
    assign s_axis_tready = s_axis.tready;
    assign s_axis.tlast  = s_axis_tlast;

    assign m_axis_tdata  = m_axis.tdata;
    assign m_axis_tvalid = m_axis.tvalid;
    assign m_axis.tready = m_axis_tready;
    assign m_axis_tlast  = m_axis.tlast;

    my_ip #(...) u_my_ip (
        .clk(clk), .rst_n(rst_n),
        .s_axis(s_axis), .m_axis(m_axis)
    );

endmodule
```

---

## Integration with IP Packaging

The typical pattern when packaging a SV interface-based IP:

```bash
# 1. Generate the flat wrapper
xviv_wrap_top \
    --top my_ip \
    --wrapper-dir srcs/rtl \
    srcs/rtl/my_ip.sv \
    srcs/rtl/axi_stream_if.sv

# 2. Point the IP entry at the wrapper as the top
```

In `project.toml`:

```toml
[[ip]]
name = "my_ip"
top  = "my_ip_wrapper"     # the generated wrapper, not the original module
```

```bash
# 3. Package the IP
xviv create-ip --ip my_ip
```

---

## Arguments

| Argument | Description |
|---|---|
| `--top` / `-t` | Top-level module name to wrap |
| `--wrapper-dir` / `-o` | Directory to write the generated wrapper file |
| `files...` | Source files containing the module and interface definitions |
| `--log-file` | Path to log file (default: `./xviv_wrap_top.log`) |
| `--dry-run` | Parse and resolve without writing any files |