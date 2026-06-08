# RPi-HAT-TT01

A custom Raspberry Pi HAT engineered by TTLab to provide a rapid, standalone user interface for field-deployed Raspberry Pi units operating without a traditional keyboard and monitor. 

A key use case for this board is serving as an interface for local LoRaWAN gateway network servers managed by TTLab. It runs both **ChirpStack** as a local network server and a **packet multiplexer**, allowing telemetry data to buffer locally and sync to an online Network Server (NS) as soon as backhaul connectivity becomes available.

---

## 🚀 Key Features & Specifications

* **Raspberry Pi Compatibility:** Fully compatible with Raspberry Pi 3, 4, 5, and Raspberry Pi Zero. 
  > ⚠️ **Note for RPi Zero:** The PCB includes a v-score/cut line. You must cut the PCB in half to perfectly form-fit the physical footprint of the Raspberry Pi Zero.
* **On-Board Peripherals:**
  * **Display:** 0.91-inch OLED LCD (SSD1306, $128 \times 32$ resolution, blue text, 4-pin I2C interface) for status updates and diagnostics.
  * **User Input:** 4x programmable tactile push-buttons for menu navigation.
  * **Indicators:** 3x standard diagnostic LEDs + 2x WS2812 addressable RGB smart LEDs for dynamic status mapping.
  * **Serial Console:** On-board **CH340** USB-to-UART bridge paired with a robust USB-C connector for plug-and-play serial console debugging.

---

## 📁 Repository Structure

```text
├── docs/
│   ├── fabrication_files/  # Production-ready Gerber, Drill, and CAD-CAM data (e.g., rev100)
│   └── others/             # Part datasheets, component bills, and mechanical drawings
└── pcb/
    └── RPi-HAT-TT01/       # Core KiCad Project Workspace
        ├── libs/           # Local footprint modules (.pretty) and 3D STEP files (CH340, USB-C, etc.)
        ├── logo/           # Custom hardware silkscreen branding assets (UIT, TTLab, FCE)
        ├── *.kicad_sch     # Modular schematic sheets (lcd.kicad_sch, button.kicad_sch, led.kicad_sch)
        └── *.kicad_pcb     # Hardware printed circuit board layout
