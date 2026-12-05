## **<u>Function of the Inverter Subsystem</u>** 

### **<u>What is a Power Inverter</u>** 

Before we get into the function of Team 11’s Inverter subsystem, we need to first understand conceptually what a power inverter looks like and how it works fundamentally. An inverter on the back side has red and black DC terminals. The red is the positive DC input while the black is the negative DC input. It also includes a ventilation window to allow airflow to move around preventing heat buildup. An inverter on the front side includes an AC receptacle outlet and sometimes a USB Type-A port (Engineering Mindset). An inverter is an electronic device that converts direct-current (DC) power into alternating-current (AC). It is used to power common household appliances and electronic devices that require AC power from DC power sources. Some real-life examples include solar power and renewable energy systems, recreational vehicles and camping, construction/field work sites, emergency backup, and telecommunication networks (LINKCHAMP, Rogerele). 

### **<u>Function of Team 11’s Inverter</u>** 

The function of Team 11’s inverter is to convert 12 V of direct-current (DC) power stored in the generator’s 12.8 V nominal Dumfume LiFePO4 battery into 120 V of alternating current (AC) power. This power conversion will allow Team 11’s renewable energy generator to charge and power small electronic devices such as laptops and phones. The inverter receives DC power from the battery through the power distribution system and supplies AC power to the generator’s AC output receptacle. 

Team 11 selected the AIMS PWRI30012S pure sine wave inverter as the commercialized solution for this subsystem. The inverter is rated as 300 W of continuous power output and 600 W for surge power capacity output for 40 milliseconds (AIMS PWRI30012S). Although the power inverter can provide up to 300 W of continuous power, Team 11 has instead established using an intended operating limit of one-third the wattage (100 W)  for the inverter output. This operating wattage limit is intended to control the power drawn by the inverter and maintain the project’s overall power requirements. 

The inverter does not receive power directly from the solar panels. Instead, the solar energy is regulated through the MPPT solar charge controller and stored in the battery before being supplied to the inverter. Additionally, the battery receives energy through the external ACto-DC conversion charging system. 

The AIMS PWRI30012S power includes a built-in USB Type-A port rated at 5 V and 1A. This provides additional charge for compatible devices. However, the primary function and responsibility is to supply 120 V AC power to our electronic devices while also providing 

internal protection features to protect the inverter from various operating conditions such as low input voltage, overload current, overtemperature protection, and short circuitry (AIMS PWRI30012S). 

## **<u>Specifcations and Constraintsi</u>** 

The inverter subsystem must convert the generator’s 12.8 V DC battery supply into 120 V AC, 60 Hz frequency using the AIMS Power PWRI30012S pure sine wave inverter. The selected inverter is rated for 300 W continuous output and 600 W peak surge output. However, Team 11 has established a maximum normal AC operating limit of 100 W and a maximum combined output of 200 W across AC, DC, and USB connections. The subsystem shall incorporate appropriate DC wiring and overcurrent protection, electrical AC power monitoring, and automatic load disconnection while maintaining battery compatibility, affordability, and manufacturer’s installation requirements. 

### **Performance Specifications** 

- **DC Input Compatibility:** Subsystem shall operate from the 12.8 V nominal DUMFUME LiFePO4 battery supply. The AIMS manufacturer’s specified DC input operating range is 9.8-16 V. The battery’s rated voltage is 12.8 V, with a rated capacity of 100Ah and nominal stored power of 1,280 Wh [1][2]. 

- **AC Output Characteristics:** Subsystem  shall provide 120 V AC at 60 Hz using a pure sine wave output. The manufacturer’s specified THD is less than 3%. This output is intended to support compatible household electronics and other small electronic devices [1]. 

- **Inverter Power Limit:** The PWRI30012S is rated for 300 W continuous output and 600 W peak surge output for 40 milliseconds, the subsystem shall operate at no more than 100 W AC [1]. 

- **Maximum AC Operating Limit:** Subsystem shall operate at no more than 100 W AC during operation. This is a Team 11 system requirement rather than a limitation imposed by the inverter manufacturer. 

- **AC Overload Enforcement:** The 100 W AC inverter limit shall be enforced through both user operating instructions and electronic power monitoring with automatic load cutoff disconnection. An AC-rated relay or contactor shall disconnect the external load when measured AC power exceeds the established trip threshold. The threshold should be set at or below 100 W to account for measurement accuracy and response time. The final threshold and response time shall be decided during implementation and testing AIMS Power confirmed that an external AC-rated 

switching device may disconnect and reconnect the load while the inverter remains powered [5]. 

