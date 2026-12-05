Detailed Design – Battery, Safety, and Integrations

**\*This iteration of Detailed Design Document is incomplete and will be expounded upon during capstone 2\***

Function of the Subsystem

The battery, safety, and integrations subsystem shall consist of the battery and integration components which include fuses, breakers, wiring, bus bars, switches and connectors. The subsystem shall provide output power safely to interconnected subsystems by using proper ratings for fuses, wiring, bus bars, switches, and connectors. The battery shall receive charge from either a solar panel or AC/DC adapter, where the source will be chosen by a power selector based on the charge the battery requires. The battery shall discharge to the positive and negative bus bars to provide power to the inverter, variable DC power supply, and USB chargers.

Wiring shall be used to interconnect subsystems and be properly rated and insulated for in line voltage and current requirements. Positive series input (solar and AC/DC adapter) and output (inverter, variable DC supply, and USB chargers) connections shall have proper current rated fuses interrupting wired connections between components to allow for overcurrent protection. Emergency stop switches shall be used for manual disconnection between input (power selector and charger) and output (battery and positive bus bar) connections. A breaker shall be implemented on inverter output to prevent electrical shock in the event of a short circuit, fault, or overload. A smart switch shall be implemented on the positive output wire of the battery prior to the positive bus bar to detect any overcurrent. The smart switch shall connect to the embedded system by data lines to allow for status display on the LCD screen.

Specifications and Constraints

**Specifications**

**\*Specifications are not fully elaborated upon and will be completed for capstone 2\***

- The battery shall provide a minimum energy capacity of 400 Wh at a consistent discharge rate. The battery subsystem shall supply a minimum continuous power output of 365 W (excluding buck/boost conversion and inverter losses) to support simultaneous operation of the inverter (300 W max), variable DC supply, (20 W max), and USB chargers (45 W max). This requirement also exceeds the minimum 200 Wh energy requirement provided by the customer.
- The battery shall house a battery management system (BMS) that enables over-voltage protection, under-voltage protection, over-current protection, under-temperature protection, and over-temperature protection during charge and discharge cycles.
- All internal DC power wiring shall use stranded copper conductors with 105°C rated insulation (UL 758 AWM) sized to limit voltage drop to <3% under full load
- Positive and negative distribution bus bars shall be constructed of tin-plated copper rated for at least 100 A continuous at 12.8 V DC, including insulating covers and a minimum air/creepage clearance of 6.4 mm (0.25 in) between opposite polarities.
- Main Disconnect Switch. A manual DC-rated rotary or toggle disconnect switch rated for a minimum of 100 A continuous at ≥12.8 V DC shall be integrated on the positive main feed to allow full isolation of the battery pack.
- All high-current internal junctions shall use crimped, heat-shrink-insulated ring terminals torqued to manufacturer specifications, while external solar inputs shall use polarized, locking MC4 connectors to prevent reverse-polarity connections.

**Constraints**

**\*Constraints are not fully elaborated upon and will be completed for capstone 2\***

| **Constraint**                                      | **Standard**                                    | **Relevance to Design**                                                                                                  | **Rationale**                                                                                                                                                                                       |
| --------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Bonding Neutral Conductor to Frame**              | 29 CFR 1926.956 (c)(4) **\[1\]**                | Prevents electrocution by creating low-resistance path for current to flow allowing a trigger for overcurrent protection | Bonding the neutral to the generator frame inhibits dangerous voltages on exposed metal housing. If an internal fault occurs, the completed circuit will immediately trip a breaker or blow a fuse. |
| **Battery Management & Thermal Runaway Protection** | UL 2743 (Portable Power Packs) **\[2\]**        | Prevents fire, explosion, and toxic gas release from internal lithium batteries.                                         | Enforces strict overcharge, over-discharge, short-circuit, and thermal cutoff limits via the Battery Management System (BMS) during charging and heavy loads.                                       |
| **Solar DC Input & AC Output Breakers**             | UL 489 / UL 1077 **\[3,4\]**                    | Protects the MPPT charge controller and inverter from sustained overloads.                                               | Trips automatically if solar input exceeds controller limits or if connected AC tools draw more continuous current than the inverter is rated to supply.                                            |
| **Wire Gauge Ampacity & Insulation Rating**         | UL 758 (AWM) / NEC Table 310.16 **\[5,6\]**     | Prevents wire insulation melting and electrical fires under peak load.                                                   | Conductors must be sized for maximum continuous current with a temperature rating (e.g., 105°C) high enough to withstand internal enclosure heat without voltage drop or thermal degradation.       |
| **Bus Bar Ampacity & Dielectric Spacing**           | UL 891 / UL 2743 **\[7,8\]**                    | Ensures safe high-current distribution between battery cells and inverter terminals.                                     | Bus bars must have sufficient cross-sectional area to minimize resistive heating and maintain strict physical air gaps/creepage distances between positive and negative bars to prevent arc flash.  |
| **Emergency Stop / BMS Contactor Cutoff**           | UL 2743 / ISO 13849 **\[7,9\]**                 | Immediately de-energizes high-voltage/high-current outputs during a fault.                                               | Provides a physical relay/contactor break triggered by the BMS or user e-stop to isolate the battery from the inverter and charge controller if over-temperature or over-voltage occurs.            |
| **Keyed & Polarized Solar/DC Connectors**           | UL 6703 (PV Connectors) / UL 1977 **\[10,11\]** | Prevents reverse-polarity damage during field integration of solar panels.                                               | Physically keyed connector housings (such as MC4 or Anderson) ensure positive and negative leads cannot be cross-connected by the user, preventing instant destruction of the MPPT controller.      |

