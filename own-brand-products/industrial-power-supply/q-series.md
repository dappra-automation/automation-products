# DAPPRA Q Series – Quad-Output Enclosed Switching Power Supply

## Product Overview

The DAPPRA Q Series is a family of quad-output enclosed switching power supplies designed for industrial equipment that requires multiple DC voltage rails from a single power supply unit.

The series provides four simultaneous DC output channels in an enclosed metal chassis. It is available in 60W and 120W power ratings, with B, C, and D model variants offering different combinations of positive and negative output voltages.

By combining multiple output rails in one unit, the Q Series can simplify power distribution in industrial control systems, communication equipment, instrumentation, and automation devices.

## Key Features

- **Power Ratings:** 60W and 120W.
- **Quad Output:** Four simultaneous DC output channels.
- **Output Voltage Options:** +5V, +12V, +15V, +24V, -5V, -12V, and -15V, depending on model.
- **Enclosure:** Enclosed metal chassis with ventilation openings.
- **Input Voltage:** Universal AC input on Q-60 models; selectable AC input on Q-120 models.
- **Cooling:** Free air convection without a cooling fan.
- **Protection:** Short circuit, overload, and overvoltage protection.
- **Output Ground:** Four output channels share a common ground (COM).
- **Warranty:** 2 years.

## Model Selection

The Q Series is available in two power ratings, with three output configurations in each rating.

| Series | Power Rating | Model Variants |
|---|---:|---|
| Q-60 | 60W class | Q-60B, Q-60C, Q-60D |
| Q-120 | 120W class | Q-120B, Q-120C, Q-120D |

### Model Naming Convention

Example: `Q-120B`

| Code | Meaning |
|---|---|
| Q | Q Series quad-output power supply |
| 120 | Rated power class: 120W |
| B | Output voltage and current distribution variant |

The model suffix identifies the output configuration. Select the model according to the required voltage and current on each of the four output channels.

**Model replacement note:** Q-120B has been replaced by RQ-125B. Check the replacement model's specifications before making a substitution.

## Q-60 Series – 60W Quad Output

The Q-60 Series uses universal AC input and provides four simultaneous DC output channels.

### Output Specifications

| Model | CH1 | CH2 | CH3 | CH4 | Rated Power | Efficiency |
|---|---|---|---|---|---:|---:|
| Q-60B | 5V / 5.5A | 12V / 2A | -5V / 0.5A | -12V / 0.5A | 60W | 70% |
| Q-60C | 5V / 5.5A | 15V / 1.5A | -5V / 0.5A | -15V / 0.5A | 60W | 72% |
| Q-60D | 5V / 4A | 12V / 1A | -5V / 1A | -12V / 0.5A | 62W | 75% |

### Input Specifications

- AC input voltage: 85–264VAC.
- DC input voltage: 120–370VDC.
- Frequency range: 47–63Hz.
- Switching frequency: Fixed at 35kHz.

### Mechanical Dimensions

| Parameter | Specification |
|---|---|
| Length | 159mm |
| Width | 97mm |
| Height | 38mm |
| Housing | Enclosed metal chassis with ventilation openings |
| Cooling | Free air convection |

## Q-120 Series – 120W Quad Output

The Q-120 Series provides four output channels with selectable AC input voltage.

### Output Specifications

| Model | CH1 | CH2 | CH3 | CH4 | Rated Power | Efficiency |
|---|---|---|---|---|---:|---:|
| Q-120B | 5V / 11A | 12V / 4A | -5V / 1A | -12V / 1A | 120W | 77% |
| Q-120C | 5V / 10A | 15V / 3.5A | -5V / 1A | -15V / 1A | 122.5W | 76% |
| Q-120D | 5V / 8A | 24V / 2A | -5V / 2A | -12V / 1A | 124W | 80% |

**Note:** Q-120B has been replaced by RQ-125B.

### Input Specifications

- AC input voltage: 88–132VAC / 176–264VAC, selected by switch.
- DC input voltage: 240–370VDC.
- Frequency range: 47–63Hz.
- Switching frequency: Fixed at 25kHz.

### Mechanical Dimensions

| Parameter | Specification |
|---|---|
| Length | 199mm |
| Width | 110mm |
| Height | 50mm |
| Housing | Enclosed metal chassis with ventilation openings |
| Cooling | Free air convection |

## Output Configuration

The Q Series provides four simultaneous DC output channels sharing a common ground (COM).

The available output combinations are:

| Model Variant | Positive Output Rails | Negative Output Rails |
|---|---|---|
| B | +5V, +12V | -5V, -12V |
| C | +5V, +15V | -5V, -15V |
| D – Q-60D | +5V, +12V | -5V, -12V |
| D – Q-120D | +5V, +24V | -5V, -12V |

The positive and negative output rails are referenced to the COM terminal.

Each model has its own current distribution and output power limits. Always check the specific model's output specifications before connecting loads.

