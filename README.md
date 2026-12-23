# Automatic Uline S-2599 foam roll cutter

## Target material

Uline S-2599 non-perforated LDPE foam roll.

| Property | Value |
| --- | --- |
| Thickness | 0.8 mm |
| Width | 152.4 mm |
| Length | 610 m |
| Core diameter | 76.2 mm |
| Full roll outside diameter | ~813 mm |
| Full roll weight | ~2 kg |

## Operating cycle

1. Thread the leading edge through the flared rear guide (156 mm channel) and under the raised `FrontClampBar` until the two pinch rollers grip it.
2. After the rollers grip the foam, operation is fully automatic with no front-panel controls.
3. The feed stepper advances the set length with a gentle acceleration ramp. The ramp prevents stretch on the thin foam from the 813 mm roll inertia. While `CutterCarriage` stays parked at `X = -86 mm` during the feed, its integral cam wedge props `FrontClampBar` 3 mm above the bed so the 0.8 mm foam feeds through with zero drag.
4. The feed pauses and `CutterCarriage` starts its left-to-right cutting stroke. In the first 10 mm of motion, before the razor reaches the foam edge at `X = -76.2 mm`, the cam wedge slides out from under `FrontClampBar` and the bar drops across the full 152.4 mm width, clamping the foam on both sides of the 1.6 mm slot.
5. The slanted utility razor slices through the clamped foam as the carriage travels left-to-right to `X = +86 mm`. After slicing to `X = +86 mm`, the carriage zips back to `X = -86 mm` through the cut gap and its cam wedge lifts `FrontClampBar` back up so the cut piece releases cleanly.

`BladeClampCap` locks the 18 mm snap-off utility blade at a 35 deg draw-slice angle on `CutterCarriage`, with the blade tip dipping 2.5 mm below the bed into a 1.6 mm through-slot in `FrontCutDeck`. `FrontClampBar` hinges on two M3 pins at `Y = 138, Z = 76.5`. Each cut runs left-to-right and the return stroke releases the clamp, so cuts no longer alternate direction.

The cutter axis uses TMC2209 StallGuard sensorless homing against integral printed hard-stops at `X = ±86 mm` and has no endstop switches or endstop wiring.

## CAD source

The 39-body SolidCraft assembly is stored as plain JSON in [cad/foam_cutter.json](cad/foam_cutter.json). All 14 printed parts carry flat print-face metadata for zero-support slicer export.

## Controller

**BIGTREETECH SKR Pico V1.0** (off-the-shelf, ~$30, no custom PCB needed).

| Feature | Specification |
| --- | --- |
| MCU | Raspberry Pi RP2040 (programmable in C/C++, Arduino-Pico, MicroPython, or Klipper) |
| Host and programming port | Onboard USB-C directly to the RP2040, exposed through a 14 x 9 mm cutout on `SidePlate_Right` |
| Stepper drivers | 4x onboard TMC2209 in UART mode with onboard DIAG jumpers for StallGuard sensorless homing |
| Power input | 12 V to 24 V DC screw terminal with onboard 5 V and 3.3 V regulation, routed through a 16 x 12 mm slot on `SidePlate_Right` |
| Footprint | 85 x 56 mm, 58 x 49 mm M2.5 Raspberry Pi mounting pattern |
| Bay clearance | 26.0 mm vertical headroom below `FrontCutDeck`, 6.5 mm rear clearance to `DriveRoller_Rubber` |

### Wiring

- Plug `Motor_Cutter` (NEMA 17, 34 mm) into the `X` 4-pin JST-XH stepper header and install the `X-DIAG` jumper for StallGuard sensorless homing.
- Plug `Motor_Feed` (NEMA 17, 40 mm) into the `Y` 4-pin JST-XH stepper header (leave `Y-DIAG` open).
- Connect a 12 V 2 A (or 24 V 2 A) DC supply to the board power screw terminal.
- Plug USB-C straight into `SidePlate_Right` to flash firmware or send length and count commands over USB serial.

## Hardware bill of materials

