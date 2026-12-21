# DeskHop-N bill of materials

Last updated 2026-12-21. Prices are rough single-unit figures in USD from memory, not quotes, and exclude shipping and import charges unless a line says so. Check each part against its datasheet or the seller's drawing before ordering.

This covers the two cheap builds from [Build options](../design.md#build-options-and-rough-costs):

- **Carrier build (the target):** a small bare PCB that the hub and output dev boards solder or plug into, with the isolators soldered straight onto it.
- **Hand-wired build:** the same parts on perfboard. Used for the bench prototype in phases 2-4, and a fallback if the carrier is never made.

Both builds use the same chips, so the bench prototype proves the exact circuit the carrier uses.

## What each build needs

| Section | Carrier | Hand-wired |
| --- | --- | --- |
| [Core parts](#core-parts) | Yes | Yes |
| [Carrier-only parts](#carrier-only-parts) | Yes | No |
| [Hand-wired-only parts](#hand-wired-only-parts) | No | Yes |
| [Development tools](#development-tools) | Once, for building the firmware | Once, for building the firmware |

## Core parts

For 3 computers plus a spare output and isolator. Reference designators match the [carrier connections](#carrier-connections).

| Ref | Part | Qty | Approx. each | Line total | Notes |
| --- | --- | --- | --- | --- | --- |
| H1 | [Waveshare RP2350-USB-A](https://www.waveshare.com/rp2350-usb-a.htm) | 1 | $6 | $6 | Hub. Remove R13 before use (see the [design](../design.md#final-hub-waveshare-rp2350-usb-a)) |
| O1-O4 | CH32V203 dev board with USB-C and the UART pins on headers | 4 (1 spare) | $2-3 | $8-12 | Outputs. The exact board is picked in phase 2; candidates below |
| U1-U4 | 2-channel isolator, SOIC-8: CA-IS3721, ISO7721DR or ADuM1201ARZ | 5 (1 spare) | $0.50-3 | $3-15 | One per link. CA-IS3721 is the cheapest. Pick one part and use it everywhere: see the note below |
| C1-C8 | 100 nF ceramic capacitor, X7R, 0805 (carrier) or through-hole (hand-wired) | 10 | lot | about $1 | One on each side of each isolator, close to the pins |
| C9 | 100 uF 10 V electrolytic capacitor | 1 | $0.20 | $0.20 | Bulk capacitor on the hub's 5 V input |
| D1 | Schottky diode, SS34 (SMA) or 1N5819 (through-hole) | 1 | $0.10 | $0.10 | In series with the hub's 5 V input, so a computer on the hub's USB-C can never feed the wall supply. The hub then runs at about 4.6 V, inside USB limits |
| J5 | USB-C power-only breakout with 5.1 k CC resistors | 1 | $1-2 | $1-2 | Hub power input |
| PS1 | 5 V 2 A USB power supply with a USB-C cable | 1 | $5-8 | $5-8 | Often already on hand |
| A1 | USB-C OTG adapter (USB-C plug to USB-A socket) | 1 | $2-4 | $2-4 | The hub's native USB input port, for the Bolt receiver |
| W1-W3 | USB cables, output to computer: USB-C to the computer's port, C to C for the iPhone | 3 | $3-5 | $9-15 | Often already on hand |
| DS1 | 0.96 in or 1.3 in I2C OLED, SSD1306 or SH1106, 4-pin header | 1 | $3-5 | $3-5 | Status screen, phase 6, optional |

Core subtotal: about $26-48 with the supply, before cables and the OLED.

**CH32V203 board candidates** (confirm the pinout and USB-C before buying):

- MuseLab nanoCH32V203: TinyUSB has a board file for it, so it is the lowest-risk start.
- WeAct BluePill Plus CH32 (CH32V203C8T6): widely sold, but large (Blue Pill size).
- Any small CH32V203 board with USB-C, a BOOT0 button or jumper, and PA9/PA10 (USART1) or another UART on the header.

**Isolator pinouts.** These three parts share a SOIC-8 footprint and power pins, but not channel directions. On the ADuM1201, pin 2 is an output on side 1. On the ISO7721, pin 2 is an input on side 1. Draw the carrier for one part, write it on the silkscreen, and do not substitute without checking. The [isolator wiring table](../design.md#isolator-wiring-one-per-link) shows the ADuM1201.

## Carrier-only parts

| Ref | Part | Qty | Approx. each | Line total | Notes |
| --- | --- | --- | --- | --- | --- |
| PCB1 | Carrier PCB, 2-layer, about 80 x 50 mm, 1.6 mm | 5 (minimum order) | - | $10-20 with shipping | JLCPCB or similar; the boards are about $2 and most of the cost is shipping |
| J1-J4 | Female headers, 2.54 mm, sized to the chosen output board | 1 set per output | $0.50 | $2 | Lets an output board be swapped. Or solder the boards straight down to save height |
| J6 | Female headers for the hub, 18 positions as on the RP2350-USB-A | 1 set | $0.50 | $0.50 | Check the board drawing for the row layout |
| J7 | 4-pin female header, 2.54 mm | 1 | $0.20 | $0.20 | OLED: 3V3, GND, SDA, SCL |
| - | M2.5 or M3 standoffs and screws | 4 | $0.25 | $1 | Mount in the enclosure |
| - | Enclosure, 3D-printed or a small project box, about 90 x 60 x 25 mm | 1 | $2-6 | $2-6 | Cut-outs for 3 or 4 output USB-C ports, the hub's USB-A and USB-C, and power |

Carrier subtotal: about $16-30.

## Hand-wired-only parts

| Part | Qty | Approx. each | Line total | Notes |
| --- | --- | --- | --- | --- |
| SOIC-8 to DIP adapter boards | 5 | $0.20 | $1 | Put each isolator on 2.54 mm pins |
| Perfboard, about 90 x 70 mm | 1 | $2 | $2 | Leave a 2-3 mm gap of bare board between the hub's ground and each output's ground |
| Pin headers, female headers, hookup wire | 1 lot | $3 | $3 | |

Hand-wired subtotal: about $6.

## Development tools

Bought once, for writing and testing the firmware. Not needed to build a second unit from finished firmware.

| Part | Qty | Approx. each | Line total | Purpose |
| --- | --- | --- | --- | --- |
| Raspberry Pi Pico 2 (Pico 2 H has headers fitted) | 2 (1 spare) | $5-7 | $10-14 | Development hub with an SWD header |
| Raspberry Pi Debug Probe | 1 | $12 | $12 | Flash the Pico 2 and read its logs without replugging |
| [Waveshare RP2350-Zero](https://www.waveshare.com/rp2350-zero.htm) | 1 | $5 | $5 | Known-good reference output |
| WCH-LinkE programmer | 1 | $4-6 | $4-6 | Debugging the CH32V203. Optional: the CH32V203 can also be flashed over USB with its built-in bootloader and `wchisp` |
| USB-serial adapter that runs at 3 Mbaud: FT232R, FT232H or CP2102N (not CH340) | 1 | $4-8 | $4-8 | Plays the hub in the [conformance test](../protocol.md#conformance-test) |
| USB-A socket breakout and two 27 ohm resistors | 1 | $2 | $2 | The Pico 2's PIO-USB input port on GP12/13 |
| Micro-USB OTG adapter (micro-B plug to USB-A socket) | 1 | $2-4 | $2-4 | The Pico 2's native USB input port |
| Breadboard and jumper wires | 1 | $5 | $5 | Phase 1-2 bench wiring |
| USB logic analyser, 24 MHz, 8 channels | 1 | $10-15 | $10-15 | Optional: link timing and debugging |

Development tools subtotal: about $45-70.

## Totals

| Build | Parts | Plus development tools (once) |
| --- | --- | --- |
| Carrier | about $42-78 | about $87-148 |
| Hand-wired | about $32-54 | about $77-124 |

Both totals include the power supply but not the USB cables to the computers or the OLED. The lower ends assume CA-IS3721 isolators and a supply already on hand.

## Carrier connections

Enough to draw the carrier schematic later. Hub pins are from the [hub pin map](../design.md#hub-pin-map-pico-2-and-rp2350-usb-a).

**Hub ground domain**

| From | To |
| --- | --- |
| J5 VBUS | D1 anode |
| D1 cathode | H1 VSYS, C9 + |
| J5 GND | H1 GND, C9 -, hub ground pour |
| H1 3V3 | Side 2 VDD of U1-U4 (each with its own 100 nF to hub ground), J7 3V3 |
| H1 GP0 / GP1 | U1 hub TX / hub RX (link 1, uart0) |
| H1 GP4 / GP5 | U2 hub TX / hub RX (link 2, uart1) |
| H1 GP6 / GP7 | U3 hub TX / hub RX (link 3, PIO UART) |
| H1 GP8 / GP9 | U4 hub TX / hub RX (link 4, PIO UART, spare) |
| H1 GP26 / GP27 | J7 SDA / SCL |

**Each output ground domain (repeat for n = 1 to 4)**

| From | To |
| --- | --- |
| On channel n's output board (On) 3V3 | Un side 1 VDD, with its own 100 nF to that output's ground |
| On GND | Un side 1 GND, that output's ground pour only |
| On UART RX / TX | Un output RX / output TX |

Layout rules:

- Each output's ground pour is an island. Nothing crosses the gap except the isolator body. Keep at least 2 mm of clearance and, ideally, a routed slot under each isolator, as DeskHop v1.1 does.
- Put the output boards on the board edge so their USB-C ports face out, and the hub so its USB-A socket and USB-C port face out.
- Wire link 4 even if it is not populated, so a fourth computer needs only an output board and an isolator.
