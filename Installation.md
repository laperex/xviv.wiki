# Installation

## Requirements

- Python 3.11+
- Xilinx Vivado 2024.1 (other versions likely work - set the path in `project.toml`)
- `pyslang` - only required for `xviv_wrap_top`, installed automatically

---

## Using a Virtual Environment

It is recommended to install `xviv` inside a `.venv` local to your project. This keeps the tool version pinned per-project and avoids polluting your system Python.

```bash
python -m venv .venv
source .venv/bin/activate        # Linux / macOS
# .venv\Scripts\activate         # Windows

pip install xviv
xviv --help
```

`.venv/` should be in your `.gitignore` - do not commit it.

Always activate the venv before running `xviv`:

```bash
source .venv/bin/activate
```

---

## Installing from GitHub

To install the latest development version directly from the repo:

```bash
pip install git+https://github.com/laperex/xviv
```

To pin to a specific commit for reproducibility:

```bash
pip install git+https://github.com/laperex/xviv@abc1234
```

Where `abc1234` is the commit hash. Useful when you don't want surprises from upstream changes mid-project.

---

## Local Development Install

If you are working on `xviv` itself:

```bash
git clone https://github.com/laperex/xviv
pip install -e ./xviv
```

The `-e` flag means editable - changes to the source are reflected immediately without reinstalling.

---

## Updating

```bash
source .venv/bin/activate
pip install --upgrade xviv
```

Or if installed from GitHub:

```bash
pip install --upgrade git+https://github.com/laperex/xviv
```

---

## Project Directory Structure

All paths are configurable in `project.toml`. The default layout:

```
my_project/
├── project.toml
├── .venv/                    # not committed
├── srcs/
│   ├── rtl/                  # RTL sources (.sv, .v)
│   ├── sim/                  # Simulation-only sources
│   └── constrs/              # XDC constraint files
├── scripts/
│   ├── ip/                   # Generated IP hooks
│   ├── bd/                   # Generated BD hooks
│   └── synth/                # Generated synthesis hooks
└── build/                    # All outputs - not committed
    ├── ip/
    ├── bd/
    └── xviv/
```