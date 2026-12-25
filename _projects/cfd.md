---
layout: page
title: Computational Fluid Dynamics
description: CFD solver via SIMPLER algorithm and dsmcFoam+ validation
img: assets/img/projects/cfd/dsmcfoam.gif
importance: 3
category: undergrad
related_publications: false
---

## Course Project: SIMPLER Algorithm

### Course Requirements

We needed to understand the pressure-correction method and apply one of its schemes to two problems:

- Couette Flow
- Lid-Driven Cavity Flow

### Project Goal

I decided to replicate the scheme proposed by Suhas Patankar in Chapters 5–6 of his book *Numerical Heat Transfer and Fluid Flow*. I also aimed to design a set of functions capable of solving both flow fields under different configurations.

### Project Results

{% include figure.liquid path="assets/img/projects/cfd/couette-stream.png" title="CouetteStream" class="img-fluid rounded z-depth-1" %}

Streamlines for the simulated Couette flow

{% include figure.liquid path="assets/img/projects/cfd/cavity-stream.png" title="CavityStream" class="img-fluid rounded z-depth-1" %}

Streamlines for the simulated lid-driven cavity flow

### Links

[Final Report on HackMD](https://hackmd.io/bVKmzV6WQP-e8f1idw35Xg?view)

[Project Code](https://github.com/TieneSabor/SIMPLER)

## dsmcFoam+ Validation Test

### Abstract

The purpose of this project was to understand how the number of simulated particles affected the accuracy of dsmcFoam+. I evaluated accuracy by comparing the simulation results with experimental data from MARHy at CNRS and plotted how the error varied as I decreased the number of simulated particles.

### Project Results

{% include figure.liquid path="assets/img/projects/cfd/bc.png" title="Boundary Condition" class="img-fluid rounded z-depth-1" %}

Boundary condition setup for the DSMC simulation

{% include figure.liquid path="assets/img/projects/cfd/ma-number.png" title="MaNumber" class="img-fluid rounded z-depth-1" %}

Mach number contours over the flow field

{% include figure.liquid path="assets/img/projects/cfd/dsmc-validation.png" title="DSMCValidation" class="img-fluid rounded z-depth-1" %}

RMSE of stagnation pressure error (labeled "Second Norm of Error" on the plot) as the number of simulated particles decreases. The orange and blue bars represent data at different x-positions.

### Links

[Project Report in Chinese](/assets/pdf/dsmcFOAM_Report.pdf)

## Shock Wave Impact on Hydrogen Fuel Tube

### Abstract

The project goal was to study how shock wave–fuel interaction affects combustion. Consider fuel flowing behind a fuel injector: the cylindrical "fuel tube" passes through a reflected shock wave. If we view this scene from behind while moving backward with the fuel, it can be modeled as a shock wave sweeping through a 2D fuel bubble, as shown in the diagram below.

{% include figure.liquid path="assets/img/projects/cfd/dsmc-bubble.png" title="DSMCBubble" class="img-fluid rounded z-depth-1" %}

In the Back View panel, a 2D shock wave front (red line) passes through a 2D fuel tube.

### Simulation

{% include figure.liquid path="assets/img/projects/cfd/dsmcfoam.gif" title="DSMCFoam" class="img-fluid rounded z-depth-1" %}

This is a simulation of the shock wave passing through a 2D fuel bubble. It shows how the gas mixture density varies over time. Chemical reactions are not included in this animation.

### Planned Next Steps

The planned next step was to compare the simulation results with and without chemical reactions. With reactions enabled, combustion would occur along the boundary between oxygen and fuel, allowing us to see how the shock wave affects combustion.
