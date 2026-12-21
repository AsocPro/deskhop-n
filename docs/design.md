# DeskHop-N design: hub and outputs

Status: design agreed, nothing built yet. Last updated 2026-12-20.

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

Each link carries small framed messages at 3 Mbaud: finished USB reports from hub to output, and a status heartbeat back. A mouse report crosses in about 53 us, so the link adds nothing noticeable on top of USB's own 1 ms polling.

### Physical layer

- UART, 8 data bits, no parity, 1 stop bit, 3,000,000 baud, no flow control.
- All boards run at 144 MHz. That divides exactly to 3 Mbaud on the hardware UARTs (divisor 3.0) and the PIO UARTs (8x oversampling at 24 MHz), and it is a multiple of 12 MHz, which the PIO-USB input port needs.
- If a link shows errors, drop every board to 1 Mbaud in the config. Latency stays under 0.2 ms.
- Receive uses a DMA ring buffer per link, as DeskHop does today, generalised to any UART or PIO state machine.

### Framing

A frame is COBS-encoded and ends with a single 0x00 byte, so a receiver can always find the next frame after noise. Decoded, a frame is:

| Byte(s) | Field | Notes |
| --- | --- | --- |
| 0 | type | Message type, tables below |
| 1 | seq | Per-link counter; used to acknowledge reliable messages |
| 2 to n-3 | payload | 0 to 60 bytes |
| last 2 | crc | CRC-16/CCITT-FALSE (poly 0x1021, init 0xFFFF) over type, seq and payload |

A frame with a bad CRC, a bad length or an unknown type is dropped and counted. This replaces DeskHop's fixed 12-byte packets and 1-byte XOR checksum.

### Messages, hub to output

| Type | Name | Payload | Delivery | What the output does |
| --- | --- | --- | --- | --- |
| 0x01 | HID_REPORT | interface, report ID, report bytes | Latest state, not acknowledged | Sends it to the computer unchanged |
| 0x02 | SET_ACTIVE | active flag, RGB colour, LED pattern | Acknowledged | Sets its LED |
| 0x03 | PING | hub uptime in ms (4 bytes) | Not acknowledged | Replies with STATUS |
| 0x7E | ENTER_BOOTSEL | 8-byte magic value | Acknowledged | Reboots into USB flashing mode, only if compiled in |

### Messages, output to hub

| Type | Name | Payload | When |
| --- | --- | --- | --- |
| 0x81 | STATUS | protocol version, firmware version, USB state, host protocol (boot or report), keyboard LED bits, error count | On any change, and every 100 ms as the heartbeat |
| 0x82 | ACK | the seq being acknowledged | After each acknowledged message |

The hub accepts only these two types from an output, each at its fixed length.

### Reliability

- Keyboard and absolute mouse reports carry full state (every held key; pointer position and buttons), so a lost frame is corrected by the next one.
- To cover a lost key release, the hub resends the current keyboard report 20 ms after each change and every 50 ms while any key is held.
- Relative mouse reports (gaming mode) are deltas: a lost one costs a few pixels. Errors are counted and shown in the hub's status.
- Acknowledged messages are retried every 10 ms, up to 5 times. The output ignores a repeated seq.
- An output with no STATUS for 300 ms is marked offline. Its screens act as walls and its hotkey does nothing until it returns, so the rest of the desk keeps working.

### What the output firmware does

1. Enumerates with a fixed USB descriptor: keyboard (boot-capable, report ID 1), absolute mouse (2), media keys (3), system keys (4), relative mouse (5), vendor channel (6, reserved), full-rollover keyboard (8). IDs 1 to 6 match DeskHop's.
2. Uses its own USB product ID and name (DeskHop-N), so it can sit on the same computers as the current DeskHop during testing.
3. Sends each HID_REPORT to the computer. If the computer has switched the keyboard to boot protocol, converts keyboard reports to the 8-byte boot form and drops the rest, as DeskHop does.
4. Wakes a suspended computer when a report arrives.
5. Reports keyboard LED changes and USB state in STATUS.

The descriptor is the one thing that would force reflashing outputs, so it is defined generously up front and versioned. The hub shows a warning if an output's protocol version does not match.

### Latency and bandwidth

| Step | Time |
| --- | --- |
| Absolute mouse frame on the wire (16 bytes incl. framing) | 53 us |
| Hub and output processing | about 20 to 50 us (to measure in phase 2) |
| USB polling by the computer (1 ms interval) | 0 to 1 ms, as with any 1000 Hz mouse |

A 1000 Hz mouse uses about 16 KB/s, 5% of one link. Only the active computer's link carries input.

### Trust model

The hub is the only trusted board. A computer can talk only to its own output, over USB. The output passes nothing from the computer to the hub except keyboard LED bits and USB state, so a compromised computer cannot type into the others or reach the hub. Commands such as ENTER_BOOTSEL flow only from hub to output. DeskHop's link was symmetric, which is why it needed its UART hardening.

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
  tools/    layout-check
  hw/       wiring notes and photos; a KiCad board later
  docs/     this design, test procedures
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
2. **One output over one link.** Output firmware with the fixed descriptor, on an RP2350-Zero and on a CH32V203 dev board; the hub sends scripted reports over link 1 through an isolator.
   - Exit: a computer sees DeskHop-N from both output chips, receives typed text and mouse moves, and wakes from sleep. A one-hour soak shows zero CRC errors. Link latency is measured. The output chip is chosen.
3. **Hub input.** Both host ports: Bolt receiver on the native port, wired keyboard on the PIO-USB port. Port DeskHop's input parsing. Swap the two devices once to confirm each works on either port.
   - Exit: the Lift and keyboard work fully on one computer through the hub, including media keys, scrolling and keyboard LEDs.
