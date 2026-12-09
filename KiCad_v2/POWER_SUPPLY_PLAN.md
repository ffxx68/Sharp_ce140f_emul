# Power supply modification plan

Status as of December 2, 2026. The schematic is an interim design and is not
ready for fabrication. The PCB has not been updated with the power path.

## Requirements and assumptions

- Operate from a single-cell LiPo battery, including while charging over USB.
- Expected USB supply: 5 V, 1 A. S1 must turn the device off even when USB is
  connected, without interrupting battery charging.
- Required runtime: at least one hour of continuous use. The battery must fit
  the PCB and be no more than 5 mm thick. A protected FP Battery 503035,
  specified as 500 mAh and approximately 37 × 30 × 5 mm, is a preliminary
  reference; actual maximum dimensions, protection and current capability
  remain to be confirmed.
- Battery-powered loads: STM32L432 and microSD at 3.3 V; level translator at
  5 V. For the microSD, assume 25 mA during access and 1.25 mA idle, with
  10% activity: average 3.625 mA at 3.3 V. These are runtime assumptions,
  not guaranteed peak limits.
- The previous 500 mA total estimate is a preliminary margin, not a measured
  value or a requirement for 500 mA on any one rail. Actual load and startup
  and SD peaks must be characterized.

## Status and tasks

### 1. USB/battery power path — added to schematic, validation pending

- Added D5 B240A between USB `+5V_USB` and `PWR_IN`, Q1 AO3401A between
  `V_BAT` and `PWR_IN`, and R17, a 100 kΩ gate pull-down. Charger U4 remains
  directly connected to J5 and C11 on the `V_BAT` net.
- S1 switches `PWR_IN` to `VCC` independently of charging. Connectivity was
  checked in the exported netlist; this does not verify electrical behavior.
- With low USB voltage, a fully charged battery or a high load, the voltage
  drop across D5 may allow the battery to supply part of the load and affect
  charge termination. Check worst-case voltage, current and temperature and
  revise the topology if necessary.
- Verify USB insertion and removal, startup without a battery, transients,
  reverse currents, diode voltage drop and dissipation, and MOSFET behavior.
- S1 PCM12SMTR is rated at 0.3 A at 6 V DC. In the interim schematic it still
  carries the load current and is not rated for an assumed 500 mA. Plan to
  use it as a low-current control with suitable electronic switching.

### 2. 3.3 V and 5 V supplies — design pending

- Select and size converters to supply the MCU and SD at 3.3 V and the
  translator at 5 V from both battery and USB, accounting for voltage
  extremes, peak currents, efficiency and runtime.
- Manage enabling through S1, startup sequencing and shutdown conditions,
  avoiding unwanted current draw and backfeeding.

### 3. Sharp interface, JP2 and JP3 — design pending

- Update JP2, JP3 and the VCCB net: VCCB is currently derived from USB through
  JP2, so step 1 does not enable the Sharp interface on battery power.
- Respect the TXS0108E VCCA ≤ VCCB requirement and hold OE low until supplies
  are stable. Verify prevention of backfeeding from VGG and signal lines,
  including when the device is off.

### 4. Battery and charging — completion pending

- Confirm the U4 MCP73831 variant and final charge voltage, charging current
  (currently R5 = 10 kΩ, approximately 100 mA), pack protections, permitted
  current and connector compatibility.
- Provide cell-temperature management and assess a safety timer: the MCP73831
  does not include these functions. Verify the effective capacitance of C10
  and C11, accounting for tolerance and DC bias.
- Confirm actual dimensions, mechanical clearance, battery mounting and
  insulation, including any protection circuitry.

### 5. Electrical validation — pending

- Calculate the energy budget for at least one hour, including converter
  efficiency, idle consumption, translator load and usable-capacity margin.
  Measure average and peak board and SD consumption.
- Verify charging and termination with the system on and off, battery discharged
  and charged, USB at the expected limits, no battery and during transitions.
  Measure voltages, temperatures, reverse currents and S1 operation.
- Repeat ERC and resolve or justify its findings. The last check of the interim
  schematic reported 9 errors and 105 warnings, including two new library
  symbol mismatch warnings for D5 and Q1.

### 6. PCB — pending completion of the schematic

- Update the PCB from the approved schematic, place components and adapt tracks,
  current return paths and thermal dissipation to the datasheets.
- Check battery clearance, mechanical fit and access to connectors and switch.
  Repeat DRC, schematic parity checks and production-file review before
  fabrication.

## References

- [Microchip: system and battery load sharing](https://support.microchip.com/s/article/Connections-for-Typical-System-and-Battery-Load-Sharing-Application)
- [AO3401A datasheet](https://www.aosmd.com/sites/default/files/res/datasheets/AO3401A.pdf)
- [B240A datasheet](https://www.diodes.com/datasheet/download/B240A.pdf)
