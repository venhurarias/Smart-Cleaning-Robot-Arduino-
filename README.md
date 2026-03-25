# Smart Cleaning Robot (Arduino)

This project is a small Arduino-based **cleaning robot** that can operate in both **automatic and manual modes**. It uses ultrasonic sensors to avoid obstacles and includes a **water pump system** for cleaning.

---

## Project Overview

The robot is designed to:

- move around automatically  
- avoid obstacles using sensors  
- spray water for cleaning  
- be controlled manually via Bluetooth  

It is suitable for:
- small cleaning applications  
- robotics learning projects  
- automation demonstrations  

---

## Features

### 🤖 Automatic Navigation
- Uses 3 ultrasonic sensors:
  - Left  
  - Middle  
  - Right  
- Detects obstacles and avoids them  
- Moves forward, backward, left, and right automatically  

---

### 📱 Manual Control (Bluetooth)
- Controlled using mobile app via Bluetooth  
- Commands:
  - `F` → Forward  
  - `B` → Backward  
  - `L` → Left  
  - `R` → Right  
  - `S` → Stop  

---

### 💧 Water Pump Cleaning
- Pump can be turned ON/OFF:
  - `P` → Pump ON  
  - `p` → Pump OFF  

---

### 🔄 Dual Mode Operation
- Button switches between:
  - Manual Mode  
  - Automatic Mode  

---

### 🧹 Servo Sweeping
- Servo motor moves left and right  
- Simulates sweeping motion  

---

### 📺 LCD Display
- Displays:
  - current mode  
  - movement direction  
  - sensor readings  

---

## System Workflow

### 1. Mode Selection
- Button pressed → Manual Mode  
- Button released → Automatic Mode  

---

### 2. Manual Mode
- Controlled via Bluetooth  
- Executes movement and pump commands  

---

### 3. Automatic Mode
- Reads distances from sensors  
- Avoids obstacles:
  - turns left or right  
  - moves backward if blocked  
- Continues cleaning automatically  

---

## Pin Configuration

### 🔌 Ultrasonic Sensors

| Sensor | TRIG | ECHO |
|--------|------|------|
| Left   | 3    | 2    |
| Middle | 5    | 4    |
| Right  | 8    | 7    |

---

### ⚙️ Motors (Motor Driver)

| Function | Arduino Pin |
|----------|------------|
| Left Motor 1 | A0 |
| Left Motor 2 | A1 |
| Right Motor 1| A2 |
| Right Motor 2| A3 |

---

### 🧹 Servo

| Component | Pin |
|----------|-----|
| Servo    | 6   |

---

### 💧 Pump

| Component | Pin |
|----------|-----|
| Pump     | 13  |

---

### 🔘 Button

| Component | Pin |
|----------|-----|
| Mode Button | 12 |

---

### 📡 Bluetooth Module

| Component | Pin |
|----------|-----|
| RX        | 10 |
| TX        | 9  |

---

### 📺 LCD (I2C)

| Component | Pin |
|----------|-----|
| SDA       | A4  |
| SCL       | A5  |

---

## Wiring Overview

### Ultrasonic Sensors
- VCC → 5V  
- GND → GND  
- TRIG/ECHO → assigned pins  

---

### Motor Driver
- Connect motor driver inputs to A0–A3  
- Power motors using external supply  

---

### Servo
- Signal → Pin 6  
- VCC → 5V  
- GND → GND  

---

### Pump
- Controlled via transistor/relay  
- Pin 13 → control signal  

---

### Bluetooth (HC-05 / HC-06)
- TX → Arduino RX (Pin 10)  
- RX → Arduino TX (Pin 9)  

---

## Hardware Components

- Arduino Uno  
- Ultrasonic Sensors (3x)  
- Motor Driver (L298N or similar)  
- DC Motors  
- Servo Motor  
- Water Pump  
- Bluetooth Module (HC-05/HC-06)  
- LCD 20x4 (I2C)  
- Push Button  
- Power Supply  

---

## Notes

- Use external power for motors and pump  
- Ensure proper grounding  
- Sensor readings may vary depending on environment  
- Servo movement is timed using Chrono library  

---

## Limitations

- No mapping or path memory  
- Basic obstacle avoidance only  
- No battery monitoring  
- Limited cleaning efficiency  

---

## Summary

This project demonstrates a **simple autonomous cleaning robot** that combines:

- obstacle detection  
- motor control  
- Bluetooth manual control  
- water-based cleaning  

It is suitable for:

- robotics projects  
- student demonstrations  
- automation learning  