- **Combined Generator Power Limit:** Subsystem shall operate within 200 W maximum output requirement across AC,DC, and USB connections. The inverter’s 100 W AC limit must be coordinated with other subsystems preventing load from exceeding 200 W. 

- **Conversion Efficiency and Standby Consumption:** The manufacturer specifies inverter greater than 90% and a no-load current draw of 0.6 A. These characteristics shall be considered when calculating battery demand and estimated generator runtime. [1] 

### **Electrical Protection and Battery Compatibility** 

- **DC Input Current:** The inverter’s DC input current shall be evaluated using its conversion efficiency and operating voltage. Using 90 % efficiency calculated assumption, the estimated DC input current at 300 W AC output is approximately 26.04 A at 12.8 V and 34.01 A at 9.8 V.  These calculations provide preliminary design estimates. The final protection arrangement shall account for the manufacturer’s specifications. 

- **Battery Discharge Compatibility:** The selected DUMFUME battery manual specifies a 12.8 V nominal voltage, 100 Ah capacity, and 100 A maximum continuous discharge current.  These ratings establish the battery’s compatibility reference for the inverter’s DC input demand. The battery’s built-in BMS provides separate battery-level protection and does not replace the inverter branch’s required overcurrent protection [2]. 

- **DC Conductor Selection:** The manufacturer confirmed that 15 AWG fine-stranded copper cable is suitable for the inverter’s 300W / 25 A operation at cables up to 10 ft. For Team 11’s planned 1-3 ft installation, the selected conductor is 8 AWG finestranded copper for the inverter DC supply conductors [5]. 

- **External DC Fuse:** AIMS confirmed that a 30 A external inline DC fuse is suitable for the inverter’s 300W output throughout the DC input voltage range 9.8 – 16 V DC specified in the manual. The external fuse shall be installed in the positive branch of the inverter in addition to the inverter’s internal DC input fuse. The fuse holder shall be designed to hold a 30 A fuse or larger and shall have compatible DC voltage and interrupting-capacity ratings for the battery supply [5]. 

- **Fuse Coordination Verification:** The preliminary formula calculations using 300 W AC output, an efficiency of 90%, and our 9.8 V minimum input voltage estimates a current of 34.01 A. AIMS manufacturer confirmed that a 30 A external inline fuse is suitable for the inverter’s full rated output across the input voltage range. 

Manufacturers also confirmed fuse ratings shall be used in design basis. The final fuse and holder selection shall be checked for DC voltage rating, interrupting capacity, terminal compatibility, and suitability for the battery fault current [5]. 

 **DC Disconnect:** A DC disconnect switch shall be installed to isolate the inverter from the DC distribution system. AIMS recommends 12 V / 90 A disconnect switch for this inverter. The selected switch shall be verified for compatibility with the DC system, conductor size, terminals, and installation arrangement [5]. 

- **DC Distribution:** Inverter shall receive power through the centralized positive and negative DC busbars rather than being connected directly to the battery terminals. The positive supply branch shall include the external 30 A fuse and DC disconnect. The negative branch should connect to the negative bus-bar. 

- **Low-Voltage Protection:** Inverter manufacturer specifies low-voltage alarm and shutdown functions. These functions shall be considered separately from the battery’s BMS over-discharge protection. The battery manual has different overdischarge voltage figures. Therefore, the inverter’s low-voltage shutdown shall not be treated the same as the battery’s BMS cutoff [1][2]. 

### **Electrical and Safety Standards** 

- **Portable Power Pack Safety:** UL 2743, Standard for Portable Power Packs shall be considered as a relevant safety reference for the complete portable generator because the inverter is integrated into a battery-powered portable system Applicable electrical construction and protection requirements shall be considered during design [3]. 

- **Wiring and Overcurrent Protection:** NFPA 70, National Electric Code (NEC), shall be used as reference when evaluating conductor ampacity, overcurrent protection, disconnecting / cutoff means, and grounding and bonding requirements [4]. 

- **Grounding and Bonding:** The inverter chassis grounding connection shall be incorporated into the generator’s grounding and bonding design according to the manufacturer’s installation instructions. AIMS clarified that this high-frequency inverter cannot be bonded and that an external neutral-to-ground bond shall not be added. The factory AC wiring and neutral configuration shall remain unmodified. The system's equipment-grounding arrangement shall be evaluated separately according to the inverter manual and applicable electrical safety requirements [1] [4][5]. 

- **Manufacturer Installation Requirements:** The inverter shall be installed and operated by AIMS instruction manual. This includes DC input limits, wiring connections, grounding instructions, ventilation requirements, and built-in protective features [1]. 

### **Environmental and Thermal Constraints** 

