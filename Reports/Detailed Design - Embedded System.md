## Function of the Embedded Subsystem
The embedded subsystem
Drive the screen, read inputs from the buttons, power both types of USB ports, read in data from ADCs and BMS, contain a digitally controlled variable DC power supply.

## Specifications and Constraints

The subsystem requires a suitable microcontroller to satisfy the function desired from the subsystem. The microcontroller must:  
1. Be able to communicate to the screen using a suitable protocol. 
2. Be able to process inputs from the outward facing buttons.
3. Accept data from external ADCs for the Inverter Subsystem output, and solar panel voltage.
4. Accept data from the Power Management Integrated Circuit (PMIC)
5. Toggle MPPT for the PMIC using a suitable protocol to edit the registers in the PMIC.

The subsystem requires a screen to display information to the user of the device. The screen must:  
1. Display at greater than 10 frames per second
2. Display video in color
3. Display in a resolution greater or equal to 640x480p to display 110-120V 60Hz AC waveform.
4. Be inherently water resistant or be able to be sealed behind a clear panel to satisfy water resistance requirements.

The subsystem requires an input method. This must:
1. Have more than one button to navigate the menu(s) shown on screen.
2. Provide intuitive controls that any user should understand with only prior knowledge of button controlled devices.
3. Be constantly shieled or have a cover to maintain water resistance.

The subsystem includes two USB Type C Power Delivery ports (USB PD), one charging only 5V Type A USB dedicated charging port (USB DCP), and one USB port for data communication with the microcontroller(port type tbd). These ports shall:  
1. Comply with relevant standards from the USB-IF
2. Have short and overcurrent protection.
3. Have plugs, covering flaps, and or be angled downward to meet the water resistance standards
4. Use a commerically available board or integrated circuit to handle the power negotiation to any connected devices for USB PD (max wattage tbd).
5. Implement the correct method to handle USB DCP.
6. Properly connect to the data port to the microcontroller.

The subsystem contains a digitally controlled variable DC power supply. The subsystem shall:  
1. Use a switching regulator and filter to deliver clean DC voltages from 0 to 12V to 4mm banana plugs on the exterior of the device.
2. Have short and overcurrent protection on the external ports
3. Use a digital potentiometer if selected switching regulator is voltage controller
4. Deliver up to 1 A to connected devices

### Constraints Table
|Constraint|Rationale|
|-|-|
|USB PD charing protocol for USB Type C port(s)| To handle power negotioation with USB PD devices, the Type C receptacles shall comply with the USB IF's latest version of the USB PD standard|
|USB DCP charging protocol for USB Type A port(s)| To enable the USB type A ports to output more than the default USB Type A ports' 5v 0.5A, the USB Type A ports shall follow the USB IF's USB charging plan specification for USB DCP to enable 5V 1.5A charging without a data line.|
|NEMA 3R and IEC IP23 Ratings for Water Resistance|To maintain the water resistance of the entire enclosure, the exposed face and ports shall have permanent sealing and spring loaded coverings where necessary to maintain the gravity based water resistance ratings.|
|FCC Title 47 Part 15| With or without wireless capablity, the subsystem contains high freqeuncy and shall not create harmful interference and must accept any harmful interference|

## Trade Study
### Deciding how to drive the embedded subsystem 
The embedded system requires some form of computer to drive the screen, user input, and internal connections to the ADCs, PMIC, and variable DC power supply. Looking at devices that drive screens and handle data, a microcontroller is the minimum viable method to solve this issue. There exist solutions more capable but also more expensive, such as a System on Chip (SoC) or single board computer (SBC). The table below compares some of these options to show the reasoning for selection a 32-bit microcontroller.
|Type|Example|Cost|Available as single IC? |Typical Power Draw|Clockspeed|
|-|-|-|-|-|-|
|8-Bit Microcontroller|ATmega328P [1] |$2.89 [2] | Yes | 5-15 mW | 16MHz |
| 32-Bit Microcontroller  | RP2350 [3] | $1-2 [4] | Yes | 25-50 mW | 150 MHz
| SBC or SoC | Raspberry Pi 3b [5] | $35 | No | 1-4 W [6] | 1,200 MHz

A SBC stands out as having signifigantly higher cost and power draw than the other options in the table. Given that the extra features of a SBC are not required for this subsystem, a 32-bit microcontroller has been affirmed as the computer used to drive the embedded system.

### Deciding which microcontroller to use  
Several 32bit microcontrollers can fulfill the specifications of the subsystem. To select one a weighted criteria was made placing heavy weight on the idle power draw and costs. Wireless capabilit was chosen as a low weight factor. Cost of supporting components was estimated by subtracting the cost of the MCU from a comparable dev board on Digikey. Power Draw was picked from typical user cases in data sheets
Devboard links:  
RP2040 devboard
https://www.digikey.com/en/products/detail/raspberry-pi/SC0915/13624793  
RP2350 devbaord
https://www.digikey.com/en/products/detail/raspberry-pi/SC1632/26241102  
stm32 devboard https://www.digikey.com/en/products/detail/raspberry-pi/SC0915/13624793



