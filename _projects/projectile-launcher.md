---
title: "Projectile Launcher"
summary: "Motorized pan-and-tilt launcher"
cover: "launcher_cover.jpg"
cover_whole: true
same_size: "4/5"
role: ""
when: ""
tools: ""
order: 5
---

## Overview

This launcher was a relatively simple, fun project put together to explore mechanical design and basic Arduino programming. The launcher is controlled with an RC controller and receiver. Pan and tilt, actuated with stepper motors, are managed by a joystick, and flywheel rotation, driven by DC motors, is initiated with a switch. Both versions of the launcher were fabricated with 3D printed PLA and PETG. Functionally they are nearly identical. The second version was simply designed to be more "sleek", as well as to reduce the friction causing jerks and vibrations in the first version.

## Version 1

![](launcher_v1_photo.jpg)
![](launcher_v1.mp4)

## Version 2

![](launcher_v2_photo.jpg)
![](launcher_v2.mp4)

## Lessons Learned

Between the friction in the plastic components and the torque required to keep the launcher from tilting unintentionally, the stepper motors selected did not meet the necessary specifications. The motors drew more current than they were designed to handle, and eventually overheated and failed. Calculating the required torque in advance would have undoubtedly led to a more suitable choice in actuators.

Even more importantly, the total maximum current draw was not calculated beforehand, and therefore the power source was not equipped to handle the system's requirements. Initially, the power source was a "custom battery box" with AA batteries placed in series to meet the motor driver's voltage requirements, and the maximum recommended current draw for AA batteries was far exceeded. The excessive heat produced by the batteries prompted a more thoroughly thought-out power source selection. The importance of designing electric circuits and mechanical components to the correct specification was made abundantly clear by this project.
