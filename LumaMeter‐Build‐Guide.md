LumaMeter Build Guide

# 🔌 LumaMeter V3 (WiFi Edition) Build Guide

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
| **Pro Tip:** Use **100 Ohm** for the best results. A 220 Ohm resistor makes the LED slightly dimmer, which can make it harder to read dark/dense filaments like Charcoal or Deep Navy.|
| **Perfboard** | 70x90mm Prototyping Board | `Double Sided PCB Prototype Board` |
| **Wires** | 26AWG Wire or DuPont Cables | `Silicone Wire 26AWG` |
| **Female Headers** | 2.54mm pitch (2x 15-pin) | 2.54mm Female Header Pins |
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

**3.Note on ESP32 Mounting:** To ensure the USB port aligns perfectly with the 3D-printed case, do not solder the ESP32 directly to the perfboard. Instead, solder **female headers** to the perfboard and plug the ESP32 into them. This provides the necessary height for the USB cutout.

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
    LED_TOP["Top LED (5mm)"]
    R1[Resistor]
    end

    %% Power Connections
    ESP32_3V3 --> OLED
    ESP32_3V3 --> SENSOR
    
    ESP32_GND --> OLED
    ESP32_GND --> SENSOR
    ESP32_GND --> LED_TOP

    %% Data Connections
    ESP32_21 --> OLED
    ESP32_21 --> SENSOR
    
    ESP32_22 --> OLED
    ESP32_22 --> SENSOR

    %% Control Logic
    ESP32_D4[GPIO 4] --> R1 --> LED_TOP
    ESP32_D5[GPIO 5] --> SENSOR
```

***

### 📝 Step-by-Step Wiring Instructions

Follow these steps to wire your LumaMeter. I recommend using **Red** wire for Power (3.3V), **Black** for Ground, and other colors for Data/Signal.

#### 1. Power Distribution (The Rails)
The ESP32 needs to power both the Screen and the Sensor.
*   **3.3V:** Connect the **3V3 pin** on the ESP32 to the **VCC/Vin pins** on BOTH the OLED and the Sensor.
*   **Ground:** Connect the **GND pin** on the ESP32 to the **GND pins** on BOTH the OLED and the Sensor.

#### 2. Data Connection (I2C Bus)
The Screen and Sensor share the same data lines (this is called "Daisy Chaining").
*   **SDA (Data):** Connect **Pin D21** on the ESP32 to the **SDA pin** on the OLED and the **SDA pin** on the Sensor.
*   **SCL (Clock):** Connect **Pin D22** on the ESP32 to the **SCL pin** on the OLED and the **SCL pin** on the Sensor.

#### 3. The Light Sources (Transmission vs. Reflection)

*   **Top LED (Transmission):**
    This is the separate 5mm LED that sits at the top of the tower.
    *   Connect the **Positive (Long Leg)** to a **100Ω Resistor**.
    *   Connect the other end of the resistor to **Pin D4**.
    *   Connect the **Negative (Short Leg)** to **Ground**.

*   **Bottom LED (Reflection):**
    This uses the tiny LED already built onto the TCS34725 Sensor board.
    *   Simply connect **Pin D5** on the ESP32 to the pin labeled **LED** on the Sensor Board.
    *   *(Note: No extra resistor is needed here; the board handles it).*

### 3.5 Critical Assembly Note: Light Leaks
The most common hardware failure isn't the wiring; it's **Light Leaks**. If light from the room gets into the sensor, or if the top LED light "bypasses" the filament, the TD math will be wrong.

### **⚠️ Assembly Tip: Prevent Light Leaks**
 For accurate TD readings, the sensor must **only** see light passing *through* the filament.
 *   **Black Filament:** Ensure the housing is printed in **Solid Black PLA**. (Avoid "Galaxy Black" or translucent blacks).
 *   **Electrical Tape:** If you see any light "bleeding" through the plastic walls, line the inside of the sensor chamber with a small piece of black electrical tape.

***

## 4. Firmware Installation (The Easy Way)
You do not need to install Arduino IDE!

1.  Connect your ESP32 to your computer via USB.
2.  Go to the **[LumaMeter Web Installer](https://ronengru.github.io/LumaLayer/flash.html)**.
3.  Click **Connect & Install**.
4.  Select your device port.
5.  *Tip: If it fails to connect, hold the **BOOT** button on the ESP32 while clicking Install.*

### **Connecting to WiFi (Smartphone Method Recommended)**
After flashing, the LumaMeter screen will say: **"Connect to: LumaMeter_Setup"**.
 1.  **Use your Smartphone:** Scan for WiFi networks and select `LumaMeter_Setup`.
 2.  **Notification:** Most phones will show a "Sign in to network" notification. Tap it to open the setup page.
 3.  **Manual Entry:** If no popup appears, open your phone's browser and go to `192.168.4.1`.
 4.  **Configure:** Click "Configure WiFi," select your home network, and enter your password.
 5.  **Status:** Once saved, the device will reboot. When it shows **"READY"** on the OLED, it is successfully linked to your network.

---

## 5. Using with LumaLayer
 1.  Open **LumaLayer** on your PC.
 2.  Toggle **"🔴 Link LumaMeter"** ON. (The status should turn green).
 3.  **Insert Filament:** Slide your filament into the slot.
 4.  **Auto-Sync:** The device will take a high-precision 300ms reading and "Push" the data to the app once.
 5.  **Re-measuring:** To take a new reading, simply remove the filament and re-insert it.
***