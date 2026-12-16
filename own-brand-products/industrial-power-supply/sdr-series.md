# DAPPRA SDR Series – High-Efficiency DIN Rail Power Supply

## Product Overview

The DAPPRA SDR Series is a family of high-efficiency, single-output industrial DIN rail power supplies designed for industrial automation, semiconductor equipment, and electromechanical control panels.

The series covers rated power from 75W to 960W, with 12V, 24V, and 48V DC output options depending on the model. It features built-in active Power Factor Correction (PFC) on models from 120W to 960W, conversion efficiency up to 94%, peak load capability, and DC OK relay monitoring.

Selected models support active parallel current sharing for high-power and redundant DC power systems.

## Key Features

- **Power Range:** 75W to 960W.
- **Output Voltage:** 12V, 24V, and 48V DC, depending on model.
- **High Efficiency:** Up to 94%.
- **Active PFC:** Built into SDR-120, SDR-240, SDR-480, SDR-480P, and SDR-960.
- **Peak Load Capability:** 150% for 3 seconds on SDR-75 through SDR-480P; 130% for 3 seconds on SDR-960.
- **DC OK Relay:** Built-in relay contact for remote power status monitoring on models equipped with the function.
- **Parallel Current Sharing:** SDR-480P supports 7+1 parallel operation, while SDR-960 supports 3+1 parallel operation, with current sharing up to 3840W.
- **Cooling:** Fanless natural air convection.
- **Housing:** Slim metal enclosure.
- **DIN Rail Mounting:** TS35/7.5 or TS35/15.
- **Protection:** Short circuit, overload, overvoltage, and overtemperature protection.

## Model Selection

The SDR Series includes 14 standard models across five power ratings.

### SDR-75 – 75W

| Model | Output Voltage | Output Current | Rated Power | Peak Power (3 sec.) | Efficiency | Width |
|---|---:|---:|---:|---:|---:|---:|
| SDR-75-12 | 12V DC | 6.3A | 75.6W | 112.5W | 88.5% | 32mm |
| SDR-75-24 | 24V DC | 3.2A | 76.8W | 112.5W | 89% | 32mm |
| SDR-75-48 | 48V DC | 1.6A | 76.8W | 112.5W | 90% | 32mm |

### SDR-120 – 120W with PFC

| Model | Output Voltage | Output Current | Rated Power | Peak Power (3 sec.) | Efficiency | Width |
|---|---:|---:|---:|---:|---:|---:|
| SDR-120-12 | 12V DC | 10A | 120W | 180W | 89% | 40mm |
| SDR-120-24 | 24V DC | 5A | 120W | 180W | 91% | 40mm |
| SDR-120-48 | 48V DC | 2.5A | 120W | 180W | 90.5% | 40mm |

### SDR-240 – 240W with PFC

| Model | Output Voltage | Output Current | Rated Power | Peak Power (3 sec.) | Efficiency | Width |
|---|---:|---:|---:|---:|---:|---:|
| SDR-240-24 | 24V DC | 10A | 240W | 360W | 94% | 63mm |
| SDR-240-48 | 48V DC | 5A | 240W | 360W | 94% | 63mm |

### SDR-480 / SDR-480P – 480W with PFC

| Model | Output Voltage | Output Current | Rated Power | Peak Power (3 sec.) | Efficiency | Parallel Function |
|---|---:|---:|---:|---:|---:|---|
| SDR-480-24 | 24V DC | 20A | 480W | 720W | 94% | No |
| SDR-480-48 | 48V DC | 10A | 480W | 720W | 94% | No |
| SDR-480P-24 | 24V DC | 20A | 480W | 720W | 94% | Yes, 7+1 |
| SDR-480P-48 | 48V DC | 10A | 480W | 720W | 94% | Yes, 7+1 |

SDR-480P supports active parallel current sharing up to 3840W.

### SDR-960 – 960W with PFC

| Model | Output Voltage | Output Current | Rated Power | Peak Power (3 sec.) | Efficiency | Input Voltage |
|---|---:|---:|---:|---:|---:|---|
| SDR-960-24 | 24V DC | 40A | 960W | 1248W (130%) | 94% | 180–264VAC |
| SDR-960-48 | 48V DC | 20A | 960W | 1248W (130%) | 94% | 180–264VAC |

SDR-960 supports active current sharing up to 3840W in a 3+1 parallel configuration. Its input voltage range is 180–264VAC or 254–370VDC.

## Input Specifications

| Model Group | AC Input | DC Input |
|---|---|---|
| SDR-75 to SDR-480P | 88–264VAC | 124–370VDC |
| SDR-960 | 180–264VAC | 254–370VDC |

The SDR Series uses active Power Factor Correction on models from 120W to 960W, with power factor greater than 0.93 at full load.

## Mechanical Dimensions

All SDR Series models use a metal housing with a uniform height of 125.2mm.

| Model | Width | Height | Depth |
|---|---:|---:|---:|
| SDR-75 | 32mm | 125.2mm | 102mm |
| SDR-120 | 40mm | 125.2mm | 113.5mm |
| SDR-240 | 63mm | 125.2mm | 113.5mm |
| SDR-480 / SDR-480P | 85.5mm | 125.2mm | 128.5mm |
| SDR-960 | 110mm | 125.2mm | 150mm |

### Mounting and Cooling

- DIN rail: TS35/7.5 or TS35/15.
- Cooling method: Free air convection (fanless).
- Mounting orientation: Vertical only, with input terminals at the bottom and output terminals at the top.
- SDR-75 operating temperature: -30°C to +70°C.
- SDR-120, SDR-240, SDR-480, SDR-480P, and SDR-960 operating temperature: -25°C to +70°C.

