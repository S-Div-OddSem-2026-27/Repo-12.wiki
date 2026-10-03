#### Table 1: Information Collected by various sources

| Sl. No. | Components or Parts used | Mechanism / Working Principle (Mechanical) | Mechanism / Working Principle (Electronics) | Identified Links |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Stepper Motor (NEMA 17)** | 1.8° step rotational movement. | 12V DC via A4988 driver. | [Adafruit NEMA 17 Stepper Motor](https://www.adafruit.com/product/324) |
| 2 | **GT2 Belt & Pulley** | Converts rotation to linear motion. | Driven via motor shaft tensioners. | [Instructables GT2 Belt Tensioner Guide](https://www.instructables.com/3D-Printer-GT2-Belt-Tensioner/) |
| 3 | **Linear Rail Guides** | Low-friction X/Y carriage guidance. | Rigid structural carriage support. | [Mechatronics Linear Rails Guide](https://mechatronics.com/linear-rails-guide/) |
| 4 | **2020 Aluminum Extrusion** | Modular T-slot structural frame. | Grounded metallic chassis. | [Engineers Garage Hardware Mechanisms](https://www.engineersgarage.com/hardware-mechanisms/) |
| 5 | **Auger Screw Dispenser** | Archimedean screw pushes powder. | Continuous servo / DC motor driven. | [Arduino Forum Auger Powder Dispenser](https://forum.arduino.cc/t/auger-powder-dispenser/643210) |
| 6 | **Micro Servo (SG90)** | Shutter gate blocks travel flow. | Arduino PWM signal control. | [Adafruit SG90 Servo Guide](https://learn.adafruit.com/adafruit-arduino-lesson-14-servomotors) |
| 7 | **Vibrating Motor Unit** | Shakes hopper to prevent clogging. | Transistor switch via digital pin. | [Instructables Vibrating Powder Feeder](https://www.instructables.com/Vibrating-Powder-Feeder-Design/) |
| 8 | **Arduino UNO + CNC Shield** | Mounts on chassis frame. | ATmega328P running GRBL firmware. | [Arduino Official CNC Shield Guide](https://forum.arduino.cc/t/cnc-shield-v3-grbl-tutorial/521094) |
| 9 | **Material Hopper (150–200 g)** | Conical gravity feed funnel. | Mounts vibrating motor pads. | [Thingiverse Conical Powder Funnel](https://www.thingiverse.com/thing:2849102) |
| 10 | **Dispenser Nozzle (2–4 mm)** | Shapes 2–4 mm powder output. | Houses servo shutter hinge. | [Instructables Precision Nozzle Design](https://www.instructables.com/Precision-Granular-Dispenser/) |

The available direct solutions for the Rangoli Bot are
To address the need for an automated 2D Rangoli drawing device under ₹5,000, existing market solutions were evaluated: commercial Cartesian XY pen plotters 
1) provide precise coordinate control but cannot handle dry powders; food 3D printers
2) offer pressure extrusion but are restricted to liquid pastes and cost over ₹30,000; manual stencils and rollers 
3) handle powder effectively but lack computer automation; and open-source DIY granular plotters 
4)combine Cartesian gantries with Archimedean auger screws and servo shutter gates, directly inspiring Team 12's low-cost Rangoli bot design.
