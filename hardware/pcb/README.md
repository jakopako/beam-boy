# Beam Boy PCB specification

> **Status: first boards (v0.1) ordered, nothing built or tested yet.** KiCad's
> electrical and design rule checks (ERC and DRC) report no errors. The outlines
> were checked against the 3D model of the v1 case and with a 1:1 paper print. Some
> points still have to be checked on real parts (see [Open points](#open-points)).

Two boards replace the hand wiring inside the existing case:

- **Main board** (79 × 42.4 mm): Feather, stick, resistors, capacitor and
  plugs for everything else.
- **Button board** (about 32 × 40 mm): the A/B contacts, on the raised platform
  where the salvaged controller board sits now.

![Layout seen from above](layout.png)

| File | Contents |
|---|---|
| `main-board/`, `button-board/` | KiCad 10 projects. Open the `.kicad_pro` file; the PDFs in each folder show the schematic and the layout without KiCad. The layout PDFs are at 1:1 |
| `BeamBoy.kicad_sym`, `BeamBoy.pretty/` | Our own symbols and footprints: Feather, stick, button contact, lying capacitor |
| `main-board.dxf`, `button-board.dxf` | Outline and screw holes in mm. For checking against the case model |
| `layout.png` | Placement of all parts |

All positions below are in the coordinates of the case model, in mm: X to the
right, Y towards the tube, Z up from the outside bottom of the case.

## Connections

Feather pin order, from the USB end (checked against Adafruit's board file and
the silkscreen):

- Left edge, X 52.41, first pin at Y 18.51: `BAT EN USB 13 12 11 10 9 6 5 SCL SDA`
- Right edge, X 72.73, first pin at Y 8.35: `RST 3V 3V GND A0 A1 A2 A3 A4 A5 SCK MO MI RX TX DB`

Pin pitch is 2.54 mm. All holes sit on this grid.

| Net | Connects |
|---|---|
| `VBAT` | Feather `BAT`, J2 pin 1 |
| `VSW` (switched) | J2 pin 2, Feather `EN`, J1 pin 1, C1 + |
| `GND` | Feather `GND`, J1 pin 3, J2 pin 3, J3 pin 2, C1 −, R3, stick GND and housing, one side of the stick push switch |
| `3V3` | Feather `3V`, stick supply (the module's "+5V" pin) |
| `USB` | Feather `USB`, R2 |
| `USB_SENSE` | R2, R3, Feather `12` |
| `LED_MCU` | Feather `5`, R1 |
| `LED_DATA` | R1, J1 pin 2 |
| `BTN_A` | Feather `6`, J3 pin 1 |
| `BTN_B` | Feather `9`, J3 pin 3 |
| `STICK_X` | stick VRX, Feather `A5` |
| `STICK_Y` | stick VRY, Feather `10` |
| `STICK_SW` | other side of the stick push switch, Feather `A3` |

On the button board, J4 has the same pin order as J3, and each contact connects
its button to `GND`.

The buttons and the stick switch use the ESP32's internal pull-ups, so they need
no resistors. The switch wiring is explained in
[`docs/phase-8-power.md`](../../docs/phase-8-power.md#power-switch).

## Parts

| Ref | Part | Notes |
|---|---|---|
| U1 | [Adafruit Feather ESP32-S3](https://www.adafruit.com/product/5323), 8 MB, no PSRAM (product 5323) | **Without headers fitted**, see [Mounting](#mounting-the-feather) |
| JS1 | Bare 2-axis stick with push switch, from the [Adafruit 512](https://www.adafruit.com/product/512) kit | See [The stick](#the-stick) |
| R1 | 330 Ω, ¼ W with wire leads | LED data |
| R2 | 10 kΩ, ¼ W with wire leads, 1% | USB sense, upper leg |
| R3 | 15 kΩ, ¼ W with wire leads, 1% | USB sense, lower leg |
| C1 | 470 µF, 10 V or 16 V, 8 × 11.5 mm, 3.5 mm lead spacing | Lying flat. There is room for up to 8.5 × 12.5 mm |
| J1 | JST PH, 3-pin, side entry (`S3B-PH-K-S`) | Tube: `VSW`, data, `GND` |
| J2 | Same as J1 | Switch: `VBAT`, `VSW` (middle terminal), `GND` |
| J3, J4 | Same as J1 | Buttons: A, `GND`, B |
| SW2, SW3 | Contacts for button A and B | Bare copper on the button board, nothing to fit |
| SW1 | SPDT slide switch, break-before-make, 19.7 mm long ([similar](https://www.ebay.com/itm/204864400188)) | Stays screwed to the case wall. See [Power switch current](#power-switch-current) |
| BT1 | Protected LiPo 504050 (5 × 40 × 50 mm, 1500 mAh) | Plugs into the Feather |

The resistors lie flat, with a body of up to 6.3 × 2.5 mm and the leads bent
7.62 mm apart. Their values are printed on the board underneath them.

### Plugs and cables

All four plugs are the same type, with a pin pitch of 2.0 mm and leads that go
through the board. `TUBE`, `SWITCH` and `BUTTONS` are printed next to the sockets
on the main board, and every pin is labelled.

Two ready-made cables with a 3-pin PH plug on both ends are enough: use one whole
for the buttons, and cut the other in half for the tube and the switch.

**Check the order of the wires before plugging the tube in.** It differs between
sellers, and a reversed cable swaps the tube's power and ground. On the button
cable it only swaps A and B; on the switch cable, on and off.

The pin order is chosen so that a correctly wired cable in the wrong socket should
do no damage: no mix-up reverses the tube's power or connects the battery
straight to `GND`. The closest case is the button cable in the switch socket:
pressing A and B together then connects the battery to `GND` through both rubber
contacts, whose resistance should keep the current small. This was worked out from
the schematic, not tested. Keep the order if the board is ever changed.

Plug in the switch and button cables before screwing the boards down: with the
boards in place, there is not enough room to push the plugs in from the side.

## The stick

The stick is soldered straight onto the main board, which sits at the same
height as the current module's board. The Adafruit 512 kit contains the stick
unsoldered, a cap and a small breakout board that is not needed here.

Pin positions in mm from the stick's centre, which is at (22.01, 19.84):

| Pins | Current module (3D model) | [Adafruit's board file](https://github.com/adafruit/2-axis-joystick-breakout-board-with-mounting-holes) |
|---|---|---|
| Potentiometer on the left | X −10.1, Y −2.4 / 0 / 2.4 | X −10.16, Y −2.54 / 0 / 2.54 |
| Potentiometer towards the USB side | X −2.4 / 0 / 2.4, Y −10.1 | X −2.54 / 0 / 2.54, Y −10.16 |
| Push switch, towards the tube | X ±3.0, Y 8.25 and 12.75 | X ±3.175, Y 8.0 and 12.5 |
| Four housing legs | X ±7.8, Y ±7.0 | X ±7.62, Y ±6.67 |

The layouts agree within 0.4 mm. The footprint `Stick_Adafruit512` uses
Adafruit's positions and pad names, in the same orientation as in the table:

| Pads | Connected to |
|---|---|
| `V1`, `V2`, `V3` (left, from the tube side) | `3V3`, `STICK_X`, `GND` |
| `H1`, `H2`, `H3` (USB side, from the left) | `3V3`, `STICK_Y`, `GND` |
| `B1A`, `B2A` | `STICK_SW`, `GND` |
| `B1B`, `B2B` | Not connected, as on Adafruit's board |
| `M1` – `M4` | Housing, `GND` |

[SparkFun's breakout board](https://www.sparkfun.com/sparkfun-thumb-joystick-breakout.html)
for the same kind of stick confirms this: the potentiometer and housing holes are
in identical positions, and every pin we use is connected the same way. Only its
push switch holes differ slightly, at Y 7.62 and 12.7 (0.4 and 0.2 mm from ours).

Left = VRX and USB side = VRY follow Adafruit's board and fit the firmware, which
reads left/right from `STICK_Y`. Swapping `3V3` and `GND` on a potentiometer
reverses that axis, so this has to match the current module.

The ready-made module was considered as a plug-in part. Its header pins are about
4 mm above its board and only about 10 mm from the Feather, which is too short for
a normal jumper plug.

## Power switch current

The tube current flows through SW1. The switch in use has no known rating; small
slide switches like it are often rated for about 0.5 A. That is enough for normal
use: no measurement on the prototype has exceeded 100 mA.

The estimated worst case is higher: about 0.9 A for an all-white tube at the
brightness cap of 128. If games or a higher cap ever get near that, use a switch
rated for at least 2 A or add a load switch chip such as the TPS22918. It was left
out of this version on purpose.

## Mounting the Feather

The Feather is soldered **flat onto the main board**, without sockets and
without the plastic spacer of a pin header. This is the only common option that leaves
room for the battery above it:

| Mounting | Free height above the Feather's battery connector |
|---|---|
| **Flat** | **8.0 mm** |
| Normal pin header | 5.5 mm |
| Low-profile socket (about 5 mm) | about 0.5 mm |
| Standard socket | does not fit |

The battery is 5 mm thick and needs room to swell with age.

Each pin goes through both boards and is soldered to both:

1. Put Kapton tape on the main board under the Feather. Keep all pin holes free.
2. Push the long ends of two header strips through the main board from below and
   put the Feather on top. The plastic of the strips stays below the main board.
3. Press the boards flat together and solder the pins on top of the Feather.
4. Turn it over, pull the plastic off the pins and solder them to the main board.
5. Trim the pins on both sides, to at most 1.5 mm below the main board.
6. Before connecting the battery, check with a multimeter that `BAT`, `EN`, `USB`,
   `3V` and `GND` are not shorted to each other.

Only 13 pins are connected: `BAT EN USB 12 10 9 6 5` on the left and
`3V 3V GND A3 A5` on the right. Solder `SDA`, `RST` and `DB` as well, so that all
four corners are held. The other pins can be left out.

- A Feather that already has headers cannot be used unless they are removed.
- Replacing the Feather later means unsoldering all of these pins.

## Heights

| Z (mm) | What |
|---|---|
| 2.0 | Case floor |
| 4.0 – 5.6 | Main board (1.6 mm thick) |
| 5.6 – 7.2 | Feather board |
| 5.6 – 10.4 | Plugs on the main board (4.8 mm high) |
| 5.6 – 14.1 | C1, at its largest (8.5 mm); not under the battery |
| 10.0 – 11.0 | Button board |
| 11.0 – 15.8 | Plug on the button board |
| 12.0 | Top of the Feather's battery connector |
| 13.0 – 18.0 | Battery, with 1 mm for a tray below it |
| 20.0 | Underside of the lid |

Only 2 mm are free below the main board: trim all pins there to 1.5 mm. This
includes the plugs, whose pins would otherwise stick out by 1.8 mm.

The plug sizes come from the [JST PH datasheet](https://www.jst-mfg.com/product/pdf/eng/ePH.pdf).
The capacitor size and its tolerances come from Panasonic's NHG series; compare
them if you buy a different one. With these sizes, the plugs stay 1.6 mm below the
battery tray, and C1 has 1.1 mm to the lid and 0.5 mm to the current stick.

## Layout rules

- 2 layers, 1 oz copper; main board 1.6 mm thick.
- Surface finish: lead-free HASL (tin) is enough for the main board and for
  prototypes of the button board. Use gold (ENIG) for the final button board: tinned
  contacts wear and oxidise over time. Avoid OSP and bare copper there.
- Ground plane on both layers.
- `VBAT`, `VSW` and their ground return: filled areas, on both layers where they
  pass between the Feather's pins. The narrowest spot is about 1.3 mm wide, at
  `EN`. They carry the whole tube current. Use 24 AWG wire for J1 and J2; PH
  contacts take nothing thicker.
- **No copper under the Feather's antenna.** The notch at the top of the main
  board is for this; keep copper 1 mm away from its edges too.
- C1 next to J1, R1 close to Feather pin `5`.
- Keep `STICK_X` and `STICK_Y` away from `LED_DATA` and `VSW`.
- Label every connector pin, and mark pin 1.
- No copper or vias within 2.2 mm of a screw hole's centre, for the screw heads.

DRC reports 26 warnings about lettering that crosses the board edge (20 on the
main board, 6 on the button board). They come from the outlines of the Feather
and the plugs and are harmless: the manufacturer cuts the lettering off there.

### Button board

- **1.0 mm thick**, like the old board, so that the contacts stay at the same
  height. The main board is 1.6 mm, so order the two boards separately.
- Rubber pad: the four-button pad from a PS4 controller repair set
  ([example](https://www.ebay.de/itm/840213766015)), cut in half. One pad is
  enough for two consoles.
- Contact centres: A at (98, 31), B at (110, 19), 17.0 mm apart, as in the current
  build. Seen from above with the tube at the top, A is the upper left one.
- Contacts: interleaved fingers in an 8 mm circle, about 0.5 mm wide with 0.5 mm
  gaps, no solder mask over them. One side goes to the button, the other to GND.
- Screw hole at (104, 25), as now.
- J4 faces the tube end.

## Changes to the case

1. Move the USB opening up by 2.6 mm: from Z 4.1–8.1 to about Z 6.7–10.7. Only
   0.3 mm would remain below the seam, so make it a notch open at the top.
2. Replace the four stick bumps with screw posts up to Z 4.0, at (9.01, 10.74),
   (35.01, 10.74), (9.01, 31.24) and (35.01, 31.24).
3. Add two more posts up to Z 4.0, at (82.5, 16.3) and (82.5, 34.5).
4. Make all six posts 4 mm wide, with a 1.5 mm pilot hole from the top down to
   Z 1.0, like the existing lid posts. The hole must not go through the floor. Use
   M2 × 4 screws, with heads up to 4 mm wide; longer ones hit the bottom of the hole.
5. Add a tray or ledges that hold the battery at Z 13, so that it never rests
   on the Feather's parts or solder joints. Leave about 1 mm free above it.

The Feather's corner guides and rear stop can stay. The smallest gap between
the main board and the case or lid is 0.5 mm.

## Open points

Still to check on real parts:

- [ ] **Stick:** buy one Adafruit 512. Compare its height, cap and pins with the
      current module.
- [ ] **Stick direction:** on the current module, with the power off, check with a
      multimeter that `+5V` goes to the pins `V1` and `H1` in
      [The stick](#the-stick), and that VRX goes to the left potentiometer. Not
      critical: a reversed or swapped axis can be corrected in the firmware.
- [ ] **Rubber pads:** check on a real set that neighbouring buttons are 17 mm
      apart, as on the current pad (measured, about 17 mm). The shape and
      proportions match in photos, but the listing gives no usable dimensions.
- [x] **Old button board:** 1 mm thick, measured.

Before ordering boards, also after any change:

- [x] Print both layout PDFs at 100% on paper, lay them into the case and put the
      real parts on them.
- [x] Check the connector and capacitor sizes against their datasheets.
- [x] Run KiCad's electrical check (ERC). Repeat it after any schematic change.
- [x] Run KiCad's design rule check (DRC). Repeat it after any layout change.
