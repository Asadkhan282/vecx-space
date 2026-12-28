# vecx-rtl

Synthesizable SystemVerilog resilience supervisor for **VecX** commodity-hardware orbital compute nodes (550–650 km dawn-dusk SSO).

Part of VecX's orbital data center stack alongside `vecx-node-sim` and https://asadkhan282.github.io/vecx-space/.

## Modules

- **`sel_watchdog.sv`** — Single-Event Latch-Up (SEL) current-monitor watchdog FSM (`NORMAL → CUT_POWER → BOOT_WAIT → ISOLATED`) with deglitch filtering, power-off discharge, startup inrush blanking, and permanent slice isolation after 3 trips.
- **`secded_13_8.sv`** — Hamming(12,8) + overall parity **SECDED(13,8)** codec that corrects 1-bit soft upsets (SEUs) silently in hardware and flags 2-bit multi-bit upsets (MBUs) for checkpoint rollback.
- **`vecx_slice_top.sv`** — Top-level GPU/HBM slice supervisor integrating `sel_watchdog` + `secded_13_8` with `seu_corrected_cnt`, `mbu_rollback_cnt`, and `rollback_irq`.

## Verification (Icarus Verilog `-g2012`)

| Testbench | Command | Result |
| :--- | :--- | :--- |
| `tb_sel_watchdog.sv` | `iverilog -g2012 -o sel_sim sel_watchdog.sv tb_sel_watchdog.sv && vvp sel_sim` | **5/5 PASS** (glitch reject, SEL power-cut, blanking, lockout, host clear) |
| `tb_secded_13_8.sv` | `iverilog -g2012 -o ecc_sim secded_13_8.sv tb_secded_13_8.sv && vvp ecc_sim` | **PASS** (13/13 SEUs corrected, 78/78 MBUs detected) |
| `tb_vecx_slice_top.sv` | `iverilog -g2012 -o slice_sim sel_watchdog.sv secded_13_8.sv vecx_slice_top.sv tb_vecx_slice_top.sv && vvp slice_sim` | **4/4 PASS** (end-to-end SEU, MBU rollback IRQ, SEL, counter clear) |

## Waveform Verification (`sel_watchdog.sv`)

[gtkwave.png]
