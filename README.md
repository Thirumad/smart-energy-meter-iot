# Project Report: Smart Energy Meter using IoT

An IoT-based energy meter that measures voltage, current, power and energy consumption and shows the readings in real time over a Wi-Fi connection.

## Objective
- Replace manual meter reading with automatic, real-time monitoring.
- Monitor consumption wirelessly over Wi-Fi.
- Help users track and reduce their electricity usage.

## Main Components
| Component | Purpose |
|---|---|
| Microcontroller with Wi-Fi | Processes sensor data and sends it wirelessly |
| Current sensor | Measures load current |
| Voltage sensor | Measures supply voltage |
| Power supply | Powers the circuit |

## Working Principle
1. The voltage and current sensors read the load values.
2. The microcontroller calculates power (P = V x I) and energy (kWh) over time.
3. The microcontroller connects over Wi-Fi and sends the readings in real time.
4. The user connects to the Wi-Fi link and views the live readings on a phone or computer.

## Tools
Arduino IDE, Proteus, Embedded C/C++

## Results
- Voltage, current, power and energy are monitored in real time over Wi-Fi.
- Manual meter reading is no longer needed.

## Images
Add your block diagram, circuit diagram and hardware photo in the `images` folder.

## Repository Structure
```
smart-energy-meter-iot/
├── code/
├── images/
├── docs/
└── README.md
```

## Future Scope
- Cloud data logging and dashboard.
- Automatic bill calculation with SMS or email alerts.
- Overload protection and load control.

## Author
Thirumurugan R
B.E. Electrical and Electronics Engineering, Mahendra College of Engineering, Salem
Email: rthirumurugan19@gmail.com
LinkedIn: https://www.linkedin.com/in/thiru-murugan-b16aa82a3
GitHub: https://github.com/Thirumad
