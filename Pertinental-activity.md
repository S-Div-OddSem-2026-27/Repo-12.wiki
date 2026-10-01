# Pertinent Information Gathering: Rangoli Bot (XY Cartesian)

## 1. Introduction

The Rangoli Bot is a 2-axis (X-Y) CNC machine that draws rangoli patterns with dry powder. This document records what exists, what DIY projects we studied, the components we need, our observations, and a cost estimate.

## 2. Information Sources Searched

- DIY portals: Instructables, Hackster.io, Arduino Forum, Duet3D and V1 Engineering forums [1]-[13]
- Component and shop pages: Pololu, Open Electronics, Probots, IndiaMART [14]-[18]
- Technical articles on powder flow: Processing Magazine and a US patent [7], [8]

## 3. Existing Solutions

1. **Rangoli robots:** a two-servo Arduino arm that draws rangoli outlines [1], and the Vigyan Ashram machine that uses a powder extruder and accepts about 5-7 mm accuracy [2].
2. **XY pen plotters:** Arduino UNO, CNC Shield, A4988 drivers and two NEMA 17 motors running GRBL [3], [4]. One 3D-printed version has a 251 x 222 mm work area, GT2 belts on linear rods, and limit switches [5].
3. **Manual aids:** stencils and ready-to-draw kits, such as a kit at about ₹300 [17] and an 18-inch stencil at ₹65 [18]. These are cheap but need a person and limit the designs.

No low-cost XY plotter found was designed for powder. The gaps are flow control and clean start/stop gating.

## 4. DIY Projects Reviewed

**Table 1.1: DIY projects and what we learned**

| Sl. No. | Project (portal) | What we learned | Ref. |
|---|---|---|---|
| 1 | Rangoli Making Robot (Hackster) | Design stored as coordinates; servo arm has a small area | [1] |
| 2 | Rangavalli machine (Fab Academy) | Powder extruder; 5-7 mm accuracy acceptable | [2] |
| 3 | Pen Plotter (Instructables) | UNO + CNC Shield + A4988 + GRBL; homing switches | [3] |
| 4 | CNC plotter with Arduino and GRBL (Luis Llamas) | GRBL acts as a G-code interpreter; servo for pen lift | [4] |
| 5 | Low-cost CNC pen plotter (CGTrader) | NEMA 17 + GT2 belt on rods, 12 V supply, 1/16 microstepping | [5] |
| 6 | Simplest CNC plotter (Hackster) | Aluminium pipe frame, plywood base, servo pen lift | [6] |
| 7 | Ratholing and bridging (Processing Magazine) | Vibration and fluidisation keep powder flowing | [7] |
| 8 | Bulk powder flow patent (USPTO) | Vibration reduces cohesion between particles | [8] |
| 9 | Filling machine for powders (Arduino Forum) | Servo can open a port; auger or vibrator stops clogging | [9] |
| 10 | Automated powder dispenser (Hackster) | SG90 servo with a load cell and HX711 to dispense by weight | [10] |
| 11 | Dog Food Dispenser (Instructables) | Auger (screw) as a metered dispenser | [11] |
| 12 | Servo pet feeder (ShillehTek) | Power the servo from a stable 5 V supply | [12] |
| 13 | CoreXY belt pattern (Duet3D forum) | Slotted motor mounts and a thumb screw push the mount to tension belts | [13] |
| 14 | GT2 idler pulley (Probots) | Idler guides or tensions a belt; mounts on a slotted bracket | [14] |
| 15 | A4988 driver (Pololu) | 2 A per coil, 1/16 microstepping, adjustable current limit | [15] |
| 16 | CNC Shield (Open Electronics) | Takes A4988 drivers, 12-36 V supply, limit switch connectors, GRBL compatible | [16] |

## 5. Components and Sub-components

**Table 1: Components, working principle and category**

