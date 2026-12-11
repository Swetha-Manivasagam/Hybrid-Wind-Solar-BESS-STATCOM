# Results Discussed in the Report

## Reported comparison cases

The report discusses four cases:

1. **Baseline wind-only case:** the existing 4.4 MW wind farm without solar, BESS, or STATCOM.
2. **Hybrid wind–solar case:** solar PV is added, without the BESS smoothing and STATCOM voltage support.
3. **Hybrid system with BESS:** PRR-threshold control is used for active-power smoothing.
4. **Hybrid system with STATCOM:** reactive-power compensation is used for PCC voltage regulation.

## Numerical values in the report

The report presents the following values as estimates:

- Wind-only baseline: PCC voltage fluctuation of approximately ±1.5–2% and frequency deviation up to approximately 0.3 Hz.
- Hybrid wind–solar case: voltage/frequency deviation estimated at approximately ±3% / 0.6–0.8 Hz during the described low-resource periods.
- With BESS: frequency deviation estimated at approximately 0.05–0.1 Hz, voltage deviation at ±0.5%, and SOC cycling described within a 20–80% band.
- With STATCOM: steady-state PCC voltage estimated within ±1% of nominal, with power factor estimated to improve from 0.92 to 0.98.

## Important interpretation

These values must not be represented as measured field results or validated site-specific simulation outputs. Chapter VI (Conclusion, page 21) explicitly says that detailed site-specific simulation was beyond the scope of the report and that the results are illustrative estimates based on comparable published studies.

The report recommends future work involving detailed simulation with actual site data, optimal component sizing, and economic-feasibility analysis.

## Figures included

- `../figures/hybrid_network_diagram_page12.png` — hybrid network diagram reproduced from page 12 of the report.
- `../figures/reported_matlab_results_page19.png` — MATLAB results screenshot reproduced from page 19 of the report.

The figures are included as documentation of what appears in the submitted report; the plotted data have not been independently validated in this repository.
