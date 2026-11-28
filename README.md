Smart Industrial Safety Monitoring System using LPC2129
Project Overview
This project is an embedded-based safety monitoring system developed
using the LPC2129 microcontroller. It monitors temperature, worker
movement, and fire/flame conditions. The system displays the temperature
and overall safety status on a 16x2 LCD and sends monitoring information
through UART serial communication.

The system classifies the environment into three states:
- SAFE -- Normal operating condition.
- WARNING -- Temperature is 40°C or above, or worker movement is
  detected.
- DANGER -- Temperature is 50°C or above, or a flame is detected.
Three LED indicators are configured for the SAFE, WARNING, and DANGER
states.
Features
- Reads the analog temperature-sensor signal through ADC channel 0.
- Detects worker movement using a PIR sensor.
- Detects fire/flame using a flame sensor.
- Displays temperature and system status on a 16x2 LCD in 4-bit mode.
- Transmits temperature, worker detection, flame detection, and system
  status through UART0.
- Updates the monitoring information once per second.
- Uses separate driver functions for ADC, LCD, UART, and delay
  operations.
Hardware Requirements
The source code indicates the use of the following hardware:
- LPC2129 microcontroller / compatible LPC21xx development board
- Analog temperature sensor connected to ADC channel 0
- PIR motion sensor
- Flame sensor
- 16x2 LCD
- Three LEDs (green, yellow, and red)
- Suitable power supply
- UART-to-USB interface or serial communication interface for viewing
  UART output
- Connecting wires and breadboard / development-board connections
Check the pin connections and sensor output levels against your actual
circuit before powering the hardware. The source code uses specific
GPIO and LCD pin assignments.

Software Requirements
- Embedded C toolchain that supports the LPC21xx device
- LPC21xx device header (lpc21xx.h)
- Serial terminal software for viewing UART0 output
- LPC2129 development board and programming/debugging setup
Pin and Peripheral Usage in the Source Code
  Peripheral / Signal   Configuration in source
  ADC                   ADC channel 0
PIR sensor            P0.30
Flame sensor          P0.5 (active-low detection in the code)
Green LED             P0.0
Yellow LED            P0.1
Red LED               P0.2
UART0                 TXD0 and RXD0 pins selected through PINSEL0
LCD                   4-bit interface using Port 1 pins configured by the LCD driver

The LCD driver configures Port 1 using IODIR1 = 0xFE << 16. Refer to
the circuit diagram and board pinout for the exact LCD data and control
connections.
Project File Structure
Smart-Industrial-Safety-Monitoring/
│
├── main.c             # Main application: reads sensors and determines status
├── header.h           # LPC21xx header, data types, and function declarations
├── adc driver.c       # ADC initialization and ADC reading functions
├── delay.c            # Millisecond delay function using Timer 0
├── lcd_driver.c       # 4-bit LCD driver and display functions
└── uart0_driver.c     # UART0 initialization and transmit/receive functions
Working Principle
1. The microcontroller initializes the GPIO pins, ADC, UART0, and LCD.
2. ADC channel 0 is read to obtain the analog sensor value.
3. The program converts the ADC reading into a temperature value using
   the conversion formula present in main.c.
4. The PIR input is checked to determine whether worker movement is
   detected.
5. The flame-sensor input is checked. In the current code, a LOW input
   is treated as flame detection.
6. The system selects a status according to these conditions:
   - DANGER: temperature is at least 50°C, or flame is detected.
   - WARNING: temperature is at least 40°C, or PIR movement is
     detected, provided the DANGER condition is not true.
   - SAFE: none of the above conditions is true.
7. The LCD displays the temperature and status.
8. UART0 transmits the temperature, worker detection, flame detection,
   and status.
9. The program repeats after a delay of approximately one second.
UART Output Format
The program sends information in a format similar to:
Temperature: 35 C
Worker: YES
Fire: NO
Status: WARNING
-------------------
The values shown above are only an example; actual output depends on the
sensor readings.
Temperature Conversion
The current application uses this formula:
temperature = ((adc_value * 3.3f) / 1023.0f) * 100.0f;
This assumes a 10-bit ADC reading and a 3.3 V reference, with the sensor
scaling represented by the formula. Confirm that this conversion matches
the temperature sensor used in your hardware.
How to Build and Run
1. Clone or download this repository.
2. Open the project files in an LPC21xx-compatible embedded C
   development environment.
3. Ensure the LPC21xx device header and device-specific build settings
   are available.
4. Add all the .c source files to the project.
5. Ensure the header file is named header.h and is included by the
   source files.
6. Build the project and resolve any toolchain or device-configuration
   issues.
7. Connect the LPC2129 board and program the generated firmware.
8. Open a serial terminal configured for 9600 baud to view UART0
   output.
9. Test the sensors under safe, controlled conditions and verify the
   LCD, serial output, and LED indications.
Important Notes
- The UART initialization in main.c is called with a baud rate of
  9600.
- The delay driver uses Timer 0 and assumes the clock configuration
  used by the source code.
- The temperature formula is sensor-dependent and should be calibrated
  for the actual sensor.
- Sensor polarity and GPIO wiring must match the assumptions in the
  program.
- This is an educational embedded-system project. It should not be
  used as the only protection or alarm system in a real industrial
  environment.
Future Improvements
- Add temperature-sensor calibration.
- Add a buzzer or dedicated alarm output for danger conditions.
- Add data logging for temperature and sensor events.
- Improve fault detection for disconnected or malfunctioning sensors.
- Add a circuit diagram, photographs, and a demonstration video to the
  repository.
Author
Your Name: Pranesh P

Update this section with your name, department, institution, and project
details if required.
