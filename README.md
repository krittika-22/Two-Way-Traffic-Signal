 🚦 Two-Way Traffic Signal Control using FSM

This project simulates and designs a Two-Way Traffic Signal System based on Finite State Machine (FSM) logic. The system controls traffic flow in two directions with proper timing and safe transitions using digital logic gates, simulated on Proteus, and laid out in EasyEDA for PCB design.

## 🛠 Tools & Technologies Used

- 🔄 FSM (Finite State Machine) – For managing signal states and transitions
- 🧠 Digital Logic – Logic gates, counters, timers
- 🧪 Proteus – Circuit simulation and validation
- 💻 EasyEDA – PCB layout and design

---

## 🎯 Objective

To design and simulate a traffic light controller that:
- Manages two-way traffic signals
- Uses FSM for systematic state transitions
- Avoids signal conflict (no simultaneous green lights)
- Is suitable for real-world PCB implementation

---

## 📈 FSM Design Overview

The controller follows a sequence of states with defined timing delays:
1. *Road A: Green | Road B: Red*
2. *Road A: Yellow | Road B: Red*
3. *Road A: Red | Road B: Green*
4. *Road A: Red | Road B: Yellow*

Each state transitions after a specific delay using digital timers/counters.

---

## 🧪 Simulation Details

- Simulated in Proteus to verify signal transitions
- Used logic gates (AND, OR, NOT), flip-flops/counters, and timers
- Signal LEDs represent Red, Yellow, Green for both roads
- Timing controlled with delay circuits (e.g., 555 timer or equivalent)

---

## 🧩 PCB Design

- Designed in EasyEDA
- Includes components like:
  - LED indicators for signal lights
  - Resistors, power rails, timing ICs (if used)
- Ensured clean routing and minimal signal overlap


---

## 📚 Learnings

- Applied FSM concepts to real-world traffic control
- Gained experience with digital logic simulation
- Practiced *PCB design* for embedded systems
