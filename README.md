🚦 Traffic Light Controller using VHDL
📌 Project Overview
This project implements a Traffic Light Controller using VHDL based on Finite State Machine (FSM) concepts.
The design simulates a real-world traffic signal system controlling Red, Yellow, and Green lights in a fixed sequence using a clock and reset signal.
The project is developed, simulated, and verified using AMD Xilinx Vivado 2020.2.
🎯 Objective
To understand FSM-based digital design
To implement state transitions using VHDL
To verify functionality using a testbench
To gain hands-on experience with Vivado simulation workflow
🧠 Design Concept
The controller follows a Moore FSM, where outputs depend only on the current state.
Traffic Light States:
RED – Stop
GREEN – Go
YELLOW – Ready / Warning
Each state stays active for a predefined number of clock cycles before transitioning to the next state.
🔌 Input & Output Ports
🔹 Inputs
clk      System clock
rst      Active-high reset
🔹 Outputs
red      Red traffic light
yellow   Yellow traffic light
green     Green traffic light
🛠 Tools & Technologies
Language: VHDL
Simulation Tool: Xilinx Vivado 2020.2
Design Style: FSM (Moore Machine)
📂 Project Structure
Copy code

traffic_controller/
│
├── traffic_controller.vhd        # Main VHDL design
├── traffic_controller_tb.vhd     # Testbench
├── README.md                     # Project documentation
▶️ Simulation & Verification
A dedicated testbench is written to generate:
Clock signal
Reset pulse
Output waveforms are analyzed to verify:
Correct state transitions
Proper activation of Red, Yellow, and Green signals
The simulation confirms that:
Only one light is ON at a time
State sequence follows RED → GREEN → YELLOW → RED
📸 Output Waveforms
Simulation waveforms clearly show:
Clock toggling
Reset initialization
Correct timing of traffic lights
(Waveform screenshots can be added here if required)
📚 Learning Outcomes
Strong understanding of FSM implementation in VHDL
Practical experience with clocked sequential logic
Ability to write and verify testbench code
Confidence in using Vivado simulation tools
🚀 Future Enhancements
Add pedestrian crossing signals
Implement configurable timing using counters
Extend design for 4-way junction
FPGA hardware implementation
👤 Author
Gunti Siva Kumar
B.Tech – Electronics & Communication Engineering
FPGA / VHDL Enthusiast
📧 Email: sshivakumark3@gmail.com
🔗 GitHub: https://github.com/shivakumar777-rgb
