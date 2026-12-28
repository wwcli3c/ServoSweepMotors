<p align="center"><img src="assets/banner.svg" width="100%" alt="Four-Servo Sweep. Four servos sweep together for two seconds, then hold at 90 degrees."></p>

An Arduino sketch that moves four servo motors together. They sweep for two seconds, then all hold at 90 degrees.

<p align="center">
  <a href="#demo"><img src="assets/nav/demo.svg" width="32%" alt="Demo: Sweep, then hold"></a>
  <a href="#wiring"><img src="assets/nav/wiring.svg" width="32%" alt="Wiring: Pins and power"></a>
  <a href="#how-it-works"><img src="assets/nav/how-it-works.svg" width="32%" alt="How it works: A timer ends the sweep"></a>
</p>

<p align="center"><img src="https://img.shields.io/badge/Arduino-00878F?logo=arduino&amp;logoColor=white&amp;style=for-the-badge" alt="Arduino"></p>

## Demo

<p align="center"><img src="assets/demo.gif" width="100%" alt="Four servos turn from 0 to 180 degrees, start back, and stop at 90 degrees after two seconds"></p>

<sub>A simulation of the sketch's timing, drawn over the circuit diagram.</sub>

## How it works

1. All four servos move one degree every 10 ms, from 0° to 180° and back.
2. After each step the sketch checks the clock. Once two seconds have passed since start-up, it leaves the sweep.
3. From then on, every servo is held at 90°.

A full sweep one way takes about 1.8 seconds, so the servos have just started back when the two seconds end.

## Wiring

| Servo | Signal pin |
|---|---|
| 1 | D10 |
| 2 | D11 |
| 3 | D12 |
| 4 | D13 |

Every servo also connects to 5 V and GND. An external supply is recommended for smooth movement; connect its ground to the Arduino's ground.

![Circuit with an Arduino Uno and four servo motors](assets/circuit-diagram.png)

## Getting started

1. Build the circuit shown above.
2. Open `servo_sweep/servo_sweep.ino` in the Arduino IDE.
3. Upload it to an Arduino Uno. Press reset to run the sweep again.
