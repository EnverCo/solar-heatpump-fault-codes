# Solar Inverter & Heat Pump Fault Codes — OEM Diagnostic Reference

A structured, manual-verified quick reference for **217 solar inverter, hybrid battery, microinverter, and air-to-water heat pump fault codes** across **10 major manufacturers**.

Each entry clearly separates **Homeowner-Safe External Checks** (57 codes) from **High-Voltage / Sealed F-Gas Refrigerant Faults Requiring Licensed Technicians** (160 codes).

- **Live Interactive Search & Schematics:** [https://voltfaults.com/](https://voltfaults.com/)
- **Complete Filterable Directory (217 Codes):** [https://voltfaults.com/directory/](https://voltfaults.com/directory/)
- **AI / LLM Plain-Text Index:** [llms.txt](https://voltfaults.com/llms.txt) · [llms-full.txt](https://voltfaults.com/llms-full.txt)

---

## Covered Manufacturers (10 Brands · 217 Verified Guides)

| Manufacturer | Hardware Category | Verified Codes | DIY External Checks | Pro / Sealed Chassis | Full Fault Table |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Growatt** | Solar Inverter | 30 | 6 | 24 | [View Growatt Codes](https://voltfaults.com/growatt/) |
| **SolarEdge** | Solar Inverter & Optimizers | 26 | 9 | 17 | [View SolarEdge Codes](https://voltfaults.com/solaredge/) |
| **Enphase** | Microinverters | 22 | 7 | 15 | [View Enphase Codes](https://voltfaults.com/enphase/) |
| **Deye** | Hybrid Solar Inverter | 26 | 4 | 22 | [View Deye Codes](https://voltfaults.com/deye/) |
| **SMA Sunny Boy** | Solar Inverter | 24 | 7 | 17 | [View SMA Sunny Boy Codes](https://voltfaults.com/sma/) |
| **Daikin Altherma** | Air-to-Water Heat Pump | 24 | 0 | 24 | [View Daikin Altherma Codes](https://voltfaults.com/daikin/) |
| **Fronius** | Solar Inverter | 22 | 13 | 9 | [View Fronius Codes](https://voltfaults.com/fronius/) |
| **Victron Energy** | Off-Grid & Battery Inverters | 12 | 4 | 8 | [View Victron Energy Codes](https://voltfaults.com/victron/) |
| **Sungrow** | Hybrid Solar Inverter | 16 | 6 | 10 | [View Sungrow Codes](https://voltfaults.com/sungrow/) |
| **Mitsubishi Electric Ecodan** | Air-to-Water Heat Pump | 15 | 1 | 14 | [View Mitsubishi Electric Ecodan Codes](https://voltfaults.com/mitsubishi/) |

---

## High-Impact Fault Code Quick Reference by Brand

### Growatt (Solar Inverter)

Full brand index: [https://voltfaults.com/growatt/](https://voltfaults.com/growatt/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Error 102` | Growatt Error 102: Consistent Fault (Dual-CPU Sampling Mismatch) | Critical | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/growatt/growatt-error-102/) |
| `Error 117` | Growatt Error 117: Internal AC Relay Fault (Grid Switch Failure) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/growatt/growatt-error-117/) |
| `Error 121` | Growatt Error 121: Internal Communication / Processor Fault | Critical | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/growatt/growatt-error-121/) |
| `Warning 207` | Growatt Warning 207: USB / U-Disk Over-Current Protection | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/growatt/growatt-warning-207/) |
| `Error 302` | Growatt Error 302: No AC Connection (Utility Grid or Breaker Loss) | Critical | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/growatt/growatt-error-302/) |
| `Warning 401` | Growatt Warning 401: Inverter Communicates with Meter Abnormal | Warning | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/growatt/growatt-warning-401/) |

### SolarEdge (Solar Inverter & Optimizers)

Full brand index: [https://voltfaults.com/solaredge/](https://voltfaults.com/solaredge/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Error 18x86` | SolarEdge Error 18x86: PV Isolation Fault (Earth Ground Leakage) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/solaredge/solaredge-error-18x86/) |
| `Error 8x58` | SolarEdge Error 8x58: Three-Phase / Synergy Array Isolation Fault | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/solaredge/solaredge-error-8x58/) |
| `Error 18xC` | SolarEdge Error 18xC: DC Arc Fault Detected (AFCI Safety Lockout) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/solaredge/solaredge-error-18xc/) |
| `Error 18x75` | SolarEdge Error 18x75: Overtemp (Internal Thermal Protection Shutdown) | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/solaredge/solaredge-error-18x75/) |
| `Error 18x37` | SolarEdge Error 18x37: V-Line Max (AC Grid Voltage Too High) | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/solaredge/solaredge-error-18x37/) |
| `Error 18x1E` | SolarEdge Error 18x1E: AC Line-to-Neutral Voltage Below Threshold (V_LN Min) | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/solaredge/solaredge-error-18x1e/) |

### Enphase (Microinverters)

Full brand index: [https://voltfaults.com/enphase/](https://voltfaults.com/enphase/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Alert: Not Reporting` | Enphase Microinverter Not Reporting (PLC Signal or Breaker Drop) | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/enphase/enphase-microinverter-not-reporting/) |
| `Error: DC Resistance Low` | Enphase DC Resistance Low — Power Off (Latched GFDI Fault) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/enphase/enphase-dc-resistance-low/) |
| `Alert: Grid Disconnected` | Enphase Grid Disconnected (AC Breaker Open or Utility Outage) | Critical | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/enphase/enphase-grid-disconnected/) |
| `Alert: Envoy Offline` | Enphase Envoy / IQ Gateway Not Reporting (Offline From Enlighten) | Info | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/enphase/enphase-envoy-offline/) |
| `Error: System Controller` | Enphase IQ System Controller Fault (MID Relay / Microgrid Failure) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/enphase/enphase-iq-system-controller-fault/) |
| `Alert: Over-Temperature` | Enphase Over-Temperature Shutdown (Thermal Derating / Cutout) | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/enphase/enphase-over-temperature-shutdown/) |

### Deye (Hybrid Solar Inverter)

Full brand index: [https://voltfaults.com/deye/](https://voltfaults.com/deye/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Error F01` | Deye Error F01: DC Input Polarity Reverse Fault | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/deye/deye-error-f01/) |
| `Error F13` | Deye Error F13: Working Mode / Grid Type Change Transition | Low | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/deye/deye-error-f13/) |
| `Error F23` | Deye Error F23: GFCI Transient Leakage Current Fault | High | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/deye/deye-error-f23/) |
| `Error F30` | Deye Error F30: AC Main Contactor / Grid Relay Fault | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/deye/deye-error-f30/) |
| `Error F35` | Deye Error F35: No Utility Grid Detected (AC Loss / Outage) | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/deye/deye-error-f35/) |
| `Error F56` | Deye Error F56: DC Busbar Voltage Too Low (Hybrid) / Phase Loss (String) | High | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/deye/deye-error-f56/) |

