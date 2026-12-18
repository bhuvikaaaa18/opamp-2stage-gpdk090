# Two-Stage Miller-Compensated CMOS Op-Amp (gpdk090, 1.2 V)

Design, hand calculation and simulation of a two-stage operational amplifier in the
Cadence **gpdk090** (90 nm) process, using Virtuoso Schematic Editor and **ADE XL** with Spectre.

**Status:** complete, from schematic to post-layout simulation. All specifications are met pre-layout at the nominal corner (TT, 27 °C, VDD = 1.2 V).
PVT corners (see [section 7](#7-pvt-corners)): tb_ol passes all 45 corners; tb_fd true slew rate ≥ 11.2 V/µs in all 45 (the 10–90 % edge rate dips below 10 V/µs in 17 hot corners); tb_cmrr passes all 45. Monte Carlo (mismatch, [section 8](#8-monte-carlo-mismatch)): input offset σ = 6.4 mV; CMRR can drop to 65 dB. Layout ([section 9](#9-layout-drc-and-lvs)) is DRC and LVS clean. Post-layout ([section 10](#10-post-layout-simulation)): gain 67.4 dB, GBW 11.75 MHz, PM 71.6°; the 10–90 % edge rate is just under target at 9.8–10.0 V/µs.

---

## 1. Results summary

| Specification | Target | Simulated | Status |
|---|---|---|---|
| DC open-loop gain | ≥ 60 dB | 62.1 – 68.1 dB (over the ICMR) | ✅ |
| Gain-bandwidth product (GBW) | ≈ 10 MHz | 12.4 MHz | ✅ |
| Phase margin | ≥ 60° | 70.4° – 70.8° | ✅ |
| Gain margin | — | 36.3 dB | ✅ |
| Slew rate (rising / falling) | ≥ 10 V/µs | 10.82 / 10.52 V/µs | ✅ |
| CMRR (low frequency) | ≥ 70 dB | 77.0 dB | ✅ |
| PSRR+ (low frequency) | ≥ 60 dB | 71.0 dB | ✅ |
| PSRR− (low frequency) | ≥ 60 dB | 110.2 dB | ✅ |
| Input common-mode range (ICMR) | 0.65 – 1.0 V | ≈ 0.50 – 1.01 V | ✅ |
| Power dissipation | < 0.3 mW | ≈ 0.16 mW | ✅ |
| All transistors in saturation | region = 2 | yes, across the whole ICMR | ✅ |

---

## 2. Circuit

![Final op-amp schematic](images/01_opamp_schematic.png)

Classic two-stage topology:

| Device | Role |
|---|---|
| NM0, NM1 | NMOS differential input pair (vin on NM0, vip on NM1) |
| PM0, PM1 | PMOS current-mirror active load (PM0 diode-connected) |
| NM3 | Tail current source |
| PM2 | Second stage, common-source amplifier |
| NM4 | Second-stage current sink |
| NM2 | Diode-connected bias reference (fed by `ibias`) |
| Cc + Rz | Miller compensation capacitor with series nulling resistor |

### Final device sizes

| Device | W | L | Drain current |
|---|---|---|---|
| NM0, NM1 | 1.25 µm | 500 nm | ≈ 7.7 µA each |
| PM0, PM1 | 4.5 µm | 500 nm | ≈ 7.7 µA each |
| PM2 | 58 µm (2 × 29 µm, 30 µm limit per device) | 500 nm | ≈ 102 µA |
| NM2 | 6 µm | 1 µm | 16 µA (reference) |
| NM3 | 6 µm | 1 µm | ≈ 15.4 µA |
| NM4 | 38 µm (2 × 19 µm) | 1 µm | ≈ 102 µA |
| Cc | 1.1 pF | | |
| Rz | 1.1 kΩ | | |
| CL (testbench load) | 5 pF | | |
| ibias | 16 µA | | |
| VDD / VSS | 1.2 V / 0 V | | |

### Netlists

The [`netlists/`](netlists/) folder holds the netlists exported from Virtuoso:

| File | Contents |
|---|---|
| [`opamp_2_stage.cdl`](netlists/opamp_2_stage.cdl) | auCdl netlist of the op-amp with the PDK capacitor and resistor. The `mimcap` value is its **area** in m² (540.6 µm² per unit, two units ≈ 1.1 pF), not farads |
| [`tb_ol.scs`](netlists/tb_ol.scs) | Spectre netlist of the open-loop testbench (includes the op-amp subcircuit) |
| [`tb_fd.scs`](netlists/tb_fd.scs) | Spectre netlist of the unity-gain buffer testbench |
| [`tb_cmrr.scs`](netlists/tb_cmrr.scs) | Spectre netlist of the CMRR / PSRR testbench |
| [`tb_ol_post.scs`](netlists/tb_ol_post.scs) | Post-layout open-loop netlist: the extracted op-amp with 363 parasitic capacitors and 269 parasitic resistors. tb_fd and tb_cmrr used the identical extracted op-amp |

`tb_ol.scs`, `tb_fd.scs` and `tb_cmrr.scs` are the pre-layout versions with ideal Cc and Rz.
The layout is in [`layout/opamp_2_stage.gds`](layout/opamp_2_stage.gds).

The `include` lines point to the PDK model files on the original machine; adjust the paths
to your own gpdk090 install before running them.

---

## 3. Hand calculation (first-cut sizing)

Square-law design procedure (Allen & Holberg style). Process values used for the
first cut (typical gpdk090 estimates at L = 0.5 µm; refine from simulation):
K′n ≈ 250 µA/V², K′p ≈ 60 µA/V², Vtn ≈ |Vtp| ≈ 0.35 V, λn ≈ λp ≈ 0.1 V⁻¹.

Targets used: VDD = 1.2 V, CL = 5 pF, GBW = 10 MHz, SR = 10 V/µs, PM ≥ 60°, ICMR 0.65–1.0 V.

| Step | Equation | Result |
|---|---|---|
| 1. Compensation cap | Cc ≥ 0.22·CL | 1.1 pF → 1.5 pF chosen first |
| 2. Tail current | I5 = SR·Cc | 15 µA |
| 3. Input pair | gm1 = 2π·GBW·Cc ; (W/L)1 = gm1² / (K′n·I5) | gm1 = 94 µS, (W/L)1 ≈ 2.5 |
| 4. Mirror load (ICMR max) | (W/L)3 = I5 / [K′p·(VDD − Vin,max − \|Vtp\| + Vtn)²] | ≈ 6 |
| 5. Tail (ICMR min) | VDS5,sat = Vin,min − √(I5/(K′n·S1)) − Vtn ; (W/L)5 = 2·I5 / (K′n·VDS5,sat²) | VDS5,sat ≈ 0.145 V, (W/L)5 ≈ 6 |
| 6. Second stage gm | gm6 ≥ 10·gm1 (RHP zero ≥ 10·GBW) | 942 µS |
| 7. PM2 size (no systematic offset) | (W/L)6 = (W/L)4 · gm6/gm4 | ≈ 77 |
| 8. Second-stage current | I6 = gm6² / (2·K′p·(W/L)6) | ≈ 96 µA |
| 9. Current sink | (W/L)7 = (W/L)5 · I6/I5 | ≈ 38 |
| 10. Nulling resistor | Rz ≈ 1/gm6 | ≈ 1.1 kΩ |

Predicted performance from these values: Av ≈ 70 dB, GBW = 10 MHz, PM ≈ 66°, SR = 10 V/µs, P ≈ 0.15 mW.

The square law is only a starting point in 90 nm; the final sizes in section 2 came from
simulation-driven tuning (section 6).

---

## 4. Testbenches

All three testbenches use the op-amp symbol with: VDD = 1.2 V (vdc), VSS = 0, an `idc` of
16 µA flowing **from vdd into the ibias pin**, and CL = 5 pF on vout.

### 4.1 `opamp_2_stage_tb_ol` — open loop: gain, GBW, phase margin, ICMR

![tb_ol schematic](images/02_tb_ol_schematic.png)

- A 1 GH inductor from vout to vin closes the loop **at DC only** (sets the bias point);
  a 1 F capacitor from vin to ground makes vin an AC ground. The AC loop is therefore open.
- vip: vdc with DC = `VCM`, AC magnitude = 1.
- Analyses: `ac` 1 Hz – 1 GHz (log, 20 points/decade) + DC operating point.
- ICMR: parametric sweep of `VCM` = 0.3 : 0.05 : 1.2 V; the ICMR is the range where gain
  stays within 3 dB of nominal and every transistor stays in saturation.

| Output | Expression |
|---|---|
| Gain | `ymax(dB20(VF("/vout")))` |
| GBW | `unityGainFreq(VF("/vout"))` |
| Phase margin | `phaseMargin(VF("/vout"))` |
| Output DC | `VDC("/vout")` |
| Region of each device | `OP("/I0/NM0" "region")` … (2 = saturation) |
| Currents / gm | `OP("/I0/NM3" "id")`, `OP("/I0/PM2" "gm")`, … |

![Bode plot](images/05_bode_plot.png)

Phase at the unity-gain frequency is −109.6° → **PM = 70.4°**. The phase reaches −180° at
197 MHz where the gain is −36.3 dB → **gain margin = 36.3 dB**.

### 4.2 `opamp_2_stage_tb_fd` — unity-gain buffer: slew rate

![tb_fd schematic](images/03_tb_fd_schematic.png)

- vout wired directly to vin.
- vip: `vpulse` 0.65 V → 1.0 V, rise/fall 1 ns, width 1 µs, period 2 µs (DC = `VCM` for DC sweeps).
- Analyses: `tran` 4 µs (conservative), `dc` sweep of VCM 0 → 1.2 V.

| Output | Expression |
|---|---|
| Slew rate, rising | `slewRate(VT("/vout") 0.65 nil 1.0 nil 10 90)` |
| Slew rate, falling | `slewRate(VT("/vout") 1.0 nil 0.65 nil 10 90)` |

![Slew rate with 10-90 % markers](images/07_slew_rate_10_90_markers.png)

10 %–90 % levels are 0.685 V and 0.965 V (ΔV = 0.28 V). Rising edge ≈ 25.7 ns →
≈ 10.9 V/µs; falling edge ≈ 26 ns → ≈ 10.8 V/µs. No ringing, consistent with the 70° PM.

![Transient and DC sweep](images/06_tb_fd_transient_and_dc_sweep.png)

Note: a DC sweep of a follower tracks almost rail-to-rail even when the op-amp is half off,
so it **overestimates** ICMR. The ICMR in this report comes from the gain-vs-VCM sweep in tb_ol.

### 4.3 `opamp_2_stage_tb_cmrr` — CMRR, PSRR+, PSRR−

![tb_cmrr schematic](images/04_tb_cmrr_schematic.png)

Unity-feedback configuration with AC sources whose magnitudes are test variables:

| Source | DC | AC magnitude |
|---|---|---|
| V0 (vdd) | 1.2 V | `psp` |
| V1 (vss) | 0 V | `psn` |
| V2 (vip) | 0.8 V | `cm` |
| V3 (in series, vout → vin, + side on vin) | 0 V | `cm` |

Three ADE XL tests from the same schematic (the variables must be **test** variables, not
global ones, or the globals override them):

| Test | cm | psp | psn | Output |
|---|---|---|---|---|
| CMRR | 1 | 0 | 0 | `value(-dB20(VF("/vout")) 10)` |
| PSRR+ | 0 | 1 | 0 | `value(-dB20(VF("/vout")) 10)` |
| PSRR− | 0 | 0 | 1 | `value(-dB20(VF("/vout")) 10)` |

Why it works (CMRR): Vp = Vcm, Vn = Vout + Vcm, so Vout = −Adm·Vout + Acm·Vcm, which gives
Vout ≈ (Acm/Adm)·Vcm = Vcm / CMRR. The same reasoning gives Vout ≈ Vdd / PSRR.

![CMRR vs frequency](images/08_cmrr_vs_freq.png)

CMRR is flat at ≈ 77 dB up to ~1 MHz. Above roughly the GBW, this method loses accuracy
because it relies on high loop gain.

![PSRR+ vs frequency](images/09_psrr_plus_vs_freq.png)

PSRR+ is 71 dB at low frequency and falls at 20 dB/decade from ~2 kHz, reaching ≈ 0 dB near
20 MHz. This is the known weakness of Miller compensation: above the dominant pole, Cc couples
vdd to the output.

![PSRR− vs frequency](images/10_psrr_minus_vs_freq.png)

PSRR− is 110 dB at low frequency (long-channel NM4 gives high ro, and vss is not coupled
through Cc).

---

## 5. Raw ADE XL results

| tb_ol, VCM = 0.5 V | tb_ol, VCM = 1.0 / 1.05 V |
|---|---|
| ![](images/13_results_tb_ol_vcm_0p5.png) | ![](images/14_results_tb_ol_vcm_1p0_1p05.png) |

| tb_fd | tb_cmrr |
|---|---|
| ![](images/12_results_tb_fd.png) | ![](images/11_results_tb_cmrr.png) |

ICMR: at VCM = 1.0 V gain = 62.12 dB with all devices saturated; at 1.05 V gain drops to
54.26 dB. Interpolating to the 60 dB line puts the upper edge at ≈ 1.01 V. At VCM = 0.5 V gain
is 68.1 dB with all devices saturated.

---

## 6. Design iterations (debug log)

| # | Symptom | Root cause | Fix | Result |
|---|---|---|---|---|
| 1 | All devices at minimum size (W = 120 nm, L = 100 nm); MOS used as Cc | Not yet sized | Sized from hand calculation; replaced the MOS cap with a real `cap` + Rz | — |
| 2 | ibias node at −530 mV, vout stuck at 1.2 V | `idc` connected ibias → gnd (pulling current out) | Rewired `idc` from vdd into ibias | Op-amp biased, vout = 0.8 V |
| 3 | Gain 65 dB but GBW 2.5 MHz, PM 29°, SR 2.1 / 0.45 V/µs | NM3/NM4 not matched to NM2 (different L), so I5 = 2.5 µA, I6 = 2.7 µA; devices in sub-threshold | Same L for the whole NMOS mirror, correct W ratios | GBW 12.2 MHz, PM 69.8°, SR ≈ 10 V/µs |
| 4 | CMRR, PSRR+, PSRR− all exactly 118.5 dB | ADE XL global variables overrode each test's variables | Deleted the global `cm`, `psp`, `psn` | Three distinct results |
| 5 | PSRR+ ≈ 0 dB | tb_cmrr had been copied before fix #2 (op-amp unbiased, vout at VDD) | Rewired `idc` in tb_cmrr | PSRR+ = 70 dB, CMRR = 69.5 dB |
| 6 | ICMR upper edge ≈ 0.94 V | PMOS overdrive too high (NM0/NM1 and PM2 run out of headroom) | PM0/PM1/PM2 widened 1.5× (ratio kept for zero systematic offset) | Upper edge ≈ 1.01 V |
| 7 | CMRR 69.5 dB (< 70 dB) | Tail output resistance too low | L of NM2/NM3/NM4 doubled to 1 µm, W doubled | CMRR 77 dB, PSRR− 110 dB |
| 8 | Falling SR 9.96 V/µs | I5/Cc marginal | ibias 15 → 16 µA | SR 10.8 / 10.5 V/µs |

Initial schematic and intermediate results are in [`images/history/`](images/history/).

Lessons learned:

- A current mirror only copies correctly when all its devices share the same L.
- "All transistors in saturation" does not mean the currents are right; check `id` and `gm`.
- AC magnitude = 1 is correct for AC (small-signal) analysis: the result is the transfer function.
- In ADE XL, global variables override test variables.
- A follower DC sweep overestimates ICMR; use the gain-vs-VCM sweep instead.

---

## 7. PVT corners

45 corners per testbench: process **NN / SS / FF / SF / FS** (gpdk090 model sections)
× temperature **−40 / 27 / 125 °C** × VDD **1.08 / 1.2 / 1.32 V** (±10 %). VCM = 0.8 V.

### 7.1 tb_ol (open loop)

| Spec | Requirement | Worst corner | Worst value | Best value | Result |
|---|---|---|---|---|---|
| DC gain | 60–75 dB | FS, 1.08 V, 125 °C | 63.56 dB | 68.40 dB | ✅ all 45 |
| GBW | 1–60 MHz | SS, 1.08 V, 125 °C | 7.86 MHz | 18.13 MHz | ✅ all 45 |
| Phase margin | ≥ 60° | FS, 1.32 V, 125 °C | 64.06° | 76.15° | ✅ all 45 |
| Saturation | all devices region = 2 | — | — | — | ✅ all 45 |
| Tail current I(NM3) | — | SS/SF, 125 °C | 15.94 µA | 16.38 µA | ±1.4 % |

**Observations**

- Every corner meets the specification.
- GBW falls with temperature (mobility ↓ → gm of the NMOS input pair ↓: gm(NM0) drops from
  ≈ 98 µA/V at NN/27 °C to ≈ 61 µA/V at SS/125 °C). It stays above the 1 MHz spec, but
  drops below the 10 MHz nominal design target in the 7 hot corners with slow NMOS
  (SS, SF, and NN at 1.08 V). Raising the tail current or the input-pair W/L would add margin.
- Phase margin is lowest at **FS** (fast NMOS, slow PMOS: higher GBW with a lower second pole
  set by gm(PM2)) and highest at **SF**.
- Bias currents are almost supply- and temperature-independent (ideal `idc` reference), so the
  spread comes from the process and temperature, not from VDD.
- Slew rate and ICMR are not covered by this sweep (VCM fixed at 0.8 V); they come with tb_fd.

![tb_ol PVT outputs vs temperature](images/pvt/tb_ol_pvt_vs_temperature.png)

<details>
<summary>All 45 tb_ol corners</summary>

| Process | VDD (V) | T (°C) | Gain (dB) | GBW (MHz) | PM (°) | I(NM3) (µA) | I(PM2) (µA) | Vout DC (mV) | GBW ≥ 10 MHz margin |
|---|---|---|---|---|---|---|---|---|---|
| NN | 1.08 | -40 | 65.94 | 15.49 | 70.98 | 16.18 | 105.6 | 800.0 | ✅ |
| NN | 1.08 | 27 | 66.16 | 12.50 | 70.55 | 16.13 | 104.7 | 800.0 | ✅ |
| NN | 1.08 | 125 | 65.12 | 9.95 | 70.94 | 16.09 | 103.8 | 800.0 | ❌ |
| NN | 1.2 | -40 | 66.79 | 15.60 | 70.94 | 16.19 | 105.6 | 800.0 | ✅ |
| NN | 1.2 | 27 | 67.40 | 12.59 | 70.44 | 16.13 | 104.5 | 800.0 | ✅ |
| NN | 1.2 | 125 | 67.26 | 10.05 | 70.80 | 16.09 | 103.8 | 800.0 | ✅ |
| NN | 1.32 | -40 | 67.09 | 15.68 | 70.93 | 16.19 | 105.6 | 800.0 | ✅ |
| NN | 1.32 | 27 | 67.75 | 12.66 | 70.42 | 16.13 | 104.5 | 800.0 | ✅ |
| NN | 1.32 | 125 | 67.71 | 10.11 | 70.77 | 16.09 | 103.8 | 800.1 | ✅ |
| SS | 1.08 | -40 | 66.22 | 12.71 | 70.68 | 16.02 | 104.1 | 800.0 | ✅ |
| SS | 1.08 | 27 | 65.89 | 10.12 | 70.62 | 15.99 | 103.3 | 800.0 | ✅ |
| SS | 1.08 | 125 | 63.63 | 7.86 | 71.35 | 15.94 | 102.8 | 800.0 | ❌ |
| SS | 1.2 | -40 | 67.47 | 12.83 | 70.62 | 16.02 | 104.1 | 800.0 | ✅ |
| SS | 1.2 | 27 | 67.92 | 10.23 | 70.51 | 15.99 | 103.3 | 800.0 | ✅ |
| SS | 1.2 | 125 | 67.49 | 7.98 | 71.11 | 15.95 | 102.9 | 800.0 | ❌ |
| SS | 1.32 | -40 | 67.83 | 12.90 | 70.59 | 16.03 | 104.0 | 800.0 | ✅ |
| SS | 1.32 | 27 | 68.40 | 10.29 | 70.47 | 16.00 | 103.3 | 800.0 | ✅ |
| SS | 1.32 | 125 | 68.25 | 8.03 | 71.05 | 15.95 | 102.8 | 800.0 | ❌ |
| FF | 1.08 | -40 | 65.57 | 17.89 | 70.96 | 16.38 | 107.3 | 800.0 | ✅ |
| FF | 1.08 | 27 | 66.05 | 14.68 | 70.26 | 16.29 | 105.8 | 800.0 | ✅ |
| FF | 1.08 | 125 | 65.45 | 11.88 | 70.58 | 16.23 | 105.1 | 800.0 | ✅ |
| FF | 1.2 | -40 | 66.24 | 18.03 | 70.93 | 16.38 | 107.3 | 800.0 | ✅ |
| FF | 1.2 | 27 | 66.95 | 14.80 | 70.21 | 16.29 | 105.8 | 800.0 | ✅ |
| FF | 1.2 | 125 | 66.86 | 11.98 | 70.47 | 16.23 | 104.9 | 800.0 | ✅ |
| FF | 1.32 | -40 | 66.50 | 18.13 | 70.93 | 16.38 | 107.3 | 800.0 | ✅ |
| FF | 1.32 | 27 | 67.22 | 14.87 | 70.19 | 16.29 | 105.8 | 800.0 | ✅ |
| FF | 1.32 | 125 | 67.16 | 12.04 | 70.44 | 16.23 | 104.9 | 800.1 | ✅ |
| SF | 1.08 | -40 | 65.76 | 13.10 | 75.36 | 16.02 | 104.0 | 800.0 | ✅ |
| SF | 1.08 | 27 | 65.89 | 10.44 | 75.34 | 15.99 | 103.3 | 800.0 | ✅ |
| SF | 1.08 | 125 | 64.76 | 8.13 | 76.15 | 15.94 | 102.8 | 800.0 | ❌ |
| SF | 1.2 | -40 | 66.44 | 13.19 | 75.35 | 16.02 | 104.0 | 800.0 | ✅ |
| SF | 1.2 | 27 | 66.84 | 10.51 | 75.30 | 15.99 | 103.3 | 800.0 | ✅ |
| SF | 1.2 | 125 | 66.28 | 8.20 | 76.09 | 15.94 | 102.8 | 800.1 | ❌ |
| SF | 1.32 | -40 | 66.71 | 13.26 | 75.35 | 16.02 | 104.0 | 800.1 | ✅ |
| SF | 1.32 | 27 | 67.12 | 10.56 | 75.29 | 15.99 | 103.3 | 800.1 | ✅ |
| SF | 1.32 | 125 | 66.61 | 8.24 | 76.07 | 15.94 | 102.8 | 800.1 | ❌ |
| FS | 1.08 | -40 | 65.37 | 17.16 | 65.32 | 16.38 | 107.3 | 799.9 | ✅ |
| FS | 1.08 | 27 | 65.36 | 14.00 | 64.48 | 16.29 | 105.9 | 799.9 | ✅ |
| FS | 1.08 | 125 | 63.56 | 11.25 | 64.46 | 16.23 | 104.9 | 799.9 | ✅ |
| FS | 1.2 | -40 | 66.62 | 17.31 | 65.22 | 16.38 | 107.3 | 800.0 | ✅ |
| FS | 1.2 | 27 | 67.36 | 14.14 | 64.29 | 16.29 | 105.8 | 800.0 | ✅ |
| FS | 1.2 | 125 | 67.32 | 11.45 | 64.14 | 16.23 | 105.0 | 800.0 | ✅ |
| FS | 1.32 | -40 | 66.98 | 17.40 | 65.19 | 16.38 | 107.3 | 800.0 | ✅ |
| FS | 1.32 | 27 | 67.83 | 14.23 | 64.24 | 16.29 | 105.8 | 800.0 | ✅ |
| FS | 1.32 | 125 | 68.04 | 11.53 | 64.06 | 16.23 | 104.9 | 800.0 | ✅ |

All 6 region outputs = 2 (saturation) in every corner: yes.

</details>

Raw ADE XL export: [`results/pvt/tb_ol_pvt.csv`](results/pvt/tb_ol_pvt.csv).

### 7.2 tb_fd (unity-gain buffer: slew rate)

Same 45 corners. Step 0.65 V → 1.0 V on the input, slew rate measured 10 %–90 % on `vout`.
The DC follower sweep starts at 0.1 V (at VCM = 0 the NMOS input pair is fully off and
Spectre found no DC solution in the FS/−40 °C/1.2 V corner).

| Spec | Requirement | Worst corner | Worst value | Best value | Result |
|---|---|---|---|---|---|
| Rising SR | ≈ 10 V/µs | SS, 1.08 V, 125 °C | 6.27 V/µs | 12.55 V/µs | ❌ 17 of 45 corners below 10 V/µs (both edges) |
| Falling SR | ≈ 10 V/µs | SS, 1.08 V, 125 °C | −7.73 V/µs | −11.63 V/µs | |
| **True slew rate** `ymax(deriv(VT("/vout")))` | ≥ 10 V/µs | — | **11.22 V/µs** | 14.36 V/µs | ✅ all 45 |
| Follower upper input (slope < 0.9) | — | FS, 1.08 V, 125 °C | 0.958 V | 1.289 V | ✅ ≥ ICMR top from tb_ol |

**Observations**

- **28 of 45 corners meet 10 V/µs; 17 fail.** All failures are hot (125 °C) or slow-NMOS
  (SS/SF) corners; the worst is SS, 1.08 V, 125 °C at 6.3 / −7.7 V/µs.
- The tail current is nearly constant across corners (15.9–16.4 µA from tb_ol), so the true
  slew limit I5/Cc ≈ 16 µA / 1.1 pF ≈ 14.5 V/µs barely changes. Yet the measured value
  varies 2×, and it tracks GBW closely (SS/125 °C: GBW 7.9 MHz → 6.3 V/µs; FF/−40 °C:
  18.1 MHz → 12.5 V/µs). With a 0.35 V step, most of the 10–90 % edge is **linear
  (GBW-limited) settling, not slewing**, so this number is really a large-signal speed figure.
- **Confirmed:** the peak output slope `ymax(deriv(VT("/vout")))`, the true slew rate, is
  **11.22–14.36 V/µs across all 45 corners**, close to I5/Cc ≈ 14.5 V/µs. So the op-amp meets
  the 10 V/µs slew-rate spec everywhere; what drops when hot is the 10–90 % edge speed, which
  is set by GBW. If that edge speed matters, raise gm1 (wider input pair or more tail current).

<details>
<summary>All 45 tb_fd corners</summary>

| Process | VDD (V) | T (°C) | SR rise (V/µs) | SR fall (V/µs) | Follower upper input (V) | \|SR\| ≥ 10 V/µs |
|---|---|---|---|---|---|---|
| NN | 1.08 | -40 | 11.48 | -11.08 | 1.030 | ✅ |
| NN | 1.08 | 27 | 10.28 | -10.31 | 1.016 | ✅ |
| NN | 1.08 | 125 | 8.53 | -9.09 | 0.999 | ❌ |
| NN | 1.2 | -40 | 11.77 | -11.20 | 1.152 | ✅ |
| NN | 1.2 | 27 | 10.82 | -10.52 | 1.140 | ✅ |
| NN | 1.2 | 125 | 9.60 | -9.52 | 1.122 | ❌ |
| NN | 1.32 | -40 | 11.83 | -11.22 | 1.273 | ✅ |
| NN | 1.32 | 27 | 10.87 | -10.54 | 1.262 | ✅ |
| NN | 1.32 | 125 | 9.68 | -9.55 | 1.245 | ❌ |
| SS | 1.08 | -40 | 10.37 | -10.41 | 1.014 | ✅ |
| SS | 1.08 | 27 | 8.77 | -9.36 | 0.997 | ❌ |
| SS | 1.08 | 125 | 6.27 | -7.73 | 0.973 | ❌ |
| SS | 1.2 | -40 | 10.93 | -10.65 | 1.137 | ✅ |
| SS | 1.2 | 27 | 9.75 | -9.73 | 1.121 | ❌ |
| SS | 1.2 | 125 | 8.31 | -8.47 | 1.097 | ❌ |
| SS | 1.32 | -40 | 10.98 | -10.67 | 1.260 | ✅ |
| SS | 1.32 | 27 | 9.86 | -9.76 | 1.243 | ❌ |
| SS | 1.32 | 125 | 8.44 | -8.52 | 1.221 | ❌ |
| FF | 1.08 | -40 | 12.21 | -11.50 | 1.038 | ✅ |
| FF | 1.08 | 27 | 11.24 | -10.88 | 1.028 | ✅ |
| FF | 1.08 | 125 | 9.88 | -9.88 | 1.014 | ❌ |
| FF | 1.2 | -40 | 12.42 | -11.62 | 1.161 | ✅ |
| FF | 1.2 | 27 | 11.59 | -11.02 | 1.151 | ✅ |
| FF | 1.2 | 125 | 10.50 | -10.12 | 1.138 | ✅ |
| FF | 1.32 | -40 | 12.48 | -11.63 | 1.282 | ✅ |
| FF | 1.32 | 27 | 11.62 | -11.05 | 1.273 | ✅ |
| FF | 1.32 | 125 | 10.56 | -10.14 | 1.261 | ✅ |
| SF | 1.08 | -40 | 10.37 | -10.53 | 1.046 | ✅ |
| SF | 1.08 | 27 | 9.05 | -9.53 | 1.037 | ❌ |
| SF | 1.08 | 125 | 7.30 | -8.00 | 1.022 | ❌ |
| SF | 1.2 | -40 | 10.59 | -10.63 | 1.168 | ✅ |
| SF | 1.2 | 27 | 9.38 | -9.72 | 1.159 | ❌ |
| SF | 1.2 | 125 | 7.86 | -8.24 | 1.144 | ❌ |
| SF | 1.32 | -40 | 10.60 | -10.64 | 1.289 | ✅ |
| SF | 1.32 | 27 | 9.43 | -9.73 | 1.280 | ❌ |
| SF | 1.32 | 125 | 7.91 | -8.27 | 1.267 | ❌ |
| FS | 1.08 | -40 | 11.79 | -11.25 | 0.997 | ✅ |
| FS | 1.08 | 27 | 10.31 | -10.42 | 0.981 | ✅ |
| FS | 1.08 | 125 | 7.95 | -9.13 | 0.958 | ❌ |
| FS | 1.2 | -40 | 12.52 | -11.45 | 1.121 | ✅ |
| FS | 1.2 | 27 | 11.75 | -10.85 | 1.104 | ✅ |
| FS | 1.2 | 125 | 10.69 | -10.04 | 1.082 | ✅ |
| FS | 1.32 | -40 | 12.55 | -11.49 | 1.244 | ✅ |
| FS | 1.32 | 27 | 11.81 | -10.88 | 1.228 | ✅ |
| FS | 1.32 | 125 | 10.84 | -10.08 | 1.207 | ✅ |

</details>

Raw ADE XL export: [`results/pvt/tb_fd_pvt.csv`](results/pvt/tb_fd_pvt.csv).

### 7.3 tb_cmrr (CMRR, PSRR+, PSRR− at 10 Hz)

Same 45 corners, three tests (AC source on the inputs, on vdd, on vss).

| Spec | Requirement | Worst corner | Worst value | Best value | Result |
|---|---|---|---|---|---|
| CMRR | ≥ 70 dB | SS, 1.2 V, 125 °C | 73.19 dB | 78.38 dB | ✅ all 45 |
| PSRR+ | ≥ 60 dB | SS, 1.08 V, 125 °C | 65.17 dB | 73.19 dB | ✅ all 45 |
| PSRR− | ≥ 60 dB | SS, 1.08 V, 125 °C | 80.15 dB | 131.9 dB* | ✅ all 45 |

**Observations**

- All three pass in every corner.
- PSRR+ has the least margin (5 dB at worst). It is lowest at **VDD = 1.08 V** in every process
  and in all SF corners; 21 of 45 corners are below 70 dB, though all are above the 60 dB spec.
- At 125 °C in the slow-NMOS corners (SS, SF), CMRR drops by ~4–5 dB and PSRR− by ~15–30 dB, as ro of the
  tail/mirror NMOS falls.
- \* PSRR− values above ~110 dB (e.g. 131.9 dB at NN, 1.32 V, 27 °C) are where two coupling
  paths cancel at 10 Hz; they are numerical nulls, not a real improvement. With ideal matching
  these are upper bounds; Monte Carlo mismatch will lower CMRR and PSRR.

<details>
<summary>All 45 tb_cmrr corners</summary>

| Process | VDD (V) | T (°C) | CMRR (dB) | PSRR+ (dB) | PSRR− (dB) | CMRR ≥ 70, PSRR ≥ 60 |
|---|---|---|---|---|---|---|
| NN | 1.08 | -40 | 77.01 | 69.04 | 99.74 | ✅ |
| NN | 1.08 | 27 | 77.66 | 68.99 | 105.00 | ✅ |
| NN | 1.08 | 125 | 76.42 | 67.76 | 104.10 | ✅ |
| NN | 1.2 | -40 | 76.45 | 70.46 | 102.90 | ✅ |
| NN | 1.2 | 27 | 77.04 | 70.98 | 110.20 | ✅ |
| NN | 1.2 | 125 | 76.14 | 70.89 | 102.10 | ✅ |
| NN | 1.32 | -40 | 76.24 | 70.93 | 108.30 | ✅ |
| NN | 1.32 | 27 | 76.89 | 71.48 | 131.90 | ✅ |
| NN | 1.32 | 125 | 76.14 | 71.53 | 100.10 | ✅ |
| SS | 1.08 | -40 | 78.31 | 68.77 | 111.20 | ✅ |
| SS | 1.08 | 27 | 78.09 | 68.05 | 97.99 | ✅ |
| SS | 1.08 | 125 | 73.76 | 65.17 | 80.15 | ✅ |
| SS | 1.2 | -40 | 77.39 | 70.83 | 127.20 | ✅ |
| SS | 1.2 | 27 | 77.19 | 71.16 | 97.46 | ✅ |
| SS | 1.2 | 125 | 73.19 | 70.66 | 80.91 | ✅ |
| SS | 1.32 | -40 | 77.13 | 71.40 | 112.00 | ✅ |
| SS | 1.32 | 27 | 77.07 | 71.85 | 96.17 | ✅ |
| SS | 1.32 | 125 | 73.33 | 71.73 | 81.11 | ✅ |
| FF | 1.08 | -40 | 75.94 | 69.03 | 97.64 | ✅ |
| FF | 1.08 | 27 | 76.67 | 69.36 | 99.27 | ✅ |
| FF | 1.08 | 125 | 76.17 | 68.62 | 102.40 | ✅ |
| FF | 1.2 | -40 | 75.54 | 70.16 | 100.10 | ✅ |
| FF | 1.2 | 27 | 76.32 | 70.79 | 102.40 | ✅ |
| FF | 1.2 | 125 | 75.96 | 70.77 | 105.60 | ✅ |
| FF | 1.32 | -40 | 75.35 | 70.58 | 104.10 | ✅ |
| FF | 1.32 | 27 | 76.21 | 71.19 | 106.40 | ✅ |
| FF | 1.32 | 125 | 75.93 | 71.20 | 110.30 | ✅ |
| SF | 1.08 | -40 | 78.38 | 68.11 | 117.40 | ✅ |
| SF | 1.08 | 27 | 78.00 | 68.11 | 98.69 | ✅ |
| SF | 1.08 | 125 | 73.51 | 66.87 | 81.24 | ✅ |
| SF | 1.2 | -40 | 77.94 | 69.09 | 115.40 | ✅ |
| SF | 1.2 | 27 | 77.72 | 69.40 | 97.17 | ✅ |
| SF | 1.2 | 125 | 73.57 | 68.86 | 81.43 | ✅ |
| SF | 1.32 | -40 | 77.70 | 69.46 | 106.40 | ✅ |
| SF | 1.32 | 27 | 77.58 | 69.77 | 95.81 | ✅ |
| SF | 1.32 | 125 | 73.64 | 69.29 | 81.51 | ✅ |
| FS | 1.08 | -40 | 75.74 | 68.89 | 95.71 | ✅ |
| FS | 1.08 | 27 | 76.98 | 68.29 | 97.76 | ✅ |
| FS | 1.08 | 125 | 77.17 | 65.73 | 102.30 | ✅ |
| FS | 1.2 | -40 | 74.63 | 71.47 | 96.99 | ✅ |
| FS | 1.2 | 27 | 75.50 | 72.08 | 98.78 | ✅ |
| FS | 1.2 | 125 | 75.33 | 72.00 | 102.40 | ✅ |
| FS | 1.32 | -40 | 74.44 | 72.14 | 99.34 | ✅ |
| FS | 1.32 | 27 | 75.37 | 72.88 | 101.30 | ✅ |
| FS | 1.32 | 125 | 75.29 | 73.19 | 105.90 | ✅ |

</details>

Raw ADE XL export: [`results/pvt/tb_cmrr_pvt.csv`](results/pvt/tb_cmrr_pvt.csv).

### 7.4 PVT summary

| Testbench | Specs | Corners passing |
|---|---|---|
| tb_ol | gain, GBW, PM, saturation | 45 / 45 |
| tb_fd | true slew rate (peak dV/dt) ≥ 10 V/µs | 45 / 45 (10–90 % edge rate: 28 / 45, GBW-limited when hot) |
| tb_cmrr | CMRR ≥ 70 dB, PSRR± ≥ 60 dB | 45 / 45 |

## 8. Monte Carlo (mismatch)

gpdk090 ships its mismatch statistics inside the device model files (`statistics { mismatch {...} }`
in `gpdk090_mos.scs`); there is no global-process block, so the runs use **mismatch only** at the
nominal corner (NN, 27 °C, VDD = 1.2 V). The stray gpdk180 `stat` include was removed first.

### 8.1 tb_ol — 200 samples

| Output | Mean | σ | Min | Max |
|---|---|---|---|---|
| **Input offset** `VDC("/vout") - VAR("vcm")` | **0.06 mV** | **6.41 mV** | −19.8 mV | 15.8 mV |
| DC gain | 67.40 dB | 0.10 dB | 67.16 dB | 67.71 dB |
| GBW | 12.61 MHz | 0.23 MHz | 11.92 MHz | 13.32 MHz |
| Phase margin | 70.45° | 0.33° | 69.71° | 71.47° |
| Tail current I(NM3) | 16.15 µA | 0.38 µA | 15.29 µA | 17.17 µA |
| I(PM2) | 104.6 µA | 1.86 µA | 100.3 µA | 110.1 µA |
| All devices in saturation | yes in all 200 | | | |

All 200 samples meet gain, GBW and PM; every device stays in saturation.

**Offset.** σ(Vos) = 6.4 mV (±19 mV at 3σ) is set by the small input pair: NM0/NM1 are
1.25 µm × 0.5 µm = 0.63 µm². Pelgrom, σ(ΔVth) ≈ A_VT/√(W·L) with A_VT ≈ 3.5 mV·µm, gives
≈ 4.4 mV per device and ≈ 6 mV for the pair, matching the simulation. Quadrupling the input-pair
area would halve σ(Vos) and also raise gm1 (helping GBW at hot corners).

![tb_ol Monte Carlo histograms](images/mc/tb_ol_mc_histograms.png)

### 8.2 tb_fd — 50 samples

| Output | Mean | σ | Min | Max |
|---|---|---|---|---|
| **True slew rate** `ymax(deriv(VT("/vout")))` | **13.47 V/µs** | 0.26 V/µs | 12.85 V/µs | 14.22 V/µs |
| Rising 10–90 % edge rate | 10.76 V/µs | 0.30 V/µs | 9.88 V/µs | 11.29 V/µs |
| Falling 10–90 % edge rate | −10.50 V/µs | 0.28 V/µs | −11.19 V/µs | −9.82 V/µs |
| Follower upper input | 1.140 V | 5.0 mV | 1.129 V | 1.151 V |

Mismatch barely moves speed (σ ≈ 2–3 %): the true slew rate is ≥ 12.85 V/µs in every sample.

![tb_fd Monte Carlo histograms](images/mc/tb_fd_mc_histograms.png)

### 8.3 tb_cmrr — 200 samples

| Output | Spec | Mean | Median | σ | Min | Max |
|---|---|---|---|---|---|---|
| CMRR | ≥ 70 dB | 78.87 dB | 77.00 dB | 8.68 dB | **65.19 dB** | 118.5 dB |
| PSRR+ | ≥ 60 dB | 71.82 dB | 70.96 dB | 4.75 dB | 64.99 dB | 101 dB |
| PSRR− | ≥ 60 dB | 87.16 dB | 84.47 dB | 10.37 dB | 68.47 dB | 123.6 dB |

- **CMRR falls below 70 dB in some samples** (minimum 65.2 dB). With perfect matching CMRR was
  77 dB; mismatch in the input pair and the PMOS mirror converts common-mode to differential
  signal. The distribution is skewed (mean > median, long upper tail from near-cancellations),
  so mean − 3σ is not meaningful here; the minimum is the useful number. Larger input-pair and
  mirror devices would tighten it.
- PSRR+ and PSRR− stay above 60 dB in every sample.
- ADE XL reported 4 output-evaluation errors (CMRR yield 99 %); the Spectre logs contain no
  errors, and those samples are left out of the statistics.

Raw ADE XL exports: [`results/mc/`](results/mc).

## 9. Layout, DRC and LVS

Drawn in Virtuoso Layout XL from the schematic and verified with Assura.

| Check | Result |
|---|---|
| DRC | ✅ no errors |
| LVS | ✅ schematic and layout match (0 net, device, pin and parameter mismatches) |
| Size | ≈ 67 µm × 73 µm, dominated by the compensation capacitor |

![Op-amp layout](images/layout/02_layout_full.png)

**Schematic changes made for layout** (total W, L, R and C unchanged):

- The ideal Cc became a gpdk090 `mimcap`: two 23.25 µm × 23.25 µm units in parallel, 1.1 pF.
- The ideal Rz became a `ressnpoly` resistor: 5 series segments of 0.5 µm × 11 µm, 1.1 kΩ.
- The transistors were split into fingers.

The nominal, PVT and Monte Carlo results in this report were simulated **before** these changes,
with ideal Cc and Rz and without layout parasitics. [Section 10](#10-post-layout-simulation) covers both.

**Problems found and fixed**

| Check | Problem | Fix |
|---|---|---|
| DRC | Via cuts oversized and too close together (64 errors) | Standard cuts: 0.12 µm contact, 0.14 µm Via1/Via2 |
| DRC | Metal3 closer than 2.5 µm (1 error) | Joined the two capacitor plates and rerouted Metal3 |
| LVS | One NM0 source finger left floating, extracted as an extra transistor | Metal1 strap joining both source fingers to `net20` |

The final LVS run uses the gpdk090 Assura technology setup and reports no extraction or comparison
problems.

| DRC | LVS |
|---|---|
| ![DRC clean](images/layout/01_drc_clean.png) | ![LVS match](images/layout/03_lvs_match.png) |

## 10. Post-layout simulation

Parasitic R and C (coupled) were extracted with Assura RCX into an `av_extracted` view. A `config`
view of each testbench swaps the op-amp schematic for that view; everything else is unchanged.
Conditions: typical corner, 27 °C, VDD = 1.2 V, VCM = 0.8 V.

| Parameter | Target | Pre-layout | Post-layout | Status |
|---|---|---|---|---|
| DC gain | ≥ 60 dB | 67.40 dB | **67.36 dB** | ✅ |
| GBW | ≈ 10 MHz | 12.59 MHz | **11.75 MHz** | ✅ |
| Phase margin | ≥ 60° | 70.4° | **71.6°** | ✅ |
| True slew rate, rising (peak dV/dt) | ≥ 10 V/µs | 13.47 V/µs (Monte Carlo mean) | **12.57 V/µs** | ✅ |
| 10–90 % edge rate, rising | ≥ 10 V/µs | 10.82 V/µs | **9.96 V/µs** | ⚠️ 0.4 % under |
| 10–90 % edge rate, falling | ≥ 10 V/µs | 10.52 V/µs | **9.82 V/µs** | ⚠️ 1.8 % under |
| Follower upper input (slope < 0.9) | ≥ 1.0 V | 1.140 V | **1.136 V** | ✅ |
| CMRR (low frequency) | ≥ 70 dB | 77.04 dB | **77.05 dB** | ✅ |
| PSRR+ (low frequency) | ≥ 60 dB | 70.98 dB | **70.91 dB** | ✅ |
| PSRR− (low frequency) | ≥ 60 dB | 110.20 dB | **109.7 dB** | ✅ |

- DC behaviour (gain, CMRR, PSRR) is practically unchanged.
- GBW falls 6.7 %. Extraction adds about **98 fF directly across Cc** (`net25`–`net024`), roughly 9 %
  on top of 1.1 pF, and GBW ∝ 1/Cc. Most of it probably comes from the large capacitor plates, and
  part may already be in the `mimcap` model. A slightly smaller capacitor would compensate.
- The 10–90 % edge rate follows GBW (see [section 7.2](#7-pvt-corners)) and ends just under 10 V/µs.
- The pre-layout column uses the ideal Cc and Rz, so the difference also includes the change to
  the PDK `mimcap` and `ressnpoly` devices, not only the wiring.
- The currents in the tb_ol capture are per finger (the extracted netlist lists each finger as a device): PM2 10.47 µA × 10 ≈ 104.7 µA
  (pre-layout 104.5 µA).
- Corners and Monte Carlo were not repeated on the extracted view.

| Extracted view | Parasitic R and C (zoomed) |
|---|---|
| ![Extracted view](images/layout/04_av_extracted.png) | ![Parasitics](images/layout/05_parasitics_zoom.png) |

![tb_ol post-layout](images/post_layout/01_tb_ol_post_layout.png)
![tb_fd post-layout](images/post_layout/02_tb_fd_post_layout.png)
![tb_cmrr post-layout](images/post_layout/03_tb_cmrr_post_layout.png)

Values: [`results/post_layout/post_layout_nominal.csv`](results/post_layout/post_layout_nominal.csv).

## 11. Known limitations

- After layout the nominal 10–90 % edge rate is 9.96 / 9.82 V/µs, just under 10 V/µs.
- The input pair is placed side by side, not common-centroid, so process gradients can add offset.
- PSRR+ degrades at 20 dB/decade above ~2 kHz (Miller Cc feedthrough). Indirect (cascode)
  compensation would improve it.
- Input offset σ = 6.4 mV (±19 mV at 3σ) from the small 1.25 µm × 0.5 µm input pair.
- With mismatch, CMRR can fall to ≈ 65 dB (below the 70 dB target) in some samples.
- The 10–90 % edge rate of the buffer drops below 10 V/µs at hot / slow-NMOS corners because
  GBW falls; the true slew rate stays ≥ 11.2 V/µs.
- A larger input pair (and mirror), e.g. 4× the area, would reduce the offset and improve CMRR, and
  also raises gm1 and GBW.
- The three pre-layout testbench netlists were exported before the stray gpdk180 `stat` include was
  removed; it did not affect the gpdk090 devices.

## Next steps

**Done:** the full flow is complete: design, three testbenches, PVT corners (45 each), Monte Carlo,
layout, DRC, LVS, parasitic extraction and nominal post-layout simulation.

**Possible improvements** (not started):

- [ ] Reduce Cc by about 8 % (to ≈ 1.0 pF) to offset the ~98 fF of extracted capacitance across it and
      bring the post-layout 10–90 % edge rate back above 10 V/µs; then recheck phase margin.
- [ ] Enlarge the input pair and mirror (about 4× the area) to lower the input offset and keep CMRR
      above 70 dB with mismatch.
- [ ] Redraw the input pair as a common-centroid layout with dummy devices.
- [ ] Run PVT corners on the extracted view; so far they are pre-layout only.
- [ ] Measure the falling-edge peak slew rate after layout.
- [ ] Improve high-frequency PSRR+ with indirect (cascode) compensation.

---

## Repository layout

```
.
├── README.md            this report
├── netlists/            auCdl netlist of the op-amp, Spectre netlists of the 3 testbenches, post-layout netlist
├── layout/              op-amp layout (GDSII)
├── results/pvt/         ADE XL corner exports (CSV)
├── results/mc/          ADE XL Monte Carlo summaries (CSV)
├── results/post_layout/ pre- vs post-layout values (CSV)
└── images/
    ├── 01–04            schematics (op-amp, tb_ol, tb_fd, tb_cmrr)
    ├── 05–10            waveforms (Bode, transient/DC, slew rate, CMRR, PSRR+, PSRR−)
    ├── 11–14            ADE XL result tables
    ├── pvt/             PVT corner plots
    ├── mc/              Monte Carlo histograms
    ├── layout/          layout, DRC, LVS and extracted view
    ├── post_layout/     post-layout result tables
    └── history/         initial schematic and pre-fix results
```

Tools: Cadence Virtuoso (Schematic Editor, Layout XL, ADE XL, Spectre), Assura, gpdk090 generic PDK.
