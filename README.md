<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="CorSense Electronic Stethoscope Banner" src="docs/assets/banner-light.svg">
</picture>

<p align="left">
  <img src="https://img.shields.io/badge/Domain-All--Analog%20Biomedical-1E3A8A?style=flat-square" alt="All-Analog"/>
  <img src="https://img.shields.io/badge/Op--Amps-TL072%20%7C%20LM386-0EA5E9?style=flat-square" alt="Op-Amps"/>
  <img src="https://img.shields.io/badge/Passband-20--600%20Hz%20Switchable-334155?style=flat-square" alt="Passband"/>
  <img src="https://img.shields.io/badge/Simulation-LTspice%20Verified-475569?style=flat-square" alt="LTspice"/>
  <img src="https://img.shields.io/badge/License-MIT-64748B?style=flat-square" alt="MIT License"/>
</p>

**CorSense** is a fully analog electronic stethoscope designed to capture faint cardiac and pulmonary sounds using a source-amplified electret condenser microphone, switchable Butterworth Sallen-Key filters (Bell & Diaphragm modes), and a low-distortion headphone driver.

---

## Key Specifications

| Parameter | Design Value |
| :--- | :--- |
| **Acoustic Transducer** | Electret Condenser Microphone (ECM) in shielded chest-piece |
| **Pre-Amplifier Stage** | `TL072` JFET-input Op-Amp — `~22x` (`26.6 dB`) active gain at source |
| **Bell Mode (Heart S1–S4)** | 2nd-Order Sallen-Key Butterworth LPF (`fc ≈ 103–120 Hz`, `K = 1.59`) |
| **Diaphragm Mode (Lungs / S1–S2)** | 2nd-Order Sallen-Key Butterworth HPF (`fc ≈ 154 Hz`, band up to `600+ Hz`) |
| **Power Amplifier** | `LM386` / Class AB Audio Stage — **`1.35 Vpp`** into `32 Ω` stereo headphones |
| **Power Supply** | Dual-rail `±9 V` battery architecture with reservoir decoupling |

---

## Signal Conditioning Chain

```mermaid
flowchart LR
    MIC["Electret Mic<br/>(Chest-Piece)"] --> PRE["TL072 Pre-Amp<br/>Gain ~22x (26.6 dB)"]
    PRE --> SW{"SPDT Mode<br/>Selector"}
    SW -- "Bell Mode" --> LPF["Sallen-Key LPF<br/>fc < 120 Hz<br/>(Heart S3/S4)"]
    SW -- "Diaphragm Mode" --> HPF["Sallen-Key HPF<br/>fc > 154 Hz<br/>(Lungs & S1/S2)"]
    LPF --> POT["10 kΩ Log<br/>Volume Pot"]
    HPF --> POT
    POT --> AMP["LM386 / Class AB<br/>Audio Power Amp"]
    AMP --> OUT["3.5 mm TRS Jack<br/>32 Ω Headphones (1.35 Vpp)"]
```

---

## Engineering Highlights

- **Active Chest-Piece SNR Boost:** Placed the `TL072` preamplifier directly beside the electret microphone inside the chest-piece so faint physiological signals are amplified *before* traveling down the cable, rejecting 50 Hz mains hum and EMI.
- **Maximally Flat Butterworth Filtering:** Engineered 2nd-order Sallen-Key filter stages using `1%` tolerance metal-film resistors and C0G/film capacitors with fixed gain `K = 1 + 33 kΩ / 56 kΩ = 1.589` for flat passband response without ringing.
- **Dual-Mode Auscultation:** Implemented an SPDT toggle switch allowing clinicians to isolate deep low-frequency cardiac sounds (Bell Mode) or broader respiratory/heart harmonics (Diaphragm Mode).
- **Simulation-to-Hardware Verification:** Validated transient and AC frequency responses in **LTspice** ([`simulation/corsense_stethoscope.asc`](simulation/corsense_stethoscope.asc)), verified waveforms on oscilloscope hardware bench tests, and designed a dual-board SMD PCB and custom 3D enclosure.

---

## Circuit Schematic & Switchable Filter Design

![Switchable Bell and Diaphragm Stethoscope Schematic](docs/images/switchable-filter-schematic.jpg)

---

## Filter Design Equations

For the equal-component 2nd-order Sallen-Key Butterworth topology (`R1 = R2 = R`, `C1 = C2 = C`):

- **Cutoff Frequency:** $f_c = \frac{1}{2\pi R C}$
  - **Bell Mode (LPF):** $R = 33\text{ k}\Omega,\ C = 47\text{ nF} \implies f_c \approx 102.6\text{ Hz}$
  - **Diaphragm Mode (HPF):** $R = 22\text{ k}\Omega,\ C = 47\text{ nF} \implies f_c \approx 153.9\text{ Hz}$
- **Butterworth Passband Gain ($Q = 0.707$):** $K = 1 + \frac{R_f}{R_g} = 1 + \frac{33\text{ k}\Omega}{56\text{ k}\Omega} = 1.589$

---

## Repository Structure

```text
corsense-electronic-stethoscope/
├── simulation/
│   ├── corsense_stethoscope.asc   # Full LTspice schematic & transient setup
│   └── README.md                  # Simulation notes & model dependencies
├── pcb/
│   └── README.md                  # Dual-board SMD PCB architecture
├── docs/
│   ├── assets/                    # Light/Dark adaptive SVG headers
│   └── images/                    # Switchable filter circuit schematic
├── .gitignore
└── LICENSE
```

---

## License

Released under the [MIT License](LICENSE).