- **Operating Temperature:** Inverter shall operate within the manufacturer’s specified operating temperature range of 32-113°F. The enclosure shall provide sufficient ventilation to prevent excessive heat accumulation [1]. 

- **Overtemperature Protection:** Inverter includes overtemperature protection at 149 °F ±8°F. This protection shall not be used as a alternative for adequate cooling and ventilation [1]. 

- **Ventilation and Mounting:** Inverter shall securely be mounted within the generator’s enclosure without preventing ventilation openings or cooling fan. Installation shall allow adequate airflow and access for maintenance and inspection. 

- **Moisture and Physical Protection:** Inverter shall be installed inside the generator’s enclosure to reduce exposure to rain, moisture, dust, and physical impact damage. The enclosure’s final IP rating shall be determined by the enclosure design. 

### **Ethical and Socioeconomic Constraints** 

- **Affordability:** Inverter subsystem including wiring, protection devices, and monitoring components, shall be selected with consideration for the project’s Team 11 $1,000 budget total. The inverter subsystem can only use a certain portion of the budget because the battery, solar panels, enclosure, embedded system, and other components must also be funded. 

- **User Safety:** Inverter shall include operating instructions and clearly identify output limitations. Users shall be informed of the 100 W AC restriction, electrical hazards, and importance of connecting compatible loads. Electrical cutoffs shall provide additional safety against accidental overload. 

- **Responsible Material Selection:** Conductors, protective devices, connectors, and mounting hardware shall be selected for durability and service life. Replaceable components shall be considered in open areas to reduce material waste and maintenance costs. 

## **<u>Trade Studies and Design Selection</u>** 

<u>Purpose</u> 

Team 11 evaluated several things including waveform types, custom inverters, and commercially available inverters before finalizing the inverter for the renewable energy generator. The purpose of the first trade study was to determine which output waveform would best support the renewable energy generator’s intended applications. These applications include powering electronic devices during outdoor demonstrations, in remote locations, and in other environments where utility power may not be available. The waveform produced by an inverter directly affects the quality of its AC output and the types of electrical equipment it can support. Three inverter waveform options were considered based on several evaluation criteria, including  AC output quality, electronic device compatibility, efficiency, purchase cost, total harmonic distortion, and suitability for the generator’s applications. 

### **<u>Square Wave Inverter</u>** 

A square wave inverter produces an AC waveform that switches instantly between positive and negative voltage levels. This type of waveform is generally associated with lower-cost inverter designs. However, its abrupt voltage transitions and high harmonic content result in poorer power quality than the other options. Additionally, the square wave output has limited compatibility with electronic devices and may cause electrical devices to operate incorrectly. These limitations make it unsuitable for Team 11’s renewable energy generator to support a variety of electronic devices. 

### **<u>[Eneronix]</u>** 

### **<u>Modified Sine Wave Inverter</u>** 



<!-- Start of picture text -->
Time<br><!-- End of picture text -->

Square Wave 

A modified sine wave inverter produces a stepped waveform that resembles a sinusoidal waveform. In terms of output quality and costs, it provides an intermediate option between the square wave and pure sine wave inverters. They operate many basic electrical loads, including lights, fans, and household appliances. However, the stepped waveform contains more harmonic distortion than a pure sine wave inverter and may not be fully compatible with sensitive electronic devices. This limitation is very important for  Team 11, because the renewable energy generator is intended to supply power to electronic devices such as laptops, phones, and other small consumer electronics. N 



<!-- Start of picture text -->
Modified Sine V<br>[Eneronix]<br><!-- End of picture text -->

### **<u>Pure Sine Wave Inverter</u>** 

A pure sine wave inverter produces a smooth AC waveform that resembles electrical power supplied by utility outlets, providing better waveform quality than modified and square wave inverters (CHISAGE ESS, Samlex America ). Its extremely low harmonic distortion and broad device compatibility make it suitable for a wide range of electrical devices. Sadly, good and efficient things come at a price. Pure sine wave inverters usually have a higher purchase cost than the square and modified sine wave alternatives. Despite the higher cost, the improved output quality better supports Team 11’s intended applications. 

Furthermore, this waveform reduces the risk of incompatibility with sensitive electronic devices. 

# <u>M</u> 

### **<u>[Eneronix]</u>** 

### **<u>Waveform Trade Study #1 – Weighted Decision Matrix</u>** 

1. <u>Evaluation Criteria and Weights</u> 

The weights below reflect Team 11’s intended use for powering a variety of electronic devices while controlling cost and energy losses. 

