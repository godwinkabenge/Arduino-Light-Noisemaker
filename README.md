# Arduino-Light-Noisemaker


## Overview

This project uses an Arduino, phototransistor, and piezo element to show the changes in the amount of light detected by the phototransistor control the pitch produced by the piezo.

## Objective

* Use a phototransistor to detect changes in light
* Map sensor values to different sound frequencies


## Components used

* Arduino board
* Phototransistor
* Piezo 
* 10 kΩ resistor
* Breadboard
* Connecting wires

## How It Works

1. Reads the intensity of the light using the phototransistor connected to analog pin A0.
2. Calibrates the sensor by recording this as its reference point.
3. Maps the sensor readings to a range of sound frequencies.
4. Uses the `tone()` function to generate the corresponding pitch through the piezo.
5. Increasing the intensity of the light shown to the phototransistor increases the pitch of the piezo and vice versa.

## What I Learned

* Using analog sensors to detect changes in light
* Calibrating sensor readings using `while()` and `millis()`
* Mapping sensor values to different ranges using `map()`
* Generating sound with the `tone()` function

## Demonstration

A video showing how the exposure to different levels of the light-based theremin can be seen here.

[Watch the project demonstration](./Arduino_Light_Noisemaker_demo.mp4)

