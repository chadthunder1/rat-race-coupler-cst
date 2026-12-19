# 2.4 GHz Microstrip Rat-Race (180° Hybrid) Coupler: CST Studio Suite

Design and full-wave simulation of a 2.4 GHz microstrip rat-race coupler on FR-4, built and simulated in CST Studio Suite (Learning Edition) with the time-domain solver.

A rat-race coupler is a four-port passive network that splits a signal equally between two output ports with either a 0° or a 180° phase difference, depending on which input port is driven.

## Design summary

| Parameter | Value |
|---|---|
| Centre frequency | 2.4 GHz |
| Port impedance Z₀ | 50 Ω |
| Ring impedance | √2 · Z₀ = 70.7 Ω |
| Substrate | FR-4 (lossy), εr = 4.4, tan δ = 0.02, μr = 1 |
| Substrate height h | 1.6 mm |
| Copper thickness | 0.035 mm |
| 50 Ω feed width | about 3.05 mm |
| 70.7 Ω ring width | about 1.6 mm |
| Guided wavelength λg | about 70 mm |
| Ring circumference | 1.5 λg ≈ 105 mm |
| Ring radii (inner / mean / outer) | 16.0 / 16.8 / 17.6 mm |
| Substrate size | 80 × 65 mm |

Ports sit at 0°, 60°, 120° and 180° on the ring (ports 1, 2, 3 and 4). Three arcs are λg/4 long (60° each) and the fourth is 3λg/4 (180°).

| Excited port | Behaviour |
|---|---|
| Port 3 (Σ) | Ports 2 and 4 in phase, port 1 isolated |
| Port 1 (Δ) | Ports 2 and 4 180° apart, port 3 isolated |

## Repository contents

```
.
├── ratrace_openended.cst   CST project file (open this one)
├── Model/                  CST model data (geometry, materials, ports, solver settings)
└── README.md
```

Solver results (`Result/`), mesh cache and temporary folders are excluded through `.gitignore`. They are regenerated when you run the simulation.

## How to open and run

1. Install CST Studio Suite (the Learning Edition is enough).
2. Copy the project to a local folder such as `C:\CST`. **Do not run it from OneDrive**, because sync locks can stop CST writing its result folder.
3. Open `ratrace_openended.cst`.
4. Click **Simulation → Setup Solver → Start**.
5. Under **1D Results → S-Parameters**, plot S11, S21, S31 and S41 in dB. Switch the plot to **Phase** to check the output phase difference.

## Simulation setup

- Solver: time domain, frequency range 2.0 to 2.8 GHz, accuracy −40 dB.
- Boundaries: open (add space) on X and Y sides and Zmax; **Zmin = electric (Et = 0)** acts as the ground plane.
- Ports: four waveguide ports at the feed ends, each covering the strip, the substrate and the air above it (Z from 0 to 10 mm). **Every port points into the board.** A wrongly oriented port sends the signal into air and gives a useless response with almost no transmission.
- The Learning Edition limits the mesh to 100,000 cells, so the mesh was coarsened and the frequency range narrowed to stay under it.

## Results at 2.4 GHz

| Parameter | Target | Simulated |
|---|---|---|
| S11 (port 1 return loss) | below −20 dB | about −22.8 dB |
| S22, S33 (ports 2 and 3 return loss) | below −20 dB | about −17.5 dB |
| S21 / S41 (port 1 excited) | about −3 dB | −3.08 dB / −3.21 dB |
| S23 / S43 (port 3 excited) | about −3 dB | −3.36 dB / −3.09 dB |
| S31 (isolation) | below −20 dB | about −23.6 dB |
| Amplitude imbalance | below 0.3 dB | 0.13 dB (port 1), 0.27 dB (port 3) |
| Phase difference, port 1 excited | 180° | about 175° |
| Phase difference, port 3 excited | 0° | about −4° |

Other observations:

- The metrics peak at slightly different frequencies: deepest isolation near 2.17 GHz, equal power split near 2.35 GHz, exactly 180° near 2.57 GHz. 2.4 GHz sits in the middle of these.
- S11 and S31 stay below −20 dB from 2.0 GHz up to about 2.55 GHz.
- Reciprocity holds (S12 = S21, S13 = S31), and the port 1 output powers sum to about 0.98.
- The simulated insertion loss (about 0.1 dB) is lower than expected for FR-4 with tan δ = 0.02, so check the loss-tangent setting if you reuse the model.

## Tuning

If the response is not centred where you want it, scale the ring radius by f_actual / f_target, rebuild the feeds to match, and re-run.

## Possible improvements

- Use a low-loss substrate such as Rogers RO4003C (εr = 3.38, tan δ = 0.0027) for lower insertion loss and a sharper response.
- Tune the ring and junctions with the CST optimizer to bring S22 and S33 below −20 dB.
- Fabricate the board and compare measured S-parameters with the simulation.

## References

1. D. M. Pozar, *Microwave Engineering*, 4th ed., Wiley, 2012.
2. E. O. Hammerstad and O. Jensen, "Accurate models for microstrip computer-aided design," *IEEE MTT-S Int. Microwave Symp. Dig.*, 1980.
3. CST Studio Suite, Dassault Systèmes, Help documentation.

## Author

Narayan Aravind, B.Tech Electronics and Telecommunication Engineering, KIIT Deemed to be University, Bhubaneswar.