## Wiring and Terminal Information

The Q Series uses screw-type terminal blocks for AC input and DC output connections.

### AC Input Terminal

| Terminal | Assignment |
|---|---|
| FG | Frame Ground (Protective Earth) |
| AC/N | AC Neutral Input |
| AC/L | AC Line Input |

The FG terminal must be connected to PE (Protective Earth) for electrical safety and EMC performance.

### DC Output Terminal

| Terminal | Assignment |
|---|---|
| CH1 | Positive output rail 1 (+5V) |
| CH2 | Positive output rail 2 (+12V / +15V / +24V) |
| CH3 | Negative output rail 1 (-5V) |
| CH4 | Negative output rail 2 (-12V / -15V) |
| COM | Common Ground |

The exact terminal layout depends on the model. Refer to the terminal markings on the power supply and the corresponding model datasheet before wiring.

### Recommended Wiring

| Wire Gauge | Rated Current Range | Cross-Section |
|---|---:|---:|
| 18 AWG | 0–6A | 0.75mm² |
| 16 AWG | 6–10A | 1.00mm² |
| 14 AWG | 13–16A | 1.52mm² |
| 12 AWG | 16–25A | 2.5mm² |

Wiring requirements:

- Use stranded copper wire only.
- Use wire insulation rated for at least 80°C.
- Ensure all wire strands are fully inserted into the terminal connection.
- Do not exceed the rated current or power of any output channel.

### Terminal Tightening Torque

| Model Group | Tightening Torque |
|---|---|
| Q-60 Series | 5kgf-cm (4.4lb-in) |
| Q-120 Series | 6.9kgf-cm (6lb-in) |

Recommended screwdriver: 3mm slotted type.

## Installation and Cooling

The Q Series uses an enclosed chassis design for installation inside industrial equipment.

### Chassis Mounting

- Mount the power supply on a flat metal surface.
- Use the mounting holes on the chassis base.
- Secure the unit to prevent vibration and movement.

### Ventilation Clearance

Maintain adequate ventilation space around the power supply:

| Position | Minimum Clearance |
|---|---:|
| Left | 5mm |
| Right | 5mm |
| Above | 40mm |
| Below | 20mm |

When an adjacent device is a heat source, maintain a clearance of 10–15cm.

Keep the ventilation openings clear. Do not block the perforated chassis openings.

### Operating Environment

- Operating temperature: -10°C to +60°C.
- Derating is required above +45°C or +50°C, depending on the model.
- Install in a dry, well-ventilated indoor environment.
- Do not install in locations with high moisture or near water.
- Avoid installation near fire sources or high-temperature equipment.

## Protection Functions

The Q Series includes the following protection functions:

- **Short Circuit Protection:** Protects the power supply against output short circuits.
- **Overload Protection:** Operates at approximately 105–150% of rated output power, with hiccup-mode auto-recovery.
- **Overvoltage Protection:** Protects the output against excessive voltage.

The power supply should always operate within its specified output current and power limits.

## Safety and Compliance

Read and follow all safety instructions before installation, wiring, maintenance, or modification.

### Electrical Safety

- Disconnect the system from the supply voltage before installation or maintenance.
- Ensure accidental reconnection is prevented during servicing.
- Connect FG (Frame Ground) to PE (Protective Earth).
- Do not connect the primary and secondary sides together.
- Do not exceed the rated output current or power.
- Replace fuses only with the same type and rating.
- Do not touch the unit during operation or shortly after disconnection.
- Protect ventilation openings from foreign objects and dripping liquids.
- Any internal failure should be examined by a qualified technician. Do not remove the power supply enclosure yourself.

### Final Equipment Compliance

The Q Series is a component intended for installation in final equipment. The completed equipment must be evaluated again to confirm that it meets applicable EMC requirements.

## Typical Applications

The Q Series is designed for industrial equipment that requires multiple DC voltage rails from a single power supply.

Typical applications include:

- Industrial control systems.
- Communication equipment.
- Factory automation devices.
- Test and measurement equipment.
- Instrumentation systems.
- Process control systems.
- Laboratory equipment.
- Mixed-voltage electronic systems.
- Embedded control systems.

## Product Selection Guide

When selecting a Q Series power supply, consider the following:

1. Required output power: 60W or 120W class.
2. Required voltage on each of the four output channels.
3. Required current for each output channel.
4. Total output power and the load distribution across channels.
5. Input voltage compatibility.
6. Available chassis mounting space.
7. Ventilation clearance and ambient operating temperature.
8. Whether the Q-120B replacement model RQ-125B is more appropriate for the application.

Do not select a model based only on its total wattage. Confirm the voltage and current rating of every output channel.

## Official Product Information

For the latest specifications, model details, and product documentation, visit the official DAPPRA website:

[DAPPRA Q Series – Quad-Output Enclosed Switching Power Supply](https://dappra.com/q-series-quad-output-enclosed-switching-power-supply/)
