#### Table 1: Information Collected by various sources

| Sl. No. | Components or Parts used | Mechanism / Working Principle (Mechanical) | Mechanism / Working Principle (Electronics) | Identified Links |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Stepper Motors (NEMA 17)** | Rotates in 1.8° steps for precise positioning. | Driven by 12V DC A4988 driver modules. | [Adafruit NEMA 17 Stepper Motor](https://www.adafruit.com/product/324) |
| 2 | **GT2 Timing Belt & Pulley System** | Converts motor rotation into linear carriage motion. | Driven mechanically with adjustable belt tensioners. | [Instructables GT2 Belt Tensioner Guide](https://www.instructables.com/3D-Printer-GT2-Belt-Tensioner/) |
| 3 | **Linear Rail Guides** | Guides low-friction linear translation along X/Y axes. | Provides rigid structural carriage support. | [Mechatronics Linear Rails Guide](https://mechatronics.com/linear-rails-guide/) |
| 4 | **Aluminum Extrusion Frame (2020)** | Rigid modular frame with T-slots for mounting. | Grounded metallic framework for machine structure. | [Engineers Garage Hardware Mechanisms](https://www.engineersgarage.com/hardware-mechanisms/) |
| 5 | **Auger Screw Dispenser** | Rotating Archimedean screw pushes dry powder down. | Driven by a small continuous rotation servo or DC motor. | [Arduino Forum Auger Powder Dispenser](https://forum.arduino.cc/t/auger-powder-dispenser/643210) |
| 6 | **Micro Servo Motor (SG90)** | Actuates shutter gate to stop flow on travel moves. | Controlled via PWM signal from Arduino. | [Adafruit SG90 Servo Guide](https://learn.adafruit.com/adafruit-arduino-lesson-14-servomotors) |
| 7 | **Vibrating Motor Mechanism** | Shakes hopper wall to break powder bridges and prevent clogging. | Triggered via transistor switch from Arduino digital pin. | [Instructables Vibrating Powder Feeder](https://www.instructables.com/Vibrating-Powder-Feeder-Design/) |
| 8 | **Arduino UNO + CNC Shield V3** | Mounts on frame and directs axis motion. | ATmega328P running GRBL firmware at 12V DC input. | [Arduino Official CNC Shield Guide](https://forum.arduino.cc/t/cnc-shield-v3-grbl-tutorial/521094) |
| 9 | **Material Hopper (150–200 g)** | Conical funnel guiding powder down by gravity. | Houses vibrating motor contact pads. | [Thingiverse Conical Powder Funnel](https://www.thingiverse.com/thing:2849102) |
| 10 | **Dispenser Nozzle (2–4 mm)** | Directs powder outlet to form 2–4 mm lines. | Houses micro servo shutter gate hinge. | [Instructables Precision Nozzle Design](https://www.instructables.com/Precision-Granular-Dispenser/) |