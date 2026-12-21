# iOS pointer test (computer C, iPhone 17 Pro)

Status: not run yet. Until it is, the design treats the iPhone as a normal absolute-pointer screen with no special-case code.

This test uses the **current, production DeskHop**, not DeskHop-N. It needs no reflashing or config change: one output cable moves to the iPhone and back.

## What it decides

| Result | What DeskHop-N does for C |
| --- | --- |
| Absolute positioning works | Nothing special. C is a normal screen in `config/desk.h`. |
| Only relative movement works | Relative reports on C. The hub pins the cursor to the entry edge on crossing, then tracks an estimate. Crossing back may drift, so a hotkey stays available. |
| Pointer unusable | C becomes hotkey-only: keyboard and mouse go there by hotkey, with no edge crossing. |

## What you need

- A USB-C to micro-USB cable or adapter (the current DeskHop's Picos have micro-USB).
- About ten minutes.

## Steps

1. Unplug one DeskHop output's USB cable from its computer and plug it into the iPhone.
2. If no cursor appears when that output is active, turn on Settings > Accessibility > Touch > AssistiveTouch. iPhones only show a mouse pointer through AssistiveTouch.
3. **Absolute check.** Switch to the iPhone from the other computer by moving the mouse across the edge.
   - Absolute: the cursor appears at the edge you crossed from, at a height matching where you left the other screen.
   - Relative: the cursor reappears wherever it was last on the iPhone.
4. **Repeatability check.** Move fast to one spot, then slowly back to the same physical mouse position. Repeat a few times.
   - Absolute: the cursor returns to the same place every time.
   - Relative: it drifts depending on speed.
5. **Rotation check.** Rotate the phone to landscape and repeat step 4. Note whether positions still map correctly or appear rotated or squashed.
6. **Keyboard check.** Type in Notes, toggle Caps Lock and watch its LED, and press a media key (volume up or down).
7. Plug the cable back into its computer.

## Record the result here

- Date run:
- iOS version:
- AssistiveTouch needed (yes/no):
- Step 3 (absolute or relative):
- Step 4 (repeatable or drifting):
- Step 5 (rotation behaviour):
- Step 6 (typing, Caps Lock LED, media keys):
- Notes:

Then update the iOS rows in `docs/design.md` (the OS table and the risks table).
