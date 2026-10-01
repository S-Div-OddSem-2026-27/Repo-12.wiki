# Problem Definition: Rangoli Bot

## 1. Need Statement

There is a need for a quick, repeatable way to produce neat rangoli patterns without drawing every line by hand. Hand drawing takes time and skill, and the result varies from person to person.

## 2. Problem Statement

Design and build a compact, low-cost machine that automatically draws single-colour rangoli patterns with dry powder. A Cartesian (X-Y) gantry moves a powder nozzle over a 20 x 20 cm area, and the powder flows only while a line is being drawn.

## 3. Objectives (what the design must achieve)

| Row | Objective |
|---|---|
| 1 | Draw a full rangoli pattern in an acceptable time: [add drawing time] |
| 16 | Make the powder hopper easy to clean and reload (quick-release hopper) |
| 20 | Keep the total build cost under ₹5,000 |

## 4. Functions (what the machine must do)

| Row | Function | How it is achieved |
|---|---|---|
| 9 | Move the nozzle along X and Y | 2-axis Cartesian gantry driven by NEMA stepper motors |
| 2 | Keep the timing belts tight | Slotted motor mounts and adjustable tensioning screws on idler pulleys |
| 10 | Control the motion | Arduino UNO with a CNC Shield and A4988 stepper drivers |
| 11 | Dispense powder without clogging | Servo plunger with a vibrating powder feeder |
| 3 | Adjust powder flow | Change the PWM signal to the vibration motor to alter flow density |
| 13 | Prevent leakage during non-drawing moves | Servo instantly closes the nozzle during travel |
| 19 | Stop flow during travel moves in software | The Python script inserts M107 before every G0 command |
| 15 | Draw in one colour | Single-colour only; powder is swapped manually to change colour |

## 5. Constraints (limits the design must stay within)

| Row | Constraint | Limit |
|---|---|---|
| 4 | Overall size | 1 x 1 x 1 ft |
| 5 | Weight | About 2.5 kg |
| 6 | Maximum drawing area | 20 x 20 cm |
| 7 | Powder line width | 2 mm to 4 mm |
| 8 | Frame material | Extrusion rails with 3D-printed joints |
| 12 | Power supply | 12 V, 3-5 A DC adapter; consumes 20-25 W |
| 14 | Hopper capacity | 150 g to 200 g of dry powder |
| 17 | Powder type | Fine, dry powders such as white rangoli chalk powder, quartz powder or fine rice flour |
| 18 | Dispensing uniformity | Precise, uniform dispensing requires load-cell feedback |
| 20 | Cost | Under ₹5,000 |

## 6. Success Criteria

The project is successful if the machine draws a recognisable single-colour rangoli on its own, within the 20 x 20 cm area, with 2-4 mm lines and no stray powder during travel, and stays within the size, weight, power and cost limits above.

## 7. Scope

**In scope:** Cartesian gantry, powder hopper with