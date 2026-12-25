# Bill of materials

This list covers the current build in [cad/foam_cutter.json](cad/foam_cutter.json) and its three linked module files [cad/chassis.json](cad/chassis.json), [cad/roller_module.json](cad/roller_module.json), and [cad/cutter_module.json](cad/cutter_module.json) for Uline S-2599 foam roll stock. It uses salvaged Ender 3 hardware where listed and uses zero M2.5 screws.

## Modules

The master linked assembly [cad/foam_cutter.json](cad/foam_cutter.json) contains 3 linked module components, 48 closed bodies, 18 structural printed parts, and 3 printed 95A TPU parts (`DriveRoller_Rubber`, `IdlerRoller_Rubber`, and `ClampGripPad_TPU`).

- Chassis in [cad/chassis.json](cad/chassis.json). 6 closed bodies. 3 flat-printed parts `BaseRail_Left`, `BaseRail_Right`, and `ElectronicsTray`, plus 3 hardware parts `Extrusion_Rear`, `Extrusion_Front`, and `BTT_SKR_Pico_V1`. Compact 116 mm base depth (`Y = 42..158`, `Z = 0..33`, overall machine height 135 mm).
- Roller and feed module in [cad/roller_module.json](cad/roller_module.json). 20 bodies. 6 printed parts `FeedTower_Left`, `FeedTower_Right`, `RearFeedDeck`, `FeedMotorMount`, `IdlerArm_Left`, and `IdlerArm_Right`, plus shafts, rollers, 608ZZ bearings, `Motor_Feed`, `Coupler_5x8`, pivot bolts, and springs.
- Cutter and toolhead module in [cad/cutter_module.json](cad/cutter_module.json). 22 bodies. 9 structural printed parts `CutterTower_Left`, `CutterTower_Right`, `FrontCutDeck`, `HoldDownBridge`, `FrontClampBar`, `CutterCarriage`, `BladeClampCap`, `CutterMotorBracket`, and `IdlerPulleyBracket`, plus `ClampGripPad_TPU`, the salvaged clamp springs `ClampSpring_Left` and `ClampSpring_Right`, `MGN12_Rail`, `MGN12H_Block`, `UtilityBlade_18mm`, `ClampPivotPin_Left`, `ClampPivotPin_Right`, `Motor_Cutter`, pulleys, idler bolt, and GT2 belt.

## Parts to buy

- 1x BIGTREETECH SKR Pico V1.0 with an RP2040 MCU, USB-C, and 4x onboard TMC2209 UART drivers with DIAG jumpers. Install the `X-DIAG` jumper for StallGuard homing on the cutter axis and leave `Y-DIAG` open.
- 1x 20 V USB-C PD bare-wire trigger cable, rated 20 V at 3 A or 5 A, with a PD negotiation chip inside the USB-C plug and bare tinned leads clamped straight into the SKR Pico `DCIN` 12 to 24 V screw terminal. Power it from any 45 W or higher USB-C PD laptop charger.
- 1x 1000 uF 35 V electrolytic capacitor, clamped into the same SKR Pico `DCIN` screw terminal alongside the trigger cable leads to absorb stepper braking spikes so the USB-C PD charger never trips over-voltage protection.
- 4x 608ZZ ball bearings, 22 mm OD x 8 mm ID x 7 mm wide, for the lower drive roller and upper pinch roller.
- 2x steel roller shafts using 8 mm or 5/16 inch (7.94 mm) hardware-store rod. Cut `DriveShaft` to 257 mm and `IdlerShaft` to 221 mm.
- 1x 18 mm snap-off utility blade, Olfa 18 mm, snapped to 3 segments for a 28 x 18 x 0.5 mm blade.
- 1x USB-C data cable for firmware flashing and USB serial commands.

The SKR Pico `USB Power` jumper stays uninstalled so the RP2040 runs off the 20 V rail through its onboard buck converter and never back-feeds the host computer USB port.

## Parts salvaged from spare rail and scrapped Ender 3

