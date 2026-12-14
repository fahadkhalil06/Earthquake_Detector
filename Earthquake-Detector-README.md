# Earthquake Detector

An Arduino-based educational prototype that monitors vibration or movement along three axes and activates an audible and visual alert when readings cross a configured threshold. The project was developed for an Applied Physics Lab to explore how motion sensors and microcontrollers can be used in a simple vibration-alert system.

> **Important:** This is a learning prototype, not a certified seismometer or an official earthquake early-warning system. It does not predict earthquakes and must not be relied on for personal or building safety.

## Project Overview

Earthquakes produce ground motion. This prototype demonstrates a basic way to monitor movement and alert nearby users when sensor readings change beyond a selected limit.

Depending on the Arduino sketch being used, the system can:

- Read movement values from the X, Y, and Z axes.
- Compare readings against a threshold or an initial baseline.
- Activate a buzzer and LED when the configured condition is met.
- Display status or sensor information on an LCD in the LCD-enabled versions.
- Send readings to the Arduino Serial Monitor for observation and debugging.

## How It Works

1. The Arduino starts the sensor and output components.
2. The program reads motion or vibration values from the three axes.
3. Some code versions collect initial readings to establish a baseline; other versions use configured threshold values.
4. The program checks whether the readings exceed the selected limits.
5. When the programmed condition is met, the buzzer and/or LED are activated. LCD and Serial Monitor output depend on the selected sketch.

## Hardware

The project report lists these components:

- Arduino UNO
- MPU6050 motion sensor (accelerometer/gyroscope module)
- LCD display (16x2; parallel or I2C interface depending on the sketch)
- Buzzer
- LED indicator
- Breadboard, jumper wires, resistors, and connectors
- Supporting components listed in the report, including a capacitor and BC548 transistor
- Suitable power supply

**Check the selected sketch before wiring:** the supplied archive includes both MPU6050/I2C code and alternative sketches that read X, Y, and Z from analog pins `A0`, `A1`, and `A2`. These approaches require different sensor connections.

## Software and Libraries

- Arduino IDE
- Arduino C/C++
- `Wire.h` for I2C communication in applicable versions
- `MPU6050.h` or `Adafruit_MPU6050.h` and `Adafruit_Sensor.h` for the corresponding MPU6050 sketch
- `LiquidCrystal.h` or `LiquidCrystal_I2C.h` for the corresponding LCD version

Install only the libraries required by the sketch you choose. Library APIs can differ, so use a library compatible with that sketch's function names.

## Getting Started

1. Download or clone this repository.
2. Review the Arduino sketches and choose the version that matches the sensor and LCD hardware you have connected.
3. Install the libraries required by that sketch in the Arduino IDE.
4. Connect the components according to the pin definitions in the selected sketch. Do not assume that every code version uses the same pins.
5. Open the `.ino` file in Arduino IDE, select **Arduino Uno** (or the board actually used), choose the correct port, and upload the sketch.
6. Open the Serial Monitor at the baud rate set in the sketch to inspect sensor readings, where Serial output is implemented.
7. Test with controlled, gentle movement and adjust the threshold only after observing normal baseline readings.

## Repository Notes

The supplied project archive contains multiple development versions rather than one clearly identified final sketch:

- `code.correct.txt` contains an MPU6050-based version with an LCD and digital alert outputs.
- `code/sketch_dec12a/` contains analog-axis versions that read from `A0`, `A1`, and `A2`.
- `code/Buzzer Modified/` contains additional buzzer/LCD experiments. The file `Earthquake Detector Code.txt` appears incomplete in the supplied archive.
- The proposal and final report describe the project design, components, and intended operation.

Before presenting a single sketch as the final implementation, verify it against the physical circuit. In particular, one supplied LCD sketch assigns digital pin `12` to both the LCD and buzzer, which needs to be corrected to avoid a pin conflict. The MPU6050 examples also differ in whether they evaluate accelerometer or gyroscope readings.

## Learning Outcomes

Through this project, the team explored:

- The basic relationship between vibration, motion, and sensor measurements.
- Three-axis motion sensing.
- Connecting sensors and output devices to a microcontroller.
- Reading analog values and communicating with an I2C sensor.
- Using threshold-based conditions to trigger alerts.
- Basic calibration, testing, and debugging with the Serial Monitor.
- Integrating hardware and Arduino programming into a working project concept.

## Limitations and Possible Improvements

- The prototype may react to non-earthquake vibrations, such as knocks, nearby movement, or traffic.
- Sensitivity depends on sensor placement, calibration, and threshold values.
- The supplied files do not include measured accuracy, a calibrated seismic scale, or validated real-earthquake test results.
- The code versions and pin assignments should be consolidated and checked against one final circuit.

Possible future improvements include a single documented firmware version, more reliable filtering and calibration, a clear sensor-status display, data logging, and controlled testing with recorded measurements.

## Team

- Fahad Khalil
- Rahmeen Amjad
- Ayesha Ahmed
- Ayesha Tariq Khan

**Course:** Applied Physics Lab  
**Project:** Earthquake Detector
