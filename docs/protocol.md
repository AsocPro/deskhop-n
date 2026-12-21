# DeskHop-N link protocol

Version 0.1 (draft). Last updated 2026-12-21.

This is the contract between the hub and an output board. Any board that meets it, on any chip, works as an output, and different chips can be mixed on one desk. Phase 2 may still change details; from version 1.0 on, the rules in [Versioning](#versioning) apply.

Multi-byte fields are little-endian unless stated otherwise.

## Physical layer

- UART, 8 data bits, no parity, 1 stop bit, no flow control.
- 3,000,000 baud. The actual rate on both ends must be within 2% of that.
- A build option drops every board to 1,000,000 baud if a link shows errors. A conforming output supports both.
- Logic levels are 3.3 V. Every link crosses a digital isolator, so the hub and the output share no ground.
- An output must receive back-to-back frames at full line rate without losing bytes: DMA into a ring buffer, or an interrupt-driven FIFO of at least 256 bytes.

## Framing

A frame is COBS-encoded and ends with one 0x00 byte, so a receiver can always find the next frame after noise or a partial frame. Decoded, a frame is:

| Byte(s) | Field | Notes |
| --- | --- | --- |
| 0 | type | Message type, tables below |
| 1 | seq | Sender's per-link counter, incremented on every frame it sends |
| 2 to n-3 | payload | 0 to 60 bytes; each type has a fixed length |
| last 2 | crc | CRC-16/CCITT-FALSE (poly 0x1021, init 0xFFFF, no reflection, no final XOR) over type, seq and payload; low byte first |

- CRC test vector: the ASCII bytes `123456789` give 0x29B1.
- The largest decoded frame is 64 bytes; encoded, at most 66 bytes plus the delimiter.
- The receiver drops a frame with a bad CRC, a payload length that does not match its type, or an unknown type, and counts it as an error. It never acts on part of a frame.

## Messages, hub to output

| Type | Name | Payload | Length | Delivery |
| --- | --- | --- | --- | --- |
| 0x01 | HID_REPORT | report ID, then the report bytes | 1 + report length | Latest state, not acknowledged |
| 0x02 | SET_ACTIVE | flags, R, G, B, pattern | 5 | Acknowledged |
| 0x03 | PING | hub uptime in ms (uint32) | 4 | Not acknowledged |
| 0x7E | ENTER_BOOTSEL | magic: ASCII `DHNBOOT!` | 8 | Acknowledged |

**HID_REPORT.** The report ID selects the report; the output knows which USB interface carries it. The payload length must match the table in [USB device](#usb-device).

**SET_ACTIVE.**

| Byte | Field |
| --- | --- |
| 0 | flags: bit 0 = this output is the active computer |
| 1-3 | LED colour, R, G, B |
| 4 | LED pattern: 0 off, 1 solid, 2 slow blink, 3 fast blink |

**PING.** The hub sends a PING on every link at least every 100 ms when it has nothing else to send. The output replies with STATUS.

**ENTER_BOOTSEL.** The output reboots into its USB flashing mode only if the magic matches and the feature was compiled in. Otherwise it ignores the message but still acknowledges it.

## Messages, output to hub

| Type | Name | Payload | Length | When |
| --- | --- | --- | --- | --- |
| 0x81 | STATUS | see below | 12 | On any change, after each PING, and at least every 100 ms |
| 0x82 | ACK | the seq being acknowledged | 1 | After each acknowledged message |

**STATUS.**

| Byte(s) | Field |
| --- | --- |
| 0 | protocol major version |
| 1 | protocol minor version |
| 2-3 | output firmware version (uint16) |
| 4 | chip: 1 RP2350, 2 RP2040, 3 CH32V203, 4 CH32X035; others assigned as ports are added |
| 5 | USB state: 0 not connected, 1 connected but not configured, 2 configured, 3 suspended |
| 6 | host protocol: bit 0 = the computer put the keyboard into boot protocol |
| 7 | keyboard LED bits from the computer, as in the HID LED report (bit 0 Num Lock, 1 Caps Lock, 2 Scroll Lock) |
| 8-9 | receive errors since boot (uint16, stops at 0xFFFF) |
| 10-11 | reports dropped because the USB endpoint was busy (uint16, stops at 0xFFFF) |

The hub accepts only these two types from an output, each at its fixed length. Nothing else from a computer reaches the hub.

## Reliability

- **Acknowledged messages:** the hub retries every 10 ms, up to 5 times, with the same seq. The output acknowledges every copy but acts only on the first: it ignores an acknowledged message whose seq equals the last one it acted on.
- **Keyboard and absolute mouse** reports carry full state, so the next report corrects a lost one. To cover a lost key release, the hub resends the current keyboard report 20 ms after each change and every 50 ms while any key is held.
- **Relative mouse** reports carry movement deltas. If the USB endpoint is busy, the output adds new deltas to the pending report instead of dropping them.
- **Other reports:** if the USB endpoint is busy, the output keeps only the latest report for each report ID.
- **Hub goes quiet:** an output that receives no valid frame for 300 ms sends an all-released keyboard report and a no-buttons mouse report, then shows LED pattern 3 in red. This stops stuck keys when the hub resets or a cable comes loose.
- **Output goes quiet:** the hub marks an output offline after 300 ms with no STATUS.

## USB device

Every output enumerates with the same descriptor, defined once in `common/`, so a computer cannot tell which chip an output uses.

- Product name "DeskHop-N" with its own product ID, so it can sit on the same computer as the current DeskHop.
- Full speed, 1 ms polling interval on every input endpoint.
- Remote wakeup: when a report arrives while the computer is suspended, the output wakes it.
- If the computer selects boot protocol for the keyboard, the output converts report ID 1 to the 8-byte boot form and drops other report IDs, as DeskHop does.

Report IDs and lengths (draft; phase 2 fixes the descriptor bytes):

| ID | Report | Length (bytes) | Layout |
| --- | --- | --- | --- |
| 1 | Keyboard, boot-capable | 8 | modifiers, reserved, 6 key codes |
| 2 | Absolute mouse | 7 | buttons, X (0-32767), Y (0-32767), wheel, pan |
| 3 | Media keys (consumer control) | 2 | one 16-bit usage |
| 4 | System keys (power, sleep, wake) | 1 | one usage |
| 5 | Relative mouse | 7 | buttons, X (int16), Y (int16), wheel, pan |
| 6 | Vendor channel | reserved | not used in version 0.1 |
| 8 | Full-rollover keyboard | 16 | modifiers, then a 15-byte bitmap of key codes 0x00-0x77 |

IDs 1 to 6 keep DeskHop's numbering.

## Versioning

- STATUS carries the protocol version.
- **Major version:** changes that break compatibility. The hub routes nothing to an output with a different major version, shows a warning, and treats it as offline.
- **Minor version:** additions only. A new hub-to-output message type is sent only to outputs that report that minor version or later. A new STATUS field goes at the end, with the length change tied to the minor version.
- Changing the USB descriptor is a major version change, because it means reflashing every output.

## Trust model

The hub is the only trusted board. A computer talks only to its own output, over USB. The output passes nothing from the computer to the hub except the STATUS fields above, so a compromised computer cannot type into the others or reach the hub. Commands such as ENTER_BOOTSEL flow only from hub to output. DeskHop's link was symmetric, which is why it needed its UART hardening.

## Timing budget

| Step | Time |
| --- | --- |
| Absolute mouse frame on the wire (about 16 bytes with framing) | about 53 us |
| Output: from the frame's last byte to the report queued for USB | at most 100 us |
| USB polling by the computer (1 ms interval) | 0 to 1 ms, as with any 1000 Hz mouse |

A 1000 Hz mouse uses about 16 KB/s, about 5% of one link.

## Conformance test

An output port (a new chip or board) is done when it passes this test on the bench. It runs on one Linux PC with no hub:

- A USB-serial adapter that can run at 3 Mbaud (FT232R, FT232H or CP2102N; not CH340) plays the hub, wired straight to the output's link pins. No isolator is needed, because both ends share the PC's ground.
- The output's own USB port goes to the same PC.
- A script in `tools/conformance/` (Python: pyserial for the link, hidraw and pyusb for the USB side) sends frames, reads what arrives over USB, and prints a pass or fail line per check.

| # | Check | Pass when |
| --- | --- | --- |
| 1 | Enumeration | Product ID, name and report descriptor match the reference bytes in `common/` exactly |
| 2 | Heartbeat | STATUS arrives every 100 ms (plus or minus 20 ms) with valid fields and the expected protocol version |
| 3 | PING | STATUS arrives within 5 ms of each PING |
| 4 | Reports | Every report ID reaches hidraw byte for byte; the median time from frame to hidraw is recorded |
| 5 | Boot protocol | After SET_PROTOCOL(boot), keyboard reports arrive in 8-byte boot form and other IDs are dropped |
| 6 | Keyboard LEDs | An LED report written by the PC shows up in STATUS within 20 ms |
| 7 | Bad frames | Bad CRC, wrong length, unknown type, truncated frames, random bytes and a missing delimiter: nothing reaches USB, the error count rises, and the next good frame works |
| 8 | Acknowledgement | SET_ACTIVE is acknowledged with its seq; a repeated seq is acknowledged again but not acted on twice |
| 9 | Burst | 1,000 back-to-back HID_REPORT frames at line rate arrive with none lost from the link (busy-endpoint drops are reported in STATUS) |
| 10 | Hub silence | With a key held, stopping all frames produces an all-released report between 300 and 400 ms later |
| 11 | ENTER_BOOTSEL | The wrong magic is ignored; the right magic reboots into flashing mode only in builds with the feature |
| 12 | Wake (manual) | With the PC suspended, a report wakes it |
| 13 | Soak | One hour of mixed traffic at 1000 reports per second: zero errors, zero lost frames |

Run it again at 1,000,000 baud. The same script checks the hub side in reverse later: the adapter plays an output, and the script checks the hub's PING timing, retries and offline handling.