- 1x MGN12 linear rail with MGN12H block. Cut the rail to 242 mm so it seats in the cutter tower pockets, and clamp it with the top M3 screws.
- 2x 2020 aluminum extrusion, each cut to 224 mm from the Ender 3 X-bar and top bar with zero tapping needed. The two extrusions sit at `Y = 46..66` and `Y = 136..156` (`Z = 0..20`) and bolt to the four integral 45 deg T-slot corner brackets on `BaseRail_Left` and `BaseRail_Right` with zero tapping.
- 1x NEMA 17 40 mm stepper from the Ender 3 extruder. It has a D-shaft and plugs into the `Y` stepper header for the pinch roller feed.
- 1x NEMA 17 34 mm stepper from an Ender 3 X, Y, or Z axis. It plugs into the `X` stepper header for the cutter belt drive.
- 1x 5 mm to 8 mm aluminum Z shaft coupler, 19 mm OD x 25 mm long, from the Ender 3 Z axis. It joins the 5 mm feed motor shaft to the 8 mm drive shaft.
- 1x GT2 20T drive pulley with a 5 mm bore for a 6 mm belt, press-fit on the 5 mm shaft of the cutter stepper from an Ender 3 X or Y axis.
- 1x GT2 20T smooth idler pulley with a 5 mm bore from the Ender 3 belt tensioner.
- 1x GT2 open belt, 6 mm wide, cut from the Ender 3 X or Y belt to about 630 mm and locked at `CutterCarriage` with zip ties.
- 2x 4-pin JST-XH to 6-pin JST-PH stepper cables, the stock Ender 3 motor cables, for the `X` and `Y` stepper connections. Match wire order to the motor phases before powering the drivers.
- 4x light compression springs salvaged from Ender 3 Pro bed springs, 8 to 9 mm OD. 2x cut down to about 15 mm free length load the hinged upper pinch roller through the M5 tensioner screws, and the remaining 2x (stock ~20 to 21 mm free length) sit in shallow 9.6 mm pockets on `FrontCutDeck` (`X = +-105 mm, Y = 150 mm`) to push up on the `FrontClampBar` front seesaw tails and clamp the TPU pad firmly down onto the foam.

## Fasteners

Exact counts below cover the full assembly. The build uses zero M2.5 screws.

### M5 fasteners

Total 9x M5 SHCS, 6x M5 T-nuts, 2x M5 nuts, 1x M5 nyloc nut, and 2x M5 washers.

- 2x M5 x 16 mm SHCS + 2x M5 nuts for the upper pinch roller spring tensioners.
- 6x M5 x 10 mm SHCS + 6x M5 2020 T-nuts for the four integral 45 deg T-slot corner brackets on `BaseRail_Left` and `BaseRail_Right` to the inboard 2020 T-slots (4x), and for `ElectronicsTray` directly onto the `Extrusion_Front` top T-slot (2x).
- 1x M5 x 35 mm SHCS + 1x M5 nyloc nut + 2x M5 washers for `IdlerBolt_M5` in the slotted `IdlerPulleyBracket`.

### M4 fasteners

Total 30x M4 SHCS, 20x M4 x 5 mm (6 mm OD) brass heat-set inserts, 8x M4 nuts, and 2x M4 nyloc nuts. All 20 modeled M4 insert bores are 5.6 mm diameter with 2.2 mm minimum walls.

- 2x M4 x 20 mm SHCS + 2x M4 nyloc nuts for the `IdlerArm_Left` and `IdlerArm_Right` hinge pivots.
- 8x M4 x 16 mm SHCS + 8x M4 heat-set inserts for `RearFeedDeck` and `FrontCutDeck` to the towers.
- 4x M4 x 20 mm SHCS + 4x M4 heat-set inserts for `FeedMotorMount` to `FeedTower_Left`.
- 8x M4 x 20 mm SHCS + 8x M4 nuts for `CutterMotorBracket` and `IdlerPulleyBracket` to the cutter towers.
- 8x M4 x 10 mm SHCS + 8x M4 heat-set inserts for the tower lap joints onto `BaseRail_Left` and `BaseRail_Right`.

### M3 fasteners

Total 20x M3 SHCS, 4x M3 nuts, and 2x M3 nyloc nuts.

