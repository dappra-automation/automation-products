# DAPPRA KL Series – Color Mark & Grayscale Sensors

## 1. Series Overview

The DAPPRA KL Series is an industrial optical sensor series designed for color mark detection and grayscale differentiation in automated production processes.

It combines two detection technologies:

- **KL-GC Series:** Red laser color mark sensors for detecting printed registration marks and color contrast.
- **KL-GS Series:** White LED grayscale sensors for distinguishing similar shades and brightness differences.

The series is suitable for packaging machinery, printing and labeling lines, film processing, and industrial inspection applications.

## 2. Detection Technologies

### 2.1 KL-GC – Red Laser Color Mark Detection

The KL-GC Series uses a red laser light source with a small parallel light spot. It detects color marks by comparing the reflected light intensity between the mark and its background.

Key characteristics:

- Red laser light source.
- Parallel light spot for color contrast detection.
- Available sensing distances: 60 mm, 100 mm, and 300 mm.
- GC060 features a particularly small 0.3–0.5 mm light spot.
- GC100 and GC300 feature an approximately 2 mm light spot.
- Suitable for printed registration marks on packaging, film, and paper.
- Inclined mounting can help reduce direct reflected-light interference on glossy surfaces.

### 2.2 KL-GS – White LED Grayscale Detection

The KL-GS Series uses a white LED light source and evaluates reflected light across 32 grayscale levels.

It is designed to distinguish brightness differences and similar shades that may be difficult to detect using conventional color contrast sensing.

Key characteristics:

- White LED light source.
- 32 grayscale levels.
- Detection range: 10–30 mm.
- Φ5 mm circular light spot at 20 mm.
- Stable detection on rough and glossy surfaces.
- Suitable for distinguishing similar shades, including bright silver against white.
- Can detect printed marks behind transparent film or shrink wrap, subject to actual application verification.

## 3. KL-GC and KL-GS Comparison

| Feature | KL-GC | KL-GS |
|---|---|---|
| Detection principle | Color mark detection | Grayscale detection |
| Light source | Red laser | White LED |
| Detection distance | 60 / 100 / 300 mm | 10–30 mm |
| Light spot | 0.3–0.5 mm (GC060); approx. 2 mm (GC100 / GC300) | Φ5 mm at 20 mm |
| Light spot type | Parallel | Circular |
| Grayscale levels | — | 32 |
| Repeatability | 0.2 mm | 1 mm |
| Response time | Max. 0.5 ms | Max. 0.5 ms |
| Switching frequency | 2,000 Hz | 2,000 Hz |
| Output options | NPN / PNP / Selectable NPN-PNP | NPN / PNP / Selectable NPN-PNP |

**Selection guidance:**

- Choose KL-GC for detecting printed marks or clear color contrast over longer working distances.
- Choose KL-GS for distinguishing similar shades, grayscale differences, and low-contrast targets.

Actual detection performance should be verified under the intended machine conditions.

## 4. Model Selection

The KL Series offers 12 orderable models across four detection configurations.

### 4.1 KL-GC Series – Color Mark Sensors

| Model | Detection Distance | Light Spot | Output |
|---|---:|---|---|
| KL-GC060N | 60 mm | 0.3–0.5 mm (parallel) | NPN |
| KL-GC060P | 60 mm | 0.3–0.5 mm (parallel) | PNP |
| KL-GC060NP | 60 mm | 0.3–0.5 mm (parallel) | Selectable NPN / PNP |
| KL-GC100N | 100 mm | Approx. 2 mm (parallel) | NPN |
| KL-GC100P | 100 mm | Approx. 2 mm (parallel) | PNP |
| KL-GC100NP | 100 mm | Approx. 2 mm (parallel) | Selectable NPN / PNP |
| KL-GC300N | 300 mm | Approx. 2 mm (parallel) | NPN |
| KL-GC300P | 300 mm | Approx. 2 mm (parallel) | PNP |
| KL-GC300NP | 300 mm | Approx. 2 mm (parallel) | Selectable NPN / PNP |

### 4.2 KL-GS Series – Grayscale Sensors

| Model | Detection Distance | Light Spot | Output |
|---|---:|---|---|
| KL-GS030N | 10–30 mm | Φ5 mm at 20 mm | NPN |
| KL-GS030P | 10–30 mm | Φ5 mm at 20 mm | PNP |
| KL-GS030NP | 10–30 mm | Φ5 mm at 20 mm | Selectable NPN / PNP |

## 5. Model Number Explanation

The KL Series model code identifies the detection technology, nominal sensing distance, and output configuration.

Example: **KL-GC300NP**

| Code | Meaning |
|---|---|
| KL | DAPPRA KL Series |
| GC | Red laser color mark detection |
| GS | White LED grayscale detection |
| 060 | 60 mm detection distance |
| 100 | 100 mm detection distance |
| 300 | 300 mm detection distance |
| 030 | 10–30 mm working range |
| N | NPN output |
| P | PNP output |
| NP | Selectable NPN / PNP output |

