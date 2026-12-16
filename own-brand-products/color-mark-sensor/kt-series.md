# DAPPRA KT Series – High-Speed RGB Contrast Sensor

## Product Overview

The DAPPRA KT Series is a high-speed industrial contrast sensor designed for detecting printed registration marks, print marks, and color marks on moving packaging and printing materials.

The sensor combines a three-color RGB LED light source with automatic gloss adaptation to provide stable mark detection on glossy, reflective, and laminated surfaces.

With a switching frequency of up to 10 kHz and a response time of up to 50 µs, the KT Series is designed for high-speed packaging, printing, labeling, and automated production lines.

Its IP67-rated die-cast zinc housing provides protection for demanding industrial environments.

## Key Features

- **High-Speed Switching:** Up to 10 kHz.
- **Fast Response Time:** Up to 50 µs.
- **RGB LED Light Source:** Automatic selection of red (640 nm), green (525 nm), and blue (470 nm).
- **Automatic Gloss Adaptation:** Helps maintain stable detection on glossy and reflective surfaces.
- **Detection Distance Options:** 10 mm, 20 mm, and 40 mm, depending on model.
- **Light Spot Size:** 1.2 mm × 4.2 mm.
- **Teaching Methods:** 2-point static/dynamic teach-in or potentiometer adjustment, depending on variant.
- **Signal Display:** 10-segment bar display.
- **Output Options:** NPN or PNP, depending on model.
- **Connection:** M12 5-pin connector.
- **Housing:** Die-cast zinc.
- **Protection Rating:** IP67 (IEC 60529).
- **Maximum Output Load:** 100 mA.
- **Supply Voltage:** 10–30 VDC.

## Detection Technology

### RGB LED Three-Color Automatic Selection

The KT Series uses three LED wavelengths:

| LED Color | Wavelength |
|---|---:|
| Blue | 470 nm |
| Green | 525 nm |
| Red | 640 nm |

The sensor evaluates reflected light from the mark and background, then selects the wavelength that provides the strongest contrast difference.

This automatic selection helps detect different combinations of ink and background materials without manually changing the LED light source.

Typical applications include:

- Yellow marks on white film.
- Colored registration marks on packaging film.
- Low-contrast printed marks.
- Print marks on laminated materials.

### Automatic Gloss Adaptation

Glossy packaging materials can produce strong specular reflections that interfere with contrast detection.

The KT Series uses automatic gloss adaptation to adjust its switching threshold and improve detection stability.

Benefits include:

- Compensation for direct reflections from glossy surfaces.
- More stable detection on reflective packaging films.
- Reduced false switching caused by shrink wrap and laminated materials.
- Improved performance when the web experiences slight vibration or tension changes.

For extremely reflective mirror-gloss materials, the sensor can be tilted approximately 10°–15° to divert direct reflections away from the receiver.

## Technical Specifications

### Detection and Performance

| Specification | Value |
|---|---|
| Switching Frequency | Up to 10 kHz |
| Response Time | Up to 50 µs |
| Light Source | RGB LED, 3-color |
| Blue LED Wavelength | 470 nm |
| Green LED Wavelength | 525 nm |
| Red LED Wavelength | 640 nm |
| Detection Distance | 10 mm / 20 mm / 40 mm |
| Distance Tolerance | ±3 mm |
| Light Spot Size | 1.2 mm × 4.2 mm |
| Setting Method | 2-point teach-in / potentiometer, depending on variant |
| Output Switching | NPN or PNP, depending on variant |

### Electrical and Environmental Specifications

| Specification | Value |
|---|---|
| Supply Voltage | 10–30 VDC |
| Supply Voltage Ripple | Less than 10% |
| Current Consumption | Less than 80 mA (without load) |
| Maximum Output Current | 100 mA |
| Output Protection | Short-circuit and reverse-polarity protection |
| Connection | M12, 5-pin |
| Housing Material | Die-cast zinc |
| Protection Rating | IP67 (IEC 60529) |
| Operating Temperature | -10°C to +55°C |
| Storage Temperature | -25°C to +75°C |
| Weight | Approximately 400 g |

## Model Selection

The KT Series provides different configurations according to detection distance, output polarity, and setting method.

### Main Selection Parameters

| Parameter | Available Options |
|---|---|
| Detection Distance | 10 mm / 20 mm / 40 mm |
| Output Type | NPN / PNP |
| Setting Method | 2-point teach-in / potentiometer |
| Light Source | RGB LED, 3-color |
| Light Spot | 1.2 mm × 4.2 mm |
| Connection | M12, 5-pin |
| Protection | IP67 |

