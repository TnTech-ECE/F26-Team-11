**Function of Subsystem:**

The solar power and charger system is responsible for taking the input
voltage and supplying said voltage to the charger and then to the
battery which would then power the load on the system. The system will
take either solar power or be able to plug into a normal 120V outlet
which would be converted into DC and the system will choose which of the
two is powering the system seamlessly and automatically. The system will
also employ different methods of protection to ensure there is no damage
done through any current backflow.

The system will take the solar power at whichever voltage it is
operating at under its outside conditions, as well as 24VDC converted
from the outlet source and will send both of those to a power selector.
After the voltage is sent to the selector it will either use the wall
voltage if it is available or the solar voltage if it is not. Once the
input source is decided the voltage will be sent to the charger which
will then handle all of the charging circuitry and send the power to the
battery to charge it. In order to prevent any damage caused by potential
reverse current draw there will be fuses, breakers, and current blocking
transistors in place to prevent anything from being broken or causing
safety hazards.

**Specifications and Constraints:**

The solar power and charging system shall be able to deliver constant
power to the battery or to the load and seamlessly switch between
sources if it is needed.

**Overview of Proposed Solution:**

Work in progress

**Interface with other Subsystems:**

The solar and charger system will interface with each of the other
subsystems in some way with some more than others. The most impactful
connections are with the battery, safety, and integrations subsystem as
well as the embedded subsystem. The subsystem with the least connection
is the enclosure which will only entail a small number of places for
outlets and some dimension changes to accommodate the internal parts of
the solar and charger subsystem.

**Schematic:**

<img src="./media/media/Solar_Charger_Schematic.png"
style="width:7.18229in;height:3.12077in" />

Figure 1: Power Selector and Charge Controller Schematic

| Component | Schematic Symbol | Datasheet Link |
|----|----|----|
| LTC4416 PowerPath Controller | U1 | [Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/4416fa.pdf) |
| BQ25756RRVR Buck-Boost Charge Controller | U2 | [Datasheet](https://www.ti.com/lit/ds/symlink/bq25756.pdf) |
| Host Microcontroller | U3 | TBD |
| AONS66614 60 V N-Channel MOSFET | Q1, Q2, Q3, Q4 | [Digi-Key](https://www.digikey.com/en/products?keywords=AONS66614) |
| −60 V P-Channel MOSFET | Q5, Q6, Q7 | TBD |
| 150060VS75000 Green LED | D1, D2, D3 | [Digi-Key](https://www.digikey.com/en/products?keywords=150060VS75000) |
| V1FM10-M3/H Schottky Diode | D4, D5 | [Digi-Key](https://www.digikey.com/en/products?keywords=V1FM10-M3/H) |
| IHLP6767GZER100M01 10 µH Inductor | L1 | [Digi-Key](https://www.digikey.com/en/products?keywords=IHLP6767GZER100M01) |
| 103AT-2 10 kΩ NTC Thermistor | TH1 | [Digi-Key](https://www.digikey.com/en/products?keywords=103AT-2) |
| ERJ-6ENF1333V 133 kΩ Resistor | R1 | [Digi-Key](https://www.digikey.com/en/products?keywords=ERJ-6ENF1333V) |
| 30.31 kΩ Resistor | R2 | [Digi-Key](https://www.digikey.com/en/products?keywords=30.31k%20resistor) |
| 5.24 kΩ Resistor | R3 | [Digi-Key](https://www.digikey.com/en/products?keywords=5.24k%20resistor) |
| 24.88 kΩ Resistor | R4 | [Digi-Key](https://www.digikey.com/en/products?keywords=24.88k%20resistor) |
| ERJ-PB6B2493V 249 kΩ Resistor | R5 | [Digi-Key](https://www.digikey.com/en/products?keywords=ERJ-PB6B2493V) |
| RC0805FR-0710KL 10 kΩ Resistor | R6, R7, R8 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-0710KL) |
| CRCW060310R0FKEB 10 Ω Resistor | R9, R10, R17, R19 | [Digi-Key](https://www.digikey.com/en/products?keywords=CRCW060310R0FKEB) |
| FCSL110R005FER 5 mΩ Current Sense Resistor | R11, R18 | [Digi-Key](https://www.digikey.com/en/products?keywords=FCSL110R005FER) |
| CRCW120610R0FKEAHP 10 Ω Resistor | R12 | [Digi-Key](https://www.digikey.com/en/products?keywords=CRCW120610R0FKEAHP) |
| RC0805FR-0727K4L 27.4 kΩ Resistor | R13 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-0727K4L) |
| RC0805FR-0773K2L 73.2 kΩ Resistor | R14 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-0773K2L) |
| RC0805FR-071ML 1 MΩ Resistor | R15 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-071ML) |
| 2.4 Ω, 2 W Resistor | R16 | [Digi-Key](https://www.digikey.com/en/products?keywords=2.4%20ohm%202W%20resistor) |
| RC0805FR-07432KL 432 kΩ Resistor | R20 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-07432KL) |
| RC0805FR-07523KL 523 kΩ Resistor | R21 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-07523KL) |
| RC0805FR-0724K9L 24.9 kΩ Resistor | R22 | [Digi-Key](https://www.digikey.com/en/products?keywords=RC0805FR-0724K9L) |
| C0603C474K4RACTU 470 nF Capacitor | C1, C11 | [Digi-Key](https://www.digikey.com/en/products?keywords=C0603C474K4RACTU) |
| HMK107B7104KAHT 100 nF Capacitor | C2, C3, C8, C9 | [Digi-Key](https://www.digikey.com/en/products?keywords=HMK107B7104KAHT) |
| CGA4J1X7R1E475K125AE 4.7 µF Capacitor | C4, C5 | [Digi-Key](https://www.digikey.com/en/products?keywords=CGA4J1X7R1E475K125AE) |
| 100 µF, 63 V Capacitor | C6 | [Digi-Key](https://www.digikey.com/en/products?keywords=100uF%2063V%20SMD%20capacitor) |
| A771MS826M1JLAS018 82 µF, 63 V Capacitor | C7, C10, C12, C18 | [Digi-Key](https://www.digikey.com/en/products?keywords=A771MS826M1JLAS018) |
| 08051C105K4Z2A 1 µF Capacitor | C13 | [Digi-Key](https://www.digikey.com/en/products?keywords=08051C105K4Z2A) |
| 06033C104KAT2A 100 nF Bootstrap Capacitor | C14, C16 | [Digi-Key](https://www.digikey.com/en/products?keywords=06033C104KAT2A) |
| System Output Capacitor | Csys | TBD |

**Printed Circuit Board Layout:**

Work in progress

**Flowchart:**

Work in progress

**BOM:**

Work in progress

**Analysis:**

Work in progress

**References:**

Work in progress

**Trade Study:**

Solar Panel:

| **Criterion**  | **Weight** |     |     |     |
|----------------|------------|-----|-----|-----|
| Cost           | 0.6        |     |     |     |
| Weight         | 0.2        |     |     |     |
| Size           | 0.1        |     |     |     |
| Output         | 0.1        |     |     |     |
| Weighted Total |            |     |     |     |

Charger: IC’s only

| **Criterion** | **Weight** | **MPPT Charger** | **DC Charger** | **BQ25756 Standalone Charge Controller** |
|----|----|----|----|----|
| Cost | 0.5 |  |  |  |
| Current Rating | 0.25 |  |  |  |
| Voltage Output | 0.15 |  |  |  |
|  | 0.1 |  |  |  |
| Weighted Total |  |  |  |  |

Power Selector:
