# IoT Current Monitoring Board with ESP32

## 📝 Project Overview
This project involves the complete hardware design (Schematic & PCB Layout) for an IoT-based current monitoring device. The system is built around the **ESP32-WROOM-32** module, designed to collect sensor data and transmit it via Wi-Fi/MQTT. 

**Key Features:**
* Central MCU: ESP32-WROOM-32
* Communication: RS485 Interface (MAX3485)
* Power Management: Step-down converter using TPS5430 (VIN to 3.3V)
* Software: Designed in **Altium Designer**

## 🖼️ Hardware Design Previews

### 1. 3D Board View
*(Shows the physical placement and overall aesthetic of the PCB)*
![3D View](Board_3d.png)

### 2. 2D PCB Layout (Top & Bottom Layers)
*(Demonstrates routing techniques, via placement, and copper pouring)*
![Top Layer](Toplayer.png)
![Bottom Layer](Botlayer.png)

### 3. Schematic Diagram
The full logical wiring and component definitions can be found in the attached PDF:
📄 **[View Full Schematic PDF](Schematic.pdf)**

## 🛠️ Skills Demonstrated
* **Logic Design:** Symbol creation, netlist management, and electrical rule check (ERC).
* **Physical Design:** Component placement, manual routing, DRC clearance, and power plane design.
* **Documentation:** Generating manufacturing outputs (OutJob) and technical reports.