# Robotic Arm with Pneumatic Suction System

## Project Overview

This project presents a **3 DOF robotic arm with a pneumatic suction system** designed to handle bagged and packed food products for packaging. The system is teleoperated via Bluetooth using a custom remote control, which allows the user to move the arm, control the suction system and trigger a predefined transport routine, as a first step towards the automation of this task.

The project integrates **mechanical design, electronic control, pneumatic systems, embedded programming, and robotic kinematics**, making it a complete mechatronic prototype and a first step towards Industry 4.0 automation of food packaging.

<img width="642" height="506" alt="brazoyctrl" src="https://github.com/user-attachments/assets/3991440d-2409-4312-83fe-59521a3ed7ab" />


---

## Main Features

- 3 DOF anthropomorphic robotic arm with parallelogram mechanism  
- Pneumatic vacuum suction cup for food handling  
- Bluetooth teleoperation using Arduino  
- Master–Slave communication architecture  
- Custom PCB design for modular electronics  
- Kinematic analysis (Forward, Inverse, Jacobian)  
- Performance testing and validation  

---

## System Architecture

### Mechanical System
- Based on EEZYbotArm MK2 model (modified base and end-effector)
- Three MG946R servomotors driving the three revolute joints: base rotation, shoulder and elbow
- Parallel mechanism keeps the end-effector horizontal
- 45 mm flat suction cup installed at the tip for food handling

### Pneumatic System
- FESTO VN vacuum generator operating at 4 bar (about 0.91 bar of vacuum)
- 45 mm flat suction cup (minimum required diameter: 11.4 mm for a 300 g load)
- 3V3 (3/2) solenoid valve, selected using flow coefficient calculations (Cv ≈ 0.23)
- Designed for loads up to approximately 300 g

### Electronic System
Two independent circuits:

1. **Robotic Arm Controller**
   - Arduino
   - HC-05 Bluetooth module
   - Three MG946R servomotors
   - Relay module that switches the 3V3 solenoid valve
   - 12 V / 5 A power supply, step-down converter and protection components

2. **Remote Control**
   - Arduino powered by a 9 V battery
   - Three potentiometers for joint control
   - Two push buttons:
     - Suction ON/OFF
     - Predefined transport routine (from the right to the left extended position)
    
   <img width="529" height="915" alt="3" src="https://github.com/user-attachments/assets/c86bab02-3655-404b-9a87-d213fdf32438" />


---

## Programming Logic

### Remote Control
- Reads potentiometer values
- Encodes each joint angle with offsets (+1000, +2000, +3000)
- Sends commands via Bluetooth
- Push buttons trigger suction or routine execution

<img width="4032" height="1960" alt="20221218_193746" src="https://github.com/user-attachments/assets/803e5602-7c78-424b-8383-c05008235fab" />


### Robotic Arm
- Decodes Bluetooth commands
- Moves corresponding servomotor
- Activates/deactivates the suction system through the relay
- Executes the predefined transport routine

<img width="1102" height="772" alt="image" src="https://github.com/user-attachments/assets/77da5e97-15e3-4066-a1e2-8031c0285eaf" />


---

## Kinematics

The robotic arm is modeled using Denavit-Hartenberg parameters.

Implemented analyses:

- Forward kinematics
- Inverse kinematics (closed-form solution using atan2)
- Jacobian matrix for velocity analysis

Link lengths:

- l0 = 9.3 cm  
- l1 = 15.2 cm  
- l2 = 15.1 cm  
- l3 = 6.8 cm  

---

## Tests and Results

### Lifting Capacity

| Weight (g) | Product          | Result     |
|----------|------------------|------------|
| 80       | Tea flavoring box | Success   |
| 145      | Tuna can         | Success    |
| 160      | Popcorn box (ACT II) | Success |
| 290      | Tuna packaging   | Success    |
| 400      | Canned product   | Partial    |
| 450      | Butter packet    | Partial    |
| 500      | Popcorn bag      | Failed     |

<img width="1305" height="738" alt="prueba3" src="https://github.com/user-attachments/assets/df85e377-06c9-4729-8ffe-849e5706fdf7" />


### Stacking Test

Stacking three tuna cans took an average of **53.4 s** over 10 trials (range: 50–60 s).

---

## Limitations

- Suction cup does not work well with smooth or soft bags
- Maximum reliable load is approximately 300g
- Performance depends on initial placement by the operator

---

## Future Improvements

- Replace servomotors with higher torque models
- Use bellows suction cups for better bag handling
- Improve automatic stacking precision
- Implement closed-loop feedback control

---

## Folder Structure

Robotic Arm with Pneumatic Suction System to Pack Bagged Food/
│
├── Paper documentation
│   ├── 3 DOF Anthropomorphic Manipulator With a Pneumatic Suction System to Pack Bagged and Packed Food.pdf
│   └── Overleaf
│       └── Manipulador_Antropomórfico_3_DOF_con_Succión_Neumática_para_Alimentos.zip
│
└── Code
    ├── Master
    │   └── Master.ino
    └── Slave
        └── Slave.ino

---

## Authors

- Sebastián Betancourt  
- Harold Lucero  
- María Fernanda Maldonado  

School of Mechatronics  
Universidad Internacional del Ecuador  

---

## Acknowledgments

Special thanks to Professors Patricio Cruz and Alexander Tirira for their academic guidance, and to Universidad Internacional del Ecuador for providing facilities and equipment.

---

## Purpose of This Repository

This repository is published **for academic and professional portfolio purposes** and is referenced in the author's résumé.


