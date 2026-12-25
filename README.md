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

The SolidCraft master assembly in [cad/foam_cutter.json](cad/foam_cutter.json) contains 3 linked module components, 48 closed bodies, 18 structural printed parts, and 3 printed 95A TPU parts (`DriveRoller_Rubber`, `IdlerRoller_Rubber`, and `ClampGripPad_TPU`). Each module also has its own file. All 18 structural printed parts carry flat print-face metadata for zero-support slicer export.

| File | Module | Bodies | Printed parts |
| --- | --- | --- | --- |
| `cad/chassis.json` | Chassis | 6 | `BaseRail_Left`, `BaseRail_Right`, `ElectronicsTray` |
| `cad/roller_module.json` | Roller and feed | 20 | `FeedTower_Left`, `FeedTower_Right`, `RearFeedDeck`, `FeedMotorMount`, `IdlerArm_Left`, `IdlerArm_Right` |
| `cad/cutter_module.json` | Cutter and toolhead | 22 | `CutterTower_Left`, `CutterTower_Right`, `FrontCutDeck`, `HoldDownBridge`, `FrontClampBar`, `CutterCarriage`, `BladeClampCap`, `CutterMotorBracket`, `IdlerPulleyBracket` |

The chassis module in [cad/chassis.json](cad/chassis.json) contains 6 closed bodies and 3 flat-printed parts (`BaseRail_Left`, `BaseRail_Right`, `ElectronicsTray`), plus 3 hardware parts (`Extrusion_Rear`, `Extrusion_Front`, `BTT_SKR_Pico_V1`). The compact 116 mm base depth sits at `Y = 42..158` and `Z = 0..33`, with an overall machine height of 135 mm.

The two 224 mm 2020 extrusions sit at `Y = 46..66` and `Y = 136..156` (`Z = 0..20`). They bolt to the four integral 45 deg T-slot corner brackets on `BaseRail_Left` and `BaseRail_Right` with zero tapping.

## Controller

**BIGTREETECH SKR Pico V1.0** (off-the-shelf, ~$30, no custom PCB needed).

| Feature | Specification |
| --- | --- |
| MCU | Raspberry Pi RP2040 (programmable in C/C++, Arduino-Pico, MicroPython, or Klipper) |
| Host and programming port | Onboard USB-C directly to the RP2040, accessible through open bottom arches in `CutterTower_Right` and a relief notch in `BaseRail_Right`, with full open-air top access when the cutter module is removed |
| Stepper drivers | 4x onboard TMC2209 in UART mode with onboard DIAG jumpers for StallGuard sensorless homing |
| Power input | 12 V to 24 V DC screw terminal with onboard 5 V and 3.3 V regulation, fed from a 20 V USB-C PD bare-wire trigger cable rated 20 V at 3 A or 5 A, with a 1000 uF 35 V electrolytic capacitor across the same terminal, routed through open bottom arches in `CutterTower_Right` and a relief notch in `BaseRail_Right`, with full open-air top access when the cutter module is removed |
| Footprint | 85 x 56 mm PCB, 58 x 49 mm mounting hole pattern |
| Bay clearance | 26.0 mm vertical headroom below `FrontCutDeck`, 6.5 mm rear clearance to `DriveRoller_Rubber` |

`BTT_SKR_Pico_V1` snaps directly onto `ElectronicsTray` via four printed locating pegs and three perimeter snap-fit clips. The board uses zero M2.5 screws.

### Wiring

- Plug `Motor_Cutter` (NEMA 17, 34 mm) into the `X` 4-pin JST-XH stepper header and install the `X-DIAG` jumper for StallGuard sensorless homing.
- Plug `Motor_Feed` (NEMA 17, 40 mm) into the `Y` 4-pin JST-XH stepper header (leave `Y-DIAG` open).
- Clamp the bare tinned leads of the 20 V USB-C PD trigger cable into the SKR Pico `DCIN` 12 to 24 V screw terminal and power the cable from any 45 W or higher USB-C PD laptop charger. The trigger cable carries a PD negotiation chip inside the USB-C plug.
- Clamp a 1000 uF 35 V electrolytic capacitor into the same `DCIN` screw terminal alongside the trigger cable leads to absorb stepper braking spikes so the USB-C PD charger never trips over-voltage protection.
- Leave the SKR Pico `USB Power` jumper uninstalled so the RP2040 runs off the 20 V rail through its onboard buck converter and never back-feeds the host computer USB port.
- Plug USB-C through the open bottom arches in `CutterTower_Right` and the relief notch in `BaseRail_Right`, or remove the cutter module for full open-air top access to flash firmware or send length and count commands over USB serial.

## Hardware bill of materials

