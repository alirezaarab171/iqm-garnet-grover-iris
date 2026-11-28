# Three-qubit Grover search on IQM Garnet

This repository contains the research notebook, exact eight-record Iris subset, measurement counts, statistical summary, and selected figures for a hardware pilot. The circuit marks predefined indices 6 and 7 and measures three output bits after one Grover iteration.

| Run | Marked shots | Total shots | Marked fraction |
| --- | ---: | ---: | ---: |
| IQM Garnet Grover | 115 | 128 | 89.84% |
| IQM Garnet same-layout uniform control | 29 | 128 | 22.66% |
| Ideal Qiskit Aer Grover | 8192 | 8192 | 100% |
| Ideal Qiskit Aer uniform control | 1991 | 8192 | 24.3042% |

## Files

- `Grover_Iris_Experiment.ipynb` holds the research notebook with execution outputs cleared. It prompts for IQM credentials when connecting and contains exploratory cells and hardware submission calls. Use the archived results to reproduce the reported comparison without launching new QPU jobs.
- `iris_grover_pilot_8records.csv` holds the eight records in circuit-index order. Iris is distributed by the [UCI Machine Learning Repository](https://doi.org/10.24432/C56C76).
- `paper_report/Complete_Experimental_Report.json` identifies the selected runs and records simulation and hardware counts, job IDs, environment versions, and comparison statistics.
- `results/` contains the per-circuit aggregate hardware result files. The reported difference is 67.1875 percentage points. The two-sided Fisher p-value is 2.6125 × 10⁻²⁹ and the sample odds ratio is 30.1989.
- `figures/` contains the logical circuit, Grover and control circuits recorded before submission, hardware counts, and the Wilson interval comparison. `paper_report/Execution_Provenance.md` ties the circuit metrics to their corresponding jobs.

The recorded environment was Python 3.13.3, Qiskit 2.1.2, Qiskit Aer 0.17.2 and IQM Client 37.0.0 on Windows 11. The hardware endpoint was `garnet` through IQM Resonance. The physical qubit indices were 0, 1 and 4. The same-layout control has a shallower circuit and no entangling gates.