| Criteria | Weight || RP2040 ||| RP2350 ||| STM32C071C8 ||| ESP32-C3 ||
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|||Info|Value|Score|Info|Value|Score|Info|Value|Score|Info|Value|Score
| Cost of Chip | 0.20 | $0.76| | | $1.59| | | $2| | | $2| | |
| Developement Board Cost | 0.20 | $6 |  |  | $4.59 |  |  | $6.95 |  |  | $5.9 |  |  |
| Power Draw | 0.40 | 40mW |  |  | 50mW |  |  | 15mW |  |  | 80mW |  |  |
| Wireless | 0.05 | No |  |  | No |  |  | No |  |  | Yes |  |  |
| Total             |      |  |  |  |  |  |  |  |  |  | || |  
   
*Note: Table not complete but apparent result that microcontroller choice isn't self evident and within reason one was chosen. Power consumption figure on STM32 no certain. Exact situiation where power figure was pulled from needs to be added.

### Deciding how to drive the variable power supply
The variable power supply is specified to be controlled and output up to 15V 1A. The power rails have a voltage range from 11 to 14.4 V, so the variable supply will need to be capable of bucking or boosting the voltage for the variable output. The specifications also state that the supply should be controlled digitally. Many existing solutions use knobs attached to potentiometers to vary the voltage.

### Picking a Switching Regulator  
Becaue a custom solution was deemed appropraite, a switching regulator is necsesary
Two suitable options for a digitally controlled buck boost converter were found.
The TPS55285 and TPS55288 by Texas instruments both can be controlled with I2C and satisfy the voltage and current requirements.  
*note: a comparison table will be added between the two to compare specs  
https://www.ti.com/lit/ds/symlink/tps55285.pdf
https://www.ti.com/lit/ds/symlink/tps55288-q1.pdf  
The TPS55285 was chosen because it did not require as many supporting components, namely the two buck mosfets.
### Handling USB PD 
Custom vs module table
Custom implementation requires implementing logic in the embedded system to handle power negotiaion. The cost of a board that handles stepdown and negotiation seems affordable but good examples found at this moment. Using USB PD modules is definitely prefereable compared to trying to directly handle negotiation. Either solution seems viable at this moment.
### Handling USB DCP 
*custom vs module. Should be much simpler to implement compared to the USB PD.
### Picking a Screen  
Because the design require water resistance, a touch screen is not required. However the screen is required to have a certain frame rate and resolution to be able to display the AC waveform for the output of the inverter. 
*table or list of requirements for the screen
The exact dimensions and connection method are not decided at this moment and much of the screen is able to be changed. So details of the screen shall be determined later during implementation.
### Picking a control scheme
To allow a user to interect with the renewable energy generator, there must be some method of input or control. The display being touchscreen was ruled out previously. A sensible approach is buttons with a flexible but water resistant covering. Options such as external knobs or a seperate touchscreen were considered. However the simplicity and water resistance of covered buttons win out. 
Exact number of buttons will be determined after the menu system has been worked out.
### Menu style and Operating system
Menu style is subject to change and will be determined.
*Operating system, whether this is a bare metal program or a real time operating system should be decided at this point. It will be determined for the next revision of this document. A trade study is sensible to compare the time investment and benefits of both options.
### Solutions for Water Resistance
*Will compare solutions to protect the following: Screen, buttons, and output ports
## Overview of proposed Solution
### Standards and Constraints table
*Describe the solution and how it will fulfill the specifications and constraints of this subsystem  
*note: Test Table for proving compliance with standards will go here
## 3D Model of Embedded Unit
*The unit is modular in the larger enclosure. There is a PCB, Display, Acrylic Panel with gasket  
*include renders of entire bay and show all mounting points
## Buildable Schematic
*Instructions for assembling screen and other connectors to PCB. Instructions for assembling PCB to unit. Instructions for sealing the see through panel and or employing spring loaded covers.
## Writing menu system and programs for embedded system
*this section will describe what is needed for the embedded system to handle on the software side.  
  
It should in the background:  
1. Read data from PMIC to record voltage and current levels of the input source and battery. Read statuses for whether MPPT is enabled and other processes the PMIC is doing.
2. Read from the ADC connected to the AC to DC adapter to know when to configure the PMIC to toggle MPPT on when the AC to DC converter is supplying poower to the PMIC.
3. Read from the ADC connected to the inverter's output to create a waveform to display. This will also be used to see if the inverter's breaker has been flipped.  

It should use a navigable menu controlled by the outward buttons to let a user view different statuses, change the Variable DC supplies target voltage, and control whatever other features that may get implemented. 
## Printed Circuit Board Layout and Schematic
*Renders of PCB and Schematic with important notes.  
![Embedded System Schematic](Embedded_Schematic.png)
## BOM
*Table of BOM  
*Digikey specific List

## Skills required to implement subsystem
1. Proficiency with EDA to design PCB
2. Embedded system knowledge to program microcontroller
3. Soldering skills for through hole and surface mount devices.
4. CAD with software such as Autodesk Fusion or Solidoworks. 
## References
[1] ATMEGA328P product page https://www.microchip.com/en-us/product/atmega328p  
[2] https://www.digikey.com/en/products/detail/microchip-technology/ATMEGA328P-ANR/2357084  
[3] https://www.digikey.com/en/products/detail/raspberry-pi/SC1509-A4/26241108  
[4] https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008373-DS-4-rp2350-datasheet.pdf  
[5] RP 3b price link https://www.adafruit.com/product/3055  
[6] Power Consumption Benchmarks https://www.pidramble.com/wiki/benchmarks/power-consumption.html