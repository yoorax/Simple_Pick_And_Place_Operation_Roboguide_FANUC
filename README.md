# Roboguide Simulation: Pick & Place with R-2000iC/165F

![Project Status](https://img.shields.io/badge/Status-Completed-success) ![Software](https://img.shields.io/badge/Software-Fanuc_Roboguide-blue) ![Robot](https://img.shields.io/badge/Robot-Fanuc_R--2000iC%2F165F-yellow)

## Project Overview
This repository contains a **Fanuc Roboguide** simulation project demonstrating a **Simple Pick and Place Operation**.

The project simulates an industrial automation cell where a heavy-duty **Fanuc R-2000iC/165F** robot transfers workpieces (boxes) from a conveyor belt onto a stationary pallet. This simulation was developed to master Tool Center Point (TCP) setup, User Frame calibration, and the execution of precise pick-and-drop sequences. A key focus was placed on developing efficient and flexible motion programming by recording optimized robot targets to ensure smooth path execution.
---

## Cell Layout

### Isometric View 
<img width="1038" height="630" alt="image" src="https://github.com/user-attachments/assets/ca5e8331-c9d0-40b7-a583-54bd562e397c" />

### Program view
<img width="1020" height="653" alt="image" src="https://github.com/user-attachments/assets/3e758d9f-d419-412d-afad-21c47dbe5667" />

---

## Simulation Demo 

https://github.com/user-attachments/assets/e64d71e4-e6a2-4c29-be25-5b5c15f1b212

## Technical Specifications

### 1. Robot Model: Fanuc R-2000iC/165F
* **Type:** 6-Axis Articulated Robot
* **Payload:** 165 kg (Heavy payload class)
* **Reach:** 2655 mm
* **Application:** Ideal for spot welding, palletizing, and material handling.

### 2. Cell Components
* **In-feed Conveyor:** Simulates the arrival of raw material.
* **Part:** Standard Box (simulated payload).
* **End of Arm Tooling (EOAT):** Vacuum/Gripper simulation attached to the robot flange.
* **Output:** Standard Wooden Pallet.