|**Criterion**|**Weight**|**Weight Rationale**|
|---|---|---|
|Device Compatibility|0.30|The generator must support<br>a broad range of consumer<br>electronics.|
|AC output quality|0.20|A cleaner waveform is<br>important for sensitive<br>electronic loads.|
|Purchase Cost<br>f|0.20|The generator must remain<br>within theproject budget.|
|Efficiencyand heat|0.15|Energylosses reduce run-|



|generation||time and increase cooling|
|---|---|---|
|||requirements.|
|Harmonic distortion and|0.15|Lower distortion and|
|EMI||interference are desirable|
|||for reliable operation|
|**Total**|**1.00**||



#### 2. <u>Scoring scale</u> 

Each alternative receives a rating from 1 to 5. Higher scores represent more desirable performance than lower ones. 

|**Score**|**Description**|
|---|---|
|1|VeryPoor|
|2|Poor|
|3|Acceptable|
|4|Good|
|5|Excellent|



#### 3. <u>Weighted Decision Matrix</u> 

|**Criterion**|**Weight**|**Square Wave**|**Modified Sine**<br>**Wave**|**Pure Sine**<br>**Wave**|
|---|---|---|---|---|
|Device Compatibility|0.30|1|3|5|
|AC output quality|0.20|1|3|5|
|Purchase Cost|0.20|5|4|2|
|Efficiency and Heat<br>Generation|0.15|1|3|5|
|Harmonic distortion<br>and EMI|0.15|1|3|5|
|**Weighted Total**|**1.00**|**1.80**|**3.20**|**4.40**|



#### 4. <u>Example Calculation</u> 

For the pure sine wave option: 

_S pure_ = ( 0.30 )(5 ) + ( 0.20 )(5 )+ ( 0.20 )( 2)+( 0.15 )(5 )+( 0.15 )(5 )=4.40 / 5.00 

The same calculation is also applied to the square and modified sine wave inverters, and we see that they received a score of 1.80 and 3.20 as the weighted total. 

### **<u>Inverter Output Waveform Trade Study – Final Selection</u>** 

Team 11 evaluated the square wave, modified sine wave, and pure sine wave inverter outputs using a weighted decision matrix. Five evaluation criteria were selected: device compatibility, AC output, quality, purchase cost, efficiency and heat generation, and harmonic distortion and electromagnetic interference (EMI). Each criterion was given a weight based on its importance to the generator’s intended applications. The weights total 1.00, and each waveform option was rated using a scale from 1 to 5 with 1 being very poor and 5 being excellent. The outcome of the weighted matrix produced the following results: Square wave received the lowest score of 1.80, Modified sine wave received the intermediate score of 3.20, and Pure sine wave received the best score of 4.40. The strongest advantages of the pure sine wave include device compatibility, AC output quality, efficiency, and low harmonic distortion. These traits support Team 11’s objective of providing AC power to a variety of consumer electronics and electrical loads. 

The modified sine wave received an intermediate weighted score of 3.20. Its lower purchase cost compared to the pure sine wave makes it a reasonable option for less demanding applications. However, its stepped output waveform makes it less compatible with sensitive electronics. The square wave received the lowest score of 1.80. Although it offers the lowest purchase cost, its limited device compatibility and poor output quality make it unsuitable for the generator’s intended applications. Based on these comparisons, Team 11 selected pure sine wave output despite having the highest cost. The selection was because device compatibility was prioritized over initial cost. The selected AIMS PWRI30012S inverter supports this decision with a manufacturer specified total harmonic distortion (THD) of less than 3 percent. The numerical ratings in the decision matrix evaluation are preliminary qualitative engineering judgments based on a general comparison between the different types of output waveforms (CHISAGE ESS). 

### **<u>Commercial Pure Sine Inverter Trade Study #2 – Weighted Decision Matrix</u>** 

#### <u>Purpose</u> 

After selecting pure sine wave output as the preferred inverter waveform, the next step was to do another trade study between the commercially available inverters. The purpose was to identify the best inverter that satisfies the electrical requirements of the system while also considering things like compatibility, AC output quality, purchase cost, efficiency, and 

total harmonic distortion. This eliminated the commercialized modified sine wave inverters and square wave inverters by justification of our waveform trade study previously. 

The three commercialized candidates evaluated were the AIMS PWRI30012S, WZRELB SE300, and the Go Power GP-SW300-12. Each of them provides 300 W continuous output, making them good options. Team 11 will limit the inverter’s AC output to a maximum of 100 W to remain within the overall 200 W combined output requirement. 

