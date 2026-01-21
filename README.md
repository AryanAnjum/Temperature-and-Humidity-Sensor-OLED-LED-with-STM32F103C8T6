# Temperature-and-Humidity-Sensor-OLED-with-STM32F103C8T6

This repository contains the source code for my CSE331 embedded systems project, which implements a temperature and humidity monitoring system using the DHT11 sensor and displays real-time data on an OLED screen.
An additional LED blinking indicator was implemented to visually confirm that the system is running correctly.

📌 Project Overview
This project uses the DHT11 Temperature and Humidity Sensor to measure environmental data and displays the values on an OLED display in real time.
The system is built using the STM32F103C8T6 (Blue Pill) microcontroller and developed with STM32CubeIDE.
An LED is configured to blink continuously, serving as a system activity indicator.

⚙️ Hardware Components Used
  • STM32F103C8T6 (Blue Pill)
  • DHT11 Temperature & Humidity Sensor
  • 0.96" OLED Display (I2C)
  • LED
  • STM32 ST-Link Programmer
  • Resistors, jumper wires, breadboard

🧠 Software & Tools
  • STM32CubeIDE – Code development and compilation
  • STM32 ST-Link Utility – Flashing and debugging
  • HAL Libraries – Peripheral configuration and control
  • Embedded C – Application logic

✨ Features
  • Real-time temperature measurement (°C)
  • Real-time humidity measurement (%)
  • OLED display output
  • LED blinking indicator for system status
  • Accurate sensor data acquisition
  • Modular and well-structured embedded C code

💡 LED Functionality
  • The LED blinks continuously while the system is running
  • Indicates that the main loop is executing correctly
  • Useful for debugging and visual confirmation of operation

🛠 How to Build & Run
 1. Open the project in STM32CubeIDE
 2. Connect the STM32F103C8T6 (Blue Pill) using ST-Link
 3.Build the project
 4. Flash the program to the microcontroller
 5. Power the board
 6. Observe:
   • Temperature and humidity values on the OLED display
   • LED blinking to indicate active operation

🎓 Academic Information
  • Course: CSE331L
  • Project Type: Course Project
