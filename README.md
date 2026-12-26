# 5T OTA in 250 nm CMOS (Tanner EDA)

## Specifications
| Parameter | Value |
|---|---|
| Supply | VDD = 2.5 V, VSS = 0 V |
| Load | CL = 10 pF |
| Input common mode | 1.55 V |
| Reference current | 50 µA |
| M1, M2 (NMOS25) | 10u / 1u |
| M3, M4 (PMOS25) | 70u / 825n |
| M5, M6 (NMOS25) | 13u / 1u |

## Testbenches
All testbenches use VDD = 2.5 V and CL = 10 pF.

| Analysis | Input setup | Measured |
|---|---|---|
| AC, open loop | Both inputs at 1.55 V DC, with 1 V AC on Vin+ only; decade sweep, 100 Hz to 10 MHz, 10 points per decade | DC gain, −3 dB frequency, GBW, phase margin |
| DC transfer | Vin− at 1.55 V, Vin+ swept 1.50 to 1.60 V in 0.1 mV steps | Gain (slope), output swing |
| CMRR | Both inputs at 1.55 V DC with the same 1 V AC, ideal matched devices | Common-mode gain; CMRR = Ad (dB) − Acm (dB) |
| Transient | Unity-gain buffer (Out to Vin−); Vin+ pulse 1.35 to 1.75 V, TD = 100 ns, TR = TF = 1 ns, PW = 2 µs, PER = 4.2 µs | Rising and falling slew rate |

## Results (VCM = 1.55 V)
| Parameter | Simulated | Hand calculation |
|---|---|---|
| DC gain | 37.39 dB (74 V/V) | 37.4 dB (74.2 V/V) |
| −3 dB frequency | 64.8 kHz | 66.5 kHz |
| Gain-bandwidth product | 4.80 MHz | 4.93 MHz |
| Phase margin | 88.8° | about 90° (single dominant pole) |
| Output swing (gain ≥ 70% of peak) | 1.19 to 2.20 V (1.01 V) | n/a |
| Output swing (gain ≥ 10% of peak) | 0.98 to 2.37 V (1.39 V) | 0.98 to 2.39 V (1.41 V) |
| Slew rate, rising / falling | 5.22 / 4.88 V/µs | 5.12 V/µs |
| Common-mode gain Acm | −45.29 dB | about −43.8 dB |
| CMRR (ideal matching) | 82.68 dB | about 81 dB |
| ICMR (gain within 3 dB at upper end) | 0.8 to 2.3 V | n/a |
| Total static power | 253.08 µW | n/a |

CMRR assumes perfectly matched devices, so a fabricated circuit would be expected to do worse.

## AC response
![Bode plot](bode.png)

The low-frequency gain is 37.39 dB, the −3 dB frequency 64.8 kHz, the unity-gain frequency 4.80 MHz and the phase margin 88.8°.

## Operating point
Full device values: [operating_point.md](operating_point.md)

Vout = 1.92 V, tail node = 0.837 V, ID1 = ID2 = 25.6 µA, tail current = 51.2 µA. All transistors are in saturation.

Vth2 = 0.572 V, |Vdsat2| = 0.149 V, |Vdsat4| = 0.111 V, Vdsat5 = 0.174 V, gm2 = 309.9 µS, gds2 = 2.715 µS, gds4 = 1.462 µS.

## Hand calculations
- Gain = gm2 / (gds2 + gds4)
- f(−3 dB) = (gds2 + gds4) / (2π CL)
- GBW = gm2 / (2π CL)
- Slew rate = Itail / CL
- Vout,max = VDD − |Vdsat4|
- Vout,min = VCM − Vth2

## Input common-mode range
**Chosen ICMR: 0.8 to 2.3 V.**

The transistors stay saturated beyond 2.3 V, up to at least VDD = 2.5 V. The upper limit is set at 2.3 V because gain is lost above it.

| VCM | M1, M2 margin | gds2 | Estimated gain | Change |
|---|---|---|---|---|
| 1.55 V | 937 mV | 2.72 µS | 74.2 V/V (37.4 dB) | reference |
| **2.3 V** | 287 mV | 4.05 µS | 57.5 V/V (35.2 dB) | −2.2 dB |
| 2.5 V | 112 mV | 8.28 µS | 32.4 V/V (30.2 dB) | −7.2 dB |

Gain is estimated as gm2 / (gds2 + gds4) from each operating point. The criterion is a drop of no more than 3 dB from the 1.55 V value.

![Gain vs VCM](gain_vs_vcm.png)

As VCM rises, the tail node rises and VDS of M2 shrinks. This increases gds2 and lowers the gain. It also raises the minimum output, roughly V(tail) + Vdsat2: about 0.99 V at 1.55 V, 1.63 V at 2.3 V and 1.81 V at 2.5 V.

Saturation limits:
- ICMR(min) = VGS2 + Vdsat5, about 0.76 V.
- ICMR(max) = VDD − VSG3 + Vth1 = 2.5 − 0.582 + 0.708 = about 2.63 V, which is above the supply.

## Common-mode rejection
CMRR = Ad − Acm = 37.39 − (−45.29) = 82.68 dB. Hand estimate: Acm ≈ gds5 / (2 gm3).

## Power
The VDD source delivers 101.23 µA at 2.5 V, or **253.08 µW** in total. This includes the 50 µA reference branch. The 51.23 µA tail branch alone accounts for 128.08 µW.

## Output swing
Vin− was held at 1.55 V and Vin+ swept from 1.50 to 1.60 V in 0.1 mV steps. The gain is the slope of the curve, with a peak of 77.4 V/V at Vin+ = 1.5468 V.

![Transfer characteristic at 1.55 V](vtc_vcm_1p55.png)

The 10% limits agree closely with the saturation-based theory. The 70% range is the more practical one, as gain falls gradually near both ends.

## Effect of input common mode on swing
| VCM | Swing at 10% | Swing at 70% |
|---|---|---|
| 1.55 V | 0.98 to 2.37 V | 1.19 to 2.20 V |
| 0.8 V | 0.356 to 2.37 V | 0.58 to 2.18 V |
| 0.775 V | 0.335 to 2.37 V | 0.56 to 2.18 V |

![Gain vs output level](gain_vs_vout.png)

Lowering VCM lowers the minimum output, while the maximum stays almost unchanged. The tail transistor has very little saturation margin at 0.775 V.

## Conclusion
At VCM = 1.55 V the OTA gives 37.4 dB gain, 4.80 MHz GBW and 88.8° phase margin with a 10 pF load. Gain, bandwidth and slew rate agree closely with hand calculations. The high-gain output swing is 1.01 V; a lower common mode increases it, at the cost of tail-device headroom.
