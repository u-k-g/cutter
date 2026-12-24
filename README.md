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

The SolidCraft master assembly in [cad/foam_cutter.json](cad/foam_cutter.json) contains 3 linked module components, 54 closed bodies, and 25 structural printed parts. Each module also has its own file. All 25 structural printed parts carry flat print-face metadata for zero-support slicer export.

| File | Module | Bodies | Printed parts |
| --- | --- | --- | --- |
| `cad/chassis.json` | Chassis | 15 | `BaseRail_Left`, `BaseRail_Right`, `ChassisCorner_RL`, `ChassisCorner_RR`, `ChassisCorner_FL`, `ChassisCorner_FR`, `PSU_TieBar_Left`, `PSU_TieBar_Right`, `TrayRiser`, `ElectronicsTray` |
| `cad/roller_module.json` | Roller and feed | 20 | `FeedTower_Left`, `FeedTower_Right`, `RearFeedDeck`, `FeedMotorMount`, `IdlerArm_Left`, `IdlerArm_Right` |
| `cad/cutter_module.json` | Cutter and toolhead | 19 | `CutterTower_Left`, `CutterTower_Right`, `FrontCutDeck`, `HoldDownBridge`, `FrontClampBar`, `CutterCarriage`, `BladeClampCap`, `CutterMotorBracket`, `IdlerPulleyBracket` |

The two 224 mm 2020 extrusions sit at `Y = 18..38` and `Y = 154..174` (`Z = -14..+6`), forming a 224 x 116 mm interior bay that encloses the salvaged Ender 3 Pro MeanWell LRS-350-24 (215 x 115 x 30 mm) fan-side up at `Z = -14..+16`, 24 mm below `DriveRoller_Rubber` and 4.1 mm below `ElectronicsTray`. The stock 46 mm AC inlet and rocker switch shroud exits cleanly out the right side below `BaseRail_Right` (`Z = +16.2..+33.0`) and `Motor_Cutter`. Total machine height drops 19 mm compared to an underneath cradle (157 mm overall vs 176 mm), while keeping the same 172 mm overall Y envelope and zero edits to `RollerModule` or `CutterModule`.

## Controller

**BIGTREETECH SKR Pico V1.0** (off-the-shelf, ~$30, no custom PCB needed).

| Feature | Specification |
| --- | --- |
| MCU | Raspberry Pi RP2040 (programmable in C/C++, Arduino-Pico, MicroPython, or Klipper) |
| Host and programming port | Onboard USB-C directly to the RP2040, accessible through open bottom arches in `CutterTower_Right` and a relief notch in `BaseRail_Right`, with full open-air top access when the cutter module is removed |
| Stepper drivers | 4x onboard TMC2209 in UART mode with onboard DIAG jumpers for StallGuard sensorless homing |
| Power input | 12 V to 24 V DC screw terminal with onboard 5 V and 3.3 V regulation, routed through open bottom arches in `CutterTower_Right` and a relief notch in `BaseRail_Right`, with full open-air top access when the cutter module is removed |
| Footprint | 85 x 56 mm PCB, 58 x 49 mm mounting hole pattern |
| Bay clearance | 26.0 mm vertical headroom below `FrontCutDeck`, 6.5 mm rear clearance to `DriveRoller_Rubber` |

`BTT_SKR_Pico_V1` snaps directly onto `ElectronicsTray` via four printed locating pegs and three perimeter snap-fit clips. The board uses zero M2.5 screws.

### Wiring

- Plug `Motor_Cutter` (NEMA 17, 34 mm) into the `X` 4-pin JST-XH stepper header and install the `X-DIAG` jumper for StallGuard sensorless homing.
- Plug `Motor_Feed` (NEMA 17, 40 mm) into the `Y` 4-pin JST-XH stepper header (leave `Y-DIAG` open).
- Connect the salvaged 24 V DC supply to the board power screw terminal.
- Plug USB-C through the open bottom arches in `CutterTower_Right` and the relief notch in `BaseRail_Right`, or remove the cutter module for full open-air top access to flash firmware or send length and count commands over USB serial.

## Hardware bill of materials

See [BOM.md](BOM.md) for the full itemized bill of materials with exact counts for purchased parts, salvaged parts, fasteners, printed parts, and tools.

