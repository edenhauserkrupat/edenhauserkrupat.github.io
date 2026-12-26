---
title: "Zaydabot Rover"
summary: "Remote-controlled indoor rover designed for easy, intuitive use."
cover: "zaydabot_cover_photo.jpeg"
role: ""
when: "2026"
tools: "Mechanical Design, Onshape CAD Software, FDM 3D Printing, Arduino, Custom Lighting and Power Circuitry"
featured: true
order: 1
---

## Overview

The Zaydabot is a project I built for my grandfather (my Zayda). The rover was designed to be safe, smooth, hard to break, easy to use, and most importantly, lots of fun! Featuring bright headlights, turn signals, and brake lights, the rover uses a differential skid-steer system to drive forwards, backwards, and turn both on the spot and while in motion. A single charge lasts for over 5 hours of use, and soft tires provide traction for indoor driving on any floor surface.

## Keeping it Simple

The Zaydabot asks very little of the user - just turn on the controller, turn on the rover, and drive. The rover has a single on/off switch which powers the entire system. The charging port interfaces directly with a wall charger, which charges the battery safely whether the robot is switched on or off. The turn signals and brake lights do not require any additional user input, as they are coupled directly to turning and throttle commands. The user is therefore left simply with two (continuously variable) automatically smoothed controls: forward/backward and left/right. The rest takes care of itself.

![](zaydabot_driving.mp4)

## Engineering Design Choices

### Drive System
The skid steer system, synchronizing the wheel rotation on either side of the rover, is driven by timing belts. Each side has its own 12V DC planetary gear motor, providing sufficient torque to overcome small obstacles. All drive shafts are supported by bearings that are directly pressed into the chassis, creating a smooth ride and limiting wear on drive components. The rover's wheels were designed to accommodate custom 3D printed TPU tires, providing strong traction and absorbing small bumps.
![](zaydabot_beltdrive.jpg)

### Chassis

The chassis is manufactured entirely from 3D printed PETG, a material selected for its strength, impact resistance, and heat resistance, while being inexpensive and printable without an enclosure. The drive system and electronics are fully enclosed to protect sensitive components from dirt and dust, with the exception of ventilation holes for the electronics. In case of damage, the rover is designed to be easily repaired, as every component is accessible with the removal of a single panel. Further, electronics and drive systems are isolated from each other to prevent inadvertent damage to one when operating on the other.
![](zaydabot_cad.jpg)

### Electronics

The rover is powered by a 12.8V 6Ah LiFePO4 battery. This type of battery is widely considered to be safer than the LiPo batteries found more commonly in the world of remote control, yet its current output is sufficient to accommodate the combined draw of the motors, LEDs, and controllers. The battery directly powers the dual motor driver, which receives 5V control signals from an Arduino microcontroller. The Arduino, too, is powered by the battery, but with a reduced voltage from a buck converter. The buck converter also feeds power to the LEDs, which are divided into groups, each of which is controlled by a separate MOSFET. The MOSFETs are controlled by the Arduino. The RC receiver is powered directly by the Arduino board, and sends it the control signals.

![](zaydabot_driving_faster.mp4)
![](zaydabot_spinning.mp4)
