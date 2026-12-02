# Touch controls

MaskPad keeps the engine's keyboard, pointer, and SDL game-controller paths.
The UIKit overlay adds a touch path by emitting the same semantic bindings
used by 2S2H.

| Touch target | Engine binding | Meaning |
|---|---|---|
| Stick | W/A/S/D | N64 analog movement |
| A | X | A action |
| B | C | B action |
| L | E | L trigger |
| Z | Z | Z trigger; hold to latch in customizable mode |
| R | R | R trigger |
| Start | Space | Start |
| D-pad | T/F/G/H | N64 D-pad |
| C buttons | Arrow keys | N64 C directions |
| `•••` | Escape | 2S2H menu |

Short taps remain pressed for at least 50 ms so 2S2H observes both the press
and release even when UIKit receives them within one engine frame. Opening the
menu, entering the editor, disabling controls, rebuilding the overlay, or
backgrounding the app releases every held input.

The maintained mapping was verified twice: the ROM-free suite checks every
UIKit-to-SDL transition, and the user-data-gated gameplay suite observes the
real 2S2H N64 input state for the D-pad, C buttons, L, R, and Z latch on both
representative iPhone and iPad Simulators.

## Controllers and auto-hide

**Auto-hide Touch Controls with Controller** (on unless you saved another
choice) hides the gameplay controls while a controller with a stick, face
buttons and Start is assigned to player 1, and restores them when it leaves.
While the controls are hidden, **Show Touch Controls** brings them back at once,
even with a controller connected, and turns auto-hide off until you turn it on
again.

MaskPad keeps 2S2H/libultraship's SDL2 controller manager and per-port mapping
model. It reconciles SDL instance IDs and handles at startup, controller
add/remove/remap events, foreground resume, and a bounded active check. Valid
controllers keep their port. Stale handles are closed and cannot be polled.
The sole returning controller reclaims port 1, and additional controllers take
the next free port without moving port 1. The deterministic regression covers
missed removal with held button/axis state and foreground recovery. Physical
Bluetooth, wired, natural-sleep, full-mapping, and two-controller acceptance
remain hardware gates.

## Custom layout

Open `•••`, then **Settings → Controls → Customize Touch Layout**.

- Tap a control to select it.
- Drag it to move it.
- Use **Size** for 70–150% scaling.
- Use **Hide/Show** for optional controls.
- **Reset** restores the current device-class default.
- **Done** saves normalized positions and sizes.

The stick cannot be hidden. The persistent `•••` menu affordance is outside
the editable layout. Layouts are stored separately under the MaskPad phone
and tablet namespaces, and every control is clamped to the safe area.

The **Legacy Fixed Touch Controls** option keeps the fixed UIKit presentation
and disables customization, Z latching, and native HUD artwork alignment.

Enable **Touch Control Transparency** to reveal a persisted 25%–100% opacity
slider. Opacity changes only presentation: control frames, gesture recognizers,
bindings, and saved layouts remain unchanged. The layout editor temporarily
shows visible controls at full opacity.

## Controller gyro aiming

The controller's motion sensor and Majora's Mask's first-person gyro behavior
are configured separately:

1. Open **Settings → Controls → Gyro** and add the controller's motion sensor.
2. Enable **Enhancements → Camera → First Person → Gyro Aiming**.

The second option is the gameplay gate
`gEnhancements.Camera.FirstPerson.GyroEnabled`; adding a gyro mapping does not
silently change that preference. The mapping UI previews SDL gyro motion before
gameplay consumes it. Actual wired DualShock 4 sensor input still requires a
physical iPad/controller test.

## Native HUD behavior

During gameplay the transparent A/B/C touch targets remain interactive while
Majora's Mask draws its own button backgrounds, item icons, ammo, and action
label at their customized centers. UIKit artwork returns in menus, the layout
editor, and non-gameplay states.