See [BOM.md](BOM.md) for the full itemized bill of materials with exact counts for purchased parts, salvaged parts, fasteners, printed parts, and tools.

| Item | Quantity | Specification | Use |
| --- | --- | --- | --- |
| BIGTREETECH SKR Pico V1.0 | 1 | RP2040, USB-C, 4x onboard TMC2209 with DIAG jumpers, install `X-DIAG` | Motion controller snapped onto `ElectronicsTray` |
| USB-C data cable | 1 | USB-C to host USB | Firmware flashing and USB serial control |
| 20 V USB-C PD trigger cable | 1 | Bare-wire trigger cable rated 20 V at 3 A or 5 A, PD negotiation chip inside the USB-C plug, bare tinned leads into the SKR Pico `DCIN` 12 to 24 V terminal, powered by any 45 W or higher USB-C PD laptop charger | Controller and stepper power on the 20 V rail |
| 1000 uF 35 V electrolytic capacitor | 1 | Clamped into the same SKR Pico `DCIN` screw terminal alongside the trigger cable leads | Absorbs stepper braking spikes so the USB-C PD charger never trips over-voltage protection |
| 2020 aluminum extrusion | 2 | 224 mm (cut from Ender 3 X-bar and top bar, zero tapping) | Front and rear base rails at `Y = 46..66` and `Y = 136..156`, `Z = 0..20`, bolted to the four integral 45 deg T-slot corner brackets on `BaseRail_Left` and `BaseRail_Right` |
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
| Light compression spring | 4 | 8 to 9 mm OD, salvaged Ender 3 Pro bed springs. 2x cut down to ~15 mm free length, 2x stock ~20 to 21 mm free length | The 2x cut-down springs load the hinged upper pinch roller through the M5 tensioner screws, and the 2x stock springs sit in shallow 9.6 mm pockets on `FrontCutDeck` at `X = +-105 mm, Y = 150 mm` to push up on the `FrontClampBar` front seesaw tails and clamp the TPU pad firmly down onto the foam |
| Printed 95A TPU grip pad (`ClampGripPad_TPU`) | 1 | 156 x 11 x 2.5 mm (0.75 mm pad plus 1.7 mm dovetail spine), 95A TPU | Matching 4.4 to 7.2 mm dovetail spine slides or snaps into the zero-adhesive 45 deg dovetail groove in the angled underside of `FrontClampBar` so the full 11 mm contact patch seats flat on the foam with zero print supports |
| M5 fasteners | 9 SHCS | 2x M5 x 16 mm, 6x M5 x 10 mm, 1x M5 x 35 mm, plus 6x M5 2020 T-nuts, 2x M5 nuts, 1x M5 nyloc nut, and 2x M5 washers | Spring tensioners, four integral 45 deg T-slot corner brackets to the inboard 2020 T-slots, `ElectronicsTray` to the `Extrusion_Front` top T-slot, and `IdlerBolt_M5` in slotted `IdlerPulleyBracket` |
| M4 fasteners | 30 SHCS | 8x M4 x 10 mm, 8x M4 x 16 mm, and 14x M4 x 20 mm, plus 20x M4 x 5 mm (6 mm OD) brass heat-set inserts matching the 5.6 mm modeled bores with 2.2 mm minimum walls across all 20 bosses, 8x M4 nuts, and 2x M4 nyloc nuts | Tower lap joints, decks, feed motor mount, cutter motor bracket, idler pulley bracket, and idler arm hinge pivots |
| M3 fasteners | 20 SHCS | 14x M3 x 10 mm, 4x M3 x 12 mm, and 2x M3 x 20 mm, plus 4x M3 nuts and 2x M3 nyloc nuts | Motors, MGN12H saddle, rail clamps, blade cap, hold-down bridge, and clamp bar pivots |

## 3D printed parts

All 18 structural parts print flat without supports. The largest dimension on any structural part is 223.6 mm. The three printed 95A TPU parts are the two grip sleeves (`DriveRoller_Rubber` and `IdlerRoller_Rubber`) that cover the pinch rollers and the grip pad `ClampGripPad_TPU` (`156 x 11 x 2.5 mm`, 0.75 mm pad plus 1.7 mm dovetail spine) whose matching 4.4 to 7.2 mm dovetail spine slides or snaps into the zero-adhesive 45 deg dovetail groove in the angled underside of `FrontClampBar` (4.8 mm mouth, 7.8 mm inner width, 1.8 mm deep) so the full 11 mm contact patch seats flat on the foam with zero adhesive and zero print supports. The grip sleeves can also be cut from rubber tubing. [BOM.md](BOM.md) lists overall sizes and recommended materials.

