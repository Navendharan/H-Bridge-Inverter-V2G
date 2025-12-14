MOSFET-Based H-Bridge Inverter for V2G Systems

This project involves the design and simulation of a single-phase H-Bridge Inverter using MOSFETs, specifically tailored for Vehicle-to-Grid (V2G) and Grid-to-Vehicle (G2V) applications. It demonstrates the feasibility of bidirectional energy flow between Electric Vehicles (EVs) and the smart grid.

⚡ Key Objectives

Bidirectional Power Flow: Enable both DC-to-AC (Inverter mode for V2G) and AC-to-DC (Rectifier mode for charging).

Efficiency: Utilize MOSFETs for high switching speed and low conduction losses.

Power Quality: Implement Sinusoidal Pulse Width Modulation (PWM) to minimize Total Harmonic Distortion (THD).

🔧 System Design

Components

H-Bridge Topology: 4 MOSFET switches arranged to control polarity.

Controller: PWM generator with PI control loops for voltage and current regulation.

Filter: LC filter to smooth the output waveform and remove high-frequency switching noise.

Control Strategy

Inversion Mode: Converts battery DC voltage to synchronized AC grid voltage.

Rectification Mode: Converts grid AC to controlled DC for battery charging.

Feedback Loops: Dual-loop control (Voltage Outer Loop + Current Inner Loop) ensures stability and grid synchronization.

📈 Simulation Results (MATLAB/Simulink)

Output Stability: Generated a stable 50Hz AC waveform from a 12V-24V DC source.

THD Reduction: Significant reduction in harmonics compared to square-wave inverters.

Response: Fast transient response during mode switching (Charging <-> Discharging).

📂 How to Run

Open MATLAB.

Navigate to the project directory.

Open the .slx Simulink file (e.g., HBridge_V2G_Sim.slx).

Run the simulation and view the scope for Voltage (V_out) and Current (I_out) waveforms.

Developed by: Navendharan G & Team