|**Specification**|**AIMS PWRI30012S**|**WZRELB SE300**|**Go Power GP-**<br>**SW300-12**|
|---|---|---|---|
|Nominal DC input|12 V DC|12 V DC|12 V DC|
|Continuous Output|300 W|300 W|300 W|
|Surge Output|600 W|600 W|450 W|
|AC Output Voltage|120 V|120 V|110 V|
|Output Frequency|60 Hz|60 Hz|60 Hz|
|THD|Less than 3%|Less than 5%|Less than 3%|
|Efficiency|Greater than 90%|85%|80-90%|
|f<br>Cooling|Load-based fan|Temperature-<br>controlled fan|Thermostatically<br>controlled fan|



The AIMS PWRI30012S provides 300 W continuous output and 600 W surge capacity. Its published manufacturer specifications include greater than 90 percent efficiency, less than 3 percent total harmonic distortion, and a 120 V AC output. Its 12 V DC input is compatible with the project’s nominal 12.8 V battery system. (AIMS Power) 

The WZRELB SE300 is another 300 W pure sine wave inverter with a 600 W peak surge capacity. The 12 V version is listed at a price of $61.99, however when it comes to compatibility, THD, and safety certification information this was not verified by the manufacturer. (WZRELB) 

The Go Power GP-SW300-12 provides 300 W continuous output and 450 W peak surge capacity. It produces pure sine wave output with less than 3% THD and has an efficiency range of 80 to 90 percent. Additionally, it includes two GFCI outlets and is listed for UL 458. Unfortunately, this model is outdated and being sold at outlet pricing making it very limited and difficult to find. (Go Power!) 

#### 1. <u>Evaluation Criteria and Weights</u> 

Just like the waveform output quality, we used the same five criteria to compare the three inverters. Each criterion was given a weight percentage based on its importance to design 

and operating requirements. In addition, we also added the rating scale from 1 to 5, where 1 represents the least favorable (very poor) and 5 represents the most favorable (excellent). 

|**Criterion**|**Weight**|**Weight Rationale**|
|---|---|---|
|Device Compatibility|0.30|Evaluates compatibility with the<br>12.8 V battery system and<br>required AC output voltage and<br>frequency.|
|AC output quality|0.20|Evaluates inverter’s ability to<br>provide stable AC output suitable<br>topoweringdevices.|
|Purchase Cost<br>f|0.20|Evaluates inverter’s purchase<br>price to overallproject’s budget.<br>f|
|Efficiency and heat<br>generation|0.15|Evaluates conversion efficiency<br>and potential energy losses and<br>heatgeneration duringoperation.|
|Harmonic distortion and<br>EMI|0.15|Evaluates inverter’s total<br>harmonic distortion (THD) and<br>concerning electromagnetic<br>interference(EMI).|
|**Total**|**1.00**||



#### 2. <u>Scoring scale</u> 

|**Score**|**Description**|
|---|---|
|1|VeryPoor|
|2|Poor|
|3|Acceptable|
|4|Good|
|5|Excellent|



The weighted score for each inverter was calculated using the following equation: 

#### **Weighted Score = Σ (Criterion Weight x Candidate Rating)** 

Each potential solution received a rating between 1 and 5 for each criterion. The individual weighted scores were then added to determine the overall score with the maximum possible score being 5.00. 

#### 3. <u>Weighted Decision Matrix</u> 

|**Criterion**<br>**Weight**|**AIMS**|**WZRELB**<br>**Go Power**|
|---|---|---|



|||**PWRI30012S**|**SE300**|**GP-SW300-12**|
|---|---|---|---|---|
|Device|0.30|5|4|4|
|Compatibility|||||
|AC outputquality|0.20|5|4|5|
|Purchase Cost<br>f|0.20|4|5|4|
|Efficiency and|0.15|5|4|4|
|heatgeneration|||||
|Harmonic<br>distortion and EMI|0.15|5|4|5|
|**Total**|**1.00**|**4.80**|**4.20**|**4.35**|



#### 4. <u>Weighted Score Calculations</u> 

AIMS PWRI30012S 

(0.30)(5) + (0.20)(5) + (0.20)(4) + (0.15)(5) + (0.15)(5) 

**Total Weighted Score = 4.80 / 5.00** 

WZRELB SE300 

(0.30)(4) + (0.20)(4) + (0.20)(5) + (0.15)(4) + (0.15)(4) 

**Total Weighted Score = 4.20 / 5.00** 

Go Power GP-SW300-12 

(0.30)(4) + (0.20)(5) + (0.20)(4) + (0.15)(4) + (0.15)(5) 

**Total Weighted Score = 4.35 / 5.00** 

#### 5. <u>Trade study Results and Analysis</u> 

Based on the preliminary weighted decision matrix, the AIMS PWRI30012S achieved the highest overall score of 4.80 out of 5.00. The Go Power GP-SW300-12 ranked second with a score of 4.35, followed lastly by the WZRELB with a score of 4.20 

