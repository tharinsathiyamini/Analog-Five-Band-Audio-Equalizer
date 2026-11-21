# Five Band Audio Equalizer

An analog **Five-Band Audio Equalizer** with real-time logarithmic LED level indicators, designed and implemented by **Team SincWave** for the module **EN 2091: Laboratory Practice and Projects** at the Department of Electronic & Telecommunication Engineering, University of Moratuwa, Sri Lanka.

![Final Product](images/final_product.jpg)

---

## Overview

This project implements a high-fidelity (hi-fi) analog equalizer that partitions the audible frequency spectrum ($20\text{ Hz}$–$20\text{ kHz}$) into five distinct bands. Each band is isolated using a fourth-order active Multiple Feedback (MFB) Butterworth band-pass filter, independently adjusted via rotary potentiometers, and recombined through a variable scaling adder with master volume control. Six logarithmic LED bar graphs provide real-time visual feedback for each individual band and the combined output.

## Key Features

* **Five-Band Frequency Control:** Independent gain adjustment across five audio bands spanning $20\text{ Hz}$ to $20\text{ kHz}$.
* **4th-Order Active MFB Butterworth Filters:** Cascaded stagger-tuned 2nd-order stages delivering a flat passband ($0\text{ dB}$ nominal gain), $40\text{ dB/decade}$ roll-off per side, and phase-consistent recombination ($360^\circ$ net passband phase shift).
* **Master Volume Control:** Variable scaling adder to recombine all five bands with overall output level control.
* **Impedance Matching:** Dedicated input pre-amplifier and unity-gain output buffer interfacing with standard $3.5\text{ mm}$ TRS analog audio jacks.
* **Real-Time Audio Level Visualizer:** Six 10-segment LED bar graphs driven by LM3915N-1 logarithmic ($3\text{ dB}$/step) display driver ICs.
* **Low-Noise SMD Design:** Built with NE5532 low-noise audio op-amps and tight-tolerance SMD passive components on custom 2-layer PCBs under a $\pm 12\text{ V}$ dual supply.

---

## System Architecture

```text
3.5 mm Input ──► Input Pre-Amp ──┬──► Band 1 BPF (20 Hz–300 Hz)    ──► Gain Adj ──┬──► Variable Scaling Adder ──► Output Buffer ──► 3.5 mm Output
                                 ├──► Band 2 BPF (300 Hz–1 kHz)    ──► Gain Adj ──┤               │
                                 ├──► Band 3 BPF (1 kHz–4 kHz)     ──► Gain Adj ──┤               ▼
                                 ├──► Band 4 BPF (4 kHz–10 kHz)    ──► Gain Adj ──┤      6-Channel LM3915N-1
                                 └──► Band 5 BPF (10 kHz–20 kHz)   ──► Gain Adj ──┴──►   LED Bar Graph Display
```

![System Architecture Block Diagram](images/system_block_diagram.png)

---

## Frequency Bands & Filter Design

The fourth-order stagger-tuned Butterworth filter parameters were computed analytically in Python (`calculations/band_pass_filters.ipynb`) using `NumPy` and `SciPy`, following the MFB design methodology from *Op Amps for Everyone* (Texas Instruments).

| Band | Frequency Range | Center Freq. $f_m$ | Stage 1 $f_{m1}$ | Stage 2 $f_{m2}$ | Stage $Q_i$ | $C_1$ / $C_2$ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Band 1 (Bass)** | $20\text{ Hz}$ – $300\text{ Hz}$ | $77.46\text{ Hz}$ | $21.25\text{ Hz}$ | $282.39\text{ Hz}$ | $0.7668$ | $470\text{ nF}$ / $100\text{ nF}$ |
| **Band 2 (Low-Mid)** | $300\text{ Hz}$ – $1\text{ kHz}$ | $547.72\text{ Hz}$ | $340.27\text{ Hz}$ | $881.65\text{ Hz}$ | $1.2343$ | $15\text{ nF}$ / $10\text{ nF}$ |
| **Band 3 (Midrange)** | $1\text{ kHz}$ – $4\text{ kHz}$ | $2000.00\text{ Hz}$ | $1136.51\text{ Hz}$ | $3519.55\text{ Hz}$ | $1.0975$ | $4.7\text{ nF}$ / $2.2\text{ nF}$ |
| **Band 4 (High-Mid)** | $4\text{ kHz}$ – $10\text{ kHz}$ | $6324.56\text{ Hz}$ | $8944.30\text{ Hz}$ | $4472.12\text{ Hz}$ | $1.5812$ | $1.0\text{ nF}$ / $1.5\text{ nF}$ |
| **Band 5 (Treble)** | $10\text{ kHz}$ – $20\text{ kHz}$ | $14142.14\text{ Hz}$ | $18248.02\text{ Hz}$ | $10960.09\text{ Hz}$ | $2.0653$ | $1.0\text{ nF}$ / $1.0\text{ nF}$ |

