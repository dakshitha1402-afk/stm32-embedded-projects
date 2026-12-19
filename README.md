

https://github.com/user-attachments/assets/55d03542-3fc4-4030-acce-510eea136ad7

# 1.stm32-embedded-projects
# 🚦 STM32 Traffic Light Controller

A standalone automated traffic light sequence built using the **STM32F103C8T6 (Blue Pill)** microcontroller, programmed via **Arduino IDE** and **ST-Link V2 (SWD)**. Once flashed, the circuit runs independently using a standard 5V micro-USB power adapter.

## 🛠️ Hardware Components
* **Microcontroller:** STM32F103C8T6 (Blue Pill)
* **Programmer:** ST-Link V2 USB Dongle (SWD interface)
* **LEDs:** 1× Green, 1× Blue (or Yellow), 1× Red
* **Resistors:** 3× 1kΩ current-limiting resistors
* **Prototyping:** Full-size breadboard & jumper wires
* **Power Supply:** Standard 5V micro-USB charger (standalone operation)

## 🔌 Circuit Connections (Pinout)

| Component | STM32 Pin | Connection Details |
| :--- | :--- | :--- |
| **Green LED (+)** | `PA2` | Anode (long leg) to `PA2`; Cathode (short leg) to `GND` via 1kΩ resistor |
| **Blue/Yellow LED (+)** | `PA1` | Anode (long leg) to `PA1`; Cathode (short leg) to `GND` via 1kΩ resistor |
| **Red LED (+)** | `PA0` | Anode (long leg) to `PA0`; Cathode (short leg) to `GND` via 1kΩ resistor |
| **Common Ground** | `GND` (`G`) | Connected to the breadboard's negative (`-`) rail |

### ST-Link V2 Flashing Wiring
| ST-Link V2 Pin | STM32 Blue Pill Pin |
| :--- | :--- |
| `SWDIO` | `SWIO` |
| `GND` | `GND` |
| `SWCLK` | `CLK` |
| `3.3V` | `3.3` |

## ⚙️ Software & Flashing Notes
1. **Arduino IDE Setup:** Installed `STM32 MCU based boards` via Boards Manager (`Generic STM32F1 series` → `BluePill F103C8`, Upload Method: `STM32CubeProgrammer (SWD)`).
2. **Flashing Mode (`BOOT0 = 1`):** Moved the `BOOT0` jumper to `1` during code upload to ensure reliable SWD connection.
3. **Standalone Run Mode (`BOOT0 = 0`):** Returned `BOOT0` to `0` after flashing so the board automatically boots the saved firmware on 5V micro-USB power.

## ⏱️ Light Sequence
1. **Green LED:** ON for `5 seconds`
2. **Blue/Yellow LED:** ON for `2 seconds`
3. **Red LED:** ON for `5 seconds`
4. Repeats continuously
