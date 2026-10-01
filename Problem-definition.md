# Problem Definition: Rangoli Bot

## 1. Need Statement

A need says what is lacking, without describing a solution.

There is a need for a way to produce neat, symmetric rangoli patterns quickly and repeatably. Drawing a detailed rangoli by hand takes a lot of time and skill, and the result varies from person to person.

## 2. Problem Statement

A problem statement says what is to be designed, for whom, and why, in a solution-neutral way and then narrowed to our chosen approach.

**General:** Design a low-cost system that draws rangoli patterns on a flat surface automatically.

**Specific (chosen approach):** Design and build a machine that positions a powder-dropping head using polar coordinates (arm angle and distance along the arm) and releases coloured powder only where a line is to be drawn, so that a stored pattern is reproduced without human drawing.

## 3. Users and Stakeholders

| Group | What they want |
|---|---|
| Festival and home users | Quick, neat, repeatable rangoli with little effort |
| Expo visitors and judges | A working, impressive, well-explained machine |
| Project team and guides | A machine that can be built, tested and explained within the semester |

## 4. Objectives

Objectives are what the design should achieve.

1. Draw circular and symmetric rangoli patterns automatically from a stored design.
2. Place the powder head accurately and repeatably.
3. Release powder cleanly, only where required.
4. Be low-cost and built from locally available parts.
5. Be simple to set up, load a design into, and refill.

## 5. Functions

The machine must perform these functions:

- **Rotate** the arm to a required angle.
- **Slide** the powder head to a required radius.
- **Dispense** powder on command and stop it cleanly.
- **Interpret** a design into angle, radius and dispense on/off commands.
- **Control** all movements in the right order and timing.
- **Support and power** the system safely.

## 6. Constraints

Constraints are limits the design must stay within.

| Type | Constraint |
|---|---|
| Time | One semester (planned 12 weeks); fixed expo date |
| Cost | Limited student budget (target about ₹8,000 or less) |
| Skills and team | First-semester ECE students, team of five |
| Materials and parts | Common components available locally |
| Safety | Insulated wiring; no motor connected or disconnected while powered |
| Environment | Indoor use on a flat, level surface |

## 7. Specifications (Measurable Criteria)

These are proposed targets for the team to confirm. Each one is tested at the end.

| Sl. No. | Criterion | Target | How it is tested |
|---|---|---|---|
| 1 | Drawing area | About 60 cm diameter | Measure the drawable circle |
| 2 | Position accuracy | Within about 5-7 mm | Compare drawn and commanded points |
| 3 | Repeatability | Same pattern drawn twice looks the same | Overlay two runs |
| 4 | Powder control | No drip when closed; clear lines when open | Visual check on a test line |
| 5 | Patterns | Circle and line first, then a full rangoli | Run each in turn |
| 6 | Cost | About ₹8,000 or less | Final bill of materials |
| 7 | Set-up | Load a design and start with simple steps | Timed trial by a new user |

## 8. Scope and Assumptions

**In scope:** a round surface of about 60 cm, a rotating arm with a sliding powder hopper, a controller box, and software to convert designs to commands.

**Out of scope:** outdoor or uneven ground, multi-colour switching in one run, and automatic image-to-pattern generation.

**Assumptions:** fine dry powder flows through a small funnel, the surface is flat, and the college lab is available for 3D printing and cutting.

## 9. Success Criteria

The project is successful if the machine draws a recognisable rangoli from a stored design on its own, meets the specifications above, and the team can explain its design choices and test results.

## 10. Redefined Problem Statement

After information gathering, the problem is refined as follows:

Design and build a rigid polar-coordinate machine, with a home reference and a reliable powder gate, that draws rangoli patterns automatically within the stated accuracy and cost targets.

The three refinements are:
- A **home reference** (limit switch), so commanded positions match real positions after power-up.
- A **reliable powder gate**, since powder can clog and may need an auger or vibrator.
- A **rigid arm**, since small angle errors grow toward the edge of a polar machine.