| Part | Function |
| --- | --- |
| `BaseRail_Left` | Left chassis base rail with a 116 mm footprint, integral 45 deg T-slot corner brackets and 3 mm stops with no end-tapping, and a 5.8 mm inner lap registration tongue with 4x M4 heat-set insert holes modeled at 5.6 mm diameter for CNC Kitchen optimal M4 inserts with 2.2 mm minimum walls around every hole |
| `BaseRail_Right` | Right chassis base rail mirrored from left with a 5.8 mm inner lap registration tongue, 4x M4 heat-set insert holes modeled at 5.6 mm diameter for CNC Kitchen optimal M4 inserts with 2.2 mm minimum walls around every hole, and open USB-C and 20 V power relief notches |
| `ElectronicsTray` | SKR Pico tray with four locating pegs, three perimeter snap-fit clips, and two M5 mounting holes directly onto the front 2020 top T-slot |
| `FeedTower_Left` | Left roller module cheek with a 4.0 mm outer lap foot, single 45 deg cantilevered rear funnel horn, 608ZZ bearing pocket, feed motor mount holes, inward top spring shelf, bottom stop ledge, and M4 idler pivot bore |
| `FeedTower_Right` | Right roller module cheek mirrored from left without feed motor mount holes, trimmed at Y = 93.5 mm so the right cutter tower keeps a 5 mm rear wall behind the USB-C arch |
| `CutterTower_Left` | Left cutter module gantry cheek with a 4.0 mm outer lap foot, StallGuard hard-stop boss, MGN12 pocket and M3 clamp hole, idler bracket mount holes, and M3 clamp-bar pivot bore |
| `CutterTower_Right` | Right cutter module gantry cheek mirrored from left with cutter motor mount holes and open bottom arches for unobstructed USB-C and 20 V USB-C PD power cable access |
| `RearFeedDeck` | Rear feed deck, 223.6 x 53 x 21 mm, with a flared 156 mm guide channel mounted across the cantilevered 45 deg tower horns, a 10 mm thick base carrying four 5.6 mm x 7.0 mm blind M4 heat-set insert bores, 2.2 mm top and bottom walls, and CNC Kitchen optimal M4 insert sizing |
| `FrontCutDeck` | Front cutting bed, 223.6 x 67 x 10 mm, with a 1.6 mm through-slot for the slanted utility razor, two shallow 9.6 mm x 1.5 mm spring locating pockets at `X = +-105 mm, Y = 150 mm` for the clamp seesaw springs, no anvil mat, a 10 mm thick bed carrying four 5.6 mm x 7.0 mm blind M4 heat-set insert bores, 2.2 mm top and bottom walls, and CNC Kitchen optimal M4 insert sizing |
| `HoldDownBridge` | Anti-lift hold-down bridge (2.5 mm foam exit throat) |
| `FrontClampBar` | Stiffened 12.5 mm wide hinged 223 mm front clamp beam, envelope 223 x 32 x 24.5 mm, with a -10 deg angled clamping face that lands dead flat on 0.8 mm foam when clamped, a 45 deg dovetail groove cut into that angled underside (4.8 mm mouth, 7.8 mm inner width, 1.8 mm deep) that captures the matching 4.4 to 7.2 mm TPU dovetail spine by slide-in or snap-in with zero adhesive and zero print supports, two forward seesaw spring arms with centering nubs at `Y = 145..155` mm, pivot arms, lift stem, and a left cam-follower ear lifted by the `CutterCarriage` cam wedge. Prints flat on its `Y = 123 mm` back face with zero supports |
| `FeedMotorMount` | Open-sided U-bracket holding `Motor_Feed` in line with the 5 mm to 8 mm shaft coupler, sized 36.6 x 52 x 44 mm, with 10 mm wide U-arms and four stepped M4 heat-set insert bores using 5.6 mm x 7.0 mm insert pockets plus 4.4 mm x 11.0 mm screw-tail reliefs and 2.2 mm side walls |
| `IdlerArm_Left` | Left hinged trailing rocker arm with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `IdlerArm_Right` | Right hinged trailing rocker arm with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `CutterCarriage` | Rigid MGN12H saddle with a 35 deg blade spine, belt clamp, StallGuard bumper, and integral cam-lift wedge |
| `BladeClampCap` | Two-screw clamp plate locking the 18 mm blade at 35 deg on `CutterCarriage` |
| `CutterMotorBracket` | Right vertical cutter NEMA 17 mount with a 9 mm clearance access hole in the vertical flange for the front `FrontCutDeck` M4 bolt head and a `CutterTower_Right` mounting flange |
| `IdlerPulleyBracket` | Left cutter belt idler mount with a 9 mm clearance access hole in the vertical flange for the front `FrontCutDeck` M4 bolt head and a 5 mm horizontal X-axis tensioning slot for the M5 idler axle |
