# Two-Stage Miller-Compensated CMOS Op-Amp (gpdk090, 1.2 V)

Design, hand calculation and simulation of a two-stage operational amplifier in the
Cadence **gpdk090** (90 nm) process, using Virtuoso Schematic Editor and **ADE XL** with Spectre.

**Status:** all specifications met at the nominal corner (TT, 27 °C, VDD = 1.2 V).
PVT corners and Monte Carlo are the next step (see [Next steps](#next-steps)).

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
| [`opamp_2_stage.cdl`](netlists/opamp_2_stage.cdl) | auCdl netlist of the op-amp cell alone |
| [`tb_ol.scs`](netlists/tb_ol.scs) | Spectre netlist of the open-loop testbench (includes the op-amp subcircuit) |
| [`tb_fd.scs`](netlists/tb_fd.scs) | Spectre netlist of the unity-gain buffer testbench |
| [`tb_cmrr.scs`](netlists/tb_cmrr.scs) | Spectre netlist of the CMRR / PSRR testbench |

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

## 7. Known limitations

- PSRR+ degrades at 20 dB/decade above ~2 kHz (Miller Cc feedthrough). Indirect (cascode)
  compensation would improve it.
- Slew rate (≈ 10.5 V/µs) and the ICMR upper edge (≈ 1.01 V) have little margin and are the
  most likely to fail at the slow corner / low supply.
- CMRR and PSRR values are with ideal matching; mismatch will lower them.
- The testbenches also include a stray `gpdk180 ... section=stat` model file. It does not
  affect the gpdk090 devices, but it must be removed (and the gpdk090 statistical models
  used instead) before running Monte Carlo.

## Next steps

- [ ] Remove the stray `gpdk180` model include from all three testbenches and make VDD a design variable.
- [ ] PVT corners on all three testbenches: process NN/SS/FF/SF/FS × temperature −40/27/125 °C × VDD 1.08/1.2/1.32 V.
- [ ] Monte Carlo (mismatch, ~100–200 runs) on tb_ol (input offset = `VDC("/vout") - VCM`) and tb_cmrr (CMRR, PSRR).
- [ ] Layout, DRC/LVS and post-layout simulation.

---

## Repository layout

```
.
├── README.md            this report
├── netlists/            auCdl netlist of the op-amp + Spectre netlists of the 3 testbenches
└── images/
    ├── 01–04            schematics (op-amp, tb_ol, tb_fd, tb_cmrr)
    ├── 05–10            waveforms (Bode, transient/DC, slew rate, CMRR, PSRR+, PSRR−)
    ├── 11–14            ADE XL result tables
    └── history/         initial schematic and pre-fix results
```

Tools: Cadence Virtuoso (Schematic Editor L, ADE XL, Spectre), gpdk090 generic PDK.
