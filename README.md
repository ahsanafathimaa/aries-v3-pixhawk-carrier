# Pixhawk-6C-compatible carrier for C-DAC ARIES v3.0

KiCad 10 project for a **100 x 70 mm** two-layer carrier board that accepts a pluggable
**C-DAC ARIES v3.0** (69 x 53 mm) as a shield-style mezzanine underneath, and breaks out
Pixhawk/Holybro 6C-style external connectors.

## Current status

| Item | State |
| --- | --- |
| Schematic | Complete incl. on-board LSM6DSO IMU + BMP280 barometer and 4 x 100 nF decoupling. **ERC: 0 violations.** |
| PCB placement | Complete on 2 copper layers: bottom-side ARIES mating headers, top-side JST-GH connectors, 8 PWM headers, pull-ups, IMU, barometer and decoupling caps. |
| PCB routing | **Not routed yet** (45 pre-sensor unrouted connections + sensor nets; no copper traces or GND pour added). |
| Fabrication | **Not ready for fabrication** until routing, GND pour and final DRC are done. |

Known DRC items before routing:
- 3 benign courtyard overlaps inherent to the ARIES header arrangement (J1/J3, J9/J11, J3/J4).
- 11 fine-pitch clearance markers on U1 (LSM6DSO LGA-14, 0.5 mm pitch, pads 0.35 mm wide -> 0.15 mm gap) against the 0.2 mm default clearance rule. Either lower the board minimum clearance to 0.15 mm or use a finer LGA-14 footprint rule before routing.

## Connectors (external, top side)

| Ref | Type | Function / pinout |
| --- | --- | --- |
| J21 | 4-pin JST-GH | UART1: 1=+5V_PM, 2=TX(out), 3=RX(in), 4=GND |
| J22 | 6-pin JST-GH | GPS + compass (UART2 + I2C1): 1=+5V_PM, 2=TX(out), 3=RX(in), 4=SCL, 5=SDA, 6=GND |
| J23 | 4-pin JST-GH | I2C1: 1=+5V_PM, 2=SCL, 3=SDA, 4=GND |
| J24 | 6-pin JST-GH | Power module: 1=+5V_PM, 2=+5V_PM, 3=CURRENT, 4=VOLTAGE, 5=GND, 6=GND |
| J25-J32 | 8 x 3-pin 2.54 mm male header, 3.6 mm pitch | PWM0-PWM7: 1=signal, 2=NC, 3=GND |

- External VCC `+5V_PM` comes from power-module pins 1-2 only; the ARIES is powered from its own USB-C or 7-12 V VIN (J11_5 left NC).
- `ARIES_3V3` (from ARIES J5_4 / J11_4) feeds the I2C1 pull-ups R1/R2 (4.7 kOhm) and is the only 3.3 V rail on the carrier; I2C1 devices must be 3.3 V only.

## On-board sensors (top side)

| Ref | Part | Package / footprint | Bus | Address |
| --- | --- | --- | --- | --- |
| U1 | ST LSM6DSO IMU (6-DoF accel + gyro) | LGA-14 2.5 x 3.0 mm, `Package_LGA:LGA-14_3x2.5mm_P0.5mm_LayoutBorder3x4y` | I2C1 (SCL/SDA), CS tied to ARIES_3V3, SDO/SA0 + SDx + SCx tied to GND | 0x6A |
| U2 | Bosch BMP280 barometer | LGA-8 2.0 x 2.5 mm, `Package_LGA:Bosch_LGA-8_2x2.5mm_P0.65mm_ClockwisePinNumbering` | I2C1 (SCL/SDA), CSB tied to ARIES_3V3, SDO tied to GND | 0x76 |
| C1-C4 | 4 x 100 nF X7R 0603 | `Capacitor_SMD:C_0603_1608Metric` | VDD and VDDIO decoupling for U1 and U2 | - |

Interrupt pins (LSM6DSO INT1/INT2) and auxiliary pins (OCS_Aux, SDO_Aux) are left unconnected for now.

## ARIES mating (bottom side)

Headers on the carrier underside mate with the ARIES v3.0 headers. Mixed genders as confirmed:
- ARIES J1/J2/J3/J9/J10/J11 are female sockets -> carrier has male pin headers.
- ARIES J4/J5/J7/J12 are male pins -> carrier has female sockets (custom mirrored footprints in `pixhawk.pretty`).
- J3 is 1x10 (pins 9-10 NC) for mechanical symmetry with J1.
- J4 and J7 are currently unconnected; J12 pin 2 = GND.

Detailed coordinates, footprint rotation recipe and pin mapping notes are in
[`ARIES_V3_PINOUT_VERIFIED.md`](ARIES_V3_PINOUT_VERIFIED.md).

## Repository layout

- `pixhawk.kicad_pro`, `pixhawk.kicad_sch`, `pixhawk.kicad_pcb` - KiCad 10 project.
- `pixhawk.pretty/` - project footprints (ARIES mating headers, mirrored female sockets).
- `fp-lib-table` - maps the `pixhawk` footprint library.
- `ARIES_V3_PINOUT_VERIFIED.md` - pinout / placement reference notes.

## Caveats / to verify on real hardware

- ARIES header coordinates were derived from a top-view layout image (approx. +/-0.1-0.2 mm); check against a physical ARIES before fabrication.
- J5 / J7 / J12 pin orders and the UART2_TX pin (J5_3 per pinout image vs J5_2 per datasheet table) still need bench verification.
- Mounting-hole positions on the ARIES side show a small discrepancy between official datasheet and layout image.

## Next steps

1. Resolve fine-pitch clearance rule for U1 (0.15 mm) and route all nets on F.Cu / B.Cu.
2. Add GND copper pours, refill zones, run DRC to zero real errors.
3. Review and export fabrication outputs (Gerbers, drill, BOM, CPL).