The AIMS PWRI30012S received the highest overall rating because its specifications aligned closely with electrical requirements of Team 11’s generator. The 12 V DC input is compatible with the nominal 12.8 V battery system, and its 120 V AC output meets the intended AC supply requirement. The inverter provides 300 W continuous output and 600 W surge capacity. The efficiency is greater than 90% and the THD is less than 3%. (AIMS Power) 

The WZRELB SE300 provides a lower-cost alternative listed at approximately  $61.99. It provides a 300 W continuous output rating and a 600 W peak surge capacity. However, the electrical configuration, THD, efficiency, and safety certification information were not verified by the manufacturer manual. This ultimately, reduces its compatibility with the project. (WZRELB) 

The Go Power GP-SW300-12 provides 300 W continuous output, 450 W peak surge capacity, and THD less than 3%. Additionally, it includes two GFCI receptacle outlets and has been listed to UL 458. However, the AC output is 110 V AC, which is below the intended 120 V AC target. The efficiency is less than the AIMS inverter, and the model is outdated making it harder to obtain. (Go Power!) 

The commercialized inverter comparison therefore identifies the AIMS PWRI30012S as the strongest candidate based on specifications and weighted matrix decision. 

#### 6. <u>Final Inverter Selection</u> 

Team 11 selected the AIMS PWRI30012S 300 W Pure Sine Wave Inverter for the renewable energy generator. The AIMS inverter was selected because it provides the required 12 V DC input and 120 V AC output while offering a 600 W surge rating, greater than 90% efficiency, and less than 3% THD. These attributes make it suitable for supplying AC power to electronics like laptops, phones, and other small electronics. The WZRELB SE300 and the Go Power GP-SW300 12 were good candidates but just did not satisfy our requirements to the same extent as the AIMS inverter. The WZRELB SE300 has the lowest purchase price, but the manufacturer did not provide enough information that was verifiable. The Go Power GP-SW300-12 was a very close option compared to the AIMS. It has great safety features, but the efficiency was a bit lower, output voltage is 110 V AC RMS, purchase price was slightly higher, and it is not manufactured anymore due to being outdated. Overall, the AIMS PWRI30012S provides the strongest documented combination of output voltage, efficiency, peak surge capacity, and waveform quality based on Team 11’s project requirements. 

#### 7. <u>Integration with the Generator</u> 

Although the selected AIMS PWRI30012S inverter is rated for 300 W of continuous output power, Team 11 has established an operational limit of 100 W maximum AC output from the inverter. This limit is part of the overall system power-management plan and is separate from the inverter’s manufacturer-rated capacity. Based on an estimated inverter efficiency of 90%, delivering 100 W of AC output requires approximately 111.11 W of DC input power. 

At nominal battery voltage of 12.8 V, this corresponds to approximately 8.68 A of DC input current. 

The inverter will connect to the generator’s DC distribution bus-bars through a dedicated protected branch. The branch includes an external DC fuse, a DC overcurrent breaker, and a DC disconnect switch. Conductor sizing and protective-device ratings will be finalized based on the inverter manufacturer’s installation guidance, applicable electrical requirements, and the team’s operating conditions. The inverter’s 100 W AC output limit will be managed as part of the system’s power-management plan. The remaining DC and USB outputs, including the USB Type-A and Type-C,  will share the remaining output capacity keeping the generator’s combined output within the 200W system limit. 

## <u>Overview of Proposed Solutions</u> 

The inverter subsystem will use the AIMS PWRI30012S pure sine wave inverter to convert the generator’s 12.8 V DC battery supply into 120 V AC output and outputting a waveform frequency of 60 Hz with less than 3% total harmonic distortion (THD). The inverter is rated for 300 W continuous output and 600 W peak surge output. However, Team 11 will reduce the operating limit of the continuous limit to 100 W to maintain the generator’s 200 W combined output limit. 

The inverter will receive power through the generator’s DC positive and negative bus-bars. The positive supply branch will include a 30 A external DC fuse and a recommended 12 V / 90 A DC disconnect switch. The planned 1-3 ft cable length DC connection will use 8 AWG fine-strapped copper conductors, subject to change up until final installation. 

To enforce the 100 W AC limit, an external power-monitoring system will measure the inverter’s AC output and control an AC-rated relay or contactor. If the power is measured above our established threshold, the relay will disconnect the external load while the inverter remains powered. The threshold max will be set at or below 100 W to factor in measurement accuracy and response time. Users will receive instructions regarding the required AC load. 

