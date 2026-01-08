# 🤖 Advanced_PickAndPlace_ZoneControl (KUKA KRL)

This project is an advanced **Pick & Place** application written in **KUKA Robot Language (KRL)**.  
It demonstrates industrial programming concepts such as **dynamic position generation**, **zone occupied/free control**, **digital I/O handling**, **safety interrupts**, and **modular code structure**.

The project is designed as a realistic training example aligned with real industrial automation practices.

## 📌 Project Overview

The robot transfers multiple parts from a **source pallet** to a **destination pallet** while:

- Calculating pick and place positions dynamically
- Monitoring whether the placement zone is free or occupied
- Waiting safely if the zone is busy
- Handling errors from sensors
- Reacting safely to safety-related interrupts
- 
## ⚙️ Functional Description

The robot performs the following sequence:

1. Move to HOME position
2. Calculate pick position dynamically based on part index
3. Pick the part from the source pallet
4. Verify successful gripping (sensor check)
5. Check if the destination zone is free
6. Wait until the zone becomes available if occupied
7. Place the part on the destination pallet
8. Repeat for **N parts**
9. Return safely to HOME

## 🧠 Key Concepts Demonstrated

### ✔ Dynamic Position Generation
Pick and place positions are calculated using row/column indexing instead of fixed taught points.

X = Start.X + (column - 1) * STEP_X
Y = Start.Y + (row - 1) * STEP_Y

✔ Zone Occupied / Free Logic

The robot monitors a digital input representing zone status:

ZONE_FREE = TRUE → placement allowed
ZONE_FREE = FALSE → robot waits safely

Visual feedback is provided via indicator outputs (green/red).

✔ Digital I/O Handling

The program uses digital inputs and outputs for:

Gripper open/close control
Safety monitoring
Zone status
Optional part presence detection

✔ Error Handling

Sensor validation ensures that parts are properly picked before continuing.
If a fault is detected, the program stops safely and informs the operator.

✔ Safety Interrupts

A safety interrupt monitors the system state and immediately stops the robot if safety conditions are violated.

✔ Modular Program Structure

The logic is split into reusable subprograms:

PICK_AT()
PLACE_AT()
CHECK_PART_OK()
WAIT_ZONE_FREE()
CALC_PALLET_POS()
SAFE_STOP()

This structure reflects real industrial KUKA applications.

📂 Project Files
File	Description
Advanced_PickAndPlace_ZoneControl.src	Main robot program and subprograms
Advanced_PickAndPlace_ZoneControl.dat	Tool, base, pallet parameters, and configuration data
🔧 Configuration (DAT File)

The .dat file contains:

Tool and base definitions
Pallet dimensions (rows / columns)
Spacing between parts
Safe Z distance
Start positions for source and destination pallets
Optional feature flags

This allows easy adaptation to different layouts without changing logic.

🛡️ Safety Notes

Always test the program in T1 mode first
Verify TOOL and BASE calibration
Confirm digital I/O mapping before runnin
Ensure safety signals are correctly wired

🎯 Purpose

This project serves as a professional training example for learning:

Industrial Pick & Place logic
KUKA KRL best practices
Safe and maintainable robot programming
Process-oriented automation thinking
