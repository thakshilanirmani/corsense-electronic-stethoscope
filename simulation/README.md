# LTspice Circuit Simulation

Contains [`corsense_stethoscope.asc`](corsense_stethoscope.asc) — the complete all-analog LTspice simulation for the **CorSense** electronic stethoscope.

## Simulated Stages
1. **Input Source (`V3`):** `1 mV` sinusoidal test signal emulating electret condenser microphone output (`SINE(0 1m 50)` / `AC 1`).
2. **Pre-Amplifier (`U5`, TL072):** Inverting stage (`R3 = 2.2 kΩ`, `R4 = 47 kΩ`, `C2 = 4.7 µF`) delivering ~`21.4x` (`26.6 dB`) gain with high-pass DC blocking (`f_hp ≈ 15.4 Hz`).
3. **Bell Mode LPF (`U1`, TL072):** 2nd-order Butterworth Sallen-Key Low-Pass Filter (`R5 = R6 = 33 kΩ`, `C3 = C6 = 47 nF`, `fc ≈ 103 Hz`, gain `K = 1 + 33k/56k ≈ 1.59`).
4. **Diaphragm Mode HPF (`U4`, TL072):** 2nd-order Butterworth Sallen-Key High-Pass Filter (`R1 = R2 = 22 kΩ`, `C1 = C7 = 47 nF`, `fc ≈ 154 Hz`, gain `K ≈ 1.59`).
5. **Volume & Power Stage (`U3` 10 kΩ pot + `U2` LM386):** Audio power stage with Zobel compensation (`3.9 Ω` + `1 µF`) and `1000 µF` output coupling capacitor.

> **Note:** Running `corsense_stethoscope.asc` in LTspice requires standard third-party `TL072`, `LM386.sub`, and `pot.sub` SPICE models in your LTspice library path.