### SMA Sunny Boy (Solar Inverter)

Full brand index: [https://voltfaults.com/sma/](https://voltfaults.com/sma/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Error 101` | SMA Event 101: Grid Fault — High Grid Voltage / Line-Neutral Peak | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sma/sma-error-101/) |
| `Error 102` | SMA Event 102: Grid Fault — Upper Grid Voltage / Impedance Limit | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sma/sma-error-102/) |
| `Error 301` | SMA Event 301: 10-Minute Rolling Mean Grid Voltage Exceeded | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sma/sma-error-301/) |
| `Error 3501` | SMA Event 3501: Insulation Failure (PV Array Earth Ground Fault) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/sma/sma-error-3501/) |
| `Error 6501` | SMA Event 6501: Overtemperature Interior (Thermal Derating / Shutdown) | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sma/sma-error-6501/) |
| `Error 7501` | SMA Event 7501: Interior Cooling Fan Failure or Blocked Airflow | Warning | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sma/sma-error-7501/) |

### Daikin Altherma (Air-to-Water Heat Pump)

Full brand index: [https://voltfaults.com/daikin/](https://voltfaults.com/daikin/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Fault A1` | Daikin Altherma Fault A1: Indoor Unit PCB / EEPROM Failure | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/daikin/daikin-fault-a1/) |
| `Fault C4` | Daikin Altherma Fault C4: Heat Exchanger Thermistor Abnormality | Warning | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/daikin/daikin-fault-c4/) |
| `Fault E1` | Daikin Altherma Fault E1: Outdoor Unit PCB Defect / EEPROM Error | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/daikin/daikin-fault-e1/) |
| `Fault E3` | Daikin Altherma Fault E3: High Pressure Switch Actuated (HPS Trip) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/daikin/daikin-fault-e3/) |
| `Fault L4` | Daikin Altherma Fault L4: Inverter Heatsink Overheating (>93°C) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/daikin/daikin-fault-l4/) |
| `Fault L5` | Daikin Altherma Fault L5: Instantaneous Compressor Overcurrent | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/daikin/daikin-fault-l5/) |

### Fronius (Solar Inverter)

Full brand index: [https://voltfaults.com/fronius/](https://voltfaults.com/fronius/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `State 102` | Fronius State 102: AC Grid Voltage Too High (Overvoltage Trip) | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/fronius/fronius-state-102/) |
| `State 103` | Fronius State 103: AC Grid Voltage Too Low (Undervoltage Trip) | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/fronius/fronius-state-103/) |
| `State 240` | Fronius State 240: DC Arc Detected (AFCI Safety Shutdown) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/fronius/fronius-state-240/) |
| `State 307` | Fronius State 307: DC Low Input Voltage (PV Array Under Start Threshold) | Low | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/fronius/fronius-state-307/) |
| `State 509` | Fronius State 509: No Solar Feed-In for 24 Hours (Production Pause Alert) | Low | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/fronius/fronius-state-509/) |
| `State 560` | Fronius State 560: Power Reduction Due to Over-Frequency (Grid Support P(f)) | Low | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/fronius/fronius-state-560/) |

