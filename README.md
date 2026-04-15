# 4Q-DC-Motor-Drive
Four-quadrant chopper-fed DC motor drive — closed-loop control simulation in MATLAB/Simulink

Closed-loop simulation of a separately-excited DC motor driving a constant-torque load, implemented in MATLAB/Simulink as part of ESL263 (Power Electronics) at IIT Delhi.

Highlights
- Cascaded current and speed control loops with PI controllers
- Switching frequency: 2 kHz
- Sized 2.29 mH external smoothing inductor (3.29 mH total) to keep 
  peak-to-peak armature current ripple within 10%
- Operation analyzed across all four torque-speed quadrants

Files
- `ESL263_Project_1_Report-10.pdf` — full project report with derivations, 
  control design, and simulation results
