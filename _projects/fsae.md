---
layout: page
title: Race Car Data Analysis
description: Data acquisition system on a Formula Student (FSAE) race car
img: assets/img/projects/fsae/fsae-ep2.jpg
importance: 1
category: undergrad
related_publications: false
---

## Motivation

My classmates and I started the FSAE team at National Taiwan University in pursuit of practical engineering experience. After some discussion, we agreed that logging data from every sensor would be important for this project.

First, we needed a robust way to send the gas and brake signals from the pedals to the motor driver.
Second, a data logger could show us how the race car performed on specific sections of the track.
Lastly, a network linking the sensors, Vehicle Control Unit (VCU), and actuators would lay the groundwork for developing control systems such as traction control and torque vectoring.

As a result, we decided that I would lead the electronics team to design and build a data-logging system connecting the sensors (wheel speed, GPS, Inertial Measurement Unit, driver inputs, etc.), the VCU (Raspberry Pi 3 B+), and the actuators (motor driver).

## Design Concepts

Since many automotive sensors use the CAN bus as their communication interface, and its differential signaling better resists external disturbances, we chose the CAN bus as the primary way to connect the individual nodes in our race car. Our nodes included MCUs that read the sensors and published data, a VCU that managed overall vehicle behavior, and actuators such as the motor driver. On the VCU, we processed the data to monitor speed, sent torque commands to the motor driver over the CAN bus, and logged all other data.

{% include figure.liquid path="assets/img/projects/fsae/data-logger-structure.png" title="Data Logger" class="img-fluid rounded z-depth-1" %}

## Implementation and Results

1. The sensor network successfully sends and receives data over the CAN bus during racing. In fact, it must succeed, or the race car will not move.
2. The logged data can be replayed in MATLAB for post-processing.

{% include figure.liquid path="assets/img/projects/fsae/acceleration.png" title="Logged Acceleration Data" class="img-fluid rounded z-depth-1" %}

Logged data shown in MATLAB

## Planned Next Steps (at the Time)

1. We planned to replace the Arduinos in the Front Wheel Node and Rear Wheel Node with 32-bit STM32 MCUs to gain better performance, built-in CAN controllers, and a deeper understanding of MCU firmware design. Furthermore, we wrote a higher-level driver library on top of the Standard Peripheral Library (SPL) to improve code reusability. It is available here: [NTU Racing STM Library](https://github.com/NTURacingTeam/STM_Library).
2. We planned to deploy an Extended Kalman Filter (EKF) to estimate vehicle sideslip so we could take safety measures, such as cutting torque output, when the vehicle lost control, and eventually provide a reliable reference for traction control to maintain cornering stability. At the time, we tested the estimation algorithm on recorded data.

## Gallery

{% include figure.liquid path="assets/img/projects/fsae/fsae-ep2.jpg" title="FSAE Ep2" class="img-fluid rounded z-depth-1" %}

Ep 2: Second-generation race car of the NTU Racing Team

{% include figure.liquid path="assets/img/projects/fsae/fsae-ep1.jpg" title="FSAE Ep1" class="img-fluid rounded z-depth-1" %}

Ep 1: First-generation race car of the NTU Racing Team