### Victron Energy (Off-Grid & Battery Inverters)

Full brand index: [https://voltfaults.com/victron/](https://voltfaults.com/victron/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Error #20` | Victron SmartSolar Error #20: Maximum Bulk Time Exceeded | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/victron/victron-error-20/) |
| `Error #34` | Victron SmartSolar Error #34: PV Input Over-Current Shutdown | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/victron/victron-error-34/) |
| `Error #68` | Victron SmartSolar Error #68: Network Misconfigured | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/victron/victron-error-68/) |
| `VE.Bus Error 8` | Victron MultiPlus VE.Bus Error 8: Ground Relay Test Failed | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/victron/victron-vebus-error-8/) |
| `Low Battery Alarm` | Victron MultiPlus: Low Battery Pre-Alarm & Dynamic Cutoff | High | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/victron/victron-low-battery-alarm/) |
| `Overload Alarm` | Victron MultiPlus: Inverter Overload Pre-Alarm & Shutdown | High | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/victron/victron-overload-alarm/) |

### Sungrow (Hybrid Solar Inverter)

Full brand index: [https://voltfaults.com/sungrow/](https://voltfaults.com/sungrow/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Fault 003` | Sungrow Fault 003: Grid Transient Overvoltage Protection Trip | High | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sungrow/sungrow-fault-003/) |
| `Fault 012` | Sungrow Fault 012: Excess Leakage Current (Residual Current Fault) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/sungrow/sungrow-fault-012/) |
| `Fault 014` | Sungrow Fault 014: 10-Minute Average Grid Overvoltage Trip | High | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sungrow/sungrow-fault-014/) |
| `Fault 036` | Sungrow Fault 036: Radiator (Heatsink) Over-Temperature Protection | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sungrow/sungrow-fault-036/) |
| `Fault 037` | Sungrow Fault 037: Inverter Internal Over-Temperature Protection | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/sungrow/sungrow-fault-037/) |
| `Fault 039` | Sungrow Fault 039: Low System Insulation Resistance (ISO Fault) | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/sungrow/sungrow-fault-039/) |

### Mitsubishi Electric Ecodan (Air-to-Water Heat Pump)

Full brand index: [https://voltfaults.com/mitsubishi/](https://voltfaults.com/mitsubishi/)

| Code | OEM Fault Definition | Severity | Safety Access Boundary | Reset & Schematic Guide |
| :--- | :--- | :---: | :--- | :--- |
| `Fault Code L5` | Mitsubishi Ecodan Fault L5: Water Thermistor Open or Short | High | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/mitsubishi/mitsubishi-fault-code-l5/) |
| `Fault Code L6` | Mitsubishi Ecodan Fault L6: Circulation Water Freeze Protection | Critical | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/mitsubishi/mitsubishi-fault-code-l6/) |
| `Fault Code L8` | Mitsubishi Ecodan Fault L8: Heating Error (No Water Temperature Rise) | High | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/mitsubishi/mitsubishi-fault-code-l8/) |
| `Fault Code L9` | Mitsubishi Ecodan Fault L9: Low Primary Circuit Water Flow | High | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/mitsubishi/mitsubishi-fault-code-l9/) |
| `Fault Code J0` | Mitsubishi Ecodan Fault J0: FTC & Wireless Receiver Comm Fault | High | Licensed Tech Only | [Diagnostic Guide](https://voltfaults.com/mitsubishi/mitsubishi-fault-code-j0/) |
| `Fault Code J5` | Mitsubishi Ecodan Fault J5: Wireless Thermostat Communication Fault | Medium | Homeowner External Check | [Diagnostic Guide](https://voltfaults.com/mitsubishi/mitsubishi-fault-code-j5/) |

---

## Safety & Verification Standard

- **Zero Hallucination Policy:** All fault definitions, trigger thresholds, and model variations are cross-referenced against official manufacturer installation and service manuals ([Methodology & Review Standard](https://voltfaults.com/about/)).
- **Electrical & Refrigerant Safety:** Photovoltaic DC arrays (400V–1000V DC) and pressurized R32/R410A heat pump refrigerant circuits present lethal shock, arc-flash, and frostbite hazards. Never open sealed enclosures or probe energized terminals — consult a licensed solar electrician (NEC/UL/IEC) or F-Gas / EPA Section 608 HVAC technician ([Safety Disclaimer](https://voltfaults.com/disclaimer/)).

## Machine-Readable Documentation for AI Agents

Developers building solar/HVAC monitoring assistants or RAG workflows can consume the compact plain-text indexes directly:
- Summary index: `https://voltfaults.com/llms.txt`
- Full 217-code technical summary: `https://voltfaults.com/llms-full.txt`
