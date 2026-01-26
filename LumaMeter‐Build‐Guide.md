LumaMeter Build Guide

# 🔌 LumaMeter V2 Build Guide

## Overview
The **LumaMeter** is an Open Hardware scientific instrument designed for Filament Painting.
It measures the **Transmission Distance (TD)** and **Hex Color Code** of any 3D printer filament and transmits it wirelessly to the LumaLayer software.

**Cost:** Approx. $15 - $30 USD.
**Time:** 2 - 4 Hours.
**Difficulty:** Beginner Soldering.

---

## 1. Bill of Materials (BOM)

| Component | Description | Search Terms |
| :--- | :--- | :--- |
| **Microcontroller** | ESP32 DevKit V1 (30 or 38 pin) | `ESP32 WROOM-32 DevKit V1` |
| **Color Sensor** | TCS34725 RGB Sensor Module | `TCS34725 RGB Sensor Module (I2C)` |
| **Display** | 0.91" OLED Screen (I2C) | `0.91 OLED I2C 128x32` |
| **LED** | 5mm White LED (Clear Lens) | `5mm White LED Clear` |
| **Resistor** | 100 Ohm or 220 Ohm | `100 Ohm Resistor` |
| **Perfboard** | 70x90mm Prototyping Board | `Double Sided PCB Prototype Board` |
| **Wires** | 26AWG Wire or DuPont Cables | `Silicone Wire 26AWG` |
| **Misc** | Heat Shrink, M3 Screws (x4) | |

### ⚠️ Critical Part Notes (Check before buying!)

To ensure the components fit the 3D Printed Housing, please try to match these specific footprints:

**1. Color Sensor (TCS34725)**
The housing is designed for the standard **Dual Hole** board style.
*   **Reference Link:** [See this example on Amazon](https://www.amazon.ca/dp/B0CW9PQPYX)
*   *Note: Ensure your board has the mounting holes in the corners as shown in the reference.*

**2. OLED Display (0.91")**
The housing fits the standard 4-pin I2C module.
*   **Reference Link:** [See this example on Amazon](https://www.amazon.ca/dp/B085NHJYBV)
*   **⚡ IMPORTANT:** Check your Pin Order!
    *   Some displays are **GND - VCC**.
    *   Some displays are **VCC - GND**.
    *   *Both will work, but you MUST wire them according to the labels on YOUR board, not just from memory.*

---

## 2. 3D Printed Parts
Download the STL files from the repository here:
    **📂 [Download LumaMeter STL Pack (Zip)](https://github.com/RonenGru/LumaLayer/releases/tag/v2_Hardware)**
<img width="1000" alt="LumaMeter_Exploded_View_For_Wiki" src="https://github.com/user-attachments/assets/c9d0aff9-4d4e-47f8-b490-8c770c538fdd" />

*   **Bottom_stl**: The main case.
*   **Top_stl**: The top cover.
*   **Tower_Cover.stl**: A Cover for the LED Housing.
*   **Perfboard_Base.stl**: Base Riser for Perfboard.
*   **USB_Cover**: An attractive cover for USB hole
*   **LED_Screen_Press_Fit**: Cover for LED holder
*   **Sensor_Housing_Bottom**: Holder for the sensor
*   **Top_LED_Insert**: Holder for top LED
*   **Filament_Guide**: Guide for Inserting Filament

**Print Settings:**
*   **Material:** **Black PLA** (Must be opaque to block light!).
*   **Layer Height:** 0.2mm.
*   **Infill:** 40% (Crucial for light blocking).
*   **Support:** None required (Designed for printing flat).

---

## 3. Wiring Diagram
We use standard I2C connections.

### **The Sensor (TCS34725)**
*   **VIN** → 3.3V
*   **GND** → GND
*   **SDA** → ESP32 Pin **D21**
*   **SCL** → ESP32 Pin **D22**
*   **LED/INT** → ESP32 Pin **D5** (Controls the bottom light)

### **The Display (OLED)**
*   **VCC** → 3.3V
*   **GND** → GND
*   **SDA** → ESP32 Pin **D21** (Shared)
*   **SCL** → ESP32 Pin **D22** (Shared)

### **The Top LED (Transmission Light)**
*   **Long Leg (+)** → Resistor → ESP32 Pin **D4**
*   **Short Leg (-)** → GND

---

### Wiring Diagram (Visual)

```mermaid
graph TD
    subgraph POWER
    VCC[3.3V Rail] --- ESP32_3V3[ESP32 3V3]
    GND[Ground Rail] --- ESP32_GND[ESP32 GND]
    end

    subgraph I2C_BUS
    SDA[SDA Line] --- ESP32_21[GPIO 21]
    SCL[SCL Line] --- ESP32_22[GPIO 22]
    end

    subgraph COMPONENTS
    OLED[0.91 OLED]
    SENSOR[TCS34725 Sensor]
    LED_TOP[Top LED]
    LED_BOT[Bot LED]
    R1[Resistor]
    R2[Resistor]
    end

    %% Connections
    ESP32_3V3 --> OLED
    ESP32_3V3 --> SENSOR
    
    ESP32_GND --> OLED
    ESP32_GND --> SENSOR
    ESP32_GND --> LED_TOP
    ESP32_GND --> LED_BOT

    ESP32_21 --> OLED
    ESP32_21 --> SENSOR
    
    ESP32_22 --> OLED
    ESP32_22 --> SENSOR

    %% LED Logic
    ESP32_D4[GPIO 4] --> R1 --> LED_TOP
    ESP32_D5[GPIO 5] --> R2 --> LED_BOT
```

## 4. Firmware Installation (The Easy Way)
You do not need to install Arduino IDE!

1.  Connect your ESP32 to your computer via USB.
2.  Go to the **[LumaMeter Web Installer](https://ronengru.github.io/LumaLayer/flash.html)**.
3.  Click **Connect & Install**.
4.  Select your device port.
5.  *Tip: If it fails to connect, hold the **BOOT** button on the ESP32 while clicking Install.*

### **Connecting to WiFi**
1.  After flashing, the LumaMeter screen will say: **"Connect to: LumaMeter_Setup"**.
2.  Use your phone to connect to that WiFi Hotspot.
3.  A configuration page will pop up automatically.
4.  Select your Home WiFi network and enter your password.
5.  The device will reboot and show **"READY"**.

---

## 5. Using with LumaLayer
1.  Open **LumaLayer** on your PC.
2.  Click the toggle **"🔴 Link LumaMeter"**.
3.  Insert filament into the slot.
4.  Watch the sliders move automatically!

***