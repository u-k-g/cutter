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

1. Thread the leading edge through the flared rear guide (156 mm channel) until the two pinch rollers grip it.
2. After the rollers grip the foam, operation is fully automatic with no front-panel controls.
3. The feed stepper advances the set length with a gentle acceleration ramp. The ramp prevents stretch on the thin foam from the 813 mm roll inertia.
4. The feed pauses and the rotary blade sweeps once across the 156 mm width.
5. Cuts alternate left-to-right and right-to-left with zero idle return stroke.

The cutter axis uses TMC2209 StallGuard sensorless homing against integral printed hard-stops at X = ±86 mm blade center. The axis has no endstop switches or endstop wiring.

## CAD source

The 39-body SolidCraft assembly is stored as plain JSON in [cad/foam_cutter.json](cad/foam_cutter.json). All 13 printed parts carry flat print-face metadata for zero-support slicer export.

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
| Rotary cutter blade | 1 | 45 mm, Olfa RB45 style, 8 mm bore | Cross-cut blade |
| Cutting mat or HDPE anvil strip | 1 | 200 x 10 x 3 mm, self-healing mat or HDPE | Blade anvil |
| Light compression spring | 3 | 8 to 9 mm OD, ~15 mm free length | 2x upper pinch roller tension, 1x spring-loaded blade holder |
| Fasteners | as required | M5 | 2020 ends (4x), idler bolt, tray mounts, and spring tensioners |
| Fasteners | as required | M4 | Decks and motor brackets |
| Fasteners | as required | M3 | NEMA 17 mounts, MGN12H block (4x M3), and side-plate rail clamp screws (2x M3) |
| Fasteners | 4 | M2.5 x 6 mm | SKR Pico V1.0 mounting |

## 3D printed parts

All 13 parts print flat without supports. The largest dimension on any part is 223.6 mm (`RearFeedDeck`).

| Part | Function |
| --- | --- |
| `SidePlate_Left` | Left frame side plate with StallGuard hard-stop and feed motor mount holes |
| `SidePlate_Right` | Right frame side plate with StallGuard hard-stop, USB-C window, and power slot |
| `FeedMotorMount` | Open-sided U-bracket holding `Motor_Feed` over the 5x8 mm shaft coupler |
| `RearFeedDeck` | Rear flared guide (156 mm channel) and feed deck |
| `FrontCutDeck` | Front cut bed with recessed anvil groove |
| `HoldDownBridge` | Anti-lift hold-down bridge (2.5 mm foam exit throat) |
| `ElectronicsTray` | SKR Pico V1.0 tray with 58 x 49 mm M2.5 standoffs |
| `IdlerBlock_Left` | Left spring-loaded idler bearing block |
| `IdlerBlock_Right` | Right spring-loaded idler bearing block |
| `CutterCarriage` | Fixed saddle bolted to MGN12H block with vertical slide channel, spring cap, and belt clamp |
| `BladeHolder` | Vertical-float rotary blade carrier preloaded by `BladeSpring` |
| `CutterMotorBracket` | Right vertical cutter NEMA 17 mount |
| `IdlerPulleyBracket` | Left cutter belt idler mount |