**Trade Study for Battery**

Team 11 deduced in the midterm design document out of the various battery options that Lithium Iron Phosphate (LiFePO4) batteries would be the safest and most efficient option for the renewable energy generator. The next course of action is to weigh the best option for LiFePO4 batteries, which includes deciding whether to build a battery or buy a premanufactured battery.

| **Criteria**                                |            | **Battery Options**                                            |     |                 |                   |                                                                        |                |                  |                                                          |                 |                   |
| ------------------------------------------- | ---------- | -------------------------------------------------------------- | --- | --------------- | ----------------- | ---------------------------------------------------------------------- | -------------- | ---------------- | -------------------------------------------------------- | --------------- | ----------------- |
|                                             |            | LiFePO4 Prismatic Cells 4 pack (3.2 V 100Ah each) **\[2\]**    |     |                 |                   | LiFePO4 18650 Single Cells (3.2 V 1.5Ah each) **\[3\]**                |                |                  | LiFePO4 Premanufactured Battery (12.8V 100Ah) **\[4\]**  |                 |                   |
| Team Requirement<br><br>≥400 Watt Hours     |            | Info<br><br>1,280 Wh (4 in series)                             |     |                 | Y/N<br><br>Yes    | Info<br><br>240 Wh (50 cells 5S x 10P)                                 |                | Y/N<br><br>No    | Info<br><br>1,280 Wh                                     |                 | Y/N<br><br>Yes    |
| Customer Requirement<br><br>≥200 Watt Hours |            | Info<br><br>1,280 Wh (4 in series)                             |     |                 | Y/N<br><br>Yes    | Info<br><br>240 Wh (50 cells 5S x 10P)                                 |                | Y/N<br><br>Yes   | Info<br><br>1,280 Wh                                     |                 | Y/N<br><br>Yes    |
| **Category**                                | **Weight** | **Information, Values (0-10), and Scores for Battery Options** |     |                 |                   |                                                                        |                |                  |                                                          |                 |                   |
| Power Output                                | 0.3        | Info<br><br>1,280 Wh                                           |     | Value<br><br>7  | Score<br><br>2.1  | Info<br><br>240 Wh                                                     | Value<br><br>0 | Score<br><br>0   | Info<br><br>1,280 Wh                                     | Value<br><br>7  | Score<br><br>2.1  |
| Life Cycles                                 | 0.1        | Info<br><br>≥5000 cycles @ 0.5C discharge at 25°C              |     | Value<br><br>10 | Score<br><br>1    | Info<br><br>≥2000 cycles @ 0.2C discharge at 20-22°C                   | Value<br><br>4 | Score<br><br>0.4 | Info<br><br>≤4000 cycles at 100% depth of discharge      | Value<br><br>8  | Score<br><br>0.8  |
| Repairability (within generator enclosure)  | 0.05       | Info<br><br>Moderate (replace affected cell)                   |     | Value<br><br>5  | Score<br><br>0.25 | Info<br><br>Difficult (requires disassembly of the whole battery pack) | Value<br><br>0 | Score<br><br>0   | Info<br><br>Easy (Replace whole battery)                 | Value<br><br>10 | Score<br><br>0.5  |
| Weight                                      | 0.2        | Info<br><br>4.36 lbs each (17.44 lbs for 4 cells)              |     | Value<br><br>5  | Score<br><br>1    | Info<br><br>0.09 lbs each (4.5 lbs for 50 cells)                       | Value<br><br>9 | Score<br><br>1.8 | Info<br><br>22.05 lbs                                    | Value<br><br>4  | Score<br><br>0.8  |
| Environmental Temperature Operation         | 0.05       | Info<br><br>0~55°C (Charge)<br><br>\-20~55°C (Discharge)       |     | Value<br><br>7  | Score<br><br>0.35 | Info<br><br>0~45°C (Charge)<br><br>\-10~60°C (Discharge)               | Value<br><br>6 | Score<br><br>0.3 | Info<br><br>0~65°C (Charge)<br><br>\-20~70°C (Discharge) | Value<br><br>9  | Score<br><br>0.45 |
| Cost                                        | 0.3        | Info<br><br>\$179.00                                           |     | Value<br><br>1  | Score<br><br>0.3  | Info<br><br>\$249.04 (50 cells)                                        | Value<br><br>0 | Score<br><br>0   | Info<br><br>\$169.96                                     | Value<br><br>2  | Score<br><br>0.6  |
| Final Scores                                |            |                                                                |     |                 | 5                 |                                                                        |                | 2                |                                                          |                 | 5.25              |
| Selected<br><br>Battery                     |            |                                                                |     |                 |                   |                                                                        |                |                  | LiFePO4 Premanufactured Battery (12.8V 100Ah)            |                 |                   |

The result of the trade study determined that out of the options of the selected LiFePO4 batteries that buying a premanufactured LiFePO4 battery shall be the best option for the renewable energy generator. Buying a premanufactured battery is considered the safest option as it has a built-in BMS and the cells are in an enclosure. Extensive safety tests and building a custom BMS would have been required for creating a custom battery. Furthermore, a custom battery could possibly interfere with completing the project by the deadline and raise the costs by a sizable amount. Therefore, team 11 shall buy a premanufactured LiFePO4 battery for the renewable energy generator.