- 14x M3 x 10 mm SHCS + 2x M3 nuts for the 8x stepper motor mounts, the 4x `CutterCarriage` to `MGN12H_Block` screws, and the 2x `BladeClampCap` screws.
- 4x M3 x 12 mm SHCS + 2x M3 nuts for the 2x top MGN12 rail clamps and the 2x `HoldDownBridge` screws.
- 2x M3 x 20 mm SHCS + 2x M3 nyloc nuts for the `FrontClampBar` hinge pivots.

`BTT_SKR_Pico_V1` snaps directly onto `ElectronicsTray` via four printed locating pegs and three perimeter snap-fit clips with zero M2.5 screws. No board mounting screws, standoffs, or heat-set inserts are used on the tray for the PCB.

## 3D printed parts

The 18 structural bodies print flat with zero supports. The three printed 95A TPU parts are `DriveRoller_Rubber`, `IdlerRoller_Rubber`, and `ClampGripPad_TPU`. The two grip sleeves can be replaced by rubber tubing cut to width. Overall sizes below are assembly bounding boxes in X x Y x Z order, including bosses, clips, and tabs.

| Body | Overall size (mm) | Function |
| --- | --- | --- |
| `BaseRail_Left` | 34 x 116 x 33 | Left chassis base rail with a 116 mm footprint, integral 45 deg T-slot corner brackets and 3 mm stops with no end-tapping, and a 5.8 mm inner lap registration tongue with 4x M4 heat-set insert holes modeled at 5.6 mm diameter for CNC Kitchen optimal M4 inserts with 2.2 mm minimum walls around every hole |
| `BaseRail_Right` | 34 x 116 x 33 | Right chassis base rail mirrored from left with a 5.8 mm inner lap registration tongue, 4x M4 heat-set insert holes modeled at 5.6 mm diameter for CNC Kitchen optimal M4 inserts with 2.2 mm minimum walls around every hole, and open USB-C and 20 V power relief notches |
| `ElectronicsTray` | 91.8 x 63 x 14.1 | SKR Pico tray with four locating pegs, three perimeter snap-fit clips, and two M5 mounting holes directly onto the front 2020 top T-slot |
| `FeedTower_Left` | 21.5 x 93.5 x 91.8 | Left roller module cheek with a 4.0 mm outer lap foot, single 45 deg cantilevered rear funnel horn, 608ZZ bearing pocket, feed motor mount holes, inward top spring shelf, bottom stop ledge, and M4 idler pivot bore |
| `FeedTower_Right` | 21.5 x 89.5 x 91.8 | Right roller module cheek mirrored from left without feed motor mount holes, trimmed at Y = 93.5 mm so the right cutter tower keeps a 5 mm rear wall behind the USB-C arch |
| `CutterTower_Left` | 21.8 x 60 x 111.8 | Left cutter module gantry cheek with a 4.0 mm outer lap foot, StallGuard hard-stop boss, MGN12 pocket and M3 clamp hole, idler bracket mount holes, and M3 clamp-bar pivot bore |
| `CutterTower_Right` | 21.8 x 64 x 111.8 | Right cutter module gantry cheek mirrored from left with cutter motor mount holes and open bottom arches for unobstructed USB-C (5 mm rear wall) and 20 V USB-C PD power cable access (3.35 mm wall to front M4 hole) |
| `RearFeedDeck` | 223.6 x 53 x 21 | Rear feed deck mounted across the cantilevered 45 deg tower horns, with flared 156 mm guide fences, a 10 mm thick base carrying four 5.6 mm x 7.0 mm blind M4 heat-set insert bores, 2.2 mm top and bottom walls, and CNC Kitchen optimal M4 insert sizing |
| `FrontCutDeck` | 223.6 x 67 x 10 | Front cutting bed with a 1.6 mm through-slot for the blade, two shallow 9.6 mm x 1.5 mm spring locating pockets at `X = +-105 mm, Y = 150 mm` for the clamp seesaw springs, and a 10 mm thick bed carrying four 5.6 mm x 7.0 mm blind M4 heat-set insert bores, 2.2 mm top and bottom walls, and CNC Kitchen optimal M4 insert sizing |
| `HoldDownBridge` | 223.6 x 16 x 9.9 | Anti-lift bridge forming the 2.5 mm foam exit throat |
| `FrontClampBar` | 223 x 32 x 24.5 | Stiffened 12.5 mm wide hinged front clamp beam with a -10 deg angled clamping face that lands dead flat on 0.8 mm foam when clamped, a 45 deg dovetail groove cut into that angled underside (4.8 mm mouth, 7.8 mm inner width, 1.8 mm deep) that captures the matching 4.4 to 7.2 mm TPU dovetail spine by slide-in or snap-in with zero adhesive and zero print supports, two forward seesaw spring arms with centering nubs at `Y = 145..155` mm, pivot arms, lift stem, and cam-follower ear. Prints flat on its `Y = 123 mm` back face with zero supports |
| `FeedMotorMount` | 36.6 x 52 x 44 | Open-sided U-bracket holding `Motor_Feed` in line with the 5 mm to 8 mm coupler, with 10 mm wide U-arms and four stepped M4 heat-set insert bores using 5.6 mm x 7.0 mm insert pockets plus 4.4 mm x 11.0 mm screw-tail reliefs and 2.2 mm side walls |
| `IdlerArm_Left` | 10 x 50 x 26 | Left hinged trailing rocker arm for the upper pinch roller shaft with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `IdlerArm_Right` | 10 x 50 x 26 | Right hinged trailing rocker arm for the upper pinch roller shaft with M4 pivot bore, 608ZZ bearing bore, top spring seat, and front thumb-lift tab |
| `CutterCarriage` | 45.4 x 36.5 x 59.2 | MGN12H saddle with 35 deg blade spine, belt clamp, StallGuard bumper, and integral cam wedge |
| `BladeClampCap` | 23 x 2 x 17.5 | Two-screw clamp plate that holds the 18 mm blade at 35 deg on the blade spine |
| `CutterMotorBracket` | 49.8 x 56 x 36 | Right vertical cutter NEMA 17 bracket with motor shelf, a 9 mm clearance access hole in the vertical flange for the front `FrontCutDeck` M4 bolt head, and a `CutterTower_Right` mounting flange |
| `IdlerPulleyBracket` | 21.8 x 44 x 36 | Left cutter belt idler bracket with a 9 mm clearance access hole in the vertical flange for the front `FrontCutDeck` M4 bolt head and a 5 mm horizontal X-axis tensioning slot for the M5 idler axle |

