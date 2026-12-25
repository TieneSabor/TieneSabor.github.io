---
layout: page
title: Propeller-Driven Vehicle
description: Control system for a propeller-driven autonomous vehicle
img: assets/img/projects/fancar/overtake-mode1.gif
importance: 2
category: undergrad
related_publications: false
---

## Course Requirements

1. Students must design a 20 × 30 cm propeller-driven autonomous vehicle.
2. The vehicle must stay on a track marked with black duct tape.
3. The vehicle must track a sequence of speed setpoints with an error of less than 5 cm/s.
4. The vehicle must overtake another propeller-driven vehicle twice and be overtaken by it twice while driving on an oval track.

## Design Concepts

My role was to design the control system, including both software and hardware, to meet the course requirements. My design had the following features:

1. I divided the system into two parts — the track-following control loop and the speed control loop — and deployed them on two separate Arduino boards. This prevented a temporary failure in one loop from interfering with the other. I also connected the two boards via I2C.
2. We used a series of infrared sensors to detect the position of the duct tape. The track-following controller was governed by a simple rule: if the duct tape was on the left side, the vehicle would turn right.
3. We used an optical encoder to measure the current wheel speed and a PID controller to compute the propeller motor's torque command and control the vehicle's speed. We also tracked the distance traveled to determine when the two vehicles should overtake each other.
4. We used an ultrasonic sensor to measure the distance between the two vehicles so we could maintain a safe distance between them.

## Implementation and Results

### The Propeller-Driven Vehicle

{% include figure.liquid path="assets/img/projects/fancar/fancar.jpg" title="PropellerDrivenVehicle" class="img-fluid rounded z-depth-1" %}

Our final build — one of the propeller-driven vehicles.

### Overtaking Maneuver

{% include figure.liquid path="assets/img/projects/fancar/overtake-mode1.gif" title="Overtake_Mode1" class="img-fluid rounded z-depth-1" %}

The overtaking maneuver — First Mode

{% include figure.liquid path="assets/img/projects/fancar/overtake-mode2.gif" title="Overtake_Mode2" class="img-fluid rounded z-depth-1" %}

The overtaking maneuver — Second Mode

### Track and Front-Car Following

{% include figure.liquid path="assets/img/projects/fancar/adaptive-cruise-control.gif" title="ACC" class="img-fluid rounded z-depth-1" %}

Track and front-car following on an oval track.
