---
title: "Off-Road Rover"
summary: "Remote-controlled rover designed to climb, absorb bumps, and traverse difficult terrain."
cover: "rd_cover_photo.jpeg"
role: ""
when: "2026"
tools: "Mechanical Design, Onshape CAD Software, FDM 3D Printing, Arduino, IMU-Based Control"
featured: true
order: 2
---

## Overview

The Off-Road Rover was built primarily to address a question: how can a 3D printed rover be made to traverse bumpy, off-road conditions without sustaining damage? With the careful and deliberate integration of soft, flexible components, this rover effectively decouples each side of its drivetrain, as well as its main housing, to dampen and isolate the effect of any impact sustained through its wheels while driving. With All-Wheel-Drive, it crawls over objects up to half as tall as its wheel diameter, and drives effortlessly over grass, rocks, and dirt.

![](rd_dirt.mp4)
![](rd_pavement.mp4)

## Engineering Design Choices

### Drive System

The Off-Road Rover works using a skid-steer drive system; the wheels on the right side of the rover are connected with a timing belt and controlled together with one DC motor, as are the wheels on the left side. Each axle is supported with its own piece (red) and mounted to a bridging piece (blue), enabling easy, independent iteration for each component. All axles are supported by bearings, reducing friction and reducing component wear.

![](rd_drive_system.jpg)

### Impact Absorption

The rover relies on the flexibility and damping properties of TPU to absorb bumps and keep its wheels in contact with the ground. The wheels are made entirely of TPU and are soft enough to deform noticeably under the rover's weight. Each side of the drive system is free to rotate relative to the main chassis, as in a rocker suspension. Unlike a traditional rocker, however, this rover does not use a differential. Instead, deformable TPU inserts connect the two sides of the drive system to each other and to the main chassis. These inserts damp vibrations and allow the frame to flex slightly, so the wheels spend more time on the ground.

![](rd_climbing.mp4)

### Control

The rover is controlled remotely with an off-the-shelf drone transmitter. When driving on loose or slippery terrain, a straight-line throttle command does not necessarily produce straight-line rover movement; it only guarantees equal wheel speeds on either side. If one side slips and the other does not, the rover rotates undesirably. As a compensatory measure, the steering system is heading based (as measured by a gyroscope) instead of wheel-speed based. When a driver commands the rover to turn, they are commanding a desired rate of rover rotation instead of a desired differential in wheel speed. Wheel speeds are increased or decreased automatically as required to achieve the desired rate of rotation of the rover's body. A "heading lock" system uses this concept to keep the rover driving in a straight line regardless of terrain. Further, a remote switch allows the driver to toggle between crawl mode and sport mode. Crawl mode decreases the rover's maximum speed, scales the throttle accordingly, and makes the heading lock more aggressive. Sport mode does the opposite. Automatic mode allows the rover to choose between crawl mode and sport mode on its own, based on the intensity of measured vibrations.


## Pitfalls

Oversights in the design of the rover's frame compromised its structural integrity and performance. Certain pieces were poorly reinforced, resulting in unintended flexing, changing the axle spacing, causing belt skipping, and ultimately worsening control. Largely due to battery placement, the rover's centre of gravity was excessively high, making it unstable and occasionally causing it to topple. Mechanical components were exposed to the environment, making the system more susceptible to damage, especially in off-road conditions. While the flexible wheels were effective in absorbing impacts and vibrations, the stresses induced by skid-steer caused them to warp. **These pitfalls informed the design of the [Zaydabot Rover](/projects/rover-2/)**, which is far more robust and durable.