---

## Hardware & Component Selection

| Component | Part / Specification | Purpose |
| :--- | :--- | :--- |
| **Operational Amplifier** | NE5532 (SOIC-8) | Pre-amp, MFB filters, gain stages, adder, and output buffer ($5\text{ V}/\mu\text{s}$ SR, $5\text{ nV}/\sqrt{\text{Hz}}$ noise) |
| **LED Display Driver** | LM3915N-1 ($\times 6$) | Logarithmic ($3\text{ dB}$/step) analog voltage sensing and LED bar driving |
| **LED Bar Graphs** | 2510SR ($\times 6$) | 10-segment multi-color visual audio level indicators |
| **Passive Components** | SMD Resistors (1%–5%) & Capacitors (5%–20%) | High precision, low parasitic inductance, and compact PCB layout |
| **Gain Controls** | $10\text{ k}\Omega$ Rotary Potentiometers ($\times 6$) | Five band gain controls and one master volume control |
| **Audio Connectors** | $3.5\text{ mm}$ TRS Audio Jacks ($\times 2$) | Standard analog audio input and output |
| **Power Supply** | $\pm 12\text{ V}$ Dual DC Supply | Headroom-safe operation for line-level audio signals |

---

## PCB & Enclosure Design

* **PCBs (Altium Designer):** Partitioned into two double-sided boards—the **Filters & Amplifiers PCB** (with test points `TP1`–`TP8` and continuous ground plane) and the **6-Channel LED Display PCB**.
* **Enclosure (SolidWorks):** Custom 3D-printed two-part sloped desktop housing ($151\text{ mm} \times 75\text{ mm} \times 87\text{ mm}$, $\text{L} \times \text{W} \times \text{H}$) with an angled top display panel for the six LED bars, front-mounted rotary knobs, and rear power/audio interfaces.

| Filters & Amplifiers PCB | LED Display PCB | Enclosure Assembly |
| :---: | :---: | :---: |
| ![Filters PCB](images/pcb_filters_2d.png) | ![LED PCB](images/pcb_led_2d.png) | ![Enclosure](images/enclosure_front.png) |

---

## Simulation & Testing

1. **LTspice Simulation:** Full circuit AC sweep (`.ac dec 1000 10 50k`) using the `NE5532.lib` SPICE model to verify passband flatness, $-3\text{ dB}$ cutoffs, and phase response.
2. **Breadboard Prototyping:** Verified individual filter responses and LED driver scaling using function generators and oscilloscopes.
3. **PCB Verification:** Tested the assembled PCBs, potentiometer controls, and LED bar graphs with live audio signals prior to final enclosure assembly.

![PCB Hardware Testing](images/pcb_testing.png)

---

## Repository Structure

```text
five-band-audio-equalizer/
├── calculations/        # Python Jupyter Notebook for 4th-order MFB filter calculations
├── docs/                # Project report (LaTeX/PDF), presentation slides, datasheets
├── enclosure/           # SolidWorks CAD files (.SLDPRT, .SLDASM) and 3D-print STL files
├── images/              # Diagrams, PCB renders, simulation plots, and hardware photos
├── pcb/                 # Altium schematics, PCB layouts, Gerber files, and BOM
├── simulations/         # LTspice .asc schematics, NE5532.lib, and Bode plots
├── .gitignore           # Excludes temporary Altium, LTspice, SolidWorks, Jupyter & LaTeX files
└── README.md            # Project overview and documentation
```

---

## Running the Filter Calculations

To reproduce or modify the filter component calculations locally:

```bash
pip install numpy scipy jupyter
jupyter notebook calculations/band_pass_filters.ipynb
```

---

## Team SincWave

| Index No. | Name |
| :--- | :--- |
| `240153K` | Eranda W.K.O. |
| `240546T` | Ranasinghe K.M.N.N. |
| `240669X` | Thiyamini M.W.T. |
| `240421G` | Manvidu E.M.K.I. |

---

## References

1. R. Mancini (Ed.), *Op Amps for Everyone*, 1st ed. Dallas, TX, USA: Texas Instruments, 2002.
2. International Electrotechnical Commission, *Preferred number series for resistors and capacitors*, IEC 60063:2015, Mar. 2015.
3. Texas Instruments, *NE5532 Dual Low-Noise Operational Amplifiers Datasheet*.
4. Texas Instruments, *LM3915 Dot/Bar Display Driver Datasheet*.