**\*Trade studies for other safety and integration topics will be explored in capstone 2\***

**Broader Global, Social, Environmental & Economic Context**

**Societal, Environmental, and Economic Design Drivers**

- **Environmental & Lifecycle Sustainability:** Lithium Iron Phosphate (LiFePO4) chemistry was explicitly chosen over traditional lead-acid and cobalt-heavy Nickel Manganese Cobalt (NMC) lithium batteries. LiFePO4 eliminates toxic lead and conflict-mined cobalt/nickel, is non-combustible under puncture or overcharge, and delivers 4,000+ charge cycles (roughly 4–8 times the lifespan of NMC or lead-acid packs), dramatically reducing hazardous battery e-waste over the product's service life. **\[15,16\]**
- **Social & Public Welfare Impact:** Portable solar generators provide clean, quiet, zero-emission backup power for off-grid communities, medical device users during grid outages, and indoor/enclosed construction sites where gas generators pose lethal carbon monoxide and noise hazards. Integrating OSHA-compliant grounding and E-stop isolation ensures safe operation by non-technical end users.

Overview of Proposed Solution

**\*Proposed solution doesn't currently include all specifications and constraints, will be elaborated upon in capstone 2\***

The Battery, Safety, and Integrations subsystem shall provide a centralized, fault-protected 12.8 V DC power architecture capable of storing energy, distributing power across multiple load subsystems, and enforcing hardware and software level safety isolation. The core of the subsystem consists of a 12.8 V, 100 Ah LiFePO4 battery pack (1,280 Wh) with an integrated Battery Management System (BMS). This capacity exceeds both the customer's 200 Wh baseline and the subsystem's 400 Wh minimum energy requirement, while sustaining continuous output needed to simultaneously drive the AC inverter, variable DC power supply, USB chargers, and embedded control electronics. The integrated BMS enforces automated charge and discharge cutoffs for over-voltage, under-voltage, over-current, and extreme thermal conditions to prevent cell degradation or thermal runaway.

To safely distribute power from the battery to downstream loads, the subsystem utilizes isolated Positive and Negative Bus Bars rated for 12–15 V operation. All subsystems—including the 120V AC inverter, variable DC supply (0–20 V @ 1 A), USB chargers, and the embedded microcontroller—tie into the common distribution buses. The Negative Bus is bonded to the chassis ground to establish a unified reference potential and provide a low-resistance fault return path in compliance with electrical safety standards (such as 29 CFR 1926.956). Proper conductor sizing and insulated bus bar clearances minimize resistive voltage drop and localized heating during peak continuous discharge.

Multi-layered overcurrent and isolation controls are integrated throughout the charging and distribution paths to protect both hardware and operators:

- **Overcurrent Protection:** Dedicated fuses shall be placed on the main battery positive lead, the solar and AC/DC charging inputs, and the individual DC output lines (variable DC and USB). Furthermore, a resettable circuit breaker shall protect the 120V AC inverter output from sustained overloads or short circuits.
- **Emergency & Automated Isolation:** Two normally closed Emergency Stop (E-Stop) switches—one placed between the Power Selector and MPPT Charger, and another on the main positive battery feed— shall be implemented to allow immediate manual disconnection of all charging and discharging current during a fault. In series with the main E-Stop, an embedded-controlled Smart Switch enables automated load shedding, allowing the microcontroller to isolate the distribution buses if the embedded system indicates an over-temperature or critical under-voltage condition.

Interface with Other Subsystems

The Battery, Safety, and Integrations subsystem interfaces with three primary subsystems—Solar and Charging, Embedded System, and the Inverter—via dedicated high-current DC power conductors, isolated distribution bus bars, and low-voltage digital/analog control lines.

| **Connected Subsystem** | **Direction**                                           | **Interface Type**                           | **Electrical / Signal Specification**                                           | **Purpose & Data/Power Transferred**                                                                                              |
| ----------------------- | ------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Solar and Charging**  | Input (Power)<br>Bi-directional (Safety)                | Wired DC Power & Mechanical E-Stop           | 12–14.6 V DC regulated charging current; inline fuse & E-Stop                   | Delivers regulated charging energy from MPPT Charger to battery; enforces emergency isolation between Power Selector and Charger. |
| **Embedded System**     | Output (Power)<br>Input (Control)<br>Output (Telemetry) | Wired DC Power, Digital GPIO, & BMS Data Bus | 12.8 V DC nominal supply; digital logic control signal; serial/analog telemetry | Powers the microcontroller from the main bus; receives Smart Switch trip commands; provides voltage/current/fault status.         |
| **Inverter Subsystem**  | Output (Power)<br>Pass-through (Safety)                 | Positive/Negative Bus Bars & AC Breaker      | 12–15 V DC input (up to 20–30 A); 120 V AC output via inline breaker            | Supplies DC power from the main distribution buses to the inverter; protects the 120 V AC output receptacle from overcurrent.     |

**Detailed Subsystem-by-Subsystem Breakdown**

**A. Solar and Charging Subsystem**

