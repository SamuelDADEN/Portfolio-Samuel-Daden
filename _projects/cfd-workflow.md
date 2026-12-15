---
title: "CFD Workflow"
subtitle: "From parametric geometry to aerodynamic analysis via RANS simulation, with preparation for surrogate modelling and prediction."
category: "Computational Aerodynamics"
icon: "🌀"
summary: "Tool developed during my internship at ISAE-SUPAERO (DCAS department) to run preliminary RANS CFD studies and compare geometric configurations for early-stage aircraft design. It covers the whole chain: a parametric aircraft model built from OpenVSP or CATIA geometry, meshing and RANS simulation with OpenFOAM, and post-processing with ParaView. The results feed surrogate models built with SMT and PyTorch, to correct simulation error and predict future configurations."
tools: [OpenVSP, CATIA, OpenFOAM, ParaView, SMT, PyTorch, Python]
keywords: [CFD, RANS, parametric geometry, surrogate modelling, preliminary aircraft design, OpenFOAM]
image: /assets/images/cfd-flow-streamlines.png
images:
  - src: /assets/images/cfd-geometry.png
    caption: "Fig. 1 — Parametric geometry definition"
  - src: /assets/images/cfd-yplus.png
    caption: "Fig. 2 — Wall y+ on the wing surface, used to check the mesh"
  - src: /assets/images/cfd-drag-production.png
    caption: "Fig. 3 — Drag production map, top view"
  - src: /assets/images/cfd-flow-streamlines.png
    caption: "Fig. 4 — Velocity magnitude and streamlines (ParaView)"
order: 0
---

## Overview

This tool was developed at the **DCAS department** (design and optimisation of aerospace vehicles) of ISAE-SUPAERO to run **preliminary CFD RANS studies** and quickly test different geometric configurations during early-stage aircraft design. It automates the chain from a 3D model to the aerodynamic analysis, using open-source software for the CFD part.

## Workflow

1. **Parametric geometry**: a parametric aircraft model, built from OpenVSP or CATIA geometry, that can be reused for different studies.
2. **Meshing and RANS simulation**: meshing and RANS simulation with OpenFOAM.
3. **Post-processing**: analysis of the flow field and of the aerodynamic results with ParaView.
4. **Surrogate modelling**: the simulations feed surrogate models built with SMT, one correcting the simulation error to reduce computation time, and one based on a PyTorch neural network to predict the behaviour of future configurations.

## Figures

<figure>
  <img src="{{ '/assets/images/cfd-geometry.png' | relative_url }}" alt="Parametric geometry definition">
  <figcaption>Fig. 1 — Parametric geometry definition.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/cfd-yplus.png' | relative_url }}" alt="Wall y+ on the wing surface">
  <figcaption>Fig. 2 — Wall y+ on the wing surface, used to check the mesh.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/cfd-drag-production.png' | relative_url }}" alt="Drag production map, top view">
  <figcaption>Fig. 3 — Drag production map, top view.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/images/cfd-flow-streamlines.png' | relative_url }}" alt="Velocity magnitude and streamlines">
  <figcaption>Fig. 4 — Velocity magnitude and streamlines (ParaView).</figcaption>
</figure>