| Item | Quantity | Specification | Use |
| --- | --- | --- | --- |
| BIGTREETECH SKR Pico V1.0 | 1 | RP2040, USB-C, 4x onboard TMC2209 with DIAG jumpers, install `X-DIAG` | Motion controller snapped onto `ElectronicsTray` |
| USB-C data cable | 1 | USB-C to host USB | Firmware flashing and USB serial control |
| 24 V DC power supply | 1 | Salvaged Ender 3 Pro MeanWell LRS-350-24, 215 x 115 x 30 mm, with stock 46 mm plastic AC inlet and rocker switch shroud | Controller and stepper power, enclosed fan-side up between the two 2020 extrusions at `Z = -14..+16` with zero edits to `RollerModule` or `CutterModule` |
| 2020 aluminum extrusion | 2 | 224 mm (cut from Ender 3 X-bar and top bar, zero tapping) | Front and rear base rails at `Y = 18..38` and `Y = 154..174` |
| MGN12 linear rail + MGN12H block | 1 | 242 mm rail length, pocketed into the cutter towers and clamped with 2x M3 x 12 mm screws | Cutter linear gantry |
| NEMA 17 stepper | 1 | 40 mm body, D-shaft (Ender 3 extruder motor) | Direct-drive pinch roller feed on `Y` |
| NEMA 17 stepper | 1 | 34 mm body (Ender 3 X/Y/Z motor) | Cutter belt drive on `X` |
| 608ZZ bearing | 4 | 22 mm OD x 8 mm ID x 7 mm wide | Pinch rollers |
| Steel drive shaft (`DriveShaft`) | 1 | 8 mm (or 5/16 inch, 7.94 mm) x 257 mm | Pinch roller drive |
| Steel idler shaft (`IdlerShaft`) | 1 | 8 mm (or 5/16 inch, 7.94 mm) x 221 mm | Pinch roller idler |
| TPU or rubber drive sleeve (`DriveRoller_Rubber`) | 1 | 32 mm OD, 160 mm wide, 95A TPU or rubber tubing | Pinch roller drive |
| TPU or rubber idler sleeve (`IdlerRoller_Rubber`) | 1 | 26 mm OD, 160 mm wide, 95A TPU or rubber tubing | Pinch roller idler |
| 5 mm to 8 mm shaft coupler | 1 | 19 mm OD x 25 mm long (Ender 3 Z coupler) | Direct-drive feed shaft coupling |
| GT2 20T drive pulley | 1 | 5 mm bore, 6 mm belt | Cutter motor drive |
| GT2 20T smooth idler pulley | 1 | 5 mm bore | Cutter belt idler |
| GT2 open belt | 1 | ~630 mm, 6 mm wide, zip-tied at the belt clamp | Cutter axis |
| 18 mm snap-off utility blade | 1 | Olfa 18 mm snapped to 3 segments, 28 x 18 x 0.5 mm | Cross-cut blade clamped at 35 deg on `CutterCarriage` by `BladeClampCap` |
| Light compression spring | 2 | 9 mm OD, ~15 mm free length (cut-down Ender 3 bed springs) | Upper pinch roller tension only |
| Silicone or rubber grip strip | Optional | Thin strip about 155 x 8 mm | Glued under `FrontClampBar` if extra front friction on the foam is wanted |
| M5 fasteners | 13 SHCS | 2x M5 x 8 mm, 6x M5 x 16 mm, 2x M5 x 25 mm, 1x M5 x 35 mm, plus 10x M5 T-nuts, 2x M5 nuts, 1x M5 nyloc nut, and 2x M5 washers | `ChassisCorner_*` top mounts, `PSU_TieBar_*` bottom mounts, `ElectronicsTray` through `TrayRiser`, spring tensioners, and left idler axle |
| M4 fasteners | 38 SHCS | 4x M4 x 6 mm, 4x M4 x 12 mm, 8x M4 x 10 mm, 8x M4 x 16 mm, and 14x M4 x 20 mm, plus 24x M4 heat-set inserts, 8x M4 nuts, and 2x M4 nyloc nuts | PSU tie-bars to the power supply, base rails to corner risers, tower lap joints, decks, feed motor mount, cutter motor bracket, idler pulley bracket, and idler arm hinge pivots |
| M3 fasteners | 20 SHCS | 14x M3 x 10 mm, 4x M3 x 12 mm, and 2x M3 x 20 mm, plus 4x M3 nuts and 2x M3 nyloc nuts | Motors, MGN12H saddle, rail clamps, blade cap, hold-down bridge, and clamp bar pivots |

