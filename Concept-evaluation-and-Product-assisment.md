# Concept Evaluation (Pugh Matrix)

Five automated Rangoli dispenser concepts were evaluated against **Design 1** (baseline datum = `0`) using a weighted Pugh scale (`++` = +2, `+` = +1, `0` = 0, `-` = -1, `--` = -2)[cite: 1, 4].

| Objective | Weight | D1: Belt + Auger (Datum) | D2: Polar Arm | D3: Vibrating Feeder | D4: CNC + Servo Funnel | D5: Rack & Pinion |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Safety** | **9** | `0` | `+` *(+9)* | `++` *(+18)* | `++` *(+18)* | `+` *(+9)* |
| **Ease of use** | **7** | `0` | `-` *(-7)* | `+` *(+7)* | `++` *(+14)* | `--` *(-14)* |
| **Portability** | **5** | `0` | `++` *(+10)* | `-` *(-5)* | `-` *(-5)* | `--` *(-10)* |
| **Use of standard** | **6** | `0` | `-` *(-6)* | `-` *(-6)* | `+` *(+6)* | `-` *(-6)* |
| **Cost** | **6** | `0` | `+` *(+6)* | `-` *(-6)* | `--` *(-12)* | `--` *(-12)* |
| **Score (+)** | — | **0** | **+25** | **+25** | **+38** | **+9** |
| **Score (-)** | — | **0** | **-13** | **-17** | **-17** | **-42** |
| **Total Score** | — | **0** | **+12** | **+8** | **+21** | **-33** |

### Key Justifications
* **Safety (9):** **D3** and **D4** (`++`) feature enclosed linear rails and emergency/instant stop buttons[cite: 1, 2, 5]; **D2** and **D5** (`+`) have stop switches but exposed moving arms/gears[cite: 1, 3, 6].
* **Ease of Use (7):** **D4** (`++`) and **D3** (`+`) offer onboard controllers and automated powder feeding[cite: 1, 2, 5]; **D2** (`-`) and **D5** (`--`) require manual screw/knob flow tuning[cite: 1, 3, 6].
* **Portability (5):** **D2** (`++`) uses a compact frameless polar base[cite: 1, 3]; **D3** (`-`), **D4** (`-`), and **D5** (`--`) use heavy metal rails and rigid frames[cite: 1, 2, 5, 6].
* **Standard Parts (6):** **D4** (`+`) uses standard CNC profiles and G-code hardware[cite: 1, 5]; **D2**, **D3**, and **D5** (`-`) need custom turntables, vibrating feeders, or housings[cite: 1, 2, 3, 6].
* **Cost (6):** **D2** (`+`) uses a single radial arm[cite: 1, 3]; **D3** (`-`), **D4** (`--`), and **D5** (`--`) require expensive linear guides, high-torque steppers, or machined racks[cite: 1, 2, 5, 6].

### Winner: Design 4 (Score: +21)
**Design 4** is selected because it achieves top ratings (`++`) in the two highest-weighted criteria—**Safety (9)** and **Ease of Use (7)**—via dual instant-stop buttons, precision CNC linear guides, onboard G-code scaling, and a clog-free servo-gated funnel[cite: 1, 5].