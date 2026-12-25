# Coraltb

Coraltb is SHaRC's command-line tool for testing Verilog designs. It writes a starter testbench for your module, then runs it in simulation with [cocotb](https://www.cocotb.org/), so you can go from a Verilog file to a running Python test in two commands.

| Command | What it does |
|---|---|
| `coral code-gen` | Reads your Verilog and writes a testbench wrapper and a cocotb test template |
| `coral sim` | Runs a cocotb test, in Icarus Verilog by default or another simulator with `--exe` |
| `coral config` | Turns a [FuseSoC](https://github.com/olofk/fusesoc) `.core` file into a config that `coral sim` can use, for designs spread over several repositories |

Coverage reporting is partly supported. Synthesis and regression commands are in development.

## Installing

You need Python 3.12 and a simulator such as [Icarus Verilog](https://steveicarus.github.io/iverilog/).

```bash
git clone https://github.com/Sheffield-Chip-Design-Team/Coraltb.git
cd Coraltb
python3.12 -m venv .env          # create a virtual environment
source .env/bin/activate         # Linux and macOS
pip install .
coral -h
```

On Windows, activate the environment with `.\.env\Scripts\activate`.

To work on Coraltb itself, install it with `pip install -e .` so your changes take effect straight away.

## Quick start

With a module called `adder` in `rtl/adder.v`, run these from your project folder:

```bash
coral code-gen --src rtl/adder.v --top adder
coral sim --dut adder
```

The first command creates `adder_tb/adder_wtb.v` (the wrapper) and `adder_tb/test_adder.py` (the test). The generated test only drives random inputs, so add your own checks to it. The second command runs it. Use `coral sim --waves` to save waveforms, and `coral <command> -h` to see every option.

## Licence

[MIT](LICENSE)

---

Part of **[SHaRC](https://sheffield-chip-design-team.github.io/SHaRC/)**, the University of Sheffield's student-led chip design group.
