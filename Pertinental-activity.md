# Pertinent Information Gathering: Rangoli Bot

**Course:** Mini Project, ECE 1st Semester, KLE Technological University
**Prepared by:** Neha Nittali (Roll No. 1920) and team: [add names]

## 1. Introduction

Rangoli is a traditional Indian floor art made with coloured powder. Our project is the **Rangoli Bot**, a machine that draws rangoli patterns automatically. It uses *polar coordinates*: one motor swings an arm around a centre point (angle) and a second motor slides a powder-dropping head along the arm (radius). This suits the circular, symmetric patterns common in rangoli.

## 2. Information Sources Searched

- DIY portals: Instructables, Hackster.io, Arduino Forum, DFRobot community, V1 Engineering forum [3]-[9], [15]-[17]
- Academic and lab pages: KTH bachelor's thesis [8], Fab Academy labs [2], [10], MathWorks [11]
- Manufacturer and news pages: Pololu [14], Sisyphus Industries [12], Midwest Design [13], Nerdist [20]
- Local and online markets: IndiaMART listings for rangoli kits and stencils [18], [19]

## 3. Existing Solutions

No low-cost machine that draws rangoli powder with a polar arm was found. Existing solutions fall into four groups:

1. **Rangoli robots:** A two-servo arm with Arduino Uno using inverse kinematics [1]. The Vigyan Ashram "Rangavalli" machine uses a powder extruder and found 5-7 mm accuracy acceptable for rangoli [2].
2. **Polar pen plotters:** Same mechanism as ours but drawing with a pen. They use Arduino with A4988 drivers and GRBL [3], [7], a limit switch for homing [5], or toothed belts and rods built with simple tools [6].
3. **Polar sand plotters:** A KTH thesis machine that converts G-code to polar and draws in sand [8]. The commercial Sisyphus table moves a magnet under sand to drag a steel ball [12], is described as polar [13], and costs about $2,000 [14].
4. **Manual aids:** Stencils and ready-to-draw kits (e.g. about ₹300 for a kit [18], ₹65 for an 18-inch stencil [19]). They are cheap but need a person and limit the designs.

## 4. DIY Projects Reviewed

**Table 1.1: DIY projects and what we learned**

| Sl. No. | Project (portal) | What we learned | Ref. |
|---|---|---|---|
| 1 | Rangoli Making Robot (Hackster) | Inverse kinematics; design stored as coordinates | [1] |
| 2 | Rangavalli machine (Fab Academy) | Accuracy of 5-7 mm is acceptable; sturdy frame needed | [2] |
| 3 | Polar CNC Plotter V2 (Instructables) | Polar machine runs on GRBL with A4988 drivers | [3] |
| 4 | Polar CNC Plotter (Instructables) | Cartesian to polar G-code conversion; steps per degree from gear ratio | [4] |
| 5 | Polar Drawing Machine (Hackster) | Limit switch gives a reference (home) position | [5] |
| 6 | Polar plotter with simple tools (Hackster) | Can be built with basic tools using belts, rods and bearings | [6] |
| 7 | Polar CNC Pen Plotter (DFRobot) | Mega + RAMPS 1.4 supports polar kinematics directly | [7] |
| 8 | Polar sand plotter thesis (KTH) | Complex patterns possible; Sandify for pattern generation | [8] |
| 9 | Polar table design (V1 Engineering forum) | Rigidity is the main challenge | [9] |
| 10 | Polargraph (Fab Academy Cuenca) | Test each motor and servo separately first | [10] |
| 11 | Drawing robot (MathWorks) | Calibration and image-to-motor-command workflow | [11] |
| 12 | Filling machine for powders (Arduino Forum) | Servo can open a port; auger or vibrator may prevent clogging | [15] |
| 13 | Dog Food Dispenser (Instructables) | Auger (screw) as a metered dispenser | [16] |
| 14 | Servo pet feeder (ShillehTek) | Power servo from a stable 5 V supply | [17] |
| 15 | Sisyphus table (Sisyphus Industries) | Two-motor polar mechanism for precise paths | [12] |

## 5. Components and Sub-components

**Table 1: Components, working principle and category**