- **Charging Power Input:** The Battery subsystem receives regulated DC charging power directly from the MPPT Charger output. The positive terminal of the charger connects to the positive battery terminal, while the negative terminal connects to the shared negative return path.
- **Inline Charging Protection & Isolation:** The Battery, Safety, and Integrations subsystem integrates two hardware safety devices within the charging line:
  1. **Source Fuses:** Inline overcurrent fuses are installed immediately downstream of both the Solar input and the 120V AC / 24V 20A DC Adapter output prior to the Power Selector to protect against reverse current or short circuits.
  2. **Charging E-Stop Switch:** A normally closed manual Emergency Stop (E) shall be wired in series between the Power Selector and the Charger input (In). Actuating this switch physically opens the circuit, immediately halting all solar or wall-charging current into the MPPT stage.

**B. Embedded System**

- **Subsystem Power Supply:** The Embedded System shall draw its operating power directly from the Positive and Negative Distribution Buses (12–15 V DC nominal), feeding the microcontroller's onboard voltage regulators to power the core logic, screen, buttons, and Analog-to-Digital Converters (ADCs).
- **Smart Switch Control Signal:** The Embedded System shall interface with the main power distribution path via a low-voltage digital control line, which drives the Smart Switch located in series with the main battery E-Stop (E) and the Positive Bus.
- **Battery & Charging Telemetry:** The MPPT Charger shall communicate operational status (mppt, enable, Data) directly with the Embedded System. The battery's integrated BMS enforces autonomous hardware-level protection (OVP, UVP, OCP, OTP, UTP) and establishes the bus voltage level monitored by the Embedded System's internal ADC channels.
- **Bus Power Distribution:** Both the USB Chargers and the Digital Potentiometer / Variable DC Power Supply (0–20 V @ 1 A) shall receive 12–15 V DC input power directly from the Positive and Negative Bus Bars.
- **Chassis Grounding & Output Fusing:** The negative return lines of both the Variable DC Power Supply and the USB Chargers are referenced to the Negative Bus and tied to Chassis Ground. Each positive output line (DC out +) passes through a dedicated inline fuse before terminating at the user-accessible external DC ports, isolating the internal distribution buses from accidental external short circuits caused by user-connected devices.

**C. Inverter Subsystem**

- **DC Power Output to Inverter:** The Inverter shall connect directly across the Positive Bus and Negative Bus using high-current conductors sized for 12–15 V DC operation. The Negative Bus shall bond to Chassis Ground, establishing a common zero-volt reference between the battery negative terminal, the chassis enclosure, and the inverter's DC return.
- **AC Output Overcurrent Protection:** On the output side of the inverter (120V/1A Out), the Safety and Integrations subsystem shall route the live AC conductor through a resettable Circuit Breaker before reaching the external AC Out receptacle. This ensures that any downstream AC short circuit or load surge trips the physical breaker before damaging the inverter's switching stage or overloading the DC battery bus.

Buildable Schematic

**\*This section is currently unfinished, it shall incorporate the draft of the final build in capstone 2\***

