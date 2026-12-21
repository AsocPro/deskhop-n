# DeskHop-N design: hub and outputs

Status: design agreed, nothing built yet. Last updated 2026-12-21.

DeskHop-N shares one keyboard and mouse across several computers ("N devices"). It uses a dedicated hub board plus one output board per computer. It starts from [DeskHop](https://github.com/hrvach/deskhop)'s code but is a new design. The current DeskHop stays in daily use while this is built beside it.

## Goals and decisions

**Goals**

- Three computers now; up to four on the same hub board without new hardware.
- No performance loss against DeskHop: 1000 Hz input, well under 1 ms added latency.
- Keeps working when any computer is off or unplugged.
- Setup by editing one layout file, done once with an AI agent. Only the hub is ever reflashed.
- Full galvanic isolation between every computer, as in DeskHop.

**Non-goals**

- No runtime configuration UI, settings saved to flash, or web configurator.
- No firmware copying between boards over the link.
- No polling above 1000 Hz. That would need high-speed USB on every board.
- No wireless links.

**Decisions made**

| Decision | Choice | Why |
| --- | --- | --- |
| Where the logic lives | One hub holds pointer, layout, hotkeys, macros and all state | No state to keep in sync between boards; outputs stay simple |
| Hub power | Dedicated hub on its own wall supply | Works with any computer off; all outputs are identical |
| Hub to output wiring | One dedicated, isolated serial link per output | Faults stay on one link; full duplex; no polling |
| Hub chip | RP2350: Raspberry Pi Pico 2 for development, Waveshare RP2350-USB-A planned as the final hub | Two hardware UARTs plus three PIO blocks for links; the Pico 2 has an SWD header, the USB-A board has a second input port built in |
| Hub USB input | Two ports, both active: the RP2350's built-in USB as host, plus PIO-USB on GP12/13 | One port per input device, so no USB hub; if a device misbehaves on one port, swap cables |
| Output boards | One small USB microcontroller per computer; chip still open, CH32V203 the leading candidate (see [Output chip options](#output-chip-options)) | An output is a passthrough; a cheaper chip saves about $2-3 per output on dev boards |
| Firmware | Two build targets from one repo: `hub` and `output`, sharing the protocol code | Outputs carry no hub code; shared protocol code keeps the two in step |
| Output interface | A versioned link protocol, [docs/protocol.md](protocol.md), with a conformance test | Any chip that passes the test is a drop-in output, so a shortage or discontinued part means porting one small board layer |
| Build toolchains | Containerised builds (Dagger), one per chip family | A second chip family costs no local setup |
| Codebase | This repo, seeded with upstream DeskHop history, then restructured | Keeps attribution and the input-parsing fixes; allows a clean design |
| Outputs vs CH9329 chips | Programmable microcontrollers | CH9329 is capped near 115200 baud (about 500 Hz mouse) and has fixed report formats |
| High-speed USB (Teensy 4.x, STM32 HS) | Not used | Only matters for 4k/8k gaming mice; the Logitech Lift on Bolt reports every 7.5 ms (about 133 Hz) |

## The desk this is built for

| Computer | OS | Monitors | Notes |
| --- | --- | --- | --- |
| A | Linux | 1, above B's middle monitor | Reachable only from the top of B's middle monitor |
| B | macOS | 3, side by side | Main computer |
| C | iOS (iPhone 17 Pro, USB-C) | Phone screen, right of B's three monitors | Treated as a normal absolute-pointer screen; see [iOS pointer test](testing/ios-pointer.md) |

Inputs: Logitech Lift mouse on a Logi Bolt receiver, plus a wired keyboard. Each gets its own hub input port; a USB hub is not needed.

## System overview

```
                        wall 5 V
                            |
 [Bolt rx] --native USB--+--+-------------------+
                         | HUB (RP2350)         |--uart0--[iso]--[Output 1: USB MCU   ]--USB-C--> PC A (Linux)
 [keyboard] --PIO-USB----+ two USB host ports   |--uart1--[iso]--[Output 2: USB MCU   ]--USB-C--> PC B (macOS)
                         | pointer + layout map |--PIO----[iso]--[Output 3: USB MCU   ]--USB-C--> C  (iPhone)
                         | hotkeys, macros      |--PIO----[iso]--( spare link 4 )
                         | only board reflashed |
                         +----------------------+
```

The hub owns the keyboard and mouse and decides where input goes. Each output board only passes finished reports to its computer over USB-C, and reports keyboard LED state and USB state back. Each isolator keeps the hub's ground apart from that computer's ground.

## Hardware and pin maps

The hub is an RP2350 board on its own 5 V supply: a Pico 2 during development, and probably a Waveshare RP2350-USB-A once the firmware settles. Both use the same pin map and the same firmware. Each output is a small USB microcontroller board powered by its computer. Every link crosses a 2-channel digital isolator, wired the same way as DeskHop v1.1. Pin choices are a first plan: check each against the board's official pinout before soldering.

### Hub pin map (Pico 2 and RP2350-USB-A)

| Function | GPIO | Pico 2 pin | RP2350-USB-A | Notes |
| --- | --- | --- | --- | --- |
| Link 1 TX / RX | GP0 / GP1 | 1 / 2 | header | Hardware uart0 |
| Link 2 TX / RX | GP4 / GP5 | 6 / 7 | header | Hardware uart1 |
| Link 3 TX / RX | GP6 / GP7 | 9 / 10 | header | PIO UART on PIO2 |
| Link 4 TX / RX (spare) | GP8 / GP9 | 11 / 12 | header | PIO UART on PIO2 |
| PIO-USB input port D+ / D- | GP12 / GP13 | 16 / 17 | built-in USB-A socket | 27 ohm series resistor on each (on the Pico 2, wire a USB-A socket) |
| Status screen SDA / SCL | GP26 / GP27 | 31 / 32 | header | I2C1, SSD1306 or SH1106 OLED (later phase) |
| Status LED | GP25 / GP16 | on board | on board | Pico 2 plain LED on GP25; RP2350-USB-A WS2812 on GP16 |
| 5 V in | VBUS / VSYS | 40 (VBUS) | header VSYS pin | From the wall supply; also powers both USB input ports |
| Native USB input port | micro-USB / USB-C | on board | on board | OTG adapter to a USB-A socket |

- The PIO-USB port uses PIO0 and PIO1, so the hub has 4 links. A build without the PIO-USB port could put links on PIO0 and PIO1 too, up to 8, with a USB hub on the native port for the inputs.
- Never plug the hub's own USB port into a computer while the wall supply is connected: the 5 V would feed back into the computer.
- The wall supply should give at least 1 A at 5 V.

### Development hub: Raspberry Pi Pico 2

- SWD header for the Raspberry Pi Debug Probe: flash and read logs without unplugging anything. That matters while the hub is reflashed many times a day.
- The PIO-USB input port needs a USB-A socket breakout wired to GP12/13 with two 27 ohm resistors, as DeskHop does.

### Final hub: Waveshare RP2350-USB-A

From Waveshare's [schematic](https://files.waveshare.com/wiki/RP2350-USB-A/RP2350-USB-A.pdf):

- 18-pin header with GPIO 0-10, GPIO 26-29, 3V3, GND and VSYS. Every hub pin above is on it.
- Built-in USB-A socket on GP12/13 with 27 ohm resistors, powered from VSYS.
- USB-C VBUS connects straight to VSYS with no diode. Feeding 5 V into the VSYS pin powers both USB ports, so USB-C works as a host port through an OTG adapter. It also means the USB-C port must never be plugged into a computer while the wall supply is connected.
- SWD is not brought out. Flashing: disconnect the wall supply, connect USB-C to a computer, and hold BOOT while resetting.
- Remove resistor R13 (a 1.5 k pull-up on the USB-A D+ line) before use. Waveshare's FAQ requires this for USB-A host mode with low-speed keyboards or hot-plugging, and many wired keyboards are low-speed.
- 2 MB flash, WS2812 on GP16, BOOT and RESET buttons, 33 x 17.5 mm.

### Output boards

An output needs only a full-speed USB device port, one UART that runs at 3 Mbaud with DMA, and a status LED. Any chip in [Output chip options](#output-chip-options) does this. Each output build has a small board file giving its UART, LED and USB pins.

Known-good reference: Waveshare RP2350-Zero.

| Function | GPIO | Notes |
| --- | --- | --- |
| Link TX / RX | GP0 / GP1 | Hardware uart0 |
| RGB LED | GP16 | On-board WS2812, per Waveshare's wiki; shows which computer is active |
| USB to computer | USB-C | Built-in USB in device mode; the computer powers the board |

The CH32V203 pin map is set once a dev board is chosen in phase 2.

iPhones from the 15 onward supply power to USB-C accessories, so output 3 runs from the iPhone directly.

### Output chip options

Prices are approximate, from memory, not quotes. "TinyUSB" means the chip family has a port in [TinyUSB](https://github.com/hathach/tinyusb), checked on 2026-12-20, so DeskHop's USB descriptor code carries over.

| Chip | Core | USB device | Approx. chip | Approx. dev board | TinyUSB | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| WCH CH32V203 | RISC-V, 144 MHz | Full speed | $0.30-0.50 | $2-3 | Yes | Leading candidate. Flash on chip; UART divides exactly to 3 Mbaud at 144 MHz; cheap boards widely available |
| WCH CH32X035 | RISC-V, 48 MHz | Full speed, no crystal needed | $0.20-0.30 | about $2 | Yes | Fewest parts on a custom board; 3 Mbaud = 48 MHz / 16 |
| RP2350 (RP2350-Zero; RP2354A on a custom board) | Cortex-M33, 150 MHz | Full speed | $1.00-1.50 | about $5 | Yes | Same SDK as the hub. RP2354A has 2 MB flash in the package but still needs a crystal and a core-regulator inductor |
| RP2040 (RP2040-Zero) | Cortex-M0+, 133 MHz | Full speed | about $0.80 plus flash chip | about $3 | Yes | Same SDK as the hub; gets most of the dev-board saving with no new toolchain |
| ST STM32C071 | Cortex-M0+, 48 MHz | Full speed, no crystal needed | $0.50-0.80 | about $10 (Nucleo) | Yes | Newer part; ST toolchain |
| Puya PY32F0 (USB variants) | Cortex-M0+ | Full speed | about $0.20 | few | Yes | Very cheap; thin documentation |

Not suitable: WCH CH552 (8051 core, no TinyUSB port), WCH CH32V003 (no USB hardware), CH9329 (fixed function, slow serial).

**Recommendation:** prototype one output on a CH32V203 dev board in phase 2, alongside an RP2350-Zero as the known-good reference. Pick the output chip before the custom PCB. The output code is kept portable (protocol code in plain C, a thin board layer per chip) so the choice stays cheap to change.

### Isolator wiring (one per link)

ADuM1201 shown; ISO7721 or CA-IS3721 work the same way with their own pin numbers. The hub sits on side 2, as board A does in DeskHop v1.1 (`schematics/DeskHop_v1.1.pdf`).

| Isolator pin | Hub side (side 2) | Isolator pin | Output side (side 1) |
| --- | --- | --- | --- |
| 8 VDD2 | Hub 3V3 | 1 VDD1 | Output 3V3 |
| 5 GND2 | Hub GND | 4 GND1 | Output GND |
| 7 VIA | Hub TX | 2 VOA | Output RX |
| 6 VOB | Hub RX | 3 VIB | Output TX |

Each side gets a 100 nF capacitor between VDD and GND, close to the chip. The two grounds must never touch: that gap is the isolation.

### RP2350 GPIO erratum

Early RP2350 chips (before the A4 stepping) have erratum E9, which makes weak pull-downs unreliable. DeskHop-N uses no pin straps or pull-down detection (DeskHop's board auto-detection is not carried over), so any RP2350 stock works.

## Link protocol

The full specification is [docs/protocol.md](protocol.md). It is the contract every output board meets, whatever its chip, and it includes the conformance test a new output must pass. In short:

- UART at 3 Mbaud (1 Mbaud as a fallback build option), 8N1, through an isolator.
- COBS framing with a CRC-16 per frame, so noise costs one frame and never desyncs the link.
- Hub to output: HID_REPORT, SET_ACTIVE, PING, and an optional ENTER_BOOTSEL. Output to hub: STATUS (a 100 ms heartbeat with USB state and keyboard LEDs) and ACK. Nothing else from a computer reaches the hub.
- Keyboard reports carry full state and are resent while keys are held. An output releases all keys if the hub goes quiet for 300 ms, and the hub marks an output offline after 300 ms without STATUS.
- An absolute mouse frame crosses in about 53 us, so the link adds nothing noticeable on top of USB's 1 ms polling.

The hub runs at 144 MHz. That divides exactly to 3 Mbaud on the hardware UARTs (divisor 3.0) and the PIO UARTs (8x oversampling at 24 MHz), and it is a multiple of 12 MHz, which the PIO-USB input port needs. Each output chip picks its own clock to meet the protocol's 2% baud tolerance.

## Layout model

Every monitor is a rectangle on one shared desk plane, and the hub moves the pointer across that plane. Whichever rectangle the pointer is in decides the computer. Partial edges, different monitor sizes and any number of computers need no special code, and border calibration goes away. This replaces the hand-written `do_screen_switch` approach from upstream PR #231.

### The layout file

`config/desk.h` is the only file edited for a desk. Example for the desk above; resolutions and scaling are placeholders to fill in.

```c
enum { OUT_A, OUT_B, OUT_C, NUM_OUTPUTS };

static const output_cfg_t outputs[NUM_OUTPUTS] = {
  [OUT_A] = { .name = "A", .os = OS_LINUX, .link = LINK_1, .color = 0x0040FF },
  [OUT_B] = { .name = "B", .os = OS_MACOS, .link = LINK_2, .color = 0x00FF40 },
  [OUT_C] = { .name = "C", .os = OS_IOS,   .link = LINK_3, .color = 0xFF8000 },
};

/* desk: where the screen sits on your desk (shared plane)
   os:   where it sits in that computer's own display settings (pixels)
   TODO: real resolutions and scaling; phone size on the desk plane */
static const screen_cfg_t screens[] = {
  { .output = OUT_B, .desk = {    0, 1080, 1920, 1080 }, .os = {    0, 0, 1920, 1080 } },
  { .output = OUT_B, .desk = { 1920, 1080, 1920, 1080 }, .os = { 1920, 0, 1920, 1080 } },
  { .output = OUT_B, .desk = { 3840, 1080, 1920, 1080 }, .os = { 3840, 0, 1920, 1080 } },
  { .output = OUT_A, .desk = { 1920,    0, 1920, 1080 }, .os = {    0, 0, 1920, 1080 } },
  { .output = OUT_C, .desk = { 5760, 1080,  600, 1080 }, .os = {    0, 0, 1206, 2622 } },
};

static const hotkey_cfg_t hotkeys[] = {
  { MOD_LCTRL,              KEY_CAPSLOCK, ACT_CYCLE_OUTPUT },
  { MOD_LCTRL | MOD_RSHIFT, KEY_1,        ACT_SELECT_OUTPUT(OUT_A) },
  { MOD_LCTRL | MOD_RSHIFT, KEY_2,        ACT_SELECT_OUTPUT(OUT_B) },
  { MOD_LCTRL | MOD_RSHIFT, KEY_3,        ACT_SELECT_OUTPUT(OUT_C) },
  { MOD_RCTRL,              KEY_K,        ACT_SWITCH_LOCK },
  { MOD_RCTRL,              KEY_L,        ACT_LOCK_ALL_COMPUTERS },
  { MOD_LCTRL | MOD_RSHIFT, KEY_G,        ACT_GAMING_MODE },
};

#define JUMP_THRESHOLD      0   /* desk units of push needed to cross to another computer */
#define BLOCK_CROSS_ON_DRAG 1   /* no crossing to another computer while a button is held */
```

Use pixels as desk units when every monitor has the same scaling. With mixed sizes or scaling (a phone beside monitors), millimetres measured on the desk give the most natural feel.

### Pointer movement, each mouse report

1. Scale the mouse movement by the configured speed and acceleration, giving a proposed point on the desk plane.
2. If that point is inside a screen whose computer is online, move there.
3. Otherwise try moving along one axis only: horizontal first, then vertical. The pointer slides along edges and never enters empty space.
4. Otherwise stay put.
5. If the new screen belongs to a different computer, cross only when no button is held and the push past the edge has reached JUMP_THRESHOLD. On crossing, release all keys on the old computer, park its cursor, and make the new computer active. The keyboard follows.
6. Send the pointer to its computer as an absolute position: map it from the screen's desk rectangle to its os rectangle, then scale to 0-32767 across that computer's whole desktop.

Screens connect only where their edges actually touch, so A is reachable only from B's middle monitor. A select-output hotkey puts the pointer back where it last was on that computer.

### Multiple monitors on one computer, by operating system

| OS | Behaviour | Status |
| --- | --- | --- |
| Linux (A) | Absolute position spans the whole desktop | Expected to work; single monitor anyway |
| macOS (B) | Uses DeskHop's edge-nudge workaround when moving between that Mac's monitors | Carried over from DeskHop; works on the current DeskHop for B today |
| iOS (C) | Treated as a normal absolute screen; no special-case code | Pending the [iOS pointer test](testing/ios-pointer.md) |
| Windows (not on this desk) | Absolute position reaches only the main monitor since update KB5003637; relative movement on other monitors, as DeskHop does | Not needed for this desk |

### Checking a layout before flashing

The layout code is plain C with no hardware calls, so it also builds for the PC. `make layout-check` then:

- rejects overlapping screens, unreachable screens, outputs with no link, and os rectangles that do not fit their computer's desktop;
- prints an ASCII map of the desk;
- runs scripted pointer paths, such as "right along the bottom row, then up into A", and prints where each one ends.

## Firmware structure

One repo builds two firmware targets: `hub` and `output`. They share the protocol and framing code, so they cannot drift apart. About half of DeskHop's code carries over, mainly the USB input parsing, all of it in the hub build.

### Two build targets

- `hub`: RP2350, pico-sdk 2.x. Built for a 2 MB flash layout so it fits both the Pico 2 and the RP2350-USB-A.
- `output`: small (USB descriptor, link, LED). One board layer per output chip (`output/boards/rp2350`, `output/boards/ch32v203`, ...). Outputs are flashed once; after that only the hub is reflashed.
- `common/` holds the protocol, framing (COBS, CRC) and USB descriptor definitions in plain C with no SDK calls, so every target and the host-side tests build them unchanged.
- Builds run in containers (Dagger), one image per chip family, so a second toolchain needs no local setup.
- Hub cores: core 0 runs the native USB host, input parsing, layout and routing. Core 1 runs the PIO-USB host task (as in DeskHop), the status screen, LEDs, screensaver and macros.
- Both targets run a watchdog that reboots a hung board.

### Repo layout (target)

```
deskhop-n/
  common/   protocol, framing (COBS, CRC), USB descriptor definitions: plain C, no SDK
  hub/      main, usb_host, input (HID parser, keyboard state), layout, router, hotkeys,
            screensaver, ui, link drivers (UART and PIO), scheduler
  output/   main, usb_device, led
    boards/ rp2350/, ch32v203/ (UART, LED and USB setup per chip)
  build/    Dagger pipelines, one container per chip family
  config/   desk.h (your desk), desk.example.h
  test/     host-side tests: layout, framing, HID parser against recorded device descriptors
  tools/    layout-check, conformance/ (output conformance test, see protocol.md)
  hw/       wiring notes and photos; a KiCad board later
  docs/     this design, protocol.md (link contract), hardware/bom.md, test procedures
```

### What carries over from DeskHop

| DeskHop source | In DeskHop-N |
| --- | --- |
| `hid_parser.c`, `hid_report.c` | `hub/input`, nearly unchanged |
| `usb.c` (host callbacks) | `hub/usb_host`, without the A/B role logic |
| `keyboard.c` (combining keyboards, hotkey matching) | `hub/input` and `hub/hotkeys`; the hotkey table moves to `desk.h` |
| `mouse.c` (acceleration, report extraction, macOS nudge) | `hub`; the switching logic is replaced by the layout model |
| `usb_descriptors.c` | `common` (descriptor definitions) and `output`, with full-rollover keyboard (ID 8) and a new product ID |
| `uart.c`, `setup.c` (DMA receive ring) | `hub` link drivers, generalised to any UART or PIO link; the output boards get their own small UART layer |
| `tasks.c` (scheduler, watchdog) | `hub` |
| `ramdisk.c`, `disk/`, `webconfig/`, `protocol.c` config API, flash settings, firmware copy, board auto-detection | Removed |

DeskHop is GPL-3.0, so DeskHop-N stays GPL-3.0 and keeps the original copyright headers on carried-over files.

## Build phases

The current DeskHop stays connected throughout. The prototype plugs into spare ports with a second keyboard and mouse until phase 5 passes.

1. **Toolchains and folder layout.** Containerised builds for the hub (pico-sdk 2.x) and the output (RP2350 and CH32V203), the new folder layout, and Debug Probe log output on the hub.
   - Exit: one command builds `hub.uf2` and an output file per chip; the hub boots on the Pico 2 and blinks its LED.
2. **One output over one link.** Output firmware with the fixed descriptor, on an RP2350-Zero and on a CH32V203 dev board. Write the [conformance test](protocol.md#conformance-test) script and run it against both. Then the hub sends scripted reports over link 1 through an isolator.
   - Exit: both output chips pass the conformance test, including the one-hour soak. A computer sees DeskHop-N through the hub and isolator, receives typed text and mouse moves, and wakes from sleep. Link latency is measured. The output chip is chosen.
3. **Hub input.** Both host ports: Bolt receiver on the native port, wired keyboard on the PIO-USB port. Port DeskHop's input parsing. Swap the two devices once to confirm each works on either port.
   - Exit: the Lift and keyboard work fully on one computer through the hub, including media keys, scrolling and keyboard LEDs.
4. **Three links.** Add link 2 (uart1) and link 3 (PIO UART), STATUS heartbeats, offline handling, hotkey switching and LED colours.
   - Exit: hotkeys switch between all three computers, and unplugging any one leaves the other two working.
5. **Layout model.** `desk.h`, layout-check with host tests, pointer movement and crossing, thresholds, and the macOS multi-monitor handling.
   - Exit: the real desk layout works end to end with no dead zones and no accidental crossings, including on the iPhone.
6. **Polish.** Screensaver on the hub, status screen, macros, move the hub to the RP2350-USB-A, enclosure, then the carrier PCB (see [Build options](#build-options-and-rough-costs)) once the wiring has settled.
   - Exit: it replaces the current DeskHop in daily use.

## Build options and rough costs

Three ways to build the finished unit for three computers. All prices are rough estimates from memory, not quotes. They exclude the USB cables to each computer, which every option needs. Shipping and import charges can be a large share of a small order and are not counted except where stated. The full parts list for the first two options is in [docs/hardware/bom.md](hardware/bom.md).

| | Hand-wired dev boards | Carrier PCB + dev boards | Fully custom assembled PCB |
| --- | --- | --- | --- |
| What it is | Hub dev board, output dev boards and SOIC-8 isolators wired on perfboard | A bare 2-layer PCB: dev boards plug or solder on, isolators solder straight on | Every chip soldered onto one board by JLCPCB |
| Parts | about $32-54 | about $26-48 | about $8-10 per board |
| Board and fabrication | perfboard, in the parts figure | about $16-30 for 5 bare PCBs with shipping, headers and an enclosure | about $115-150 for 5 assembled boards with shipping (about $25-30 each) |
| Cash out for one desk | **about $32-54** | **about $42-78** | **about $115-150**, leaving 4 spare boards |
| Size | about 100 x 70 mm board, a box around 110 x 80 x 25 mm | about 80 x 50 mm, a box around 90 x 60 x 25 mm | about 70 x 50 mm, a box around 75 x 55 x 15 mm |
| Design effort | none | a few hours: mostly connectors and traces | about 10-30 hours of schematic and layout, plus a realistic chance of a second revision |
| Build effort | several hours of point-to-point wiring | about an hour of soldering headers and isolators | none; it arrives assembled |
| Swapping an output chip | rewire | plug in a different dev board, if its footprint fits | new board revision |

Where the custom board's cost goes (rough):

- **Parts:** the hub section is about $3 (RP2350, flash, crystal, regulator, 2 USB-A sockets, ESD protection). Each output section is about $1.25 (CH32X035, CA-IS3721 isolator, regulator, USB-C, ESD protection, LED, button).
- **Assembly** is most of it: about $8 setup, plus about $3 for each unique "extended" part. With around 10 of those that is about $30, before shipping.

**Decision: the carrier PCB is the target build.** It costs about the same as hand-wiring, has no loose wires, fits a box about two-thirds the size, and keeps the dev boards swappable if a chip goes out of stock. The bench prototype in phases 2-4 is hand-wired with the same chips, so it proves the carrier's circuit.

A fully custom board is worth it only for a polished, pocket-sized unit, or for building 3 or more units for other people. It costs about $25-30 a unit in a run of 5, less at 10 or more.

### Custom PCB (only if wanted after phase 6)

One board in one enclosure: a hub section plus 4 output sections, with 3 populated for this desk. It is DeskHop v1.1's isolated-section idea repeated four times. All the computers are at one desk, so a single box with cables out is simplest. Firmware changes only by a board pin-map file per target.

- **Hub section:** an RP2350 (or RP2354A, with flash in the package), two USB-A input sockets on board, an SWD header, and a USB-C power input with a diode or load switch so it can never back-feed a computer. That fixes the RP2350-USB-A's weak spots.
- **Each output section:** its own ground island separated by a slot, a 2-channel isolator such as the CA-IS3721, the output chip, a regulator powered from that computer's USB-C, ESD protection on the USB lines as in DeskHop v1.1, and a BOOT button. The section's USB-C port is also its flashing port.
- **Output chip:** whichever passes phase 2. The CH32X035 needs the fewest parts (no crystal); the CH32V203 and RP2354A need a crystal, and the RP2354A also needs a core-regulator inductor. With roughly $1-1.50 of difference per section in chip and support parts, a 4-output board saves about $4-6.
- **Alternative layout:** a hub board plus small output "pods" on 4-wire cables (3V3, GND, TX, RX in the hub's ground domain, with the isolator on the pod). It scales by adding pods and lets each pod sit by its computer, at the cost of more connectors. It also copes better with parts shortages, because each pod can be redesigned on its own.

## Parts list

See [docs/hardware/bom.md](hardware/bom.md) for the full bill of materials: core parts, carrier-only and hand-wired-only parts, development tools, totals, and the carrier's connection list.

## Risks and open questions

The largest risk is the RP2350's native USB host with the Bolt receiver (keyboard, mouse and a vendor channel on one device). The PIO-USB port, which DeskHop has proven with many devices, covers it.

| Risk | Effect if it happens | Mitigation |
| --- | --- | --- |
| Native host mishandles the Bolt receiver | Missing buttons, dropped input or failed enumeration | Swap ports: Bolt receiver on PIO-USB, keyboard on native; tested in phase 3 |
| Both devices misbehave on the native port | Only one input works | USB hub on the PIO-USB port for both devices |
| An output chip becomes scarce or is discontinued | Cannot build more outputs | Port the output board layer to another chip from [Output chip options](#output-chip-options) and run the conformance test |
| CH32V203 USB or UART misbehaves in phase 2 | That chip is not usable as an output | RP2350-Zero or RP2040-Zero outputs; same output code with a different board layer |
| iPhone does not handle absolute pointer reports well | Cursor lands in the wrong place on C | Run the [iOS pointer test](testing/ios-pointer.md); fall back to relative mode with edge pinning, or hotkey-only switching for C |
| macOS edge-nudge workaround is unreliable across B's three monitors | Pointer sticks between B's monitors | Same behaviour as today's DeskHop; revisit in phase 5 |
| PIO UART errors at 3 Mbaud | Error counts rise on links 3 and 4 | Drop all links to 1 Mbaud |
| Descriptor needs a change after outputs are installed | Outputs need reflashing once | Generous, versioned descriptor (a major protocol version change); ENTER_BOOTSEL command as an emergency path |

**Open questions**

- [ ] Run the [iOS pointer test](testing/ios-pointer.md) with the current DeskHop and record the result.
- [ ] Each monitor's resolution and scaling, and the phone's size on the desk plane.
- [x] Where computer C sits: right of B's three monitors.
- [x] Operating systems: A Linux, B macOS, C iOS (iPhone 17 Pro).
- [x] Keyboard: wired, so the hub uses both input ports (no USB hub).
- [x] Repo: `AsocPro/deskhop-n`, public, seeded with upstream DeskHop history.

## Sources

- [DeskHop (upstream repository)](https://github.com/hrvach/deskhop)
- [Pico-PIO-USB](https://github.com/sekigon-gonnoc/Pico-PIO-USB)
- [Waveshare RP2350-Zero](https://www.waveshare.com/rp2350-zero.htm) and [its wiki](https://www.waveshare.com/wiki/RP2350-Zero)
- [Waveshare RP2350-USB-A](https://www.waveshare.com/rp2350-usb-a.htm), [its wiki](https://www.waveshare.com/wiki/RP2350-USB-A) and [schematic](https://files.waveshare.com/wiki/RP2350-USB-A/RP2350-USB-A.pdf)
- [Raspberry Pi: RP2350 A4 stepping and erratum E9](https://www.raspberrypi.com/news/rp2350-a4/)
- [Logitech Lift specifications (7.5 ms Bolt report rate)](https://www.webstaurantstore.com/documents/specsheets/logitech_lift_vertical_ergonomic_mouse_specs.pdf)
- [Logi Bolt white paper](https://Logitech.Com/content/dam/logitech/en/business/pdf/logi-bolt-white-paper.pdf)