## 3D printed parts

All 25 structural parts print flat without supports. The largest dimension on any structural part is 223.6 mm. Two 95A TPU grip sleeves (`DriveRoller_Rubber` and `IdlerRoller_Rubber`) cover the pinch rollers and can also be cut from rubber tubing. [BOM.md](BOM.md) lists overall sizes and recommended materials.

| Part | Function |
| --- | --- |
| `BaseRail_Left` | Left upper chassis rail spanning between the rear and front corner risers with a 5.8 mm inner lap tongue and 4x M4 heat-set insert holes |
| `BaseRail_Right` | Right upper chassis rail mirrored from left with open USB-C and 24 V port relief notches above the PSU bay |
| `ChassisCorner_RL` | Rear-left flat-printed extrusion riser block gripping `Extrusion_Rear` with a top M5 T-slot bolt and vertical M4 insert for `BaseRail_Left` |
| `ChassisCorner_RR` | Rear-right flat-printed extrusion riser block mirrored from rear-left for `BaseRail_Right` |
| `ChassisCorner_FL` | Front-left flat-printed extrusion riser block gripping `Extrusion_Front` with a top M5 T-slot bolt and vertical M4 insert for `BaseRail_Left` |
| `ChassisCorner_FR` | Front-right flat-printed extrusion riser block mirrored from front-left for `BaseRail_Right` |
| `PSU_TieBar_Left` | Left counterbored bottom tie-bar bolting to both 2020 bottom T-slots (M5 x 8 mm) and the MeanWell LRS-350-24 bottom holes (M4 x 6 mm) |
| `PSU_TieBar_Right` | Right counterbored bottom tie-bar mirrored from left at X = +75 mm |
| `TrayRiser` | Flat spacer block elevating `ElectronicsTray` 4.1 mm above the PSU top while bolting down into `Extrusion_Front` |
| `ElectronicsTray` | SKR Pico tray with four locating pegs, three perimeter snap-fit clips, and a front mounting tab with two M5 holes over `TrayRiser` |
| `FeedTower_Left` | Left roller module cheek with a 4.0 mm outer lap foot, single 45 deg cantilevered rear funnel horn, 608ZZ bearing pocket, feed motor mount holes, inward top spring shelf, bottom stop ledge, and M4 idler pivot bore |
| `FeedTower_Right` | Right roller module cheek mirrored from left without feed motor mount holes |
| `CutterTower_Left` | Left cutter module gantry cheek with a 4.0 mm outer lap foot, StallGuard hard-stop boss, MGN12 pocket and M3 clamp hole, idler bracket mount holes, and M3 clamp-bar pivot bore |
| `CutterTower_Right` | Right cutter module gantry cheek mirrored from left with cutter motor mount holes and open bottom arches for unobstructed USB-C and 24 V power cable access |
| `FeedMotorMount` | Open-sided U-bracket holding `Motor_Feed` in line with the 5 mm to 8 mm shaft coupler |
| `RearFeedDeck` | Rear flared guide (156 mm channel) and feed deck mounted across the cantilevered 45 deg tower horns |
| `FrontCutDeck` | Front cut bed with a 1.6 mm through-slot for the slanted utility razor and no anvil mat |
| `HoldDownBridge` | Anti-lift hold-down bridge (2.5 mm foam exit throat) |
| `IdlerArm_Left` | Left hinged trailing rocker arm with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `IdlerArm_Right` | Right hinged trailing rocker arm with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `CutterCarriage` | Rigid MGN12H saddle with a 35 deg blade spine, belt clamp, StallGuard bumper, and integral cam-lift wedge |
| `BladeClampCap` | Two-screw clamp plate locking the 18 mm blade at 35 deg on `CutterCarriage` |
| `FrontClampBar` | Hinged 223 mm front clamp beam with a left cam-follower tab lifted by the `CutterCarriage` cam wedge |
| `CutterMotorBracket` | Right vertical cutter NEMA 17 mount with a `CutterTower_Right` mounting flange |
| `IdlerPulleyBracket` | Left cutter belt idler mount with a 5 mm horizontal X-axis tensioning slot for the M5 idler axle |
