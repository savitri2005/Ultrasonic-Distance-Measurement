# Ultrasonic Sensor-Based Distance Measurement

## Project Overview

This project measures the distance between an object and an ultrasonic sensor using an Arduino-compatible microcontroller and an HC-SR04 ultrasonic sensor.

The system measures the time taken by an ultrasonic sound wave to travel to an object and return to the sensor. The measured distance is calculated in both centimeters and inches and displayed on the Serial Monitor.

## Components Used

- Arduino-compatible microcontroller
- HC-SR04 Ultrasonic Sensor
- Connecting wires
- Breadboard
- USB cable

## Technologies Used

- Arduino
- Embedded C/C++
- HC-SR04 Ultrasonic Sensor
- Serial Monitor

## Pin Configuration

| HC-SR04 Pin | Microcontroller Pin |
|-------------|---------------------|
| TRIG        | GPIO 12             |
| ECHO        | GPIO 14             |
| VCC         | 5V                  |
| GND         | GND                 |

## Working Principle

The ultrasonic sensor works by sending an ultrasonic pulse through the TRIG pin.

The microcontroller:

1. Sends a 10-microsecond trigger pulse.
2. Receives the reflected signal through the ECHO pin.
3. Measures the echo travel time using `pulseIn()`.
4. Calculates the distance in centimeters.
5. Converts the distance from centimeters to inches.
6. Displays both values on the Serial Monitor.
7. Updates the measurement every 1 second.

## Distance Calculation

The speed of sound is approximately:

```text
0.034 cm/µs