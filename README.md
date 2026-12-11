# Hybrid Wind–Solar Power System with BESS and STATCOM for Grid Stability at Kayathar

## Project overview

This repository documents an internship study on a proposed hybrid renewable-energy system for the Kayathar region of Tamil Nadu. The concept combines the existing wind farm with a proposed solar PV plant, a Battery Energy Storage System (BESS), and a Static Synchronous Compensator (STATCOM).

The report focuses on how coordinated active- and reactive-power support could improve renewable-energy utilization and grid stability at the Point of Common Coupling (PCC).

## System described in the report

- Existing wind farm capacity: **4.4 MW**
- Proposed solar PV capacity: **2.5 MW**
- Total proposed renewable capacity: **6.9 MW**
- BESS: **2 MW / 4 MWh**, lithium-ion
- Battery SOC operating range in the specifications table: **20–90%**
- STATCOM rating: **+2 MVAr / −2 MVAr**
- Grid/PCC voltage: **33 kV**

The report's methodology section also mentions an example SOC operating range of 20–80%. This repository preserves the distinction rather than silently reconciling the two values; refer to `docs/system_specifications.md`.

## Functional roles

- **Wind farm and solar PV:** renewable active-power generation.
- **BESS:** charges during excess generation and discharges during generation shortfalls; the report describes a Power Ramp Rate (PRR)-based control approach.
- **STATCOM:** injects or absorbs reactive power to support PCC voltage, including during voltage disturbances.
- **PCC:** common grid-connection point for the proposed hybrid plant.

## Repository contents

```text
NIWE_Hybrid_Wind_Solar_GitHub/
├── README.md
├── docs/
│   ├── project_abstract.md
│   ├── methodology.md
│   ├── system_specifications.md
│   ├── results_and_limitations.md
│   └── references.md
├── figures/
│   ├── hybrid_network_diagram_page12.png
│   └── reported_matlab_results_page19.png
├── MATLAB_Code/
│   └── README.md
└── data/
    └── README.md
```

## Important note on results and code

The submitted report explicitly states that detailed site-specific simulation was beyond its scope and that the numerical results are illustrative estimates informed by comparable published studies. The MATLAB screenshot on page 19 is included as a figure from the report, but the underlying `.m` source files and original input dataset were not included in the uploaded report.

For that reason, this repository does **not** present newly written or inferred code as the original internship simulation, and it does not describe the illustrative estimates as validated field results. The `MATLAB_Code/` and `data/` folders explain what is needed to add reproducible source code and input data later.

## Source

Prepared from the internship report submitted to the National Institute of Wind Energy (NIWE), Chennai. The report title page identifies the project as a study of a hybrid wind–solar system with BESS and STATCOM for grid stability at Kayathar.

## Suggested citation

Manivasagam, S. (2026). *Design and Performance Analysis of a Hybrid Wind–Solar Power System with BESS and STATCOM for Grid Stability at the Kayathar Region*. Internship report, National Institute of Wind Energy, Chennai.