| Item | Quantity | Specification | Use |
| --- | --- | --- | --- |
| BIGTREETECH SKR Pico V1.0 | 1 | RP2040, USB-C, 4x TMC2209 | Motion controller |
| 12 V or 24 V DC power supply | 1 | >= 2 A | Controller and stepper power |
| 2020 aluminum extrusion | 2 | 224 mm (cut from Ender 3) | Front and rear base rails |
| MGN12 linear rail + MGN12H block | 1 | 242 mm rail length, pocketed directly into side plates and clamped with 2x top M3 screws | Cutter linear gantry |
| NEMA 17 stepper | 1 | 40 mm body (Ender 3 extruder motor) | Direct-drive pinch roller feed |
| NEMA 17 stepper | 1 | 34 mm body (Ender 3 X/Y/Z motor) | Cutter belt drive |
| 608ZZ bearing | 4 | 22x8x7 mm | Pinch rollers |
| Steel drive shaft | 1 | 8 mm (or 5/16 inch, 7.94 mm) x 257 mm | Pinch roller drive |
| Steel idler shaft | 1 | 8 mm (or 5/16 inch, 7.94 mm) x 240 mm | Pinch roller idler |
| TPU or rubber drive sleeve | 1 | 32 mm OD, 160 mm wide | Pinch roller drive |
| TPU or rubber idler sleeve | 1 | 26 mm OD, 160 mm wide | Pinch roller idler |
| 5 mm to 8 mm shaft coupler | 1 | 19 mm OD x 25 mm long (Ender 3 Z coupler) | Direct-drive feed shaft coupling |
| GT2 20T pulley | 1 | 5 mm bore | Cutter motor drive |
| GT2 20T smooth idler | 1 | 5 mm bore | Cutter belt idler |
| GT2 open belt | 1 | ~630 mm, 6 mm wide | Cutter axis |
| 18 mm snap-off utility blade | 1 | Snapped to 3 segments, 28 x 18 x 0.5 mm | Cross-cut blade clamped at 35 deg on `CutterCarriage` by `BladeClampCap` |
| Light compression spring | 2 | 8 to 9 mm OD, ~15 mm free length | Upper pinch roller tension only |
| Silicone or rubber grip strip | Optional | Thin strip cut to clamp bar length | Glued under `FrontClampBar` if extra front friction on the foam is wanted |
| Fasteners | as required | M5 | 2020 ends (4x), idler bolt, tray mounts, and spring tensioners |
| Fasteners | as required | M4 | Decks and motor brackets |
| Pivot screw | 2 | M3 x 16 mm (or M3 x 20 mm) | `FrontClampBar` hinge pins |
| Clamp screw | 2 | M3 x 10 mm | `BladeClampCap` mounting screws |
| Fasteners | as required | M3 | NEMA 17 mounts, MGN12H block (4x M3), and side-plate rail clamp screws (2x M3) |
| Fasteners | 4 | M2.5 x 6 mm | SKR Pico V1.0 mounting |

## 3D printed parts

All 14 parts print flat without supports. The largest dimension on any part is 223.6 mm.

| Part | Function |
| --- | --- |
| `SidePlate_Left` | Left frame side plate with StallGuard hard-stop and feed motor mount holes |
| `SidePlate_Right` | Right frame side plate with StallGuard hard-stop, USB-C window, and power slot |
| `FeedMotorMount` | Open-sided U-bracket holding `Motor_Feed` over the 5x8 mm shaft coupler |
| `RearFeedDeck` | Rear flared guide (156 mm channel) and feed deck |
| `FrontCutDeck` | Front cut bed with a 1.6 mm through-slot for the slanted utility razor and no anvil mat |
| `HoldDownBridge` | Anti-lift hold-down bridge (2.5 mm foam exit throat) |
| `ElectronicsTray` | SKR Pico V1.0 tray with 58 x 49 mm M2.5 standoffs |
| `IdlerBlock_Left` | Left spring-loaded idler bearing block |
| `IdlerBlock_Right` | Right spring-loaded idler bearing block |
| `CutterCarriage` | Rigid MGN12H saddle with a 35 deg blade spine, belt clamp, StallGuard bumper, and integral cam-lift wedge |
| `BladeClampCap` | Two-screw clamp plate locking the 18 mm blade at 35 deg on `CutterCarriage` |
| `FrontClampBar` | Hinged 223 mm front clamp beam with a left cam-follower tab lifted by the `CutterCarriage` cam wedge |
| `CutterMotorBracket` | Right vertical cutter NEMA 17 mount |
| `IdlerPulleyBracket` | Left cutter belt idler mount |
