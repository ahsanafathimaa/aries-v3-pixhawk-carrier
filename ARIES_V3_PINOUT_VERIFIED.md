# ARIES v3.0 verified pin reference (for `pixhawk` carrier board)

Sources checked on 2026-12-30:
- Attached `ARIESv3 0_Datasheet-4.pdf`:
  - page 9: pinout diagram (image, read visually)
  - pages 10-11: connector pinout table (extracted with coordinate/table parsing)
  - page 12: board outline and mounting-hole dimensions
- User-supplied image of the ARIES v3.0 top-view / silkscreen drawing (header designators)

Project backup made before any edits:
`C:\Users\ahsan\OneDrive\Documents\kicard 1\pixhawk_backup_2026-12-30`

## Electrical limits stated in the datasheet

| Item | Value |
|---|---|
| IO voltage | 3.3 V |
| DC current per I/O pin | 12 mA max |
| VIN pad | 7-12 V |
| USB-C input | 5.5 V max (typical 5 V) |

Caution: the datasheet does not state that IO pins are 5 V tolerant. Treat all ARIES signal pins as 3.3 V only unless C-DAC documentation says otherwise.

## ARIES header pinouts (electrical pin numbers)

### J1 - 1x10 header
| Pin | Signal |
|---:|---|
| 1 | I2C1_SCL |
| 2 | I2C1_SDA |
| 3 | NC |
| 4 | GND |
| 5 | SPI0_SCLK |
| 6 | SPI0_MISO |
| 7 | SPI0_MOSI |
| 8 | SPI0_SS |
| 9 | PWM[4] |
| 10 | PWM[3] |

### J2 - 2x8 header (16 pins)
| Odd pin | Signal | Even pin | Signal |
|---:|---|---:|---|
| 1 | PWM[2] | 2 | GPIO10 |
| 3 | PWM[1] | 4 | GPIO9 |
| 5 | PWM[0] | 6 | GPIO8 |
| 7 | GPIO2 | 8 | GPIO7 |
| 9 | GPIO1 | 10 | GPIO6 |
| 11 | GPIO0 | 12 | GPIO5 |
| 13 | UART1_TX | 14 | GPIO4 |
| 15 | UART1_RX | 16 | GPIO3 |

### J3 - 1x10 header (corrected 2026-12-31 per user physical board: extra 2 pins after the 8 labelled pins, NC, present for mechanical symmetry with J1)
| Pin | Signal |
|---:|---|
| 1 | PWM[7] |
| 2 | PWM[6] |
| 3 | PWM[5] |
| 4 | GPIO15 |
| 5 | GPIO14 |
| 6 | GPIO13 |
| 7 | GPIO12 |
| 8 | GPIO11 |

### J4 - 2x3 header (SPI2)
| Pin | Signal |
|---:|---|
| 1 | VCC_3V3 |
| 2 | SPI2_MISO |
| 3 | SPI2_MOSI |
| 4 | SPI2_SCLK |
| 5 | GND |
| 6 | SPI2_SS |

### J5 - 2x2 header (UART2)
| Pin | Signal (pinout image) | Signal (table p.10) |
|---:|---|---|
| 1 | UART2_RX | UART2_RX |
| 2 | GND | UART2_TX (CONFLICT) |
| 3 | UART2_TX | - |
| 4 | VCC_3V3 | - |

CONFLICT: the pinout image shows UART2_TX on J5 pin 3 and GND on J5 pin 2; the table shows UART2_TX on J5 pin 2. Resolve by continuity/scope check on the real board or official ARIES schematic before wiring UART2.

### J7 - 2x3 header (SPI1)
| Pin | Signal |
|---:|---|
| 1 | VCC_3V3 |
| 2 | SPI1_MISO |
| 3 | SPI1_MOSI |
| 4 | SPI1_SCLK |
| 5 | GND |
| 6 | SPI1_SS |

