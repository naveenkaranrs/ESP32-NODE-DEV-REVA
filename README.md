# ESP32 NODE DEV — Revision A

**Custom breadboard-oriented IoT development board | Naveen Karan R S**

![KiCad](https://img.shields.io/badge/KiCad-10.0.8-blue?logo=kicad)
![Layers](https://img.shields.io/badge/PCB-4--Layer%20FR4-green)
![Status](https://img.shields.io/badge/Status-CAD%20Verified%20%7C%20Pre--Fabrication-orange)
![ERC/DRC](https://img.shields.io/badge/ERC%20%2F%20DRC-0%20Errors%20%7C%200%20Warnings-brightgreen)

![Actual KiCad board render](Previews/Board_Top.png)

## Table of Contents
- [Purpose](#purpose)
- [System Design](#system-design)
- [PCB Specifications](#pcb-specifications)
- [Verification Results](#verification-results)
- [Real-Time Application Domains](#real-time-application-domains)
- [Real-Time Telemetry Firmware](#real-time-telemetry-firmware)
- [Open in KiCad 10](#open-in-kicad-10)
- [Repository Structure](#repository-structure)
- [Engineering Highlights](#engineering-highlights)

---

## Purpose

This original development board integrates a dual-core ESP32 Wi-Fi/Bluetooth module, USB-to-UART programming, automatic reset and bootloader control, and accessible GPIO into a compact, reusable bench-prototyping platform. It is inspired by the general NodeMCU ESP32 development-board format, not an exact copy of any vendor board. The header pin assignments are custom and listed in [`Documentation/Header_Pinout.md`](Documentation/Header_Pinout.md).

> **Project Status:** Electrical CAD and PCB routing complete, checked in **KiCad 10.0.8**. Not yet fabricated or hardware-validated. Manufacturer outputs are provided for review before fabrication.

---

## System Design

```text
USB-C 5V -> PTC -> Schottky --+
                              +--> VREG_IN -> 3.3V 1A-rated LDO --> ESP32-WROOM-32E
VIN5 header -> Schottky -----+                                  |         |
                                                                 GPIO      Wi-Fi / BLE

USB D+/D- <-- ESD protection --> CH340C UART <--> ESP32 UART0
                                  DTR / RTS --> two-transistor auto-boot
                                                 /          \
                                                EN         GPIO0
                                             RESET SW      BOOT SW
```

| Block | Implementation |
| :--- | :--- |
| **Module** | `ESP32-WROOM-32E-N4`, integrated flash and PCB antenna |
| **USB** | USB-C receptacle, CC1/CC2 5.1 kΩ, `USBLC6-2SC6` ESD protection |
| **Serial** | `CH340C` in 3.3V mode; UART0 crossed TX/RX through 0 Ω links |
| **Supply** | `AP7361C-33E-13` SOT-223 fixed 3.3V regulator; diode-OR source path |
| **Power Source** | USB 5V or regulated `VIN5` input *(use only one source during bring-up; **not 9–12 V**)* |
| **Auto-Programming** | `MMBT3904` transistor pair, DTR/RTS, EN 10 kΩ + 1 µF and GPIO0 10 kΩ |
| **User Controls** | Reset and boot tactile switches; green power LED and GPIO4 blue LED |
| **Headers** | Two 1×19 headers, 2.54 mm pitch, 22.86 mm centre spacing |
| **Test Access** | 5 underside test pads: `GND`, `3.3V`, `EN`, regulator input, `USB VBUS` |

---

## PCB Specifications

- **Dimensions & Stackup:** 27 × 62 mm bare board, nominal 1.6 mm FR4, **4 copper layers**, nominal 35 µm copper.
- **Layer Assignment:**
  - `F.Cu` — Component routing
  - `In1.Cu` — Ground reference plane
  - `In2.Cu` — 3.3V power plane
  - `B.Cu` — Signal routing
  - Outer layers include ground pours.
- **RF & Antenna Keepout:** Module mounted at the upper edge with its PCB antenna overhanging the base board. The KiCad module footprint enforces an all-layer antenna keepout. Do not enclose the antenna with metal or place cables/objects in the clearance region.
- **Pinout & Legends:** 38 header positions with purpose-assigned GPIO and power/ground; internal flash pins intentionally not connected. Front component IDs and underside GPIO legends (printed without the `"GPIO"` prefix).
- **Double-Sided Assembly Notes:** Several local bypass components and probe pads are on the underside. Verify both assembly views before ordering PCBA.

---

## Verification Results

| Check (KiCad 10.0.8) | Result |
| :--- | :---: |
| Electrical rules errors / warnings | **0 / 0** |
| PCB DRC violations | **0** |
| Unconnected pads | **0** |
| Schematic–PCB parity mismatches | **0** |

`Verification/ERC.txt` and `Verification/DRC.txt` contain genuine CLI output. Default ignored checks are explicitly listed in the reports.

> *Note:* CAD checks do not validate wireless range, USB signal integrity, current capability, thermals, firmware, or assembly tolerance.

---

## Real-Time Application Domains

Designed as a reusable bench-prototyping core, **ESP32-NODE-DEV-REVA** adapts directly to latency-sensitive embedded applications across multiple industries:

| Domain | Real-Time Use Case | Communication Stack |
| :--- | :--- | :--- |
| **Aerospace & CubeSat HITL** | Live IMU/attitude telemetry stream, ground-station anomaly detection | WebSerial (`CH340C` USB-C) / MQTT |
| **Industrial IoT & Automation** | Conveyor monitoring, vibration diagnostics, PLC gateway | Wi-Fi WebSockets / MODBUS-to-MQTT |
| **Biomedical & IoMT** | Continuous patient vitals (ECG/SpO2) alerting & cloud logging | FreeRTOS dual-core tasks + MQTT / BLE |
| **Robotics & Actuators** | Low-latency wireless PID tuning, status LED & fault telemetry | Wi-Fi WebSockets (`~10–30 ms`) |
| **Smart Agriculture & Home** | Multi-node environmental monitoring & instant relay actuation | MQTT (Mosquitto / HiveMQ / Home Assistant) |

### Live Data Flow Architecture

```text
[Sensors / Actuators on 2x19 Headers]
                 │
                 ▼
     ┌───────────────────────┐
     │  ESP32-NODE-DEV-REVA  │
     │  Core 0: Wi-Fi / BLE  │
     │  Core 1: Sensor Loop  │
     └──────────┬────────────┘
                │
    ┌───────────┴───────────┐
    ▼                       ▼
[Wi-Fi: MQTT / WS]    [USB-C: CH340C]
    │                       │
    ▼                       ▼
[Cloud / FastAPI]    [Chrome WebSerial]
```

---

## Real-Time Telemetry Firmware

Save as `Firmware/realtime_telemetry.ino` to test dual-core **FreeRTOS** telemetry streaming over the onboard **CH340C USB-C** port at **115200 baud**. Works directly with Chrome WebSerial, Python (`pyserial`), or Node.js, and uses the onboard **GPIO4 blue LED** as a heartbeat indicator.

```cpp
#include <Arduino.h>

// Onboard status LED on ESP32-NODE-DEV-REVA
#define STATUS_LED_PIN 4

// Telemetry interval (200 ms = 5 Hz real-time stream)
const TickType_t TELEMETRY_INTERVAL_MS = 200;

void telemetryTask(void *parameter) {
  uint32_t seq = 0;
  for (;;) {
    // Replace with real sensor reads (e.g., ADC, I2C IMU, SPI, etc.)
    float simulatedVoltage = 3.30f + ((random(-5, 6)) * 0.01f);
    int rawAdc = analogRead(34); // Example analog input pin

    // Stream compact JSON over CH340C USB-C UART0
    Serial.printf(
      "{\"seq\":%lu,\"uptime_ms\":%lu,\"vcc\":%.2f,\"adc\":%d,\"status\":\"OK\"}\n",
      seq++, millis(), simulatedVoltage, rawAdc
    );

    digitalWrite(STATUS_LED_PIN, !digitalRead(STATUS_LED_PIN));
    vTaskDelay(pdMS_TO_TICKS(TELEMETRY_INTERVAL_MS));
  }
}

void commandTask(void *parameter) {
  String cmd = "";
  for (;;) {
    while (Serial.available()) {
      char c = Serial.read();
      if (c == '\n') {
        cmd.trim();
        if (cmd == "PING") {
          Serial.println("{\"ack\":\"PONG\"}");
        } else if (cmd == "LED_ON") {
          digitalWrite(STATUS_LED_PIN, HIGH);
          Serial.println("{\"ack\":\"LED_ON\"}");
        } else if (cmd == "LED_OFF") {
          digitalWrite(STATUS_LED_PIN, LOW);
          Serial.println("{\"ack\":\"LED_OFF\"}");
        }
        cmd = "";
      } else {
        cmd += c;
      }
    }
    vTaskDelay(pdMS_TO_TICKS(10));
  }
}

void setup() {
  pinMode(STATUS_LED_PIN, OUTPUT);
  Serial.begin(115200);
  delay(200);

  // Pin telemetry to Core 1 and command listener to Core 0
  xTaskCreatePinnedToCore(telemetryTask, "Telemetry", 4096, NULL, 1, NULL, 1);
  xTaskCreatePinnedToCore(commandTask,   "Commands",  2048, NULL, 1, NULL, 0);
}

void loop() {
  vTaskDelete(NULL); // All work handled by FreeRTOS tasks
}
```

### Supported Serial Commands (`115200 baud`, newline-terminated)
| Command | Response | Action |
| :--- | :--- | :--- |
| `PING` | `{"ack":"PONG"}` | Verifies live serial link |
| `LED_ON` | `{"ack":"LED_ON"}` | Turns on GPIO4 blue LED |
| `LED_OFF` | `{"ack":"LED_OFF"}` | Turns off GPIO4 blue LED |

---

## Open in KiCad 10

1. Clone this repository or extract the archive to a local folder.
2. Open `ESP32-NODE-DEV-REVA.kicad_pro` in KiCad Project Manager.
3. Double-click the schematic or PCB file to edit.
4. Press **`Alt+3`** in the PCB Editor to open the 3D viewer. Standard KiCad footprint model references are included, though component bodies require KiCad's optional 3D-model package.
5. Run **Inspect → ERC** (Schematic Editor) and **Inspect → DRC** (PCB Editor); press **`B`** after editing zones to refill pours.
6. Keep the local `ESP32_Prototype` symbol library, `.pretty` footprint library, `sym-lib-table`, and `fp-lib-table` alongside the project. They provide the 3.3V-mode-specific `CH340C` symbol and narrow-courtyard physical header footprint.

---

## Repository Structure

```text
ESP32-NODE-DEV-REVA/
├── ESP32-NODE-DEV-REVA.kicad_pro   # Native KiCad 10 project, schematic, PCB & local libraries
├── Previews/                       # Schematic PDF, top/bottom/isometric bare-board PNGs, copper SVG, board-only STEP
├── Manufacturing_Review/           # Gerbers (4 copper, masks, silk, paste, profile), PTH/NPTH drills, BOM, CPL, assembly PDFs
├── Verification/                   # ERC & DRC text/JSON reports, netlist XML
├── Documentation/                  # Connector pinouts, engineering design review, bring-up worksheet
├── Firmware/                       # Optional Arduino ESP32 demo & real-time telemetry firmware
└── README.md
```

---

## Engineering Highlights

Key design decisions documented in this project:
- Selection of a pre-certified radio module (`ESP32-WROOM-32E-N4`)
- RF antenna keepout zone and 4-layer return path strategy
- 3.3V LDO regulation (`AP7361C-33E-13`) and local decoupling capacitors
- USB Type-C CC1/CC2 5.1 kΩ configuration resistors
- CH340C UART upload sequence and dual-transistor (`MMBT3904`) auto-boot reset truth table
- Boot strapping pin handling and separation of CAD review vs. bench validation

---

*Author: Naveen Karan R S — AI-assisted original CAD design.*