| Sl. No. | Component | Mechanism / working principle | Electronics | Mechanical | Ref. |
|---|---|---|---|---|---|
| 1 | NEMA 17 stepper motors (x2) | Move in countable steps to position X and Y | Yes | Yes | [3], [5] |
| 2 | A4988 drivers (x2) | Convert STEP/DIR pulses into motor power; adjustable current limit (limit = VREF x 2.5) | Yes | No | [15] |
| 3 | Arduino UNO + CNC Shield | Runs GRBL and turns G-code into stepper signals | Yes | No | [3], [16] |
| 4 | Servo (plunger / gate) | Opens and closes the nozzle on command | Yes | Yes | [12] |
| 5 | Vibration motor (PWM) | Vibration breaks bridging and rat-holing; PWM sets flow density | Yes | Yes | [7], [8] |
| 6 | Powder hopper (quick-release) | Gravity feed from a funnel; removable for cleaning | No | Yes | [9] |
| 7 | GT2 belts, pulleys, idlers | Convert motor rotation into linear gantry motion | No | Yes | [5], [14] |
| 8 | Slotted motor mounts + tension screws | Keep belts tight | No | Yes | [13] |
| 9 | Extrusion rails + 3D-printed joints | Light, rigid frame | No | Yes | [6] |
| 10 | Limit switches | Give a home position | Yes | Yes | [3], [5] |
| 11 | Power supply (12 V, 3-5 A) | Powers motors and logic | Yes | No | [16] |
| 12 | Load cell + HX711 (optional) | Measures powder weight for uniform dispensing | Yes | No | [10] |
| 13 | Vector-to-G-code script | Converts designs to G-code with flow on/off (M107 before each G0) | Yes | No | [4] |

## 6. Direct Solutions

![Fig. 1 Rangoli Making Robot [1]](images/fig1.png)
*Fig. 1 Rangoli Making Robot [1]*

![Fig. 2 Rangavalli machine [2]](images/fig2.png)
*Fig. 2 Rangavalli machine with powder extruder [2]*

![Fig. 3 Arduino CNC pen plotter [3]](images/fig3.png)
*Fig. 3 Arduino CNC pen plotter [3]*

![Fig. 4 Rangoli stencil and kit [17], [18]](images/fig4.png)
*Fig. 4 Rangoli stencil and kit [17], [18]*

## 7. Observations (Local Market, Online Market, Labs)

**Table 2: Observations**

| Sl. No. | Where observed | What was observed | Idea for our project | Image |
|---|---|---|---|---|
| 1 | [Local rangoli shop] | [Powder types, fineness] | [Choose powder, test flow] | Fig. 5 |
| 2 | [Hardware shop] | [Extrusion rails, rods, belts] | [Choose frame parts] | Fig. 6 |
| 3 | [Electronics shop / online store] | [Motors, drivers, servos, vibration motors] | [Confirm availability and cost] | Fig. 7 |
| 4 | [College lab] | [3D printer, workshop tools] | [Print joints and hopper] | Fig. 8 |
| 5 | [Festival rangoli / competition] | [Pattern size, line width] | [Check the 4 mm minimum line] | Fig. 9 |

## 8. Cost Estimation

Prices are approximate planning estimates. Replace them with real quotes and cite them.

**Table 3: Estimated bill of materials**

| Sl. No. | Item | Qty | Est. cost (INR) |
|---|---|---|---|
| 1 | Arduino UNO | 1 | 550 |
| 2 | CNC Shield | 1 | 250 |
| 3 | A4988 drivers | 2 | 200 |
| 4 | NEMA 17 stepper motors | 2 | 1,300 |
| 5 | Extrusion rails | about 1.5 m | 600 |
| 6 | 3D-printed joints | - | 150 |
| 7 | GT2 belt, pulleys, idlers | 1 set | 450 |
| 8 | Carriage wheels / bearings | 1 set | 300 |
| 9 | Servo | 1 | 100 |
| 10 | Vibration motor | 1 | 60 |
| 11 | Hopper and nozzle | 1 | 100 |
| 12 | 12 V, 5 A power adapter | 1 | 450 |
| 13 | Wires and limit switches | - | 200 |
| 14 | Rangoli powder | few packets | 150 |
| | **Total (approx.)** | | **about 4,900** |

A load cell with HX711 (optional, about ₹250) would take the total just over ₹5,000. For comparison, a ready-to-draw rangoli kit costs about ₹300 [17].

## 9. Key Findings

