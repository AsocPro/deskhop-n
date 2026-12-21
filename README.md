# DeskHop-N

A keyboard and mouse switch for N computers: one dedicated hub board holds the keyboard, mouse, layout and hotkeys, and each computer gets its own small, isolated output board. Move the pointer off the edge of one screen and onto the next computer, as with [DeskHop](https://github.com/hrvach/deskhop), across three or more machines.

**Status: design phase. Nothing here is built yet.** The code in `src/` is still upstream DeskHop (two computers) and will be restructured following the design.

- [Design](docs/design.md): architecture, link protocol, layout model, pin maps, parts list, build phases.
- [iOS pointer test](docs/testing/ios-pointer.md): pending check for using an iPhone as one of the outputs.
- [Upstream DeskHop README](README.upstream.md): the original project's documentation.

## At a glance

- Hub: RP2350 (Pico 2 for development, Waveshare RP2350-USB-A planned as final) on its own power, with two USB host ports for the keyboard and mouse.
- Outputs: Waveshare RP2350-Zero, one per computer, each on a dedicated isolated serial link.
- One firmware image for every board; a strap pin picks hub or output. Only the hub is ever reflashed.
- The monitor layout is a compiled file (`config/desk.h`), not a runtime configurator.

## License

GPL-3.0, as upstream DeskHop. See [LICENSE](LICENSE). Based on DeskHop by Hrvoje Cavrak.
