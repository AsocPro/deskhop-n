# DeskHop-N: notes for agents

- Read `docs/design.md` before changing anything. It holds the agreed architecture, layout model and build phases.
- `docs/protocol.md` is the hub-to-output contract. Hub and output code must match it. Any change to the protocol updates that file in the same commit and follows its versioning rules; a USB descriptor change is a major version change. A new output port must pass the conformance test in that file.
- `docs/hardware/bom.md` is the parts list. Keep it in step with pin maps and build options in the design.
- The project is in the design phase. `src/` is still unmodified upstream DeskHop (two boards, A/B roles) until phase 1 restructures it into `common/`, `hub/` and `output/`.
- Remotes: `origin` is AsocPro/deskhop-n; `upstream` is hrvach/deskhop. Upstream changes are copied in by hand where useful (mainly HID parser fixes); they are not merged.
- The user's production DeskHop must keep working. Never flash or reconfigure it; DeskHop-N is tested on separate hardware plugged into spare ports.
- iOS (computer C) is treated as a normal absolute-pointer screen. Do not add iOS special-case code unless `docs/testing/ios-pointer.md` records a result that calls for it.
- Configuration is compiled in (`config/desk.h`). Do not add runtime configuration, flash-stored settings or a web configurator.
- Keep GPL-3.0 and the original copyright headers on files carried over from DeskHop.