### J9 - 1x8 header (inner bottom row)
| Pin | Signal |
|---:|---|
| 1 | GPIO31 |
| 2 | GPIO30 |
| 3 | GPIO29 |
| 4 | GPIO28 |
| 5 | GPIO27 |
| 6 | GPIO26 |
| 7 | GPIO25 |
| 8 | GND |

### J10 - 2x6 header (12 pins)
| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | GPIO21 | 2 | ADC_CH0 |
| 3 | GPIO20 | 4 | ADC_CH1 |
| 5 | GPIO19 | 6 | ADC_CH2 |
| 7 | GPIO18 | 8 | ADC_CH3 |
| 9 | GPIO17 | 10 | I2C0_SDA |
| 11 | GPIO16 | 12 | I2C0_SCL |

### J11 - 1x8 header (outer bottom row; power/pass-through)
| Pin | Signal |
|---:|---|
| 1 | NC |
| 2 | IOREF |
| 3 | RST |
| 4 | VCC_3V3 |
| 5 | VCC_5V0 |
| 6 | GND |
| 7 | GND |
| 8 | VIN (7-12 V) |

### Other headers / connectors
| Ref | Pins | Function |
|---|---:|---|
| J6 | USB-C | USB / UART0 bridge |
| J8 | barrel jack | 7-12 V input |
| J12 | 2 | 1 = BOOT_SEL, 2 = GND |
| J14 | 4 | NOT SHOWN in pinout diagram - function must be verified |

## ARIES resources relevant to this carrier

| Resource | Where on ARIES | Notes |
|---|---|---|
| UART1 TX / RX | J2 pin 13 / J2 pin 15 | 3.3 V IO |
| UART2 TX / RX | J5 pin 3 (image) or pin 2 (table) / J5 pin 1 | Resolve conflict first |
| I2C1 SCL / SDA | J1 pin 1 / J1 pin 2 | 3.3 V IO, external pull-ups may be needed |
| I2C0 SCL / SDA | J10 pin 12 / J10 pin 10 | 3.3 V IO |
| SPI0 | J1 pins 5,6,7,8 | SCK, MISO, MOSI, SS |
| SPI1 | J7 pins 2,3,4,6 (+3V3 pin 1, GND pin 5) | SCK=4, MISO=2, MOSI=3, SS=6 |
| SPI2 | J4 pins 2,3,4,6 (+3V3 pin 1, GND pin 5) | SCK=4, MISO=2, MOSI=3, SS=6 |
| ADC inputs | J10 pins 2, 4, 6, 8 | ADC_CH0..ADC_CH3; voltage range still to verify |
| PWM outputs | PWM0=J2_5, PWM1=J2_3, PWM2=J2_1, PWM3=J1_10, PWM4=J1_9, PWM5=J3_3, PWM6=J3_2, PWM7=J3_1 | 3.3 V, 12 mA max per pin |
| 3.3 V rail | J11_4, J4_1, J5_4, J7_1 | current capability not stated in datasheet |
| 5 V rail | J11_5 | current capability not stated in datasheet |
| GND | J11_6, J11_7, J1_4, J4_5, J5_2?, J7_5, J9_8, J12_2 | J5_2 conflict noted above |
| Current sense input | none dedicated | ADC_CHx only; external sensor/divider required |

## Board-outline dimensions from page 12 (mm)

- Overall: approximately 69 mm wide x 53 mm tall
- Mounting holes: 3.2 mm diameter
- Top-left hole: 15.24 mm from left, 2.33 mm from top
- Bottom-left hole: 13.97 mm from left, on bottom edge
- Right-side holes: 66.04 mm from left (13.97 + 52.07); centres at 10.16 mm and 45.55 mm from top (7.45 mm above bottom edge; 35.39 mm apart)

CAUTION: header centre coordinates for ARIES are NOT dimensioned in the supplied datasheet. They must be taken from an official ARIES mechanical drawing/CAD or measured on the real board before the carrier PCB layout is finalized.

## Open items to confirm before wiring

