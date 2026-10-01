# Problem Definition: Rangoli Bot (XY Cartesian)
## 1. Need Statement

Rangoli is a culturally rich floor art, but drawing complex geometric patterns by hand is time-consuming, physically demanding and needs high artistic skill. There is a need for a quick, repeatable way to produce neat rangoli patterns without drawing every line by hand.

## 2. Problem Statement

Existing 2D CNC plotters draw well with pens or liquid ink, but adapting them to dry powder creates material-handling problems:

- **Powder flow:** particles clump and cake, and powder channels through the middle of the hopper while sticking to the walls ("rat-holing"). This causes nozzle clogging and erratic gravity flow.
- **No flow gating:** standard plotters cannot cleanly start and stop powder during rapid travel moves (G0), so they leave powder trails and blobs on the canvas.
- **Line width and frame flex:** artwork must allow for a minimum physical line width of about 4 mm and for small frame deflections.

**Goal:** Design, build and calibrate a low-cost, automated 2-axis CNC Rangoli Bot that converts digital 2D vector designs into powder floor art. It uses active flow control, with a vibration motor to fluidise the powder and a servo-driven plunger to gate the flow, to remove clogging and unwanted trails within a strict budget.

## 3. Objectives (what the design must achieve)

1. Draw a full rangoli pattern in an acceptable time: [add drawing time].
2. Make the powder hopper easy to clean and reload (quick-release hopper).
3. Keep the total build cost under ₹5,000.

## 4. Functions (what the machine must do)

| Function | How it is achieved |
|---|---|
| Move the nozzle along X and Y | 2-axis Cartesian gantry driven by NEMA stepper motors |
| Keep the timing belts tight | Slotted motor mounts and adjustable tensioning screws on idler pulleys |
| Control the motion | Arduino UNO with a CNC Shield and A4988 stepper drivers |
| Dispense powder without clogging | Servo plunger with a vibrating powder feeder |
| Adjust powder flow | Change the PWM signal to the vibration motor to alter flow density |
| Prevent leakage during non-drawing moves | Servo instantly closes the nozzle during travel |
| Stop flow during travel in software | Python script inserts M107 before every G0 command |
| Draw in one colour | Single colour only; powder is swapped manually to change colour |

## 5. Constraints (limits the design must stay within)

| Constraint | Limit |
|---|---|
| Overall size | 1 x 1 x 1 ft |
| Weight | About 2.5 kg |
| Maximum drawing area | 20 x 20 cm |
| Powder line width | 2 mm to 4 mm |
| Frame material | Extrusion rails with 3D-printed joints |
| Power supply | 12 V, 3-5 A DC adapter; 20-25 W |
| Hopper capacity | 150 g to 200 g of dry powder |
| Powder type | Fine, dry powder: white rangoli chalk powder, quartz powder or fine rice flour |
| Flow uniformity | Precise, uniform dispensing requires load-cell feedback |
| Cost | Under ₹5,000 |

## 6. Success Criteria

The machine draws a recognisable single-colour rangoli on its own within the 20 x 20 cm area, with 2-4 mm lines and no stray powder during travel moves, and stays within the size, weight, power and cost limits above.

## 7. Scope

**In scope:** Cartesian gantry, powder hopper with servo plunger and vibration feeder, Arduino-based control, and a script that converts vector designs into G-code.

**Out of scope:** multi-colour drawing in one run and areas larger than 20 x 20 cm.