| Sl. No. | Component | Mechanism / working principle | Electronics | Mechanical | Ref. |
|---|---|---|---|---|---|
| 1 | NEMA 17 stepper motor (x2) | Moves in countable steps; Motor 1 rotates the arm, Motor 2 slides the carriage | Yes | Yes | [3], [5] |
| 2 | A4988 / DRV8825 driver (x2) | Converts STEP/DIR pulses into motor power; up to 2 A per coil, 1/16 microstepping, adjustable current limit (limit = VREF x 2.5) | Yes | No | [14] |
| 3 | Arduino Uno / Mega or ESP32 | Runs the code or GRBL and sends pulses to drivers | Yes | No | [3], [7] |
| 4 | SG90 / MG90 servo | Moves to a set angle; opens and closes the powder gate | Yes | Yes | [17] |
| 5 | Lead screw + nut or GT2 belt | Converts rotation into straight-line carriage motion | No | Yes | [6] |
| 6 | Linear rods + bearings | Guide the carriage without wobble | No | Yes | [3], [6] |
| 7 | Centre pivot bearing | Lets the arm rotate smoothly | No | Yes | [4], [6] |
| 8 | Limit switch | Gives a known home position | Yes | Yes | [5] |
| 9 | Hopper with gate (optional auger or vibrator) | Powder flows by gravity; gate starts and stops it | No | Yes | [15], [16] |
| 10 | Base platform and arm | Drawing surface and rigid arm | No | Yes | [9] |
| 11 | Power supply (12 V motors, 5 V logic) | A4988 motor supply range is 8-35 V | Yes | No | [14] |
| 12 | Pattern-to-polar G-code software | Converts a design into angle and radius commands | Yes | No | [4], [8] |

## 6. Direct Solutions

![Fig. 1 Rangoli Making Robot [1]](images/fig1.png)
*Fig. 1 Rangoli Making Robot [1]*

![Fig. 2 Rangavalli machine [2]](images/fig2.png)
*Fig. 2 Rangavalli machine with powder extruder [2]*

![Fig. 3 Polar CNC Plotter V2 [3]](images/fig3.png)
*Fig. 3 Polar CNC Plotter V2 [3]*

![Fig. 4 Polar sand plotter [8]](images/fig4.png)
*Fig. 4 Polar sand plotter, KTH [8]*

![Fig. 5 Sisyphus table [12]](images/fig5.png)
*Fig. 5 Sisyphus kinetic art table [12]*

![Fig. 6 Rangoli stencil and kit [18], [19]](images/fig6.png)
*Fig. 6 Rangoli stencil and kit [18], [19]*

## 7. Observations (Local Market, Online Market, Labs)

**Table 2: Observations**

| Sl. No. | Where observed | What was observed | Idea for our project | Image |
|---|---|---|---|---|
| 1 | [Local rangoli shop] | [Powder types, fineness] | [Choose powder, test flow] | Fig. 7 |
| 2 | [Hardware shop] | [Rods, bearings, sheets, prices] | [Choose arm and base material] | Fig. 8 |
| 3 | [Electronics shop / online store] | [Motors, drivers, servos] | [Confirm availability and cost] | Fig. 9 |
| 4 | [College lab] | [3D printer, workshop tools] | [Print hopper or brackets] | Fig. 10 |
| 5 | [Festival rangoli / competition] | [Pattern size, symmetry] | [Pick drawing size and starter patterns] | Fig. 11 |

## 8. Cost Estimation

Prices are approximate planning estimates. Replace them with real quotes and cite them.

**Table 3: Estimated bill of materials**

| Sl. No. | Item | Qty | Est. cost (INR) |
|---|---|---|---|
| 1 | NEMA 17 stepper motor | 2 | 1,400 |
| 2 | A4988 / DRV8825 driver | 2 | 250 |
| 3 | SG90 / MG90 servo | 1 | 120 |
| 4 | Arduino Uno (or ESP32) | 1 | 600 |
| 5 | Lead screw, nut, coupler (or belt set) | 1 set | 600 |
| 6 | Linear rods and bearings | 1 set | 500 |
| 7 | Centre pivot bearing | 1-2 | 150 |
| 8 | Base platform | 1 | 600 |
| 9 | Arm | 1 | 300 |
| 10 | Hopper / funnel | 1 | 100 |
| 11 | Power supply (12 V + 5 V) | 1 each | 700 |
| 12 | Wires, connectors, PCB | - | 300 |
| 13 | Limit switches | 2 | 100 |
| 14 | Rangoli powder | few packets | 200 |
| | **Total (approx.)** | | **about 5,900** |

With spares and contingency, plan for about ₹7,000-8,000, roughly ₹1,500 per member. For comparison, a rangoli kit costs about ₹300 [18] and a Sisyphus table about $2,000 [14].