**Grip sleeves and materials**

| Body | Quantity and size | Material and use |
| --- | --- | --- |
| `DriveRoller_Rubber` | 1x, 32 mm OD x 7.85 mm ID x 160 mm wide | 95A TPU press-fit sleeve on `DriveShaft` for the lower pinch roller (zero slicer hole tweaks needed) |
| `IdlerRoller_Rubber` | 1x, 26 mm OD x 7.85 mm ID x 160 mm wide | 95A TPU press-fit sleeve on `IdlerShaft` for the upper pinch roller so it stays centered without collars |
| `ClampGripPad_TPU` | 1x, 156 x 11 x 2.5 mm (0.75 mm pad plus 1.7 mm dovetail spine) | 95A TPU grip pad whose matching 4.4 to 7.2 mm dovetail spine slides or snaps into the zero-adhesive 45 deg dovetail groove in the angled underside of `FrontClampBar` so the full 11 mm contact patch seats flat on the foam with zero print supports |

Use PETG as the baseline material for all structural parts. Use PA612-CF or PPA-CF for stiffer motor mounts and a stiffer carriage where higher stiffness matters more than sliding friction. For sliding cam and idler hinge surfaces, use unfilled PA612 or PETG instead of carbon-filled filament to reduce abrasion against the cam follower and hinged idler arms. Print `ElectronicsTray` in PETG or unfilled PA612 so the locating pegs and three snap-fit clips flex without brittle filler damage.

## Tools needed

- Hacksaw or angle grinder to cut the 2020 extrusion, MGN12 rail, and steel shafts to length.
- Soldering iron with a flat tip to heat-set the 20x M4 inserts into the base rails, decks, and motor mount.
- 2 mm, 2.5 mm, 3 mm, and 4 mm hex keys for the M3, M4, and M5 socket-head screws and small pulley or coupler fasteners.
- Zip ties to lock both ends of the GT2 open belt at the `CutterCarriage` belt clamp.
