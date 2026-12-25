# ESP32 NODE DEV — Revision A
**Custom breadboard-oriented IoT development board | Naveen Karan R S**

![Actual KiCad board render](Previews/Board_Top.png)

## Purpose
This original development board integrates a dual-core ESP32 Wi-Fi/Bluetooth module, USB-to-UART programming, automatic reset and bootloader control, and accessible GPIO into a compact, reusable bench-prototyping platform. It is inspired by the general NodeMCU ESP32 development-board format, not an exact copy of any vendor board. The header pin assignments are custom and listed in Documentation/Header_Pinout.md.

**Status: electrical CAD and PCB routing complete, checked in KiCad 10.0.8. Not fabricated or hardware-validated.** The manufacturer outputs are provided for review before fabrication.

## Open in KiCad 10
1. Extract the entire archive to a folder.
2. Open `ESP32-NODE-DEV-REVA.kicad_pro` in KiCad Project Manager.
3. Double-click the schematic or PCB file to edit it.
4. Press **Alt+3** in PCB Editor to open the 3D viewer. Standard KiCad footprint model references are included, but component bodies require KiCad's optional 3D-model package. The PNGs in this archive are actual bare-PCB renders.
5. Run Inspect > ERC in Schematic Editor and Inspect > DRC in PCB Editor; press B after editing zones.
6. Keep the local ESP32_Prototype symbol library, .pretty footprint library, sym-lib-table, and fp-lib-table alongside the project. They provide a 3.3V-mode-specific CH340C symbol and narrow-courtyard physical header footprint.

## System design
    USB-C 5V -> PTC -> Schottky --+
                                +--> VREG_IN -> 3.3V 1A-rated LDO --> ESP32-WROOM-32E
    VIN5 header -> Schottky -----+                                  |         |
                                                                     GPIO      Wi-Fi / BLE
    USB D+/D- <-- ESD protection --> CH340C UART <--> ESP32 UART0
                                      DTR / RTS --> two-transistor auto-boot
                                                     /          \
                                                    EN         GPIO0
                                                 RESET SW      BOOT SW

| Block | Implementation |
|---|---|
| Module | ESP32-WROOM-32E-N4, integrated flash and antenna |
| USB | USB-C receptacle, CC1/CC2 5.1 kΩ, USBLC6-2SC6 ESD protection |
| Serial | CH340C in 3.3V mode; UART0 crossed TX/RX through 0 Ω links |
| Supply | AP7361C-33E-13 SOT-223 fixed 3.3 V regulator; diode-OR source path |
| Power source | USB 5 V or regulated VIN5 input; use only one source during bring-up; **not 9–12 V** |
| Auto-programming | MMBT3904 transistor pair, DTR/RTS, EN 10 kΩ + 1 µF and GPIO0 10 kΩ |
| User controls | Reset and boot tactile switches; green power LED and GPIO4 blue LED |
| Header | Two 1×19 headers, 2.54 mm pitch, 22.86 mm centre spacing |
| Test access | 5 test pads on underside: GND, 3.3V, EN, regulator input, USB VBUS |

## PCB
- 27 × 62 mm bare board, nominal 1.6 mm FR4, 4 copper layers, nominal 35 µm copper.
- F.Cu component routing, In1.Cu ground reference, In2.Cu 3.3V power plane, B.Cu signal routing; outer ground pours.
- Module mounted at the upper edge with its PCB antenna overhanging the base board; the KiCad module footprint enforces an all-layer antenna keepout. Do not enclose the antenna with metal or place cables/objects in the clearance region.
- 38 header positions with purpose-assigned GPIO and power/ground; internal flash pins intentionally not connected.
- Front component IDs and underside GPIO legends. GPIO numbers are printed without the prefix "GPIO". See the full connector pinout table.
- Several local bypass components and probe pads are on the underside. Verify both assembly views.

## Verification results
| Check (KiCad 10.0.8) | Result |
|---|---:|
| Electrical rules errors/warnings | 0 / 0 |
| PCB DRC violations | 0 |
| Unconnected pads | 0 |
| Schematic-PCB parity mismatches | 0 |

Verification/ERC.txt and Verification/DRC.txt contain genuine CLI output. Default ignored checks are explicitly listed in the reports. The CAD checks do not validate wireless range, USB signal integrity, current capability, thermals, firmware, or assembly tolerance.

## Files
- Native KiCad project, schematic, PCB, local libraries.
- Previews: schematic PDF, top/bottom/isometric bare-board PNGs, copper SVG, board-only STEP.
- Manufacturing_Review: Gerbers for four copper layers, masks, silkscreens, pastes and profile; separate PTH/NPTH drill output and maps; BOM, pick/place for both sides, and assembly PDFs.
- Verification: ERC and DRC text/JSON, netlist XML.
- Documentation: connector pinouts, engineering design review, bring-up worksheet.
- Firmware: optional Arduino ESP32 demo source (not uploaded or hardware-tested).

## Interview walkthrough
Explain why a pre-certified radio module is used, the RF antenna keepout and four-layer return paths, the 3.3 V regulator and local capacitors, the USB Type-C CC resistors, the UART upload sequence, the dual-transistor reset truth table, the boot strapping pins, and why the board has separate production review and bench validation.

This is an AI-assisted original CAD design. Review the circuitry, reproduce the checks, and learn the engineering decisions before presenting it as your portfolio work.
