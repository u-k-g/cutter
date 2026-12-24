# Bill of materials

This list covers the current build in [cad/foam_cutter.json](cad/foam_cutter.json) and its three linked module files [cad/chassis.json](cad/chassis.json), [cad/roller_module.json](cad/roller_module.json), and [cad/cutter_module.json](cad/cutter_module.json) for Uline S-2599 foam roll stock. It uses salvaged Ender 3 hardware where listed and uses zero M2.5 screws.

## Modules

The master linked assembly [cad/foam_cutter.json](cad/foam_cutter.json) contains 3 linked module components, 45 closed bodies, and 18 structural printed parts.

- Chassis in [cad/chassis.json](cad/chassis.json). 6 bodies. Printed parts `BaseRail_Left`, `BaseRail_Right`, and `ElectronicsTray`, plus `Extrusion_Rear`, `Extrusion_Front`, and `BTT_SKR_Pico_V1`.
- Roller and feed module in [cad/roller_module.json](cad/roller_module.json). 20 bodies. Printed parts `FeedTower_Left`, `FeedTower_Right`, `RearFeedDeck`, `FeedMotorMount`, `IdlerArm_Left`, and `IdlerArm_Right`, plus shafts, rollers, 608ZZ bearings, `Motor_Feed`, `Coupler_5x8`, pivot bolts, and springs.
- Cutter and toolhead module in [cad/cutter_module.json](cad/cutter_module.json). 19 bodies. Printed parts `CutterTower_Left`, `CutterTower_Right`, `FrontCutDeck`, `HoldDownBridge`, `FrontClampBar`, `CutterCarriage`, `BladeClampCap`, `CutterMotorBracket`, and `IdlerPulleyBracket`, plus `MGN12_Rail`, `MGN12H_Block`, `UtilityBlade_18mm`, `ClampPivotPin_Left`, `ClampPivotPin_Right`, `Motor_Cutter`, pulleys, idler bolt, and GT2 belt.

## Parts to buy

- 1x BIGTREETECH SKR Pico V1.0 with an RP2040 MCU, USB-C, and 4x onboard TMC2209 UART drivers with DIAG jumpers. Install the `X-DIAG` jumper for StallGuard homing on the cutter axis and leave `Y-DIAG` open.
- 4x 608ZZ ball bearings, 22 mm OD x 8 mm ID x 7 mm wide, for the lower drive roller and upper pinch roller.
- 2x steel roller shafts using 8 mm or 5/16 inch (7.94 mm) hardware-store rod. Cut `DriveShaft` to 257 mm and `IdlerShaft` to 221 mm.
- 1x 18 mm snap-off utility blade, Olfa 18 mm, snapped to 3 segments for a 28 x 18 x 0.5 mm blade.
- 1x USB-C data cable for firmware flashing and USB serial commands.
- 1x optional thin silicone or rubber grip strip cut to about 155 x 8 mm. Glue it under `FrontClampBar` only if the clamp needs extra friction on the foam.

## Parts salvaged from spare rail and scrapped Ender 3

- 1x MGN12 linear rail with MGN12H block. Cut the rail to 242 mm so it seats in the cutter tower pockets, and clamp it with the top M3 screws.
- 2x 2020 aluminum extrusion. Cut the Ender 3 X-bar and top bar to 224 mm each with zero tapping needed.
- 1x NEMA 17 40 mm stepper from the Ender 3 extruder. It has a D-shaft and plugs into the `Y` stepper header for the pinch roller feed.
- 1x NEMA 17 34 mm stepper from an Ender 3 X, Y, or Z axis. It plugs into the `X` stepper header for the cutter belt drive.
- 1x 5 mm to 8 mm aluminum Z shaft coupler, 19 mm OD x 25 mm long, from the Ender 3 Z axis. It joins the 5 mm feed motor shaft to the 8 mm drive shaft.
- 1x GT2 20T drive pulley with a 5 mm bore for a 6 mm belt, press-fit on the 5 mm shaft of the cutter stepper from an Ender 3 X or Y axis.
- 1x GT2 20T smooth idler pulley with a 5 mm bore from the Ender 3 belt tensioner.
- 1x GT2 open belt, 6 mm wide, cut from the Ender 3 X or Y belt to about 630 mm and locked at `CutterCarriage` with zip ties.
- 1x 24 V DC power supply, the stock Ender 3 PSU.
- 2x 4-pin JST-XH to 6-pin JST-PH stepper cables, the stock Ender 3 motor cables, for the `X` and `Y` stepper connections. Match wire order to the motor phases before powering the drivers.
- 2x light compression springs, 9 mm OD and about 15 mm free length, made by cutting down Ender 3 bed springs. These load only the upper pinch roller through the M5 tensioner screws.