The inverter will operate separately from the solar charging system, drawing the stored energy from the battery through the DC distribution busbars. It will securely be installed inside the generator enclosure with adequate ventilation for airflow and access for maintenance and inspection. The chassis grounding will follow the manufacturer’s installation instructions. Factory AC wiring shall remain unmodified, and no external neutral-to-ground bond shall be added. 

Overall, the design uses a commercial inverter with external DC protection and AC load monitoring to provide the required AC power while also maintaining the generator’s operating limits and compatibility with the other subsystems. 

## <u>Interface with Other Subsystems</u> 

The inverter subsystem interfaces with the battery, DC distribution system, embedded control system, enclosure, and external electrical loads. These interfaces provide power, monitoring, protection, and physical connections required for operation. 

### **Battery and DC Distribution Subsystem** 

The inverter receives 12.8 V DC power from the Dumefume LiFePO4 battery through the centralized positive and negative DC bus-bars. The positive inverter supply branch includes a 30 A external DC fuse and a 12 V / 90 A DC disconnect switch. The negative inverter branch connects to the negative bus-bar branch. The inverter converts the supplied DC power into 120 V AC, 60 Hz output. The battery’s BMS provides battery protection, while the external fuse protects the inverter’s DC supply branch. 

### **Embedded Control and Monitoring Subsystem** 

The inverter subsystem interfaces with the embedded system through external AC powermonitoring components. Voltage and current measurements will be used to determine the real power delivered to connected AC loads. The embedded controller will monitor this information and operate an AC-rated relay or contactor to disconnect the load if the established 100 W operating threshold is exceeded. The exact sensor, controller connections, and communication method will be determined after component selection. 

### **AC Output and External Loads** 

The inverter provides 120 V AC, 60 Hz frequency power through its built-in AC receptacle. The AC output connects to the external monitoring and switching arrangement before supplying the designated project load connection. The relay or contactor allows the external load to be disconnected without shutting down the inverter. The AC interface must maintain appropriate voltage, current, insulation, and grounding requirements. 

### **Enclosure Subsystem** 

The enclosure provides the physical mounting location and protection for the inverter. It must accommodate the inverter’s dimensions, DC wiring, AC connections, and mounting hardware while maintaining adequate ventilation around the cooling fan and openings. The inverter chassis-ground connection will be incorporated into the generator’s grounding 

arrangement based on the manufacturer’s instructions. Factory AC wiring shall remain unmodified with no external neutral-to-ground bond. 

### **Interface Summary** 

The inverter subsystem receives DC power from the battery distribution system, exchanges monitoring information with the embedded control system, supplies AC power to external loads, and relies on the enclosure for mounting and environmental protection. These interfaces must work together to maintain safe operation and the generator’s 200 W combined output limit. 

## <u>Buildable Schematic</u> 

Build schematics for the inverter will be coming soon as well. AIMS manufacturer do not show what the build schematic in the specification manual. I have contacted them to see if it is possible for me to see what it looks like, but if not I will go ahead and create a buildable schematic that demonstrates what the AIMS PWRI30012S pure sine wave inverter circuit looks like. I will have this section completed by Capstone II. I sincerely apologize Dr. Storm and Owen for the latency on this. 

## <u>Flowchart</u> 



<!-- Start of picture text -->
System operating normally?<br>No<br>Open AC output relay Measure AC voltage andcurrent<br>Enter fault state Calculate real AC power inwatts<br>No Power above trip threshold?<br>Fault cleared and reset? Reset conditions satisfied?<br>Start<br>Initialize controller and sensors Keep AC relay closed Open AC output relay<br>Check sensor and relay status Display overload warning<br>Wait for load reduction and<br>reset<br><!-- End of picture text -->

Flow chart is still a work in progress and is not finalized yet, but this gives good reference to how the Inverter subsystem should work. Plan to have this ready to go and done by Capstone II. I apologize Dr. Storm and Owen on the latency. 

## <u>BOM (Build of Materials)</u> 

BOM is subject to change depending on the values needed for the items. I will have this ready and finished during Capstone II when it is time to go ahead and start building. I will continue to work on all the remaining unfinished sections, but I will not have it done by tonight unfortunately. I apologize Dr. Storm and Owen on the latency. 

|BOM Item|Product|Vendor|Qty|Unit$|Subtotal$|URL|
|---|---|---|---|---|---|---|
|Inverter|AIMS<br>PWRI30012S|Digikey|1|94.00|94.00||
|Positive DC<br>terminal<br>cable|Red 8 AWG<br>ANCOR marine<br>batterycable||1||||
|Negative DC<br>terminal<br>cable|Black 8 AWG<br>ANCOR marine<br>batterycable||1||||
|External DC<br>fuse|Renogy 30 A<br>ANL Fuse Set<br>with Cover||1||||
|DC Fuse<br>Holder|Blue Sea<br>Systems MRBF<br>Terminal Fuse<br>Block||1||||
|DC Manual<br>Disconnect<br>Switch|Victron VBS<br>127010010||1||||
|Chassis<br>grounding<br>conductor|ANCOR Green<br>8 AWG Marine<br>BatteryCable||||||



