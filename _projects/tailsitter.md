---
layout: page
title: Tandem-Wing Tail-Sitter
description: Concept and simulation for a tandem-wing tail-sitter UAV
img: assets/img/projects/tailsitter/drone.png
importance: 5
category: undergrad
related_publications: false
---

## Project Goal

This project started for the "Drone Innovation and Application Competition," which required participants to propose a novel UAV that can:

1. carry a 2 kg package
2. complete a 15 km journey
3. weigh less than 10 kg

Furthermore, the winner would have the opportunity to build the proposed aircraft with government funding.

## Design Concepts

Our proposal has the following characteristics:

1. It adopts a tandem-wing configuration for a better lift-to-drag ratio.
2. The tail-sitter design enables the UAV to take off and land vertically.
3. Tail-sitters have a thrust-to-weight ratio greater than 1, which makes the drone agile.

To reduce instability for tail-sitters flying in strong winds, we proposed a control scheme in which the drone faces the wind with its lowest-drag side.

{% include figure.liquid path="assets/img/projects/tailsitter/schematic.jpg" title="Schematic" class="img-fluid rounded z-depth-1" %}

Control system schematic

{% include figure.liquid path="assets/img/projects/tailsitter/drone.png" title="Drone" class="img-fluid rounded z-depth-1" %}

External design of our drone

## Simulation and Validation

{% include figure.liquid path="assets/img/projects/tailsitter/belly-drag.png" title="BellyDrag" class="img-fluid rounded z-depth-1" %}

We used ANSYS to understand how wind affected vertical flight. This case shows wind approaching from the drone's belly.

{% include figure.liquid path="assets/img/projects/tailsitter/drag-model.png" title="DragModel" class="img-fluid rounded z-depth-1" %}

We assumed drag was a function of pitch angle, yaw angle, and airspeed, allowing us to curve-fit the ANSYS simulation results to build a drag model.

{% include figure.liquid path="assets/img/projects/tailsitter/simulation-result.png" title="SimulationResult" class="img-fluid rounded z-depth-1" %}

Using our drag model as a reference, we used Simulink to validate whether a PID controller could stabilize the drone. As shown in the plot, the drone's position (across all three axes) converged to the setpoint from a given initial condition.

## Outcome

We were awarded the "High Distinction Award" (top 5 out of 57 teams) and received funding from the Taipei Computer Association to manufacture a scale model to prove the concept.