1. External 6-pin JST-GH connector map and exact pin order (which ARIES UART goes to which JST, and which pins carry power/ground/current/voltage).
2. ARIES J5 pin 2/3 conflict above.
3. FS-iA6B is an i-BUS/SBUS receiver, not a standard UART peripheral; verify signal format, inversion and voltage before connecting to a 3.3 V UART.
4. FXmesh/FXlink telemetry exact connector pinout and voltage (not yet verified).
5. GPS/compass connector pinout and supply voltage (not yet verified).
6. Pixhawk power-module connector pinout and voltage; ARIES has no dedicated current-sense input and its ADC range must be verified.
7. PWM header contacts: 2-pin or 3-pin, what is on the centre pin, and how servos/ESCs are powered.
8. Mating header gender/stack height: ARIES v3.0 normally has male pins on top; the carrier therefore normally needs female sockets unless the ARIES headers were changed.

## Footprint decisions (confirmed by user 2026-12-31)

| Components | Footprint |
|---|---|
| J1 (1x10) | `Connector_PinSocket_2.54mm:PinSocket_1x10_P2.54mm_Vertical` |
| J2 (2x8) | `Connector_PinSocket_2.54mm:PinSocket_2x08_P2.54mm_Vertical` |
| J3, J9, J11 (1x8) | `Connector_PinSocket_2.54mm:PinSocket_1x08_P2.54mm_Vertical` |
| J4, J7 (2x3) | `Connector_PinSocket_2.54mm:PinSocket_2x03_P2.54mm_Vertical` |
| J5 (2x2) | `Connector_PinSocket_2.54mm:PinSocket_2x02_P2.54mm_Vertical` |
| J10 (2x6) | `Connector_PinSocket_2.54mm:PinSocket_2x06_P2.54mm_Vertical` |
| J12 (1x2) | `Connector_PinSocket_2.54mm:PinSocket_1x02_P2.54mm_Vertical` |
| J21, J23 (4-pin external) | `Connector_JST:JST_GH_SM04B-GHS-TB_1x04-1MP_P1.25mm_Horizontal` (SMT, horizontal) |
| J22, J24 (6-pin external) | `Connector_JST:JST_GH_SM06B-GHS-TB_1x06-1MP_P1.25mm_Horizontal` (SMT, horizontal) |
| J25-J32 (PWM) | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` |
| R1, R2 | `Resistor_SMD:R_0603_1608Metric` |

- ARIES mating headers are **female vertical THT sockets**; ARIES (male headers) plugs in from above, Arduino-shield style.
- External JST-GH are **horizontal SMT** (Pixhawk style, cables exit parallel to board).
- 2-row pin sockets use odd/even numbering (odd pins one row, even pins the other) - matches `Conn_02xNN_Odd_Even` symbols.
- JST-GH footprints include two `MP` SMD mounting pads not present in the symbol; leave unconnected or tie to GND/NPTH as the library defines.
- All footprints verified present in KiCad 10 standard libraries; schematic ERC still 0 violations after assignment.

## PCB mechanical status (updated 2026-12-31)

- ARIES v3.0 official mechanical drawing (datasheet 2024 page 16): board outline **69 mm x 53 mm**, mounting holes ?3.2 mm:
  - top-left hole 15.24 mm from left, 2.33 mm from top
  - bottom-left hole 13.97 mm from left, on bottom edge
  - right-side holes at x = 66.04 mm, y = 10.16 mm and 45.55 mm from top (35.39 mm apart)
  - (Circuitstate layout image shows right holes at y ~17.6 and 45.5; verify on hardware.)

## Carrier ("lattice") placement decisions

- Stacking: **carrier sits above the ARIES like an Arduino shield; ARIES stays upright**.
- Carrier outline: **100 x 70 mm** (origin 0,0 to 100,70), 4 x M3 NPTH mounting holes at (4,4),(96,4),(4,66),(96,66).
- ARIES board placed under carrier at offset **(10, 4) mm** (ARIES spans x 10-79, y 4-57).
- ARIES actual board size is 69 x 53 mm (the earlier 78 x 66 mm figure is discarded).
- Mixed connector genders (from board photo): ARIES J1/J2/J3/J9/J10/J11 are **female sockets**, J4/J5/J7/J12 are **male pins**.
  - Carrier underside therefore uses **male pin headers** for J1 (1x10), J2 (2x8), J3 (1x8), J9 (1x8), J10 (2x6), J11 (1x8),
    and **female sockets** for J4 (2x3), J5 (2x2), J7 (2x3), J12 (1x2).
  - Project-local `pixhawk.pretty` holds `PinSocket_2x03_P2.54mm_Vertical_ARIES`, `PinSocket_2x02_P2.54mm_Vertical_ARIES`,
    `PinSocket_1x02_P2.54mm_Vertical_ARIES`, `PinSocket_2x03_P2.54mm_Vertical_ARIES_J7`.
- Header coordinates recovered from Circuitstate 1024x772 top-view layout image (x right, y down, relative to ARIES board top-left, mm; ~+/-0.1-0.2 mm accuracy, **verify against real board before fabrication**):
  - J1 pin1 (18.77, 2.38); J2 pin1 (45.69, 2.38); J3 pin1 (18.77, 4.90) [corrected: J3 is 1x10 aligned directly under J1; pins 9-10 NC after GPIO11]; J4 pin1 (13.71, 7.46); J5 pin1 (63.44, 11.03);
    J7 pin1 (66.12, 22.69); J9 pin1 (27.92, 48.04); J10 pin1 (50.81, 48.04); J11 pin1 (27.93, 50.61); J12 pin1 (66.82, 38.48).
- Pin-1 orientations and row order (Circuitstate top view):
  - J2/J10/J4: top row = odd 1,3,5... left to right; bottom row = even 2,4,6... left to right.
  - J5: pin1 top-right, pin2 top-left, pin3 bottom-right, pin4 bottom-left.
  - J7 nonstandard: right column top to bottom = 1,3,5; left column top to bottom = 2,6,4.
- Bottom-side placement recipe (verified with pcbnew API): `SetPosition` -> `SetOrientation` -> `Flip(FLIP_DIRECTION_LEFT_RIGHT)`.
  - 2xN column-major J2/J10/J4 (standard PinHeader_2xN): pre-rotation 270 -> final -90.
  - J5: standard PinHeader_2x02, pre-rotation 0 -> final 180.
  - J7: custom J7 footprint (pads 4/6 swapped), pre-rotation 0 -> final 180.
  - 1xN J1/J3/J9/J11/J12: pre-rotation 270 -> final -90.
- External connectors on carrier top side:
  - J21/J23 (4-pin JST-GH): `Connector_JST:JST_GH_SM04B-GHS-TB_1x04-1MP_P1.25mm_Horizontal`
  - J22/J24 (6-pin JST-GH): `Connector_JST:JST_GH_SM06B-GHS-TB_1x06-1MP_P1.25mm_Horizontal`
  - J25-J32 (PWM): `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` (pin1 signal, pin2 NC, pin3 GND)
  - Placement: J21-J24 near right edge (x=95.8, y=13/26/39/52, rotated 90); J25-J32 grouped along bottom edge at 3.6 mm pitch (x=37.4+3.6*i, y=60);
    R1/R2 pull-ups at (86.5, 36.5)/(86.5, 39.5).
- Known benign DRC items: J1/J3 and J9/J11 courtyards and silkscreen overlap because ARIES places those parallel rows 2.54 mm apart.
- UART net mapping (from ARIES side): UART1_TX = J2_13, UART1_RX = J2_15; UART2_TX = J5_3 (pinout image), UART2_RX = J5_1.
  - **Open discrepancy:** datasheet table says UART2_TX = J5_2; verify on hardware.
- ARIES IO is 3.3 V, 12 mA max/pin, not documented as 5 V tolerant. `ARIES_3V3` from J11_4/J5_4 feeds R1/R2 4.7 kOhm I2C1 pull-ups; I2C1 devices must be 3.3 V only.
- External +5V is `+5V_PM` from power-module pins 1-2; ARIES J11_5 is NC; ARIES powered by its own USB-C or 7-12 V VIN.