## <u>Analysis</u> 

The analysis section is also a work in progress (WIP) as well. Since the BOM, Flowchart, and Buildable Schematic were not finalized I wanted to finish them so that I can give an accurate analysis based on all the information up until this point. This will be done and completed by Capstone II.  I sincerely apologize Dr. Storm and Owen for the latency. 

## <u>References</u> 

References are not finalized yet. I am still currently adding more references. Additionally, I am also still making sure the format is properly cited correctly and is in numerical order. Apologies for not having this done as well this will be ready to go in Capstone II. 

_<u>CHISAGE</u>_ <u>[1] CHISAGE, “Pure Sine Wave, Modified Sine Wave, And Square Wave Inverter,”</u> _<u>ESS</u>_ <u>. [Online]. Available: https://chisagess.com/pure-sine-wave-modified-sine-wave-andsquare-wave-inverter/. [Accessed: Nov. 30, 2026].</u> 

<u>[2] Samlex America. (n.d.).</u> _<u>Pure sine wave versus modified sine wave inverters</u>_ <u>. https://samlexamerica.com/resources-support/faq/pure-sine-wave-versus-modified-sinewave-inverters/</u> 

<u>[3] Pearson South Africa. (n.d.).</u> _<u>Electrical trade theory N3</u>_ <u>(Module 10, Solar Energy, p. 209). https://za.pearson.com/content/dam/region-growth/south-africa/pearson-south-africa/ fles/9781485717393i</u> -Electrical-Trade-Theory-N3.pdf 

<u>[4] AIMS Power. (n.d.).</u> _<u>PWRI30012S / PWRI30024S DC to AC pure sine power inverter: Instruction manual</u>_ <u>.</u> 

<u>https://www.aimscorp.net/documents/PWRI30012S%20May%205%202018.pdf</u> 

<u>[5] AIMS Power. (n.d.).</u> _<u>PWRINV250W instruction manual</u>_ <u>. ManualsLib.</u> 

<u>https://www.manualslib.com/manual/2339462/Aims-Power-Pwrinv250w.html</u> 

<u>[6] DigiKey. (n.d.).</u> _<u>AIMS Power PWRI30012S: 300-watt pure sine inverter</u>_ <u>. https://www.digikey.com/en/products/detail/aims-power/PWRI30012S/14205343</u> 

<u>[7] Nature Power Products. (n.d.).</u> _<u>Nature Power 300 watt power inverter (SKU 37300)</u>_ <u>. https://naturepowerproducts.com/products/nature-power-300-watt-power-inverter/</u> 

<u>[8] Go Power! (n.d.).</u> _<u>300 watt modified sine wave inverter (GP-300)</u>_ <u>. https://gopowersolar.com/products/300-watt-modified-sine-wave-inverter/</u> 

<u>[9] Go Power! (n.d.).</u> _<u>300 watt pure sine wave inverter 12V (GP-SW300-12)</u>_ <u>. https://gopowersolar.com/products/300-watt-pure-sine-wave-inverter-12v</u> 

<u>[10] WZRELB. (n.d.).</u> _<u>Pure sine wave inverter user manual</u>_ <u>. https://cdn.enfsolar.com/z/pp/pshv1o21988w/WZRELB-Inverter-User-Manual.pdf</u> 

<u>[11] DUMFUME.</u> _<u>12 V LiFePO4 Battery User Manual.</u>_ <u>Manufacturer documentation for the selected 12.8 V battery system.</u> 

<u>[12] National Fire Protection Association.</u> _<u>NFPA 70: National Electrical Code.</u>_ <u>https://www.nfpa.org/codes-and-standards/nfpa-70-standard-development/70</u> 

<u>[13] Underwriters Laboratories.</u> _<u>UL 2743: Portable Power Packs.</u>_ 

<u>https://www.shopulstandards.com/ProductDetail.aspx?UniqueKey=49072</u> 

<u>[14] DigiKey.</u> _<u>AIMS Power PWRI30012S Product Listing.</u>_ 

<u>https://www.digikey.com/en/products/detail/aims-power/PWRI30012S/14205343</u> 

<u>[15] Tennessee Technological University.</u> _<u>Capstone Design Handbook 2026.</u>_ 

