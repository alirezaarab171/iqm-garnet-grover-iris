# Hardware job and circuit provenance

The values below are transcribed from preflight and submission outputs in the original experiment notebook. The archived notebook keeps the same cell order and clears cell outputs.

| Submitted circuit | IQM Garnet job ID | Depth | R | CZ | Measurements | Physical readout wires for c0, c1, c2 |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| Grover | `01a22445-3454-7431-8a42-1a731c080c7b` | 19 | 15 | 9 | 3 | 0, 1, 4 |
| Same-layout uniform control | `01a2244e-21c9-738f-83e7-15ee3f42ccd4` | 2 | 3 | 0 | 3 | 0, 4, 1 |

Notebook cells 23 and 24 in zero-based order report the Grover preflight, and cell 25 submits that circuit. Cell 33 reports the control preflight and cell 34 submits the control. Both use physical indices 0, 1 and 4. The two high-order bits are fixed to 1 in the primary success criterion, so the readout permutations agree on membership in the target set.

The final report cell recomputes a separate Grover compilation before reading the stored hardware counts. Use the resources above when describing the submitted circuits. The retained native drawings correspond to the preflight measurements and gate sequences. The files give aggregate QPU counts and notebook provenance. Signed or serialized job payloads and calibration snapshots are outside this archive.
