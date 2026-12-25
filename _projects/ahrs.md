---
layout: page
title: Aerial State Estimation
description: EKF-based attitude and heading reference system
img: assets/img/projects/ahrs/rc-plane.jpg
importance: 4
category: undergrad
related_publications: false
---

## Motivation

In the NTU Aviation Club, our ultimate goal is to build a DIY RC airplane at a reasonable cost. Because flying an RC airplane is very difficult for beginners, we believe a stabilization system is indispensable. Therefore, one of the short-term goals of this project is to develop an Attitude and Heading Reference System (AHRS) using data from a 6-axis or 9-axis IMU. Accurate vehicle heading estimation will provide a solid foundation for future development of our RC airplane stabilization system.

## Design Concepts

The AHRS is based on Joao Luis Marins et al.'s "An Extended Kalman Filter for Quaternion-Based Orientation Estimation Using MARG Sensors."
It consists of four main components: Linear Algebra Library (`basic_linear`), Quaternion Operation Library (`Quaternion_C`), Heading Estimator (`Quaternion_Gauss_Newton`), and Sensor Fusion Estimator (`Quaternion_EKF`).

{% include figure.liquid path="assets/img/projects/ahrs/ahrs-structure.png" title="AHRSStructure" class="img-fluid rounded z-depth-1" %}

Include relationships between the source code files

- The Linear Algebra Library provides matrix operations including addition, multiplication, transpose, Cholesky decomposition, and inverse.
- The Quaternion Operation Library provides quaternion operations including addition, multiplication, transpose, etc.
- The Heading Estimator implements a Gauss-Newton method to estimate vehicle heading from accelerometer data (and optionally magnetometer data).
- The Sensor Fusion Estimator uses an Extended Kalman Filter (EKF) to combine gyroscope data with the measured heading (represented as a quaternion) to estimate both vehicle heading and gyroscope bias.

The main difference between this AHRS method and the one proposed by Joao Luis Marins et al. is that this method is compatible with vehicles that have only an accelerometer and a gyroscope (i.e., without a magnetometer). I also implemented this method using the matrix operations from the Linear Algebra Library.
The method first estimates the vehicle heading using the Heading Estimator, and then uses the Sensor Fusion Estimator to combine gyroscope measurements with the heading estimate. It can also estimate gyroscope bias recursively.

## Implementation and Validation

### Validation on PC

{% include figure.liquid path="assets/img/projects/ahrs/roll-rate.png" title="Rollrate" class="img-fluid rounded z-depth-1" %}

To validate the Sensor Fusion Estimator, I assumed a constant roll rate of 0.05 rad/s and a constant bias of 0.005 rad/s, and fed the simulated heading and roll rate measurements into the estimator. As shown in the chart, the filter successfully estimated the roll rate bias and produced an accurate roll rate estimate.

### Test Flight on an Actual RC Airplane

{% include figure.liquid path="assets/img/projects/ahrs/rc-plane.jpg" title="RCPlane" class="img-fluid rounded z-depth-1" %}

The test platform: DIY RC airplane

{% include figure.liquid path="assets/img/projects/ahrs/roll-control.gif" title="RollControl" class="img-fluid rounded z-depth-1" %}

Roll control on a modified sailplane. The AHRS accurately estimates the roll angle.

{% include figure.liquid path="assets/img/projects/ahrs/pitch-control.gif" title="PitchControl" class="img-fluid rounded z-depth-1" %}

Pitch control on a modified sailplane. The AHRS accurately estimates the pitch angle.

### Links

[Source Code on GitHub](https://github.com/TieneSabor/Simple_AHRS)
