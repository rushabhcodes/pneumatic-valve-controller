# Pneumatic Valve Controller

A compact, USB-controlled pneumatic solenoid valve controller designed with [tscircuit](https://tscircuit.com/). The initial application is remotely triggering an airbrush or small spray head using an external compressed-air source.

**Status:** architecture proposal; schematic, PCB, firmware and pneumatic prototype are not yet implemented or validated.

## Product goals

- Mount the electronics directly to, or immediately adjacent to, an off-the-shelf pneumatic valve.
- Trigger a normally closed valve over USB, with programmable spray duration and a fail-safe timeout.
- Keep the module compact: no display, large dials or integrated compressor.
- Monitor supply voltage, coil current and board temperature where practical.
- Reuse proven circuit design patterns from existing tsCircuit motor controllers, subject to license and permission.

V1 is an **on/off controller**, not an electronic pressure regulator. The external mechanical regulator sets spray pressure. Variable pressure or flow control is a separate future development.

## Proposed V1 architecture

The preferred starting point is a dual USB-C design, inspired by the RP2040 NEMA17 controller. The original alternative (separate 24 V DC input and USB-C data) remains viable. The power architecture and exact valve SKU are pending final selection.

```mermaid
flowchart LR
    Charger["USB-PD charger"] --> PWR["USB-C PWR"]
    PWR --> PD["CH224K PD sink"]
    PD --> Protect["Input protection / power-good"]
    Protect --> Buck["15/20 V to 12 V buck"]
    Buck --> Driver["Protected solenoid driver"]
    Driver --> Coil["12 V normally closed valve coil"]
    Host["Host computer"] <-->|USB data| Data["USB-C DATA"]
    Data --> Logic["5 V to 3.3 V regulator"]
    Logic --> MCU["RP2040"]
    MCU -->|Enable| Driver
    PD -.->|Power-good| MCU
    Protect -.->|Voltage telemetry| MCU
    Driver -.->|Current / fault telemetry| MCU
    Temp["Temperature sensor"] -.-> MCU
```

The two ports have distinct roles: PWR connects to a suitable PD charger; DATA connects to the host and powers the logic domain. The grounds share a defined return, but the VBUS rails must not backfeed each other. The valve remains off until the logic supply, negotiated input voltage and valve rail are valid. Hardware must default to off during reset, brownout or loss of host control.

### Power architecture options

| Option | Architecture | Trade-off |
| --- | --- | --- |
| A — proposed | USB-C PD power (15 or 20 V), 12 V buck, separate USB-C data, 12 V valve | Matches the existing motor-controller pattern; no dedicated DC adapter, but requires two cables |
| B — original | External 24 V DC, separate USB-C data, 24 V valve | Simple valve power path and broad industrial compatibility |
| C — future | One USB-C port with PD and USB data | Fewer cables; requires a host or dock capable of supplying the required PD contract while carrying data |

A fixed 24 V rail is not a standard USB-PD fixed-voltage contract. A 12 V coil is proposed for option A; negotiate a supported 15 V or 20 V contract and regulate down to 12 V. Do not assume a charger offers a 12 V PDO. If negotiation fails or the input is insufficient, do not energize the valve.

## Pneumatic architecture

```mermaid
flowchart LR
    Compressor["Oil-free compressor / tank"] --> Filter["Filter and moisture separator"]
    Filter --> Regulator["Mechanical pressure regulator"]
    Regulator --> Valve["Normally closed pneumatic valve"]
    Valve --> Airbrush["Air-triggered spray head"]
    Paint["Paint reservoir"] --> Airbrush
    Valve -.-> Sensor["Optional downstream pressure sensor"]
```

Use a spray head that can actually atomize paint when its air supply is switched on, e.g. an external-mix siphon-feed head with its air passage held open. A standard dual-action airbrush also needs independent paint-needle actuation. Verify spray start/stop behavior rather than assuming air-only triggering works.

A 2/2 normally closed direct-acting valve is the simplest prototype. A 3/2 normally closed valve with downstream exhaust is an alternative if trapped air causes unacceptable spray tail-off. Select the valve using its rated airflow, operating pressure, coil duty rating, switching times, fittings and mechanical dimensions.

## Candidate components

These are engineering candidates, not a finalized or stock-verified BOM.

| Subsystem | Candidate | Notes |
| --- | --- | --- |
| MCU | [RP2040](https://www.raspberrypi.com/products/rp2040/) | Native USB, external flash, crystal and debug/programming support |
| PD sink | CH224K | Reuse the reference negotiation and power-good design pattern; select a supported input contract |
| Valve-rail regulator | 12 V buck, exact IC TBD | Sized for coil pull-in, steady current and thermal margin |
| Logic regulator | 5 V to 3.3 V, exact IC TBD | Powered from DATA VBUS for option A |
| Smart valve driver | [TPS1H100-Q1](https://www.ti.com/product/TPS1H100-Q1) | Candidate protected high-side switch; validate clamp energy, diagnostics and thermal performance |
| Alternative driver | [DRV110](https://www.ti.com/product/DRV110) + external MOSFET | Peak-and-hold current control if coil heating warrants it |
| Voltage monitor | [INA226](https://www.ti.com/product/INA226) | Optional PD rail monitoring; use appropriately rated sensing network |
| Temperature monitor | [TMP102](https://www.ti.com/product/TMP102) | Optional board temperature telemetry |
| Pneumatic valve | AirTAC 2V025-06 family, 12 V DC NC candidate | Confirm exact suffix, thread, flow, coil power and dimensions before purchase |
| Airbrush | External-mix siphon-feed head, e.g. Paasche H family | Test equipment, not part of the controller PCB |
| Air supply | AS-186-class oil-free compressor with tank and regulator | Test equipment; verify delivered flow at working pressure |

For illustration, a 12 V, 7 W coil would draw about 0.58 A at nominal conditions. The actual coil's rated power, cold resistance, pull-in requirements and duty cycle must be checked before sizing the power supply and driver.

## Existing tsCircuit references

| Reference | Useful design patterns |
| --- | --- |
| [Rishabh — RP2040 NEMA17 motor controller](https://tscircuit.com/imrishabh18/rp2040-motor-controller) | Dual USB-C ports, CH224K, RP2040 subsystem, PD voltage and power-good sensing, temperature and current telemetry |
| [Shibo — compact NEMA8 controller](https://snippets.tscircuit.com/ShiboSoftwareDev/nema8-20mm-dual-usbc-stepper-controller) | Compact board and connector placement |
| [Seve — dual PD stepper controller](https://snippets.tscircuit.com/seveibar/pd-dual-stepper-controller) | USB-PD power architecture and modular load control |
| [Abse — RP2350 MCU board](https://tscircuit.com/abse/rp2350-mcu-board) | Alternative MCU subsystem; review fabrication notes before adoption |

Rishabh's published v1.0.58 design uses separate PWR and DATA USB-C connectors, a CH224K for selectable PD voltage up to 20 V, an RP2040 and a DRV8825. The new controller does not need a stepper driver, winding-current channels, motor connector or encoder. Replace these with a single protected valve driver and coil connector.

The reference's published license is unset. Review the applicable license or obtain permission before copying source files or assets into this public repository. No third-party circuit source has been copied yet.

## Proposed repository structure

```text
index.circuit.tsx
schematic/
  MicrocontrollerSection.tsx
  UsbDataSection.tsx
  UsbPdPowerSection.tsx
  InputProtectionSection.tsx
  ValvePowerSection.tsx
  SolenoidDriverSection.tsx
  ValveConnectorSection.tsx
  TelemetrySection.tsx
  StatusLedSection.tsx
mechanical/
firmware/
tests/
engineering/
README.md
```

This is a planned structure, not a list of existing files.

## PCB and mechanical design

- Start with a four-layer PCB; target roughly 30 x 35 mm only as a provisional packaging goal.
- Confirm the valve's actual coil and connector geometry before fixing the PCB outline and mounting scheme.
- Keep inductive switching loops short; separate noisy power routing from USB and sensing circuitry.
- Include input overcurrent protection, transient protection, appropriate inductive turn-off clamping, USB ESD protection, and hardware default-off biasing.
- Verify coil heating, PCB temperature, connector strain relief and enclosure clearance. The enclosure is not a pressure vessel.
- Use manufacturer or supplier footprints and validate pin mapping, placement orientation and assembly availability.

## Firmware behavior

The proposed USB interface is a simple CDC serial protocol. Initial commands: `ON`, `OFF`, `PULSE <milliseconds>`, `STATUS`. These are proposed commands, not an implemented API.

The firmware should reject activation when supply or driver status is invalid, enforce a maximum continuous on-time, disable the valve on disconnect or heartbeat timeout, and report available voltage/current/temperature/fault readings. A hardware default-off path must not depend solely on firmware. Coil current does not prove that air is flowing.

## Prototype validation

- [ ] Select exact valve, spray head, fittings and compressor; verify pressure and airflow ratings.
- [ ] Verify USB-PD negotiation, fallback behavior, rail sequencing, current budget and no VBUS backfeed.
- [ ] Measure coil pull-in/hold current, switch-off transients and driver temperature.
- [ ] Measure downstream pressure drop, spray latency and tail-off.
- [ ] Verify fail-safe shutdown during reset, disconnect, undervoltage and driver fault.
- [ ] Complete schematic, PCB layout, DRC, manufacturing exports and assembly review.
- [ ] Bench-test with water and suitable ventilation before testing compatible water-based paint.

Use rated pneumatic parts, regulate pressure within component limits, and depressurize before servicing. Do not use this unvalidated prototype with flammable or hazardous spray materials.

## Roadmap

1. Validate the off-the-shelf pneumatic setup and select the valve.
2. Confirm power architecture and build the single-channel USB-controlled PCB.
3. Add diagnostics, timed spray commands and mechanical enclosure.
4. Evaluate exhaust control and closed-loop pressure/flow regulation as separate enhancements.