## Fasteners

Exact counts below cover the full assembly. The build uses zero M2.5 screws.

- 2x M5 x 16 mm SHCS + 2x M5 nuts for the upper pinch roller spring tensioners.
- 2x M4 x 20 mm SHCS + 2x M4 nyloc nuts for the `IdlerArm_Left` and `IdlerArm_Right` hinge pivots.
- 6x M5 x 10 mm SHCS + 6x M5 2020 T-nuts. 4x for the four integral angled T-slot corner brackets on `BaseRail_Left` and `BaseRail_Right` to the inboard 2020 T-slots, and 2x for `ElectronicsTray` to the front 2020 top T-slot.
- 1x M5 x 35 mm SHCS + 1x M5 nyloc nut + 2x M5 washers for the left cutter idler axle (`IdlerBolt_M5`) in the slotted tensioner on `IdlerPulleyBracket`.
- 8x M4 x 16 mm SHCS + 8x M4 heat-set inserts for the roller and cutter towers to `RearFeedDeck` and `FrontCutDeck`.
- 4x M4 x 20 mm SHCS + 4x M4 heat-set inserts for `FeedTower_Left` to `FeedMotorMount`.
- 8x M4 x 20 mm SHCS + 8x M4 nuts for `CutterMotorBracket` to `CutterTower_Right` and `IdlerPulleyBracket` to `CutterTower_Left`.
- 8x M4 x 10 mm SHCS + 8x M4 heat-set inserts for `FeedTower_Left` and `FeedTower_Right` (4x) and `CutterTower_Left` and `CutterTower_Right` (4x) onto `BaseRail_Left` and `BaseRail_Right` through the stepped lap joints, with zero protrusion past the inner walls into `ElectronicsTray`.
- 8x M3 x 10 mm SHCS split 4x to mount `Motor_Feed` to `FeedMotorMount` and 4x to mount `Motor_Cutter` to `CutterMotorBracket`.
- 4x M3 x 10 mm SHCS for the `CutterCarriage` top saddle to `MGN12H_Block` on the 20 x 20 mm hole pattern.
- 2x M3 x 10 mm SHCS + 2x M3 nuts for `BladeClampCap` to the `CutterCarriage` blade spine.
- 2x M3 x 12 mm SHCS for the top tower clamp screws that lock `MGN12_Rail` in the cutter tower pockets.
- 2x M3 x 12 mm SHCS + 2x M3 nuts for `HoldDownBridge` to `FrontCutDeck`.
- 2x M3 x 20 mm SHCS + 2x M3 nyloc nuts for the `FrontClampBar` hinge pivot pins.

`BTT_SKR_Pico_V1` snaps directly onto `ElectronicsTray` via four printed locating pegs and three perimeter snap-fit clips with zero M2.5 screws. No board mounting screws, standoffs, or heat-set inserts are used on the tray for the PCB.

## 3D printed parts

The 18 structural bodies print flat with zero supports. The two grip sleeves print in 95A TPU or can be replaced by rubber tubing cut to width. Overall sizes below are assembly bounding boxes in X x Y x Z order, including bosses, clips, and tabs.