4. **Three links.** Add link 2 (uart1) and link 3 (PIO UART), STATUS heartbeats, offline handling, hotkey switching and LED colours.
   - Exit: hotkeys switch between all three computers, and unplugging any one leaves the other two working.
5. **Layout model.** `desk.h`, layout-check with host tests, pointer movement and crossing, thresholds, and the macOS multi-monitor handling.
   - Exit: the real desk layout works end to end with no dead zones and no accidental crossings, including on the iPhone.
6. **Polish.** Screensaver on the hub, status screen, macros, move the hub to the RP2350-USB-A, enclosure, then the custom PCB below once the wiring has settled.
   - Exit: it replaces the current DeskHop in daily use.

## Custom PCB (later, after phase 5)

One board in one enclosure: a hub section plus 4 output sections, with 3 populated for this desk. It is DeskHop v1.1's isolated-section idea repeated four times. All the computers are at one desk, so a single box with cables out is simplest. Firmware changes only by a board pin-map file per target.

- **Hub section:** an RP2350 (or RP2354A, with flash in the package), two USB-A input sockets on board, an SWD header, and a USB-C power input with a diode or load switch so it can never back-feed a computer. That fixes the RP2350-USB-A's weak spots.
- **Each output section:** its own ground island separated by a slot, a 2-channel isolator such as the CA-IS3721, the output chip, a regulator powered from that computer's USB-C, ESD protection on the USB lines as in DeskHop v1.1, and a BOOT button. The section's USB-C port is also its flashing port.
- **Output chip:** whichever passes phase 2. The CH32X035 needs the fewest parts (no crystal); the CH32V203 and RP2354A need a crystal, and the RP2354A also needs a core-regulator inductor. With roughly $1-1.50 of difference per section in chip and support parts, a 4-output board saves about $4-6.
- **Assembly:** JLCPCB assembly with common LCSC parts. Rough guess: $20-40 per assembled board in a run of 5, on a board around 70 x 50 mm.
- **Alternative layout:** a hub board plus small output "pods" on 4-wire cables (3V3, GND, TX, RX in the hub's ground domain, with the isolator on the pod). It scales by adding pods and lets each pod sit by its computer, at the cost of more connectors.

## Parts list

About $85-130 with spares, the debug probe and the status screen, or about $50-70 for the bare three-computer build. Prices are approximate single-unit figures from memory, not quotes.

| Part | Qty | Approx. each (USD) | Purpose |
| --- | --- | --- | --- |
| Raspberry Pi Pico 2 (Pico 2 H has headers fitted) | 2 (1 spare) | $5-7 | Development hub |
| [Waveshare RP2350-USB-A](https://www.waveshare.com/rp2350-usb-a.htm) | 1 | about $6 | Planned final hub; remove R13 before use |
| [Waveshare RP2350-Zero](https://www.waveshare.com/rp2350-zero.htm) | 1 | about $5 | Known-good reference output |
| CH32V203 dev board (pick one with USB-C and the UART pins broken out) | 4 (1 spare) | $2-3 | Outputs, if the CH32V203 passes phase 2 |
| 2-channel isolator: ADuM1201, ISO7721 or CA-IS3721, as a breakout module or SOIC-8 on an adapter board | 4 | $2-8 | One per link |
| Raspberry Pi Debug Probe | 1 | about $12 | Flashing and logs for every board without replugging |
| Micro-USB OTG adapter (micro-B plug to USB-A socket) | 1 | $2-4 | Pico 2's native USB input port |
| USB-C OTG adapter (USB-C plug to USB-A socket) | 1 | $2-4 | RP2350-USB-A's native USB input port |
| 5 V 2 A USB power supply and a USB-C breakout wired to VBUS (Pico 2) or VSYS (RP2350-USB-A) and GND | 1 | $5-10 | Hub power |
| USB-A socket breakout and two 27 ohm resistors | 1 | about $2 | Pico 2's PIO-USB input port on GP12/13 |
| 0.96 in or 1.3 in I2C OLED (SSD1306 or SH1106) | 1 | $3-5 | Status screen, phase 6 |
| USB-C cables to the computers (C to C for the iPhone) | 3 | $3-5 | Outputs to computers |
| Perfboard, pin headers, 100 nF capacitors, hookup wire | 1 lot | about $10 | Assembly |

Isolator breakout pinouts vary between sellers. Match each one to the isolator wiring table before soldering.

## Risks and open questions

The largest risk is the RP2350's native USB host with the Bolt receiver (keyboard, mouse and a vendor channel on one device). The PIO-USB port, which DeskHop has proven with many devices, covers it.

| Risk | Effect if it happens | Mitigation |
| --- | --- | --- |
| Native host mishandles the Bolt receiver | Missing buttons, dropped input or failed enumeration | Swap ports: Bolt receiver on PIO-USB, keyboard on native; tested in phase 3 |
| Both devices misbehave on the native port | Only one input works | USB hub on the PIO-USB port for both devices |
| CH32V203 USB or UART misbehaves in phase 2 | That chip is not usable as an output | RP2350-Zero or RP2040-Zero outputs; same output code with a different board layer |
| iPhone does not handle absolute pointer reports well | Cursor lands in the wrong place on C | Run the [iOS pointer test](testing/ios-pointer.md); fall back to relative mode with edge pinning, or hotkey-only switching for C |
| macOS edge-nudge workaround is unreliable across B's three monitors | Pointer sticks between B's monitors | Same behaviour as today's DeskHop; revisit in phase 5 |
| PIO UART errors at 3 Mbaud | Error counts rise on links 3 and 4 | Drop all links to 1 Mbaud |
| Descriptor needs a change after outputs are installed | Outputs need reflashing once | Generous, versioned descriptor; ENTER_BOOTSEL command as an emergency path |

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
