# VecX — Modular Commodity-Hardware Orbital Data Center

First-principles systems model (**`vecx-node-sim` v1.0**) and synthesizable SystemVerilog resilience supervisor (**`vecx-rtl` v1.0**) for **VecX's 10 kW modular orbital compute node** operating in **550–650 km dawn-dusk sun-synchronous orbit (SSO)** over a 5-year mission.

Live site: https://asadkhan282.github.io/vecx-space/

## Core Thesis

At today's launch prices (`$2,700–$3,600/kg`), lifting flat solar arrays, passive IR radiators, and radiation shielding destroys orbital unit economics. As reusable heavy-lift launch drops cost toward `$50–$200/kg`, VecX stops miniaturizing fragile space chips and instead launches heavy, standardized **commodity compute + flat solar arrays + passive infrared radiators** into dawn-dusk SSO—unlocking 24/7 solar power, zero water cooling, and zero grid waitlists.

## 1. Systems, Thermal & Economics (`vecx-node-sim` v1.0)

### Verified 10 kW IT Baseline (`T_rad = 69 °C`, `DRAM = 84 °C`)
- **Thermal ceiling pinned by DRAM:** With a 15 °C junction-to-radiator drop, running a two-sided passive radiator at **69 °C** (`1,272.7 W/m²` net flux) cuts thermal mass in half vs. 20 °C (**81.8 kg → 41.3 kg**) and achieves **22.84 kg / eff-kW** at `1.0x` JEDEC refresh. Crossing 85 °C doubles DRAM refresh (`2.0x`), and 95 °C quadruples it (`4.0x`, `23.64 kg / eff-kW`). *(Raw mass/eff-kW minimum sits at `79 °C` / `22.71 kg/eff-kW` accepting `2.0x` refresh.)*
- **Power (Dawn-Dusk SSO):** `10,869.6 W` EOL (`869.6 W` bus loss), `323.4 W/m²` EOL yield, `33.61 m²` array, **67.8 kg** total power mass (**160.4 W/kg**).
- **Dry Mass Budget (`217.1 kg` total, `9,506 W` effective):**
  - Solar + PMAD (SSO): **67.8 kg (31.2%)**
  - Commodity Compute: **65.0 kg (29.9%)**
  - Passive Radiator + Loop (`8.54 m²`): **41.3 kg (19.0%)**
  - Structure & Avionics (18%): **33.1 kg (15.3%)**
  - LEO Shielding (`1.0 kg/kW`): **10.0 kg (4.6%)**

### Thermal Cliff, Mass Budget & Launch Break-Even
[vecx_node_analysis.png]

### Key Trade-Study Results
- **Single vs. split thermal loop (`4.5 kg` plumbing penalty):** Splitting DRAM (`69 °C`) from GPU/power heat loses at `T_hot = 75 °C` (`+2.4 kg`) and crosses over near `82 °C`, saving **5.6 kg** at `95 °C` (`211.6 kg`, `22.26 kg/eff-kW`, `6.63 m²`). For Gen 1 at `$100/kg` launch, a single `69 °C` loop is simpler and more reliable.
- **Launch `$/kg` break-even (5-yr TCO, `$15k/kW` standardized node):**
  - vs. `$0.08/kWh` wholesale grid (`PUE 1.35`): **$42/kg**
  - vs. `$0.18/kWh` tight grid (`PUE 1.45`): **$335/kg**
  - vs. `$0.30/kWh` peaker/remote (`PUE 1.50`): **$697/kg**
  - *(At `$35k/kW` today's integration cost vs. `$0.08/kWh`, hardware CapEx alone exceeds Earth by `$879/kg` — standardized commodity integration is as critical as launch cost.)*
- **Starship-class launch capacity (`100 t / 800 m³` conservative):**
  - Stowed footprint: `217.1 kg`, `1.21 m³` per 10 kW node
  - Binding limit: **MASS** — **460 nodes (`4.37 eff-MW`) per launch** (vs. `660 nodes` by volume)
  - `1.0 MW` IT cluster (`0.95 eff-MW`, 100 nodes): **21.7 metric tons** (`21.7%` of 1 launch), **121.2 m³** (`15.1%` of fairing), `3,361 m²` solar, `854 m²` radiator
- **5-yr LEO drag & Hall-thruster propellant:**
  - `400 km`: `49.98 kg` (`23.0%` of dry mass — unviable)
  - `550 km`: **3.97 kg** (`1.8%` of dry mass)
  - `650 km`: **0.85 kg** (`0.4%` of dry mass)
- **Radiation resilience tax (ECC scrub + Young/Daly optimal checkpointing + SEL watchdog):**
  - `1 / week (168 h)`: **1.44%**
  - `1 / day (24 h)`: **2.52%**
  - `1 / 12 h (SAA avg)`: **3.26%**
  - `1 / 1 h (extreme storm)`: **10.21%**

All 5 automated physics & economics sanity checks pass, and full results export to `vecx_node_summary.json`.

### Split Loop, Starship Packing, LEO Drag & Radiation Resilience
[vecx_mission_readiness_top.png]
[vecx_mission_readiness_bottom.png]

## 2. Hardware / VLSI Resilience Supervisor (`vecx-rtl` v1.0)

Synthesizable SystemVerilog protecting each commodity GPU/HBM slice against both **hard latch-ups (SEL)** and **soft bit-flips (SEU/MBU)**:

- **`sel_watchdog.sv`** — 4-state FSM (`NORMAL → CUT_POWER → BOOT_WAIT → ISOLATED`) with deglitch filtering, power-off discharge, startup inrush blanking, and permanent slice lockout after 3 trips.
- **`secded_13_8.sv`** — Hamming(12,8) + overall parity **SECDED(13,8)** codec fixing 1-bit SEUs silently and flagging 2-bit MBUs for checkpoint rollback.
- **`vecx_slice_top.sv`** — Top-level slice supervisor integrating both blocks with `seu_corrected_cnt`, `mbu_rollback_cnt`, and `rollback_irq`.

### Verification Results (Icarus Verilog `-g2012`)

| Testbench | Command | Result |
| :--- | :--- | :--- |
| `tb_sel_watchdog.sv` | `iverilog -g2012 -o sel_sim sel_watchdog.sv tb_sel_watchdog.sv && vvp sel_sim` | **5/5 PASS** (glitch reject, SEL power-cut, blanking, lockout, host clear) |
| `tb_secded_13_8.sv` | `iverilog -g2012 -o ecc_sim secded_13_8.sv tb_secded_13_8.sv && vvp ecc_sim` | **PASS** (13/13 SEUs corrected, 78/78 MBUs detected) |
| `tb_vecx_slice_top.sv` | `iverilog -g2012 -o slice_sim sel_watchdog.sv secded_13_8.sv vecx_slice_top.sv tb_vecx_slice_top.sv && vvp slice_sim` | **4/4 PASS** (end-to-end SEU, MBU rollback IRQ, SEL, counter clear) |

### SEL Watchdog Waveform (`sel_watchdog.sv`)
[gtkwave.png]