Adequate ventilation clearance is required:

- Left and right: 5mm.
- Above: 40mm.
- Below: 20mm.
- From adjacent heat sources: 15mm.

Derating is required above the specified temperature thresholds for each model.

## Wiring and Terminal Information

### TB1 – AC Input Terminal

The TB1 input terminal assignment is standardized across all SDR models.

| Pin | Assignment |
|---|---|
| 1 | FG (Frame Ground) |
| 2 | AC/N |
| 3 | AC/L |

The FG terminal must be connected to PE (Protective Earth).

### TB2 – Output Terminal

Terminal assignments vary by model. Always verify the terminal markings before wiring.

#### SDR-75 – 4 Pins

| Pin | Assignment |
|---|---|
| 1, 2 | DC Output -V |
| 3, 4 | DC Output +V |

#### SDR-120 – 4 Pins

| Pin | Assignment |
|---|---|
| 1, 2 | DC OK relay contact |
| 3 | DC Output -V |
| 4 | DC Output +V |

#### SDR-240 – 6 Pins

| Pin | Assignment |
|---|---|
| 1, 2 | DC OK relay contact |
| 3, 4 | DC Output +V |
| 5, 6 | DC Output -V |

#### SDR-480 – 6 Pins

| Pin | Assignment |
|---|---|
| 1, 2 | DC Output +V |
| 3, 4 | DC Output -V |
| 5, 6 | DC OK relay contact |

#### SDR-480P – 8 Pins

| Pin | Assignment |
|---|---|
| 1, 2 | DC Output +V |
| 3, 4 | DC Output -V |
| 5, 6 | DC OK relay contact |
| 7 | P+ (Current Share) |
| 8 | P- (Current Share) |

#### SDR-960 – 6 Pins

| Pin | Assignment |
|---|---|
| 1, 2, 3 | DC Output +V |
| 4, 5, 6 | DC Output -V |

The SDR-960 uses a separate CN205 connector for current sharing and DC OK relay functions.

### CN205 – SDR-960 Control Connector

| Pin | Assignment |
|---|---|
| 1 | P- (Current Share) |
| 2 | P+ (Current Share) |
| 3, 4 | DC OK relay contact |

Mating housing: DINKLE ESC250V-04P or equivalent.

Wire diameter: 0.081–0.517mm² (28–20 AWG).

### DC OK Relay

The DC OK relay provides remote power status monitoring.

| Contact State | Condition |
|---|---|
| Contact Closed | PSU ON / DC OK |
| Contact Open | PSU OFF / DC Fail |

Maximum contact ratings:

- SDR-120 / SDR-240 / SDR-480: 30V / 1A resistive load.
- SDR-480P / SDR-960: 60VDC/0.3A, 30VDC/1A, or 30VAC/0.5A.

### Wiring Requirements

| Model Group | Tightening Torque |
|---|---|
| SDR-75 / SDR-120 | 5 kgf-cm (4.4 lb-in) |
| SDR-240 / SDR-480 / SDR-480P | 10 kgf-cm (9 lb-in) |
| SDR-960 | 10 kgf-cm (9 lb-in) |

- Use stranded copper wire only.
- Recommended wire stripping length: 5mm.
- Recommended screwdriver: 3mm or 4mm slotted type.
- For parallel output connections, connect all corresponding positive and negative output pins to their respective wires.

## Protection and Safety

The SDR Series includes the following electronic protection functions:

- Short circuit protection.
- Overload protection with constant current limiting and auto-recovery.
- Overvoltage protection.
- Overtemperature protection.

Important installation and safety requirements:

- Disconnect the mains supply before installation, maintenance, or modification.
- Connect FG securely to PE.
- Do not connect the primary and secondary sides together.
- Do not exceed the rated output current or power.
- Replace fuses only with the same type and rating.
- Do not touch the unit during operation or shortly after disconnection.
- Protect the openings from foreign objects and dripping liquids.
- Install in a Pollution Degree 2 environment, such as a dry and well-ventilated control cabinet.

The power supply is a component intended for installation in final equipment. The final equipment must be re-evaluated for compliance with applicable EMC requirements.

## Certifications and Compliance

The SDR Series is specified with the following standards and certifications:

- SEMI F47
- UL508
- TUV BS EN/EN62368-1
- AS/NZS 62368.1
- EAC TP TC 004
- BSMI CNS15598-1
- BS EN/EN61000-6-2
- BS EN/EN61000-3-2

The series is supplied with a 3-year warranty.

## Typical Applications

The SDR Series is designed for applications including:

- Industrial control systems.
- Semiconductor fabrication equipment.
- Factory automation lines.
- Electromechanical apparatus.
- Electrical control panels.
- Process control systems.
- Test and measurement equipment.
- Machine control systems.
- High-power and redundant DC power systems.

## Product Selection Notes

When selecting an SDR Series power supply, consider the following:

1. Required DC output voltage: 12V, 24V, or 48V.
2. Required rated output power and current.
3. Whether active PFC is required.
4. Whether peak load capability is needed for startup surges.
5. Whether parallel current sharing or redundant power architecture is required.
6. Available DIN rail space and ventilation clearance.
7. Input voltage compatibility, especially for SDR-960.

For detailed model-specific specifications, installation instructions, derating curves, and wiring diagrams, refer to the corresponding product documentation.

## Official Product Information

For the latest product specifications and model details, visit the official DAPPRA website:

[ DAPPRA SDR Series – High-Efficiency DIN Rail Power Supply ](https://dappra.com/sdr-series-industrial-din-rail-power-supply/)