| Body | Overall size (mm) | Function |
| --- | --- | --- |
| `BaseRail_Left` | 34 x 116 x 33 | Left chassis base rail with 116 mm footprint, integral 45 deg T-slot corner brackets and 3 mm stops (no end-tapping), and a 5.8 mm inner lap registration tongue with 4x M4 heat-set insert holes |
| `BaseRail_Right` | 34 x 116 x 33 | Right chassis base rail mirrored from left with a 5.8 mm inner lap registration tongue, 4x M4 heat-set insert holes, and open USB-C and 24 V port relief notches |
| `FeedTower_Left` | 21.5 x 93.5 x 91.8 | Left roller module cheek with a 4.0 mm outer lap foot, single 45 deg cantilevered rear funnel horn, 608ZZ bearing pocket, feed motor mount holes, inward top spring shelf, bottom stop ledge, and M4 idler pivot bore |
| `FeedTower_Right` | 21.5 x 89.5 x 91.8 | Right roller module cheek mirrored from left without feed motor mount holes, trimmed at Y = 93.5 mm so the right cutter tower keeps a 5 mm rear wall behind the USB-C arch |
| `CutterTower_Left` | 21.8 x 60 x 111.8 | Left cutter module gantry cheek with a 4.0 mm outer lap foot, StallGuard hard-stop boss, MGN12 pocket and M3 clamp hole, idler bracket mount holes, and M3 clamp-bar pivot bore |
| `CutterTower_Right` | 21.8 x 64 x 111.8 | Right cutter module gantry cheek mirrored from left with cutter motor mount holes and open bottom arches for unobstructed USB-C (5 mm rear wall) and 24 V power cable access (3.35 mm wall to front M4 hole) |
| `RearFeedDeck` | 223.6 x 53 x 16 | Rear feed deck mounted across the cantilevered 45 deg tower horns, with flared 156 mm guide fences and four M4 insert locations |
| `FrontCutDeck` | 223.6 x 67 x 5 | Front cutting bed with a 1.6 mm through-slot for the blade |
| `HoldDownBridge` | 223.6 x 16 x 9.9 | Anti-lift bridge forming the 2.5 mm foam exit throat |
| `FrontClampBar` | 223 x 19 x 24.5 | Hinged front clamp beam with pivot arms, lift stem, and cam-follower ear |
| `ElectronicsTray` | 91.8 x 63 x 14.1 | SKR Pico tray with four locating pegs, three perimeter snap-fit clips, and two M5 mounting holes for the front 2020 top T-slot |
| `FeedMotorMount` | 36.6 x 48 x 44 | Open-sided U-bracket holding `Motor_Feed` in line with the 5 mm to 8 mm coupler |
| `IdlerArm_Left` | 10 x 50 x 26 | Left hinged trailing rocker arm for the upper pinch roller shaft with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `IdlerArm_Right` | 10 x 50 x 26 | Right hinged trailing rocker arm for the upper pinch roller shaft with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `CutterCarriage` | 45.4 x 36.5 x 59.2 | MGN12H saddle with 35 deg blade spine, belt clamp, StallGuard bumper, and integral cam wedge |
| `BladeClampCap` | 23 x 2 x 17.5 | Two-screw clamp plate that holds the 18 mm blade at 35 deg on the blade spine |
| `CutterMotorBracket` | 49.8 x 56 x 36 | Right vertical cutter NEMA 17 bracket with motor shelf and `CutterTower_Right` mounting flange |
| `IdlerPulleyBracket` | 21.8 x 44 x 36 | Left cutter belt idler bracket with a 5 mm horizontal X-axis tensioning slot for the M5 idler axle |

**Grip sleeves and materials**

| Body | Quantity and size | Material and use |
| --- | --- | --- |
| `DriveRoller_Rubber` | 1x, 32 mm OD x 160 mm wide | 95A TPU sleeve or rubber tubing on `DriveShaft` for the lower pinch roller |
| `IdlerRoller_Rubber` | 1x, 26 mm OD x 160 mm wide | 95A TPU sleeve or rubber tubing on `IdlerShaft` for the upper pinch roller |

Use PETG as the baseline material for all structural parts. Use PA612-CF or PPA-CF for stiffer motor mounts and a stiffer carriage where higher stiffness matters more than sliding friction. For sliding cam and idler hinge surfaces, use unfilled PA612 or PETG instead of carbon-filled filament to reduce abrasion against the cam follower and hinged idler arms. Print `ElectronicsTray` in PETG or unfilled PA612 so the locating pegs and three snap-fit clips flex without brittle filler damage.

## Tools needed

- Hacksaw or angle grinder to cut the 2020 extrusion, MGN12 rail, and steel shafts to length.
- Soldering iron with a flat tip to heat-set the 20x M4 inserts into the base rails, decks, and motor mount.
- 2 mm, 2.5 mm, 3 mm, and 4 mm hex keys for the M3, M4, and M5 socket-head screws and small pulley or coupler fasteners.
- Zip ties to lock both ends of the GT2 open belt at the `CutterCarriage` belt clamp.