## 6. Technical Specifications

### 6.1 Common Electrical and Environmental Specifications

| Parameter | Specification |
|---|---|
| Supply Voltage | 12–24 VDC ±10% |
| Maximum Response Time | 0.5 ms |
| Switching Frequency | 2,000 Hz |
| Maximum Output Current | 100 mA |
| Maximum Residual Voltage | 1 V |
| Current Consumption | Max. 30 mA |
| Operating Mode | Light-ON / Dark-ON |
| Teaching Method | Push-button |
| Protection Rating | IP67 |
| Indoor Ambient Light Resistance | Max. 20,000 Lux |
| Sunlight Resistance | Max. 5,000 Lux |
| Operating Temperature | −20 °C to +55 °C, no freezing |
| Relative Humidity | 35–85% RH, non-condensing |
| Protection Circuits | Reverse polarity, over-current, over-voltage |
| Housing | Plastic (ABS on KL-GS030) |
| Weight | Approx. 57 g (KL-GC) / 52 g (KL-GS) |

### 6.2 Output Configuration

The KL Series is available in three output configurations:

- **N:** NPN output.
- **P:** PNP output.
- **NP:** Selectable NPN / PNP output.

Select the output type according to the PLC input configuration.

## 7. Wiring Information

### 7.1 NPN Models – N

3-core cable:

| Wire Color | Function |
|---|---|
| Brown | 12–24 VDC |
| Blue | 0 V |
| Black | NPN output |

### 7.2 PNP Models – P

3-core cable:

| Wire Color | Function |
|---|---|
| Brown | 12–24 VDC |
| Blue | 0 V |
| Black | PNP output |

### 7.3 Selectable NPN / PNP Models – NP

4-core cable:

| Wire Color | Function |
|---|---|
| Brown | 12–24 VDC |
| Blue | 0 V |
| Black | NPN output |
| White | PNP output |

For NP models, connect only the output wire matching the selected configuration:

- Black wire for NPN.
- White wire for PNP.

The maximum output current is 100 mA. Always confirm the wiring diagram and output configuration on the individual product page and product label before installation.

## 8. Teaching and Operating Mode Setup

The KL Series supports one-button two-point teaching without requiring PC software or an external teaching device.

### Step 1 – Teach the Mark

1. Install and secure the sensor.
2. Aim the light spot at the mark to be detected.
3. Press and hold the button for approximately 3 seconds until the indicator starts flashing.
4. Release the button.

The mark position is now memorized.

### Step 2 – Teach the Background

1. Aim the light spot at the background or reference surface.
2. Press the button for less than 1 second.
3. Release the button.

The background is memorized and the sensor is ready for detection once the indicator returns to its normal state.

### Step 3 – Switch Light-ON / Dark-ON

1. Press and hold the button for approximately 10 seconds.
2. Continue holding after the first indicator color change.
3. Release after the indicator flashes and changes color for the second time.

The operating mode is now switched.

Teaching should be repeated when the target color, background, or mounting position changes.

## 9. Industrial Applications

### Packaging Machinery
Detect printed registration marks on packaging materials using KL-GC models with different working distances.

### Printing and Labeling
Perform high-speed color mark detection in rotary printing, slitting, and labeling processes.

### Film Processing
Detect printed marks behind transparent film or shrink wrap using KL-GS030, subject to verification with the actual material.

### Glossy and Metallic Surfaces
Use the small parallel light spot of KL-GC with inclined mounting to help reduce direct reflected-light interference.

### Low-Contrast Inspection
Use KL-GS030 to distinguish subtle grayscale variations and similar shades, such as bright silver against white.

## 10. Installation and Operating Precautions

- Do not look directly into the sensor light beam.
- Avoid strong direct light entering the emitting or receiving lens.
- The sensor is not suitable for detecting mirror surfaces.
- Keep the lens clean and remove oil, dust, or condensation using clean, dry, soft lens paper.
- Avoid applying excessive mechanical pressure to the plastic housing.
- Operate within the specified voltage and temperature ranges.
- Do not use the sensor in condensing or wet environments beyond its IP67 protection rating.
- For glossy surfaces, consider inclined mounting of KL-GC to reduce direct reflection.

## 11. Package Contents

The standard package includes:

- Sensor: 1 pc
- Metal mounting bracket: 1 pc
- Screws and nuts
- Instruction manual: 1 pc
- Certificate of conformity: 1 pc

## 12. Product Selection and Technical Support

The DAPPRA KL Series provides 12 orderable models for different color mark and grayscale detection requirements.

For complete technical specifications, wiring diagrams, and operating instructions, refer to the corresponding individual product detail page.

For application verification and model selection assistance, contact the DAPPRA technical support team.

**Official Product Page:**  
https://dappra.com/kl-series-color-mark-sensor/

**Product Category:**  
https://dappra.com/color-mark-sensor/