The exact detection distance, light-spot orientation, output logic, and setup method depend on the selected variant.

Confirm the complete model configuration using the model datasheet or DAPPRA technical support before ordering.

### Documented Model Examples

| Model | Output Type | Replacement Reference |
|---|---|---|
| KT-5N1116 | NPN | SICK KT5W-2N1116 |
| KT-5P1116 | PNP | SICK KT5W-2P1116 |

These models are documented as direct replacement options for the corresponding SICK KT5W models.

## SICK KT5W Replacement Compatibility

The DAPPRA KT Series provides replacement options for selected SICK KT5W high-speed contrast sensors.

| Existing SICK Model | Output Type | DAPPRA Replacement Model |
|---|---|---|
| SICK KT5W-2N1116 | NPN | KT-5N1116 |
| SICK KT5W-2P1116 | PNP | KT-5P1116 |

### Replacement Verification Checklist

Before replacing an existing SICK sensor, verify:

1. Existing sensor model number.
2. NPN or PNP output compatibility.
3. PLC input polarity and common wiring.
4. Supply voltage compatibility: 10–30 VDC.
5. Maximum output load: 100 mA.
6. M12 5-pin connector and pin assignment.
7. Detection distance.
8. Light spot size and orientation.
9. Mounting dimensions and installation clearance.

The replacement models use an M12 5-pin connection. Always verify the supplied wiring diagram and exact pin assignments before installation.

## Wiring and PLC Compatibility

The KT Series operates on a 10–30 VDC power supply and provides a high-speed discrete switching output.

### NPN Output Variant

| Signal | Description |
|---|---|
| L+ | 10–30 VDC positive supply |
| M | 0 V supply (GND) |
| Output | NPN switching output |
| Maximum Output Load | 100 mA |
| Connector | M12, 5-pin |

### PNP Output Variant

| Signal | Description |
|---|---|
| L+ | 10–30 VDC positive supply |
| M | 0 V supply (GND) |
| Output | PNP switching output |
| Maximum Output Load | 100 mA |
| Connector | M12, 5-pin |

### Connector Information

| Item | Specification |
|---|---|
| Interface | M12, 5-pin male connector |
| Connecting Cable | Standard M12 5-pin cable included |
| Package Cable | 1 pc |
| Pin Assignment | Verify product label and supplied wiring diagram |

**Important:** The exact pin assignments must be checked against the sensor label and supplied wiring diagram. Do not assume that every M12 5-pin sensor uses the same pin configuration.

### PLC Compatibility

The KT Series provides a discrete high-speed switching signal.

It does not operate as a fieldbus communication device and does not support:

- Modbus
- PROFINET
- EtherCAT

Select the NPN or PNP model according to the PLC digital input type.

## Setup and Teaching Procedure

The KT Series supports 2-point teach-in on applicable variants.

### Step 1 – Mount and Align the Sensor

- Install the sensor at the specified working distance: 10 mm, 20 mm, or 40 mm.
- Align the light spot with the printed registration mark.
- Position the narrow 1.2 mm dimension parallel to the direction of web travel.
- Keep the 4.2 mm dimension across the web.

Correct light spot alignment helps improve edge detection and reduce missed triggers.

### Step 2 – Teach the Mark

Position the sensor over the printed mark and store the mark reference.

### Step 3 – Teach the Background

Move the light spot to the background area and complete the second teaching step.

For dynamic teaching, the web can move while the sensor samples the mark and background.

### Step 4 – Verify Signal Margin

Run the machine at production speed.

Check the 10-segment bar display to verify signal margin and confirm that the PLC receives stable switching signals.

Repeat the teaching procedure if the ink color, packaging material, or mounting distance changes.

## Glossy Surface Installation Tips

For highly reflective BOPP, PET, shrink wrap, or laminated packaging:

- Tilt the sensor approximately 10°–15° when direct reflection affects detection.
- Keep the optical lens clean.
- Confirm the sensor remains within its specified detection distance.
- Check signal stability while the packaging material is moving.
- Verify detection at actual production speed.

The automatic gloss adaptation feature helps compensate for reflective surfaces and slight web movement.

## Dimensions and Package Contents

### Mechanical Information

| Specification | Value |
|---|---|
| Housing Material | Die-cast zinc |
| Connector | M12, 5-pin |
| Mounting | Standard mounting bracket, according to product manual |
| Weight | Approximately 400 g |
| Protection Rating | IP67 (IEC 60529) |