## 9. Key Findings

1. **Accuracy:** 5-7 mm is acceptable for rangoli [2], but 1° of rotation is about 9 mm at a 500 mm radius [9]. Use microstepping and a rigid arm.
2. **Homing:** Add a limit switch for a reference position [5].
3. **Powder flow:** A servo gate alone may clog, so test with real powder and consider an auger or vibrator [15], [16].
4. **Software:** Reuse GRBL and a Cartesian-to-polar converter instead of writing everything [4], [5], [8].
5. **Electronics safety:** Never connect or disconnect a motor while the driver is powered, set the current limit first, and use a stable 5 V for the servo [14], [17].
6. **Testing:** Test motors and servo separately before integration [10].

## 10. References

[1]. RoboticsEveryDay. Drawing Robot | Arduino Servo Robot | Rangoli Making Robot. Hackster.io. Retrieved from https://www.hackster.io/RoboticsEveryDay/drawing-robot-arduino-servo-robot-rangoli-making-robot-7e3d60

[2]. Fab Lab Vigyan Ashram. (2016). Rangavalli / Rangoli making machine. Fab Academy. Retrieved from https://archive.fabacademy.org/archives/2016/fablabvigyanashram/teamWork/machine.html

[3]. Polar CNC Plotter V2. Instructables. Retrieved from https://www.instructables.com/Polar-CNC-Plotter-V2

[4]. Polar CNC Plotter. Instructables. Retrieved from https://instructables.com/Polar-CNC-Plotter

[5]. ArduinoFT. Polar Drawing Machine. Hackster.io. Retrieved from https://microsoft.hackster.io/ArduinoFT/polar-drawing-machine-f7a05c

[6]. Cook, J. Polar Drawing Machine Made with Simple Tools. Hackster.io News. Retrieved from https://www.hackster.io/news/polar-drawing-machine-made-with-simple-tools-7e33990a49a7

[7]. Polar CNC Pen Plotter & Laser Engraver. DFRobot Community. Retrieved from https://community.dfrobot.com/makelog-312073.html

[8]. Turk, S. & Muller, K. (2021). Kinetic Art Table: Polar sand plotter. Bachelor's thesis, KTH Royal Institute of Technology. Retrieved from https://kth.se/polopoly_fs/1.1078161.1622115694!/gr01rapport2021-02.pdf

[9]. Polar table design (forum thread). V1 Engineering Forum. Retrieved from https://forum.v1engineering.com/t/polar-table-design/8747/10

[10]. Machine building, Week 12 (Polargraph). Fab Academy 2025, Fab Lab Cuenca. Retrieved from https://fabacademy.org/2025/labs/cuenca/machine_building.html

[11]. MathWorks. Arduino Engineering Kit: The Drawing Robot (video series). Retrieved from https://ch.mathworks.com/videos/series/arduino-engineering-kit-the-drawing-robot.html

[12]. Sisyphus Industries. Polar Pillar Table. Retrieved from https://sisyphus-industries.com/product/polar-pillar-table/

[13]. Midwest Design Magazine. Sisyphus: The Kinetic Table That Plays Paths to Wonderment. Retrieved from https://midwestdesignmag.com/interior-spaces/sisyphus-kinetic-table-plays-paths-wonderment/

[14]. Nerdist. Kinetic Art Table Creates and Erases Endless Zen Patterns. Retrieved from https://nerdist.com/article/kinetic-art-table-creates-erases-patterns/

[15]. Pololu. A4988 Stepper Motor Driver Carrier. Retrieved from https://www.pololu.com/product/1182

[16]. Filling machine for powders (forum thread). Arduino Forum. Retrieved from https://forum.arduino.cc/t/filling-machine-for-powders/303821

[17]. Dog Food Dispenser. Instructables. Retrieved from https://www.instructables.com/Dog-Food-Dispenser

[18]. Arduino Nano DS3231 RTC: Schedule Servo Pet Feeder. ShillehTek. Retrieved from https://shillehtek.com/blogs/news/arduino-nano-ds3231-servo-pet-feeder

[19]. Ready To Draw Rangoli Making Kit. IndiaMART (Ratna Handicrafts). Retrieved from https://www.indiamart.com/ratna-handicrafts/rangoli-kit.html

[20]. Sharma Products. Rangoli designs and accessories. IndiaMART. Retrieved from https://m.indiamart.com/sharma-products/rangoli.html