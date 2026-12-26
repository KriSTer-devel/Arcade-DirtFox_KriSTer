# Arcade-DirtFox_KriSTer — Namco System 2 Dirt Fox for AMD Kria KV260

Flagship custom Namco System 2 **Dirt Fox** FPGA core for the AMD Kria KV260, supporting single-cabinet, dual-cabinet split-screen, and 3-player C139 LAN link play.

## Dependencies

- Shared KV260 FPGA framework: [KriSTer-devel/Template_KriSTer](https://github.com/KriSTer-devel/Template_KriSTer)
- KV260 Linux platform & tools: [KriSTer-devel/Main_KriSTer](https://github.com/KriSTer-devel/Main_KriSTer)

## Repository Layout

- `ns2_rtl/` — Namco System 2 custom IC RTL (C123, C139, C140, C148, C169, C355, C45, C65, C68, M740, HD63705, FX68K, MC6809, JT51)
- `rtl/` — KV260 top-level integration (`kv260_dirtfox_top.sv`, `kv260_dirtfox_bd_mod.v`, `kv260_c139_fifo.sv`, `ns2_axi_ddr4_mem.sv`)
- `vivado/` — Vivado 2024.1 build script (`build_kv260.tcl`) and XDC constraints (`kv260_dirtfox.xdc`)
- `linux/` — KV260 ARM loader and C139 LAN daemon C sources + device tree overlay sources
- `sim/` — Verilator C++/SystemVerilog testbenches

## Media Policy

Source code only. No arcade ROMs, bitstreams, or screenshots are included.
