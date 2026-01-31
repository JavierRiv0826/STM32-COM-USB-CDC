# ♆ STM32 USB-CDC

📌 Description
This project demonstrates a USB CDC (Virtual COM Port) device running on a STM32F103C6 Bluepill board. This project is a foundation for streaming sensor data over USB using the CDC class.

---

## 🚀 Features
- ✔ Initial greeting message: Sends "Hello from Bluepill" to the PC terminal after USB enumeration.
- ✔ Echo: Any character typed in the terminal is echoed back by the Bluepill.
- ✔ Periodic Tick: Sends "Tick" message every 1 second as a simple timer example.


## 🔄 Clock
- HSE = 8 MHz
- PLL ×9 → SYSCLK = 72 MHz
- USB clock = 48 MHz (mandatory for USB FS)

## ♆ USB Device
- Connectivity → USB_DEVICE → Device (FS)
- Middleware → USB_DEVICE → Class: CDC (Communication Device Class)
## ↔️ GPIO
- PA11 → USB_DM
- PA12 → USB_DP
## ⚡️NVIC
- USB_LP_CAN1_RX0_IRQn enabled (priority default)

---
## 💡 How to Run

1. Flash the firmware to the Bluepill using ST-Link or USB DFU.
2. Connect a data USB cable to the Bluepill USB port.
3. Open your PC terminal software (e.g. Tera Term) and connect to the detected COM port:
    - Baud rate: any (USB ignores this)
    - 8-N-1, no flow control
4. Verify the following behavior:
    - "Hello from Bluepill!" message appears once
    - Characters typed in the terminal are echoed back
    - "Tick" messages appear every 1 second

---

## 🧩 Hardware Overview

### **Microcontroller**
- STM32F103C6
- ARM Cortex-M3 @ 72 MHz  
- 64 KB Flash, 20 KB RAM  
- USB: Full-speed device (PA11 = USB_DM, PA12 = USB_DP)
- Power: USB only (avoid connecting ST-Link 5V simultaneously)

### **Clock Configuration**
- HSE: 8 MHz external crystal  
- SYSCLK: 72 MHz  
- AHB: 72 MHz  
- APB1: 36 MHz  
- APB2: 72 MHz  
- USB clock = 48 MHz
---

## 🛠 Development Tools
- **STM32CubeIDE**
- **STM32CubeMX**
- **Git & GitHub**
- **Proteus / Hardware testing**
- **Tera Term: For testing the virtual COM port**

---

## 📂 Project Structure
/Core
/Inc → Header files
/Src → Main application source files
/Drivers → HAL drivers provided by STM32CubeMX
/USB_DEVICE →  USB Parameter Settings
/STM32F103C6.ioc → CubeMX project file
README.md → Project description

---

## 🔧 How to Use

### 1. Clone the Repository
```bash
git clone https://github.com/JavierRiv0826/STM32-COM-USB-CDC.git
```

### 2. Open in STM32CubeIDE
- File → Open Projects from File System  
- Select the project folder

### 3. Build the Project
Press **Ctrl + B**  
or  
Project → Build Project

### 4. Flash the Microcontroller
- Connect ST-Link or USB-to-Serial (bootloader mode)
- Press **Debug** or **Run*
  
---


## 👤 Author
**Javier Rivera**  
GitHub: *JavierRiv0826*