![](https://github.com/TnTech-ECE/F26-Team-11/blob/7b8bb799a1614ea38d39dade080d80bf9692b740/Reports/Picture1.png)

Figure 1: 3D model of Dumfume 12.8V 100Ah battery with dimensions

Printed Circuit Board Layout

**\*This section is currently unfinished; it shall incorporate the other subsystems integration with fuses in capstone 2. This section is unable to be completed currently as other subsystems PCB's are not finalized\***

![](https://github.com/TnTech-ECE/F26-Team-11/blob/50265c4cda32d30ab2483107e1561ad2ec950b73/Reports/fuseholderclips.png)

Figure 2: Example footprint for fuse holder clips (KiCAD)

![](https://github.com/TnTech-ECE/F26-Team-11/blob/50265c4cda32d30ab2483107e1561ad2ec950b73/Reports/bladefuseholder.png)

Figure 3: Example footprint for blade fuse holder (KiCAD)

BOM

**\*Not finalized as consulting with other teammates has not been completed, shall be finished in capstone 2\***

Table 1: Component Description, Manufacturer, and Distributor Information

| **Schematic Component Name**                  | **Component Description**                                               | **Manufacturer**      | **Manufacturer Part Number** | **Distributor** | **Distributor Part Number** |
| --------------------------------------------- | ----------------------------------------------------------------------- | --------------------- | ---------------------------- | --------------- | --------------------------- |
| **BMS and Battery (12.8V 100Ah)** _(BT1)_     | 12.8 V 100 Ah LiFePO4 Battery w/ Integrated 100A BMS (1280 Wh)          | Dumfume               | 1 PCS 12.8V 100AH            | Amazon          | B0F4MJKYXC                  |
| **Main Battery Fuse Block** _(FH1)_           | MRBF Terminal Fuse Block (30–300A, 58V DC Max, M8 Stud)                 | Blue Sea Systems      | 5191                         | Defender Marine | 5191                        |
| **Main Battery Fuse** _(F1)_                  | 60 A MRBF Marine Rated Battery Fuse (10,000 A AIC @ 14V DC)             | Blue Sea Systems      | 5178                         | Amazon          | B0019ZBTV4                  |
| **Smart Switch** _(K1 / RLY1)_ | Electromechanical Power Relay, SPST-NO, 40 A Contact, 12 V DC Coil      | CIT Relay and Switch  | J115F11A12VDCS6.9            | DigiKey         | 2449-J115F11A12VDCS6.9-ND   |
| **Emergency Stop (E)** _(SW1, SW2)_           | 22mm Mushroom Pushbutton E-Stop Switch, SPST-NC, Twist Reset, 10A       | Excel Cell Electronic | ECS-22RE1RM2Q-110Q           | DigiKey         | ECS-22RE1RM2Q-110Q-ND       |
| **Inverter AC Breaker** _(CB1)_               | Circuit Breaker Thermal 5A 250 V AC 32 V DC Push to Reset Panel Mount   | TE Connectivity       | W28-XQ1A-5                   | DigiKey         | PB186-ND                    |
| **Solar & Adapter Fuses** _(F2, F3)_          | 20 A Fast-Acting Blade Fuse, 32 V DC, ATC/ATO                           | Eaton Bussmann        | BK/ATC-20                    | DigiKey         | 283-2320-ND                 |
| **DC Out + Fuses** _(F4, F5)_                 | 5 A 250 V Fuse Cartridge, Glass Requires Holder 3AB, 3AG, 1/4" x 1-1/4" | Eaton Bussmann        | AGC-5-R                      | DigiKey         | 283-AGC-5-R-ND              |
| **Inline Fuse Holders** _(FH2–FH5)_           | Fuse Clip 1 Circuit Cartridge Through Hole                              | Eaton Bussmann        | BK/1A1907-06-R               | DigiKey         | 283-2601-ND1                |

Table 2: Quantities, Pricing, and Links

| **Schematic Component Name**            | **Qty** | **Unit Price** | **Extended Price** | **Purchasing Website URL**                                                                                                                             |
| --------------------------------------- | ------- | -------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **BMS and Battery (12.8V 100Ah)** (BT1) | 1       | \$139.99       | \$148.98           | <https://www.amazon.com/Dumfume-LiFePO4-Rechargeable-MotorHomes-Off-Grid/dp/B0F4MJKYXC/?th=1>                                                          |
| **Main Battery Fuse Block** (FH1)       | 1       | \$28.99        | \$28.99            | <https://defender.com/en_us/blue-sea-systems-single-mrbf-terminal-fuse-block-5191>                                                                     |
| **Main Battery Fuse** (F1)              | 1       | \$12.50        | \$12.50            | <https://www.amazon.com/clp/B0019ZBTV4>                                                                                                                |
| **Smart Switch** (K1 / RLY1)            | 1       | \$3.42         | \$3.42             | <https://www.digikey.com/en/products/detail/cit-relay-and-switch/J115F11A12VDCS6-9/12418880>                                                           |
| **Emergency Stop (E)** (SW1, SW2)       | 2       | \$11.70        | \$24.30            | <https://www.digikey.com/en/products/detail/excel-cell-electronic-co-ltd/ECS-22RE1RM2Q-110Q/25812737?s=N4IgTCBcDaIKIGEDKBaMYBKcCMGCyYAiittgAyEgC6AvkA> |
| **Inverter AC Breaker** (CB1)           | 1       | \$4.55         | \$4.55             | <https://www.digikey.com/en/products/detail/te-connectivity-potter-brumfield-relays/W28-XQ1A-5/45064>                                                  |
| **Solar & Adapter Fuses** (F2, F3)      | 2       | \$1.93         | \$3.86             | <https://www.digikey.com/en/products/detail/eaton-bussmann-electrical-division/BK-ATC-20/264835>                                                       |
| **DC Out + Fuses** (F4, F5)             | 5       | \$2.03         | \$10.17            | <https://www.digikey.com/en/products/detail/eaton-electronics-division/AGC-5-R/1876776>                                                                |
| **Inline Fuse Holders** (FH2–FH5)       | 4       | \$0.29         | \$1.16             | <https://www.digikey.com/en/products/detail/eaton-electronics-division/BK-1A1907-06-R/954119>                                                          |

Analysis

**\*High-level analysis, shall be completed in capstone 2\***

The proposed Battery, Safety, and Integrations subsystem shall satisfy all capacity, continuous power, fault-protection, and regulatory constraints with substantial engineering safety margins. Quantitative power-budget modeling, overcurrent coordination, and standards-compliance verification confirm that the architecture will reliably sustain simultaneous maximum loads while protecting both hardware and users against electrical and thermal hazards.

**1\. Energy Capacity & Continuous Power Analysis**  
To verify that the Dumfume 12.8 V, 100 Ah LiFePO4 battery meets the functional specifications, the subsystem was evaluated under worst-case simultaneous load conditions (300 W AC inverter, 45 W USB chargers, and 20 W variable DC supply).

- **Energy Capacity Margin:** The selected battery provides 1,280 Wh of nominal energy (12.8 V × 100 Ah). This exceeds the customer's 200 Wh minimum threshold by 540% and surpasses the subsystem's internal 400 Wh design requirement by 220% (providing 880 Wh of reserve capacity). Even after accounting for 90% usable depth of discharge (DoD) to preserve cycle life, the pack delivers 1,152 Wh—nearly triple the required 400 Wh baseline.
- **Worst-Case Power & Current Draw:** While the combined output load is 365 W, realistic power electronics introduce conversion losses. Modeling an 85% efficiency for the 300 W DC-to-AC inverter (352.94 W input) and 90% efficiency for the 65 W combined DC-to-DC converters (72.22 W input) yields a true peak battery power draw of 425.16 W:
  - **At Nominal Voltage (12.8 V):** The battery supplies 33.22 A continuous, resulting in a full-load runtime of 3.01 hours (or 3.51 hours at the unadjusted 365 W load).
  - **At Cutoff Voltage (10.0 V):** As the battery nears depletion, current draw rises to a worst-case maximum of 42.52 A. Because the Dumfume battery's integrated BMS is rated for 100 A continuous discharge (1,280 W), the subsystem operates at less than 43% of its continuous current ceiling even under worst-case low-voltage conditions.

| **Performance Metric**  | **Design Requirement** | **Calculated Worst-Case** | **Proposed Hardware Rating** | **Safety Margin** |
| ----------------------- | ---------------------- | ------------------------- | ---------------------------- | ----------------- |
| Usable Energy Capacity  | ≥ 400 Wh               | 400 Wh                    | 1,152 Wh (at 90% DoD)        | +188%             |
| Continuous Power Output | ≥ 365 W (net)          | 425.16 W (gross)          | 1,280 W                      | +201%             |
| Continuous Current Draw | ~28.5 A (nominal)      | 42.52 A (at 10.0 V)       | 100 A BMS Limit              | +135%             |

**2\. Overcurrent Coordination & Thermal Conductor Analysis**  
High current at low DC voltages (12.8 V) introduces risks of resistive heating (I²R), voltage sag, and arc-flash hazards during a dead short. The protection protocol uses selective coordination so that localized faults clear at the branch level before tripping main system protection:

- **Main Battery Protection (MRBF 60 A Fuse):** Because LiFePO4 chemistry exhibits low internal resistance, a short across the main bus can generate instantaneous currents exceeding 2,000 A. Installing a Blue Sea Systems 60 A MRBF fuse (rated at 10,000 A AIC at 14 V DC) directly on the positive battery terminal ensures high-energy faults are interrupted safely without fuse housing rupture. The 60 A rating comfortably passes the 42.52 A worst-case continuous load without nuisance tripping while protecting the downstream 8 AWG main conductors (rated for 50–55 A at 105 °C per UL 758).
- **Branch & Source Isolation:** Downstream circuits are segmented with dedicated protection: 20 A ATC blade fuses isolate the solar and AC/DC adapter inputs; 5 A fast-acting 3AG fuses protect the 20 W variable DC and USB lines; and a 5 A UL 1077 thermal breaker (TE W28-XQ1A-5) protects the 120 V AC inverter output (sized above the 2.5 A max output of a 300 W inverter).
- **Voltage Drop Verification:** Across a typical 2-foot round-trip main DC bus run using 8 AWG stranded copper (0.6282 Ω / 1000 ft), peak voltage drop at 33.22 A is 0.042 V (0.33%)—well below the 3% maximum voltage drop limit recommended by ABYC E-11, preventing premature inverter low-voltage alarms.

**3\. Multi-Layered Safety & Fault-Mitigation Analysis**  
The subsystem implements defense-in-depth across autonomous hardware, embedded firmware, and manual operator controls to satisfy UL 2743 (Portable Power Packs) and 29 CFR 1926.956(c)(4):

- **Autonomous BMS Protection:** The integrated BMS continuously monitors cell-level voltages and pack temperature, executing autonomous MOSFET disconnects for over-voltage (14.6 V), under-voltage (10.0 V), over-current (>100 A), and over/under-temperature conditions. This eliminates single-point reliance on external microcontrollers to prevent lithium thermal runaway.
- **Active Embedded Load Shedding (TD):** The CIT J115F 40 A relay (Smart Switch) in series with the positive bus allows the Embedded System to execute automated load shedding if external thermistors (TA, TB, TC) detect enclosure overheating. Note that because the worst-case current at 10.0 V reaches 42.52 A, the microcontroller firmware should enforce a software low-voltage cutoff at 11.0 V (where max current is 38.65 A) so the 40 A relay contacts never switch above their continuous rating.
- **Manual Emergency Isolation & Grounding:** Two normally closed 22 mm E-Stop pushbuttons allow immediate physical isolation of both the charging input and main discharge bus during emergencies. Finally, bonding the Negative Distribution Bus to the Chassis Ground establishes an equipotential reference frame, ensuring that any internal insulation failure creates a low-resistance fault path that immediately trips overcurrent protection rather than energizing exposed metal surfaces.

**4\. Key Trade-Offs & Design Limitations**

- **Electromechanical Relay vs. Solid-State Relay:** Selecting a mechanical 40 A power relay over a solid-state relay reduces BOM cost by over \$100 and eliminates heatsink requirements from MOSFET conduction losses, at the minor expense of 75 mA continuous coil draw (0.96 W) while energized and requiring a flyback diode/transistor driver stage on the GPIO pin.
- **E-Stop Current Routing:** Because standard 22 mm E-Stop contact blocks are rated for 10 A, the main discharge E-Stop (SW2) must be wired in series with the 12 V relay coil control circuit rather than directly in the 40 A main power path, enabling a 10 A switch to safely interrupt the full 40 A bus load.

**Implementation & Assembly Plan**

**Required Tools & Materials**

- **Hardware:** Dumfume 12.8 V 100 Ah LiFePO4 battery (BT1), Blue Sea 5191 MRBF terminal block (FH1), Blue Sea 60 A MRBF fuse (F1), CIT J115F 40 A relay (K1), two 22 mm E-stop switches (SW1, SW2), TE W28-XQ1A-5 5 A thermal breaker (CB1), ATC/3AG fuses and holders (F2–F5), dual 100 A bus bars, 8 AWG and 14 AWG 105 °C UL 758 stranded copper wire, tinned copper ring terminals, and adhesive-lined heat shrink tubing.
- **Tools:** Ratcheting lug crimper, wire strippers, heat gun, calibrated torque wrench (in-lbs), digital multimeter (DMM), and insulated hand tools.

**Step-by-Step Assembly & Integration Procedure**

1. **Mechanical Mounting & Clearance Verification:** Secure the battery pack, dual bus bars, relay (K1), and panel-mount components (SW1, SW2, CB1) to the chassis sub-plate. Verify a minimum air and creepage clearance of 6.4 mm between positive and negative bus bars per UL 891.
2. **Chassis Grounding:** Bond the Negative Distribution Bus Bar to the metal chassis frame using an 8 AWG green/yellow copper bonding strap and star washer to ensure an equipotential fault path per 29 CFR 1926.956(c)(4).
3. **Main Battery Fuse Installation:** Mount the Blue Sea 5191 MRBF fuse block directly onto the positive terminal stud of BT1 (within 7 inches of the battery post per ABYC E-11), install the 60 A MRBF fuse (F1), and torque the terminal nut to manufacturer specification (75 in-lbs) without connecting downstream loads yet.
4. **Control & Emergency Stop Wiring:** Wire the main discharge E-Stop (SW2, normally closed) in series with the 12 V coil supply of relay K1 and the Embedded System's NPN/MOSFET low-side driver (TD). Wire the charging E-Stop (SW1) in series between the Power Selector and MPPT Charger input.
5. **High-Current Bus & Branch Wiring:** Crimp and heat-shrink 8 AWG ring lugs for the main battery-to-relay-to-bus-bar path and inverter DC feed. Crimp 14 AWG leads with inline fuse holders (F2, F3 at 20 A; F4, F5 at 5 A) for charging inputs and auxiliary DC outputs.
6. **Pre-Energization Continuity & Polarity Audit:** With both E-Stops depressed (open), use a DMM in continuity/resistance mode to verify zero short circuits between the Positive Bus and Negative/Chassis Ground, verify correct polarity at every connector, and confirm E-Stop actuation cleanly opens both circuits before energizing the system.

**Alternative Architectures & Unconventional Options**

**Alternative Switching, Isolation, and Protection Architectures**  
Before finalizing the electromechanical relay and cartridge-fuse protection architecture, several alternative and unconventional engineering approaches were evaluated:

- **High-Side Back-to-Back MOSFET Solid-State Switch vs. Electromechanical Relay:** An all-solid-state high-side MOSFET switching bank (using parallel N-channel MOSFETs with a charge-pump gate driver) was evaluated for the Smart Switch (TD). While solid-state switching eliminates mechanical contact arcing and provides microsecond turn-off speeds, conduction losses across MOSFET on-resistance at 33–43 A continuous current generate continuous heat requiring bulky aluminum heatsinks inside a sealed portable enclosure. A 40 A electromechanical relay (CIT J115F) was selected instead because its metallic contacts exhibit negligible contact resistance (<50 mΩ), eliminating thermal dissipation issues at roughly one-thirtieth the cost of an industrial DC solid-state relay.
- **Resettable Polymeric PTC (Polyfuse) vs. Fast-Acting Chemical Fuses:** Self-resetting PTC thermistors were considered for branch circuits (F2–F5) to eliminate fuse replacement after a fault. However, PTC devices exhibit higher steady-state series resistance, slower trip times under moderate overloads, and low voltage/interrupt ratings. Fast-acting ATC blade and 3AG glass fuses paired with a 10,000 A AIC Marine Rated Battery Fuse (MRBF) were chosen to guarantee rapid, arc-free isolation during high-current LiFePO4 dead shorts.

**24 V / 48 V High-Voltage Battery Architecture vs. 12.8 V Nominal Bus:** Stepping up to a 24 V or 48 V battery architecture was evaluated to cut DC bus currents by 50%–75%. However, 12.8 V was retained because off-the-shelf 12 V automotive/marine components (relays, MRBF fuses, 12 V USB/DC-DC converters, and 300 W inverters) are significantly lower cost, lighter, and natively compatible with standard 12 V auxiliary accessories without requiring extra step-down stages.

References

1. "29 CFR Part 1926 Subpart V -- Electric Power Transmission and Distribution," _Ecfr.gov_, 2025. <https://www.ecfr.gov/current/title-29/subtitle-B/chapter-XVII/part-1926/subpart-V> (accessed Dec. 03, 2026).
2. "Portable Power Pack Testing," _UL Solutions_, 2019. <https://www.ul.com/services/portable-power-pack-testing> (accessed Dec. 04, 2026).
3. UL, "UL Molded-Case Circuit Breaker Marking Guide," UL, Northbrook, IL, Technical guide 07460, 2016. Accessed: Dec. 04, 2026. \[Online\]. Available: <https://code-authorities.ul.com/wp-content/uploads/2014/09/CircuitBreaker_MG.pdf>
4. UL LLC, "Supplementary Protectors for Use in Electrical Equipment," UL Standards & Engagement, June 25, 2015. <https://www.shopulstandards.com/ProductDetail.aspx?UniqueKey=29703> (accessed Dec. 04, 2026).
5. "Appliance Wiring Material Testing and Certification," UL Solutions. <https://www.ul.com/services/appliance-wiring-material-testing-and-certification> (accessed Dec. 04, 2026).
6. "Allowable Ampacity Tables NFPA 70: NEC -2023." Accessed: Dec. 04, 2026. \[Online\]. Available: <https://www.helukabel.us/HELUKABEL/Publications/Technical-Documents/Allowable-Ampacity-Tables.pdf>
7. UL Solutions, "UL 891 General Coverage Program," UL Solutions. <https://www.ul.com/services/ul-891-general-coverage-program> (accessed Dec. 04, 2026).
8. UL LLC, "UL 2743 | Portable Power Packs," UL Standards & Engagement, Sept. 24, 2025. <https://www.shopulstandards.com/ProductDetail.aspx?UniqueKey=49072> (accessed Dec. 04, 2026).
9. Iso, "ISO 13849-1:2023," ISO, 2023. <https://www.iso.org/standard/73481.html> (accessed Dec. 04, 2026).
10. UL LLC, "UL 6703 | Connectors for Use in Photovoltaic Systems," UL Standards & Engagement, Aug. 28, 2014. <https://www.shopulstandards.com/ProductDetail.aspx?UniqueKey=28341> (accessed Dec. 04, 2026).
11. "UL 1977 | Component Connectors for Use in Data, Signal, Control and Power Applications," UL Standards & Engagement, Dec. 07, 2022. <https://www.shopulstandards.com/ProductDetail.aspx?UniqueKey=43749> (accessed Dec. 04, 2026).
12. _Amazon.com_. <https://www.amazon.com/LF100LA-Phosphate-Rechargeable-Max-Continous-Discharge/dp/B0F8JDBY5J/ref=sr_1_4?crid=2FH2BZYDB01GQ&dib=eyJ2IjoiMSJ9.cOi7trwjNBWsvy6TY6PImv05UQX-XhJVrs7swFnOB_Qwg6lE1Ra0eDLpuhpoK3o4otGv-y4qHVVin1LGhcP8gmt7K1YBh6LcdMTmAH-eHwHQWrfvu64qSlrudaNQqGCRq9oOZbIwPVU1ntEG7Lqm0mU_N6BEBEZPsZE9wlTcZYbpBMF3imyJkk-FBgPebUYNroCQy1Um3SHzRw2EGFmpE--DBtB4PQatksjppos02fPhwC5RdI267oY8Ew-tBER9uBwW6reKJj7ZZAkVX4u-fESIjXX7Z9dGVZwgStBFFpQ.bzoACWcxsIAXz-NHa4IuJ9YBG0hAz9Ww4BxPOPJahVg&dib_tag=se&keywords=lithium+iron+phosphate+battery+cells&qid=1794250136&sprefix=lithium+iron+phosphate+battery+cells%2Caps%2C198&sr=8-4#averageCustomerReviewsAnchor> (accessed Nov. 11, 2026).
13. _digikey.com_. <https://www.digikey.com/en/products/detail/zeus-battery-products/PCIFR18650-1500/9828824> (accessed Nov. 11, 2026).
14. _Amazon.com_. <https://www.amazon.com/Max-Waterproof-Rechargeable-Phosphate-Protection/dp/B0F4MJKYXC/ref=sr_1_1_sspa?crid=2E74D1B4P2MUY&dib=eyJ2IjoiMSJ9.HXU5woYA9wo-xykOoRKW65ihwNOPMxGr-\_AroEgSSIxiHb1cjZIDjUeEuj98bwvYbCMsJdtYOPLS19IC232pS4sOPrjzmOoXhQxWrqHPfpLroiA1nZXyJOnDJeAIue4Cgl1RFgEIjyT6pc4CkarXjzqcMY1bHVs3LGHVUJDzh7m5MfSKPQCdlsEBOlAaO4mTPkeOpaAEpBZwfUJvYPKV9ul2TpvnpalJHZLScs1ZsjQTnq28hQcx3E0R6WRWTCxHfXx7PKeISzi8iO8Zg7ManFbpnHXtNGD5c-KGmFuQGyI.cgMn4PEYw1jvTN2SZzhQ5zwVUfFaXYb8UYCamoRBWF8&dib_tag=se&keywords=lifepo4%2Bbattery&qid=1794405567&sprefix=%2Caps%2C136&sr=8-1-spons&sp_csd=d2lkZ2V0TmFtZT1zcF9hdGY&th=1> (accessed Nov. 11, 2026).
15. R. Yudhistira, D. Khatiwada, and F. Sanchez, "A Comparative Life Cycle Assessment of Lithium-Ion and Lead-Acid Batteries for Grid Energy Storage," Journal of Cleaner Production, vol. 358, p. 131999, Apr. 2022, doi: 10.1016/j.jclepro.2022.131999.
16. T. Fan, W. Liang, W. Guo, F. Tao, and W. Li, "Life Cycle Assessment of Electric Vehicles' Lithium-Ion Batteries Reused for Energy Storage," _Journal of Energy Storage_, vol. 71, pp. 108126–108126, Nov. 2023, doi: 10.1016/j.est.2023.108126.
