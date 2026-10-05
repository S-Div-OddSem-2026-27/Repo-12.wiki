# Project Introduction 
Automated CNC Rangoli Maker using X-Y motion, stepper motors,G-code control, and a servo-based powder dispensing system 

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
### Cost Estimation Analysis

Below is the itemized Bill of Materials (BOM) cost breakdown for the Team 12 CNC Rangoli Maker prototype:

#### Table 2: Bill of Materials & Cost Estimation

| Sl. No. | Component / Sub-System | Qty | Unit Price (INR) | Total Cost (INR) |
| :---: | :--- | :---: | :---: | :---: |
| 1 | Arduino UNO R3 | 1 | ₹450 | ₹450 |
| 2 | CNC Shield V3 + A4988 Drivers | 1 set | ₹380 | ₹380 |
| 3 | NEMA 17 Stepper Motors | 2 | ₹850 | ₹1,700 |
| 4 | GT2 Belt & Pulley Kit (2m) | 1 set | ₹250 | ₹250 |
| 5 | Linear Rails / Shafts (300mm) | 4 | ₹220 | ₹880 |
| 6 | 2020 Aluminum Extrusion | 2m | ₹350 | ₹350 |
| 7 | SG90 Micro Servo | 1 | ₹120 | ₹120 |
| 8 | Vibrating DC Motor Unit | 1 | ₹60 | ₹60 |
| 9 | 3D Printed Hopper & Auger | 1 set | ₹350 | ₹350 |
| 10 | 12V 5A DC Power Adapter | 1 | ₹400 | ₹400 |
| **Total** | **Estimated Build Cost** | -- | -- | **₹4,940** |

#### Financial Evaluation
* **Calculated Cost:** ₹4,940  
* **Target Constraint:** < ₹5,000  
* **Status:** **COMPLIANT** (₹60 contingency buffer remaining)
