# DPLL Analog-Supporting Blocks: Divider, Output Buffer & Clock Counter (28nm)

Transistor-level design, layout and post-layout verification of three high-speed blocks inside the analog part (**ANA_TOP**) of a **10 GHz Digital Phase-Locked Loop (DPLL)**:
a **multi-output frequency divider**, an **output buffer with ESD protection**, and a **16-bit clock counter**.

> Final B.Sc. project (No. 3258), Tel Aviv University in collaboration with **Intel**, 2025. Team of 2.
> Designed in a **TSMC 28nm** process with **Cadence Virtuoso**.
> 🔒 The design is under NDA, so this repository is a **text summary only**. No schematics, layouts, PDK data or design files are included.

## 🧩 Where the blocks sit in the DPLL
The DPLL has two parts:
- **DIG_TOP:** digital loop control, configuration, registers and test interface.
- **ANA_TOP:** the analog part. It generates the high-speed clock (DCO) and measures timing (TDC). My blocks connect here.

```
            ┌──────────────── ANA_TOP ─────────────────┐
  ~10 GHz   │            ┌─► ÷2   ─► TDC, Clock Counter │
  DCO ─────►│  Divider ──┼─► ÷4   ─► Output Buffer ─► 50 Ω pad (ESD)
            │            └─► ÷8/16/32/64 ─► FLB (noise shaping)
            └───────────────────────────────────────────┘
```

## 🛠️ Blocks I designed
### 1. Multi-output frequency divider
- Input: **9.5–10.5 GHz** from the DCO.
- **Cascaded divide-by-2** architecture, so all outputs stay phase-coherent.
- Outputs: **÷2** (TDC and clock counter), **÷4** (output buffer), and programmable **÷8 / 16 / 32 / 64** (noise-shaping clocks for the feedback loop block).
- Targets: current **< 2 mA**, input-referred noise floor **better than −150 dBc/Hz** at offsets above 100 MHz.

### 2. Output buffer with ESD protection
- Drives a **50 Ω load** with realistic package parasitics (**~2 nH wire-bond inductance**). Target output power is **~0 dBm**.
- Self-biased inverter stages, matched to the 50 Ω port.
- **Diode-based HBM ESD protection** at the output, with the diodes placed close to the pad.
- Target current **< 2 mA**, noise floor **better than −150 dBc/Hz**.

### 3. 16-bit high-speed clock counter
- Clock input up to **5.5 GHz**. Hierarchical design built from smaller counter blocks so it scales at high speed.
- Control interface: `cc_en` (enable), `cc_rst` (reset), and a 16-bit parallel output `cc_data`.
- Target current **< 1 mA**.

## 📐 Layout and integration
- Full custom layout of the divider, buffer and counter in a block of **219 µm × 48 µm**.
- Focus on symmetric, regular layout, low parasitics on the clock paths, and low-impedance power/ground routing.
- Helped integrate ANA_TOP (DCO, TDC, divider, buffer, counter, LDO) with block placement, interface routing and high-frequency layout constraints.
- Chose a **270 pF decoupling capacitor** and ESD protection for the **LDO output**, using simulation to improve stability and noise.
- Early PCB work: coordinated the bump/pad arrangement and did first exploration in **Altium Designer**.

## ✅ Verification (schematic and post-layout)
| Check | Result |
|---|---|
| Divider: correct division and synchronized outputs | ✅ schematic + post-layout |
| Counter: counting, enable and reset at speed | ✅ schematic + post-layout |
| Buffer stability, Rollett factor K | **≈ 1.28** (> 1, unconditionally stable) |
| Buffer stability, µ factor | **≈ 1.28** (> 1) |
| Buffer output matching, S22 | ~15.6% reflected |
| Buffer: output power, output voltage, noise | Simulated post-layout |
| ESD: HBM discharge simulation | ✅ |

The post-layout simulations show that the extracted parasitics don't break functionality. The design passed the timing and functional checks for future tape-out.

## 🧠 Skills
Transistor-level high-speed CMOS design · frequency dividers · RF output buffer design (50 Ω matching, S-parameters, K/µ stability) · ESD (HBM) protection · high-speed counters · full custom layout · parasitic extraction & post-layout simulation · phase noise / jitter · mixed-signal integration · Altium Designer (intro)

## 👥 Team
Hussien Habiballah · Jamal Egbaria
