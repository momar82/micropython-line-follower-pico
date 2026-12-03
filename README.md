<div align="center">

![MicroPython Line Follower Banner](docs/images/banner.svg)

# 🚀 MicroPython Line Follower Robot with Raspberry Pi Pico

### Step-by-Step STEM Guide to Building an Autonomous Black-Line Follower with Ultrasonic Obstacle Avoidance & I2C LCD Telemetry

[![MicroPython](https://img.shields.io/badge/Language-MicroPython-2B2728?style=for-the-badge&logo=micropython&logoColor=white)](https://micropython.org/)
[![Raspberry Pi Pico](https://img.shields.io/badge/Board-Raspberry%20Pi%20Pico-10B981?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/products/raspberry-pi-pico/)
[![IDE](https://img.shields.io/badge/IDE-Thonny-0EA5E9?style=for-the-badge)](https://thonny.org/)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-10B981?style=for-the-badge)](LICENSE)

[About](#-about-this-project) • [Control Flowchart](#-robot-control-flowchart) • [Hardware](#-required-components) • [Curriculum](#-tutorial-structure) • [Quick Start](#-quick-start) • [Author](#-author--license)

</div>

---

## 📌 About This Project

This beginner-friendly, step-by-step robotics curriculum teaches students and makers how to design, wire, and program an autonomous **black-line follower robot** with **ultrasonic obstacle avoidance** using a **Raspberry Pi Pico** and **MicroPython** — no prior electronics or Python experience required!

### What You'll Learn
- Setting up **Raspberry Pi Pico** with **Thonny IDE** and flashing MicroPython
- Fundamentals of electronics: LEDs, push buttons, potentiometers, and battery power
- **DC motor driving & PWM speed control**
- Reading **Infrared (IR) reflectance sensors**, **Ultrasonic sonar**, and **ADC** inputs
- Displaying live status telemetry on a **16×2 I2C LCD screen**
- Combining line following and obstacle avoidance into a clean real-time control loop

---

## 🗺️ Robot Control Flowchart

```mermaid
flowchart TD
    START["Power ON • Initialize Pico GPIO, PWM, IR, Ultrasonic & I2C LCD"] --> DIST{"Ultrasonic Distance<br/>< Safe Threshold?"}
    DIST -->|"Yes (Obstacle!)"| STOP["🛑 Stop Motors • Alert on LCD<br/>Avoid / Wait Until Clear"] --> DIST
    DIST -->|"No (Path Clear)"| IR{"Read Left & Right<br/>IR Line Sensors"}
    IR -->|"Both on White / Centered"| FWD["⬆️ Drive Forward (PWM)"]
    IR -->|"Left IR Sees Black"| LEFT["⬅️ Steer Left (Slow Left Motor)"]
    IR -->|"Right IR Sees Black"| RIGHT["➡️ Steer Right (Slow Right Motor)"]
    IR -->|"Both See Black (Stop/Cross)"| CHECK["⏸️ Slow / Check Junction"]
    FWD --> LCD["📟 Update 16×2 I2C LCD Status"] --> DIST
    LEFT --> LCD
    RIGHT --> LCD
    CHECK --> LCD
```

---

## 🛠️ Required Components

| Component | Quantity | Purpose |
|---|---:|---|
| **Raspberry Pi Pico** (or Pico W) | 1 | MicroPython microcontroller brain |
| **Geared DC Motors + H-Bridge Motor Driver** | 2 + 1 | Differential-drive locomotion (PWM speed control) |
| **IR Line Tracking Sensors** | 2 | Left & right black-line detection |
| **HC-SR04 Ultrasonic Sensor** | 1 | Front obstacle distance sensing |
| **16×2 I2C LCD Display** | 1 | Live speed, sensor & obstacle telemetry |
| **LEDs, Push Buttons & Potentiometer** | Assorted | Beginner electronics exercises & speed tuning |
| **3.7 V Li-ion Batteries + Holder + Breadboard Power Module** | 2 + 1 | Portable dual-rail robot power |
| **Breadboard + Chassis (Cardboard / Foam Board)** | 1 | Rapid prototyping platform |

---

## 📖 Tutorial Structure

1. **Module 1** — Setting Up Raspberry Pi Pico with Thonny IDE
2. **Module 2** — Basic Electronics: LEDs, Buttons & Safe Power Supply
3. **Module 3** — Motor Control & PWM Speed Regulation
4. **Module 4** — Interfacing IR Line Sensors & Ultrasonic Sonar
5. **Module 5** — Adding a 16×2 I2C LCD Display & Potentiometer ADC Tuning
6. **Module 6** — Full Autonomous Line-Following + Obstacle-Avoidance Integration

---

## 🚀 Quick Start

1. Install [**Thonny IDE**](https://thonny.org/) on Windows, macOS, or Linux.
2. Hold the **BOOTSEL** button on your Raspberry Pi Pico, connect via USB, and install the latest **MicroPython** firmware directly inside Thonny (*Tools → Options → Interpreter → MicroPython (Raspberry Pi Pico)*).
3. Clone this repository to follow along with the guided tutorials:
   ```bash
   git clone https://github.com/momar82/micropython-line-follower-pico.git
   ```

---

## 👤 Author & License

- **Author**: **Dr. Mohammed Salameh** — GitHub [@momar82](https://github.com/momar82) · 📧 `m.omar82@gmail.com`
- **License**: Released under the [GNU General Public License v3.0 (GPL-3.0)](LICENSE).
