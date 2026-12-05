# Smart Door Lock System (IoT & Embedded Systems)

An automated, low-cost, and contactless **Smart Door Lock System** built using **NodeMCU (ESP8266)**, **Embedded C/C++**, and the **Blynk IoT** platform. Developed as a team lab project for **CSE234: Embedded Systems and IoT Lab** at Daffodil International University (DIU), this prototype replaces traditional mechanical locks with proximity-triggered and smartphone-controlled access.

---

## Key Features

- **Contactless Proximity Unlocking:** Uses an **HC-SR04 Ultrasonic Sensor** to detect authorized presence within a **10–15 cm** threshold, automatically actuating a **Micro Servo (SG90)** to unlock the door within **1–2 seconds**.
- **Remote Smartphone Control:** Integrates with the **Blynk IoT Mobile App** over encrypted Wi-Fi for remote locking, unlocking, and real-time status monitoring.
- **Audible Status Alerts:** Incorporates a **Piezo Buzzer** to provide immediate audio feedback for lock/unlock transitions and proximity triggers.
- **Low-Power Deterministic Operation:** Operates efficiently on a **5V DC** regulated supply via Type-C power module, achieving ~95% proximity detection accuracy with minimal power draw.

---

## Hardware Architecture & Pin Mapping

### Core Components
- **Microcontroller:** NodeMCU v3 (ESP8266 Wi-Fi SoC)
- **Proximity Sensor:** HC-SR04 Ultrasonic Distance Sensor
- **Actuator:** SG90 Micro Servo Motor (9g)
- **Alert Module:** Piezo Buzzer
- **Power & Connectivity:** 5V Regulated Type-C Power Module, Breadboard, Jumper Wires, Blynk IoT Cloud

### Circuit Wiring Overview
| Component | NodeMCU Pin | Function |
| :--- | :--- | :--- |
| **HC-SR04 (Trig)** | `D1` (GPIO 5) | Triggers ultrasonic pulse |
| **HC-SR04 (Echo)** | `D2` (GPIO 4) | Reads reflected echo pulse |
| **Piezo Buzzer (+)** | `D3` (GPIO 0) | Audible lock/unlock notification |
| **SG90 Servo (Signal)** | `D4` (GPIO 2) | PWM control for door latch rotation |
| **Power Rails** | `Vin / 3V3 / GND` | Common 5V/3.3V power and ground distribution |

---

## System Workflow

1. **Initialization:** NodeMCU initializes GPIO pins, PWM servo angle (`0°` locked state), ultrasonic sensor pins, and establishes a Wi-Fi connection with the Blynk IoT server.
2. **Continuous Sensing:** The microcontroller periodically triggers the HC-SR04 sensor and calculates object distance from echo pulse duration.
3. **Actuation & Feedback:**
   - When an object enters the **10–15 cm** zone (or a remote unlock command arrives via Blynk), the buzzer sounds an alert and the SG90 servo rotates to `90°` to unlock.
   - After a set delay or lock command, the servo returns to `0°` to secure the latch.

---

## Performance Metrics

| Parameter | Measured Performance |
| :--- | :--- |
| **Response Time** | ~1 – 2 seconds (detection to latch actuation) |
| **Detection Range** | 10 – 15 cm (calibrated threshold) |
| **Detection Accuracy** | ~95% in controlled indoor testing |
| **Operating Voltage** | 5V DC (Low power consumption) |

---

## Team & Supervision

Developed under the supervision of **Sakib Mahmood Chowdhury** (Lecturer, Dept. of CSE, Daffodil International University):

- **Joyassroy Barua** (`0242220005101616`)
- **Dipta Acharjee** (`0242220005101603`)
- **Sumaiya Rahman Moon** (`0242220005101589`)
- **Shafia Abedin Borna** (`0242220005101593`)
- **Ridita Sultana** (`0242220005101594`)

---

## Future Enhancements
- Add multi-factor authentication using **RC522 RFID** tags and biometric fingerprint sensors.
- Integrate local EEPROM access logging and real-time intrusion push notifications.
