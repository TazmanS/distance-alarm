# Requirements

## 1. Project Overview

**Project Name:** Distance Alarm

**Hardware Platform:** HU-048 Ultrasonic Ranging Alarm Kit

**Microcontroller:** STC89C52RC (8051)

**Programming Language:** Embedded C

**Project Description:**

Distance Alarm is an ultrasonic distance measurement device with an adjustable distance threshold and an audible alarm.

The device uses an HC-SR04 ultrasonic sensor to measure distance and a 3-digit seven-segment display to show the measured value.

## 2. Functional Requirements

### FR-01: Distance Measurement

The device shall measure the distance to an object using the HC-SR04 ultrasonic sensor.

### FR-02: Distance Display

The device shall display the measured distance on a 3-digit seven-segment display.

### FR-03: Measurement Range

The device shall support distance measurements up to 4.00 meters.

### FR-04: Alarm Threshold Configuration

The user shall be able to configure the alarm distance threshold using the control buttons.

The supported threshold range shall be 0.01–4.00 meters.

### FR-05: Alarm Activation

The device shall activate the buzzer when the measured distance is less than the configured alarm threshold.

### FR-06: Alarm Deactivation

The device shall deactivate the buzzer when the measured distance is greater than or equal to the configured alarm threshold.

### FR-07: Alarm Configuration Mode

The user shall be able to enter the alarm configuration mode by briefly pressing the Set button.

The display shall indicate the currently configured alarm threshold.

### FR-08: Threshold Adjustment

The user shall be able to increase or decrease the alarm threshold using the "+" and "−" buttons.

### FR-09: Configuration Confirmation

The user shall be able to save the configured alarm threshold and exit the configuration mode by pressing the Set button.

## 3. Hardware Requirements

| Component | Model |
|---|---|
| Microcontroller | STC89C52RC |
| Ultrasonic Sensor | HC-SR04 |
| Display | 3-digit, 7-segment, red |
| Buzzer | Active buzzer, 5 V |
| Transistors | S8550 |
| Oscillator | 12 MHz crystal |
| Buttons | Set, +, − |
| Power Supply | 3 × AA batteries |

## 4. Firmware Requirements

- Firmware shall be developed in Embedded C.
- Firmware shall target the STC89C52RC microcontroller.
- Firmware shall implement distance measurement, display control, button handling and alarm logic.
- Firmware shall be developed independently of the original manufacturer firmware.

## 5. Project Constraints

- The original HU-048 hardware platform shall be retained.
- The original electronic components and their connections shall be used as the hardware reference.
- The firmware shall be developed for the existing microcontroller.

## 6. Open Questions

The following details require further investigation:

- Exact distance display format and measurement resolution.
- Distance measurement update interval.
- Behavior when the HC-SR04 returns an invalid measurement.
- Alarm threshold persistence after power loss.
- Button debouncing and long-press behavior.
- Exact buzzer activation pattern.