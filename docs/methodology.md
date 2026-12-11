# Methodology Described in the Report

## 1. Site configuration and data

The study uses the Kayathar wind farm as its reference installation. The report gives an existing wind capacity of approximately 4.4 MW and proposes co-locating a 2.5 MW solar PV plant at the same PCC. It identifies wind-speed profiles and solar-irradiance profiles as simulation inputs.

The MATLAB section specifically states that hourly wind-speed data for Kayathar were obtained from the NASA POWER database. The uploaded report does not include the underlying CSV dataset.

## 2. Component modelling approach

### Wind Energy Conversion System (WECS)
The report describes modelling the wind turbine using aerodynamic and electromechanical relationships involving wind speed, air density, rotor swept area, and power coefficient. A DFIG-based model is proposed.

### Solar PV
The report describes a single-diode or module-level equivalent-circuit model, with output dependent on irradiance and module temperature. MPPT is included for maximum-power extraction.

### Battery Energy Storage System
The BESS is described as having a bidirectional converter for charging/discharging and SOC tracking with upper and lower operating limits.

### STATCOM
The STATCOM is described as a voltage-source-converter-based device connected at the PCC. Its reactive-power injection or absorption is controlled to regulate PCC voltage.

## 3. Control strategy

- **Active power / BESS:** a Power Ramp Rate (PRR)-based approach is described. The BESS charges or discharges when the measured PRR of combined wind–solar output exceeds a threshold.
- **Reactive power / STATCOM:** the STATCOM monitors PCC voltage and adjusts reactive-power injection or absorption. The report also discusses rapid reactive-current support during voltage sags for LVRT.

## 4. Performance measures

The report identifies:
- PCC voltage deviation.
- Frequency deviation.
- Net active-power PRR before and after BESS smoothing.
- Reactive-power support and voltage recovery during simulated faults.
- Battery SOC behaviour and cycling frequency.
- Power quality, including voltage flicker and THD where applicable.

## 5. Simulation description

The report's MATLAB section describes four plotted quantities:
1. Wind-farm output power.
2. PCC voltage profile.
3. Battery SOC.
4. STATCOM reactive power compensation.

The report does not provide the MATLAB source code or the raw input data in the submitted PDF. Therefore, the plots are preserved as report figures and are not claimed to be independently reproducible from this repository.