1. **Powder flow is the main problem.** Powder can rat-hole and bridge, and vibration is the standard fix [7], [8].
2. **Vibration should be controllable.** Fixed vibration does not suit every powder [8], so we use PWM to tune flow.
3. **Gate during travel.** Standard plotters have no powder gate, so a servo that closes the nozzle and a G-code step that stops flow before each G0 are needed.
4. **Belt tension matters.** Slotted motor mounts with tension screws give adjustable tension [13].
5. **Reuse GRBL.** Existing XY plotters already run GRBL on UNO + CNC Shield + A4988 [3], [4].
6. **Protect the electronics.** Set the A4988 current limit first, never connect a motor while powered, and power the servo from a stable 5 V [12], [15].

## 10. References

[1]. RoboticsEveryDay. Drawing Robot | Arduino Servo Robot | Rangoli Making Robot. Hackster.io. Retrieved from https://www.hackster.io/RoboticsEveryDay/drawing-robot-arduino-servo-robot-rangoli-making-robot-7e3d60

[2]. Fab Lab Vigyan Ashram. (2016). Rangavalli / Rangoli making machine. Fab Academy. Retrieved from https://archive.fabacademy.org/archives/2016/fablabvigyanashram/teamWork/machine.html

[3]. Pen Plotter: Gcode Controlled Drawing Plotter with Arduino. Instructables. Retrieved from https://instructables.com/Pen-Plotter

[4]. Llamas, L. How to Build a CNC Plotter with Arduino and GRBL. Retrieved from https://www.luisllamas.es/en/arduino-cnc-plotter-drawer/

[5]. Low-Cost CNC Pen Plotter: Arduino UNO + GRBL + 3D Printed Frame. CGTrader. Retrieved from https://www.cgtrader.com/3d-print-models/gadgets/other/cnc-pen-plotter-3d-printed-parts-arduino-grbl-drawing-machine

[6]. ProMaker_101. Simplest CNC Plotter Making. Hackster.io. Retrieved from https://hackster.io/ProMaker_101/simplest-cnc-plotter-making-9f283d

[7]. Understanding ratholing and bridging phenomena in bulk powder feeding. Processing Magazine (Dec 2023). Retrieved from https://www.processingmagazine.com/material-handling-dry-wet/weighers-feeders/article/53079307/understanding-ratholing-and-bridging-phenomena-in-bulk-powder-feeding

[8]. Systems, devices, and methods for promoting bulk powder flow. US Patent 11167942. Retrieved from https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11167942

[9]. Filling machine for powders (forum thread). Arduino Forum. Retrieved from https://forum.arduino.cc/t/filling-machine-for-powders/303821

[10]. proprietor. Automated powder dispenser. Hackster.io. Retrieved from https://www.hackster.io/proprietor/automated-powder-dispenser-8d07d3

[11]. Dog Food Dispenser. Instructables. Retrieved from https://www.instructables.com/Dog-Food-Dispenser

[12]. Arduino Nano DS3231 RTC: Schedule Servo Pet Feeder. ShillehTek. Retrieved from https://shillehtek.com/blogs/news/arduino-nano-ds3231-servo-pet-feeder

[13]. CoreXY belt pattern (forum thread). Duet3D Forum. Retrieved from https://forum.duet3d.com/post/77388

[14]. Aluminium GT2 Timing Idler Pulley for 6mm Belt, 20 Tooth, 5mm Bore. Probots. Retrieved from https://probots.co.in/aluminium-gt2-timing-idler-pulley-for-6mm-belt-20-tooth-5mm-bore.html

[15]. Pololu. A4988 Stepper Motor Driver Carrier. Retrieved from https://www.pololu.com/product/1182

[16]. CNC Shield for Arduino. Open Electronics. Retrieved from https://oe2.open-electronics.org/?p=56752

[17]. Ready To Draw Rangoli Making Kit. IndiaMART (Ratna Handicrafts). Retrieved from https://www.indiamart.com/ratna-handicrafts/rangoli-kit.html

[18]. Sharma Products. Rangoli designs and accessories. IndiaMART. Retrieved from https://m.indiamart.com/sharma-products/rangoli.html