Refer to the official mechanical drawing for exact dimensions and mounting-hole details.

### Standard Package Contents

| Item | Quantity |
|---|---:|
| KT Series Sensor | 1 pc |
| M12 5-Pin Connecting Cable | 1 pc |
| Mounting Accessories | According to product manual |
| Instruction Manual | 1 pc |
| Certificate of Conformity | 1 pc |

## Protection and Safety

The KT Series is designed for industrial environments with dust and temporary water immersion exposure within the IP67 rating.

Observe the following precautions:

- Do not look directly into the RGB LED light beam.
- Do not direct intense external strobe light or sunlight into the optical lenses.
- Keep the emitting and receiving lenses clean.
- Remove dust, oil mist, or condensation using clean, dry, soft lens paper.
- Do not apply excessive mechanical torque to the die-cast zinc housing.
- Operate within the specified temperature range of -10°C to +55°C.
- Do not exceed the 10–30 VDC supply voltage range.
- Do not exceed the maximum output load of 100 mA.
- Verify the wiring diagram before applying power.

## Typical Applications

The DAPPRA KT Series is designed for high-speed industrial mark detection applications.

### 1. VFFS and Flow-Pack Packaging Machinery

Detects printed registration marks on moving packaging webs to support accurate cut-and-seal positioning and bag length control.

### 2. High-Speed Printing and Labeling

Detects registration marks on flexographic printing and rotary or linear labeling equipment.

### 3. Date Code and Batch Code Verification

Detects printed marks or code presence to trigger inkjet and laser coding equipment.

### 4. Glossy and Laminated Packaging Film

Automatic gloss adaptation and RGB LED selection help stabilize detection on:

- Glossy BOPP film.
- PET packaging film.
- Shrink wrap.
- Laminated pouches.
- Reflective packaging materials.

### 5. Food and Beverage Packaging

Supports high-speed mark detection on automated packaging lines in food, beverage, and FMCG production.

## Product Selection Guide

When selecting a KT Series sensor, consider:

1. Required switching frequency and machine speed.
2. Detection distance: 10 mm, 20 mm, or 40 mm.
3. Mark color and background material.
4. Surface gloss and reflection conditions.
5. Required light spot orientation.
6. NPN or PNP PLC input compatibility.
7. Required teaching method.
8. M12 5-pin connection compatibility.
9. Installation clearance and mounting position.

### Recommended Selection

| Application Requirement | KT Series Configuration |
|---|---|
| High-speed registration mark detection | KT Series |
| Glossy packaging film | RGB LED with automatic gloss adaptation |
| NPN PLC input | NPN variant |
| PNP PLC input | PNP variant |
| Tight mounting clearance | 10 mm detection-distance variant |
| Greater mounting distance | 20 mm or 40 mm variant |

Always confirm the exact model configuration before ordering.

## Frequently Asked Questions

### What is the main function of the DAPPRA KT Series?

The KT Series detects contrast differences between printed marks and background materials at high speed. It is designed for packaging, printing, and labeling machinery.

### What is the maximum switching frequency?

The maximum switching frequency is 10 kHz, with a response time of up to 50 µs.

### What is automatic gloss adaptation?

Automatic gloss adaptation adjusts the switching threshold to help maintain stable mark detection on glossy and reflective surfaces.

### What RGB wavelengths does the sensor use?

The sensor uses three LED wavelengths:

- Blue: 470 nm.
- Green: 525 nm.
- Red: 640 nm.

The sensor automatically selects the wavelength that provides the strongest contrast.

### What detection distances are available?

The KT Series offers 10 mm, 20 mm, and 40 mm detection-distance options, with a tolerance of ±3 mm.

### Can the KT Series replace SICK KT5W sensors?

The documented replacement combinations are:

- KT-5N1116 replaces SICK KT5W-2N1116 (NPN).
- KT-5P1116 replaces SICK KT5W-2P1116 (PNP).

Verify wiring, PLC input polarity, supply voltage, and mounting compatibility before replacement.

### Does the KT Series support Modbus or PROFINET?

No. The KT Series provides a discrete high-speed switching signal and does not support Modbus, PROFINET, or EtherCAT.

### What is the protection rating?

The KT Series has an IP67 protection rating according to IEC 60529.

## Official Product Information

For detailed model specifications, wiring diagrams, mechanical drawings, and technical support, visit the official DAPPRA website:

[DAPPRA KT Series – High-Speed Contrast Sensors](https://dappra.com/kt-series-contrast-sensor/)
