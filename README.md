# DESI Solvent Flow Simulator v1.1

## What's new in v1.1

- **The spray now stays on.** In v1.0 it acted only at the first step, so the flow faded to almost nothing. Simulated flow patterns will look different from v1.0, including the example images below.
- Ridges at the left edge now block the incoming spray.
- This README no longer lists a wetting control, which the program does not have. The run instructions are corrected.

### Test data: v1.0 and v1.1 compared

Both versions were run for 1000 steps with the default settings (sprayer angle 72°, tip distance 5 mm, spray width 1.0, Gaussian profile, tau 1.0) and identical ridges. The table shows the mean forward speed between the ridges at x = 60, one fifth of the way across. The spray enters at a forward speed of 0.0062.

| Step | Parallel lines, v1.0 | Parallel lines, v1.1 | Whorl, v1.0 | Whorl, v1.1 |
| --- | --- | --- | --- | --- |
| 200 | 0.0000045 | 0.0017 | 0.0000019 | 0.00038 |
| 500 | 0.0000001 | 0.0030 | 0.0000003 | 0.0013 |
| 1000 | about 0 | 0.0037 | about 0 | 0.0022 |

In v1.0 the flow dies out. In v1.1 it keeps moving across the ridges.

**Limits of this data**

- The v1.1 flow is still rising slowly at step 1000, so it has not fully settled.
- Speeds are in lattice units, not physical units.
- v1.1 has not been compared with a real DESI experiment. The original code has, see [Publication](#publication).

![Forward speed at x = 60 over 1000 steps, v1.0 and v1.1](images/spray-speed-over-time.png)

The pictures below use one fixed colour scale. The program rescales its colours at every step, so a nearly dead flow can still look bright on screen.

![Flow over parallel ridges at five time steps, v1.0 and v1.1](images/spray-parallel-v1.0-vs-v1.1.png)

![Flow over whorl ridges at five time steps, v1.0 and v1.1](images/spray-whorl-v1.0-vs-v1.1.png)

## Version history

| Version | File | Changes |
| --- | --- | --- |
| v1.1 | `desi-solvent-simulator.ipynb` | Fixes listed above |
| v1.0 | [`older_versions/desi-solvent-simulator_v1.0.ipynb`](older_versions/desi-solvent-simulator_v1.0.ipynb) | First version |

## Publication

This simulator was used in a published study of DESI imaging of fingerprints:

> Krishna, R.; Millard, G.; Bradshaw, R.; Cole, L. M.; Francese, S. Dissecting the Suitability of DESI-MSI for Molecular Fingerprinting. *Anal. Chem.* **2026**. https://doi.org/10.1021/acs.analchem.5c08143

Figure 3 of the paper compares simulated solvent flow with experimental DESI ion images of fingerprints lying parallel and perpendicular to the sampling direction. The authors report that both show solvent running along the furrows of a parallel print, and spilling over the ridges of a perpendicular one.

**Settings used:** parallel ridges rotated by -32°, and whorl ridges; sprayer angle 72°, tip distance 1, spray width 1, Gaussian profile, tau 1.00.

**What the comparison covers**

- It was made with the original code (v1.0), in which the spray acts only at the first step. v1.1 has not been compared with experiment, and gives different flow pictures.
- It is a visual comparison, not a measured fit.
- The simulation shows only the flow of solvent, not the transport of analytes.

## Overview

This Python application simulates the Desorption Electrospray Ionization (DESI) solvent flow over various fingerprint ridge patterns using the Lattice Boltzmann Method (LBM). It provides a graphical user interface (GUI) for users to adjust simulation parameters and visualise the solvent flow in real-time. The current model is taking into account the fluid properties of the 95:5,Methanol:Water as the solvent system.

## Features

- Interactive GUI for adjusting DESI setup and fingerprint surface parameters
- Real-time visualization of solvent flow over the fingerprint surface
- Multiple ridge patterns: parallel lines, wavy lines, and whorls
- Adjustable parameters: spray angle, tip-to-surface distance, spray width, and more
- DESI schematic visualisation
- Added roughness to the fingerprint ridges to simulate real-life fingerprint morphology (NEW FEATURE)
- Added Tau slider to chnage the viscosity of solvents (NEW FEATURE)
  

## Dependencies

- NumPy
- Matplotlib
- PIL (Python Imaging Library)
- Tkinter
- SciPy

## Installation

1. Ensure you have Python 3.x installed on your system.
2. Install the required dependencies:
   ```bash
   pip install numpy matplotlib pillow scipy notebook
   ```
3. Clone this repository:
   ```bash
   git clone https://github.com/thealchemist26/desi-solvent-simulator.git
   cd desi-solvent-simulator
   ```

## Usage

Open the notebook and run its first cell:
```bash
jupyter notebook desi-solvent-simulator.ipynb
```

1. The main application window and a schematic window will appear.
2. Adjust the simulation parameters using the sliders and dropdown menus.
3. Click "Initialize Simulation" to start or reset the simulation.
4. Use the "Flow Time Step" slider to advance the simulation and observe the flow patterns.

## Key Components

### Simulation Parameters

- Fingerprint Ridge Type: Choose between parallel lines, wavy lines, arhc, loop or whorl patterns
- Ridge Pattern Rotation Angle: -180° to 180°
- DESI Sprayer Angle: 1° to 179°
- Tip to Surface Distance: 1mm to 10mm
- Spray Width Factor: 0.5 to 2.0
- Spray Profile Type: Gaussian or uniform

### Visualisation

- Main window: Color-coded representation of solvent flow velocity
- Optional ridge pattern overlay
- Separate window: DESI emitter setup schematic

## Lattice Boltzmann Method (LBM) Implementation

- D2Q9 LBM model
- 2D grid (300x100)
- 9 velocity directions
- Relaxation time (tau) set with a slider, 1.0 by default
- Collision and streaming steps for fluid dynamics

## Reference Table for Tau Value and Kinematic viscosity of different solvents

![image](https://github.com/user-attachments/assets/38214085-7592-4c77-bd15-576e984e268e)


## Limitations and Future Improvements

- Wetting is not modelled
- Speeds are in lattice units, not physical units
- Ridges stop the flow in a simplified way, and the top and bottom edges are joined
- Potential performance optimizations for larger simulations
- Opportunity for custom pattern import

## Contributing

Contributions to improve the simulation accuracy, add features, or optimize performance are welcome. Please submit pull requests or open issues for any bugs or suggestions.

## License

[MIT License]

Copyright (c) 2025 Rohith Krishna

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

[![Python Version](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Documentation Status](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](README.md)

Examples:

The GUI of the simulation software
![image](https://github.com/user-attachments/assets/40f89678-04b9-47ce-8064-14e8088ffd4e)

The simulation of DESI sovent flow over a whorl shape ridge pattern of fingerprint
![image](https://github.com/user-attachments/assets/3dd7ae1b-4872-427f-9586-7cfdd34fd52e)

The simulation of DESI sovent flow over a parallel shape ridge pattern of fingerprint
![image](https://github.com/user-attachments/assets/61ab198a-e542-471f-aa9f-a44ed9340696)

The simulation of DESI sovent flow over a arch shape ridge pattern of fingerprint

![image](https://github.com/user-attachments/assets/b7a174b8-3837-4200-86e7-4fbc0fdd141a)

The simulation of DESI sovent flow over a loop shape ridge pattern of fingerprint

![image](https://github.com/user-attachments/assets/6b4ba00f-9b41-4796-b9ed-e670ebb4084b)

The simulation of DESI sovent flow over a whorl shape ridge pattern of fingerprint (with roughness enabled) and a spray width of 2 vs 0.5 
![spray width 2](https://github.com/user-attachments/assets/6776ab5d-cdee-4b18-9478-55ec3d22d8e2)
![spray width 05](https://github.com/user-attachments/assets/05214062-4236-4991-be38-f3a582ddd7bc)



