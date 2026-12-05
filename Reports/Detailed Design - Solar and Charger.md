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

Specifications:

The solar power and charging system shall manage the power delivered by
the solar panels of the AC to DC adapter and send that power to the BMS
and battery. The charge controller shall be able to handle the maximum
current draw from both of the voltage sources up to 20A as well as
spikes higher than that if they are to occur. The charge controller
shall use MPPT charge regulation when the solar panel is the active and
turn the MPPT off whenever the adapter is the active source. Lastly the
charge controller shall be able to operate at 13V to 14.4V while
charging the 12V LiFePO4 battery.

The input power selector shall use a power selection IC to automatically
choose between which source is giving the higher voltage which should
default to the adapter whenever it is active due to it being higher than
the maximum rating of the solar panel. The IC will seamlessly choose
between sources and output the voltage from the active source
accordingly.

The solar panels shall provide power to the charger and in turn to the
battery or the load. The solar panel rated for 200W would run at and
average of 150W which would take a maximum of nine hours for the 1280Wh
battery assuming it is charged from empty and there is no load on the
system. The panels shall also be separate from the rest of their
enclosure and they shall also be portable while not contributing to the
overall weight of the generator. The solar panels shall be able to be
moved around such that they can be placed in more favorable positions
and have a more reliable and steady output.

The AC input from the 120V wall source shall be converted into 24V/20A
DC through a converter built into the generator and be able to supply
480W consistently. From the 480W input the AC source would take a
maximum of 3 hours to charge the battery under the same conditions as
the aforementioned solar panels.

Constraints:

The solar and charging system shall follow the complete system
constraint which states that it shall comply with FCC Title 47 Part 15
stating that the device may not create any harmful interference \[1\].
The subsystem shall also comply to table 400.5(A) of NFPA article 400
which states that the flexible cords or cables shall follow rated values
on the wire gauge and insulators. The charge controller shall maintain
proper shock protection and overcurrent charge safety in accordance with
UL 2743 \[2\].

**Overview of Proposed Solution:**

The solar and charge subsystem shall take solar power from the panel
which will connect to the power selector IC through an MC4 standard
connection which maintains a level of weather resistance. The AC source
shall also supply power to the IC, but it will first go through a
standard 24V/20A converter which will then send the power to the IC. The
power selector IC will then see which voltage is the higher source and
will have the AC source as the primary such that any time the AC source
is active it will be the one supplying the power to the generator. The
IC will decide which of the two sources is the main supply and will turn
on P-type MOSFETs to allow the respective source to power a charge
controller IC, the MOSFETs also function as active reverse current
blocking which protects and the upstream components. The charge
controller IC takes the voltage source and will send the voltage and
current data to the embedded system which will tell it whether the
source is from the AC or from the solar, this allows the embedded system
to decide if the MPPT charge controlling needs to be toggled on or if it
should operate under standard charging. The charge controller IC also
operates by operating N-type MOSFETs which means that it also has built
in reverse current blocking. The IC also uses a thermistor which
monitors the battery temperature and can decide if the temperature is
too high and needs to shut the system off. After the charge controller
has determined the type and given that the temperature is within the
limits, it will send the power to the battery to either charge the
battery or power the load if it is fully charged.

**Interface with other Subsystems:**

The solar and charger system will interface with each of the other
subsystems in some way with some more than others. The most impactful
connections are with the battery, safety, and integrations subsystem as
well as the embedded subsystem. The subsystem with the least connection
is the enclosure which will only entail a small number of places for
outlets and some dimension changes to accommodate the internal parts of
the solar and charger subsystem.

The solar and charger subsystem interface directly with the battery,
safety, and integrations subsystem through a direct connection to the
battery as well as several breakers or fuses incorporated throughout the
subsystem. The solar and charger subsystem will take the voltage input
and send it to the charger which then connects directly to the battery
and the BMS to charge the battery and to power the load on the entire
system. The solar and charger subsystem also interfaces with the
embedded system through the charger IC which will both send and receive
information. The charger IC will send information pertaining to the
battery temperature, the current draw, and the voltage source and in
exchange the embedded system will decide if the solar or the wall outlet
are the current source and choose to toggle the MPPT charging if the
solar panel is the current supply.

The solar and charging system will lastly interface with the enclosure
to through the various required connections between the power selector
and the voltage sources and the internal size required to fit all the
components of the solar and charging subsystem. There will be at minimum
two outlets required for the different sources to be plugged into the
system, and the AC to DC converter, PCB, and power rails will all
require space to be able to fit into the enclosure.

**Schematic:**

![Solar and Charger Schematic](Solar_Charger_Schematic.png)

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

<table>
<colgroup>
<col style="width: 14%" />
<col style="width: 7%" />
<col style="width: 9%" />
<col style="width: 13%" />
<col style="width: 17%" />
<col style="width: 10%" />
<col style="width: 17%" />
<col style="width: 9%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p>Component</p></th>
<th style="text-align: center;"><p>Cost (USD)</p></th>
<th style="text-align: center;"><p>Quantity</p></th>
<th style="text-align: center;"><p>Manufacturer</p></th>
<th style="text-align: center;"><p>Part No.</p></th>
<th style="text-align: center;"><p>Distributor</p></th>
<th style="text-align: center;"><p>Distributor Part No.</p></th>
<th style="text-align: center;"><p>Purchase</p>
<p>URL</p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>Solar Panel (18V, 200W)</p></td>
<td><p>129.95</p></td>
<td><p>1</p></td>
<td><p>AeternaSol</p></td>
<td><p>10511A</p></td>
<td><p>Amazon</p></td>
<td><p>B0G4MLCP6F</p></td>
<td><p><a
href="https://www.amazon.com/Monocrystalline-Efficiency-Waterproof-Rooftop-Off-Grid/dp/B0G4MLCP6F/ref=sr_1_2_sspa?">Amazon</a></p></td>
</tr>
<tr>
<td><p>LTC4416 PowerPath Controller</p></td>
<td><p>8.85</p></td>
<td><p>1</p></td>
<td><p>Analog Devices Inc.</p></td>
<td><p>LTC4416EMS#PBF</p></td>
<td><p>DigiKey</p></td>
<td><p>505-LTC4416EMS#PBF-ND</p></td>
<td><p><a
href="https://www.digikey.com/en/products/detail/analog-devices-inc/LTC4416EMS-PBF/1620181?s=N4IgTCBcDaIDIBUDCAWFBGAbCAugXyA">DigiKey</a></p></td>
</tr>
<tr>
<td><p>BQ25756RRVR Buck-Boost Charge Controller</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

**BOM:**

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

| **Criterion**  | **Weight** |     |     |     |
|----------------|------------|-----|-----|-----|
| Cost           |            |     |     |     |
|                |            |     |     |     |
|                |            |     |     |     |
|                |            |     |     |     |
| Weighted Total |            |     |     |     |
