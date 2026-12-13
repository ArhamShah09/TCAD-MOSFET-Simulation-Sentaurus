# TCAD-Based MOSFET Device Simulation

A Technology Computer-Aided Design (TCAD) study of a MOSFET device carried out for the **Electronic Materials & Devices (EMD)** course during Semester 2.

The project uses **Synopsys Sentaurus TCAD** to visualize the simulated MOSFET structure, examine its doping distribution, and study device characteristics through simulation plots.

## Project Overview

Physical fabrication and measurement of semiconductor devices can be costly and time-consuming. TCAD tools make it possible to model device structures and investigate their electrical and material behaviour through numerical simulation.

This project focuses on a MOSFET structure and its simulated device characteristics using the Sentaurus environment.

## Objectives

- Understand the role of TCAD in semiconductor device design and analysis.
- Study the structure and operating principle of a MOSFET.
- Visualize the simulated device cross-section and doping profile.
- Examine doping concentration along selected cutlines in the device.
- Review simulated drain-current versus gate-voltage characteristics.

## Tools

- **TCAD platform:** Synopsys Sentaurus
- **Visualization:** Sentaurus Visual
- **Version visible in the project presentation:** Sentaurus Visual N-2017.09

## Simulation Work and Results

The supplied project presentation contains:

- Two-dimensional MOSFET device-structure and doping-distribution views.
- Multiple cutline plots showing doping concentration at different positions in the device.
- Simulated drain-current versus gate-voltage (Id–Vg) characteristics, including a logarithmic drain-current view.

The device cross-sections show heavily doped source/drain regions surrounding the channel region beneath the gate stack. The cutline plots illustrate how the doping concentration varies spatially across the simulated structure. The Id–Vg plot shows the simulated change in drain current as the gate voltage is swept.

The presentation includes the simulation output screenshots and plots. Numerical performance values are not quoted here because the supplied slides do not provide a complete, clearly labelled set of extracted metrics.

## Repository Contents

```text
TCAD-MOSFET-Simulation-Sentaurus/
├── Presentation/
│   └── TCAD_MOSFET_Simulation_EMD.pptx
├── Simulation-Figures/
│   └── (figures are available within the presentation)
└── README.md
```

## Project Documentation

The original presentation is included in `Presentation/`. It contains the project introduction, MOSFET and TCAD background, simulation result screenshots, doping cutline graphs, and Id–Vg simulation plots.

## Scope and Reproducibility

This repository preserves the available project presentation and its simulation evidence. The original Sentaurus input decks, process/device simulation scripts, parameter files, and raw result datasets are not included in the currently available project materials. Therefore, the simulation cannot be independently rerun from this repository alone.

No source code or simulation files have been reconstructed or represented as original project files.

## Team

- C. Pranav Balaji
- Arham Shah
- Anish Deshpande
- J. Ravi Bharathi

## Course

**Electronic Materials & Devices (EMD)**  
Semester 2
