# Power System Contingency Analysis

![Power System Contingency Analysis](assets/banner.png)

**Power Systems Analysis I · Sharif University of Technology · Course Project**

## Overview

This project studies the steady-state operating limits and single-line-outage security of a six-bus power system. The network was modeled and solved in **PowerWorld Simulator (Student Edition)** using the Newton–Raphson power-flow method.

The work has two documented stages:

1. Base-case load-flow analysis and an economical corrective plan.
2. An **N−1 contingency assessment** in which each of the eleven transmission lines is removed individually and the power flow is re-solved.

## System model and operating limits

| Item | Model |
|---|---:|
| Buses | 6 |
| Generators | 3 |
| Transmission lines | 11 |
| Power base | 100 MVA |
| Voltage base | 230 kV |
| Bus-voltage limits | 0.95–1.05 p.u. |
| Generator reactive-power limits | −100 to +100 MVAr |
| Branch loading | Individual line MVA ratings |

## Analysis workflow

### 1. Base-case power flow

The initial load flow showed that all bus voltages were within the permitted range, while four transmission lines exceeded their MVA ratings. The Bus 2 generator was also at its upper reactive-power limit.

| Overloaded line | Initial loading |
|---|---:|
| Bus 1–Bus 2 | 142.1% |
| Bus 2–Bus 4 | 140.4% |
| Bus 3–Bus 5 | 128.3% |
| Bus 2–Bus 5 | 116.1% |

![Initial network](assets/base_case_network.png)

### 2. Economic base-case correction

The corrective strategy used zero-cost generator adjustments first:

- Generator 1 voltage setpoint: 1.000 → 1.050 p.u.
- Generator 2 active-power setpoint: 50 → 45 MW.
- Generator 2 voltage setpoint: 1.040 → 1.030 p.u.
- Generator 3 active-power setpoint: 60 → 61 MW.
- Generator 3 voltage setpoint: 1.040 → 1.045 p.u.

One violation remained after these adjustments. A fixed **40 MVAr shunt capacitor at Bus 5** was then added. Under the cost model in the assignment, the reported corrective plan required one paid compensator and no new transmission line.

![Corrected network](assets/corrected_network.png)

After the final base-case correction, all six bus voltages, all three generator reactive-power outputs, and all eleven line loadings were within their specified limits. The highest base-case line loading was 96.7%.

### 3. N−1 contingency analysis

Each of the eleven transmission lines was outaged individually. The final corrected base-case configuration was retained for all scenarios.

<details>
<summary><strong>N−1 result summary</strong></summary>

- 11 single-line-outage scenarios evaluated.
- 9 of 11 scenarios produced at least one branch-MVA violation.
- 28 individual branch violations were reported.
- The most severe case was the outage of line 3–6: line 2–6 reached 206.5% of its MVA limit.
- The outages of lines 2–3 and 5–6 were the only two scenarios with no reported limit violations.
- The reported contingency violations were line-MVA violations; no bus-voltage or generator-reactive-power violations were reported.

</details>

![N−1 contingency summary](assets/n1_contingency_summary.png)

![Detailed N−1 violations](assets/n1_violation_details.png)

## Main conclusion

The economical corrective plan resolves all reported **base-case** violations, but it does **not** make the network N−1 secure. The contingency study identifies the line 3–6 outage as the most critical scenario, with a maximum branch loading of 206.5%.

The included report documents the base-case correction and the N−1 assessment. The optional further redesign intended to restore N−1 security is not presented as a completed result in the supplied report.

## Repository structure

```text
power-system-contingency-analysis/
├── README.md
├── assets/
│   ├── banner.png
│   ├── base_case_network.png
│   ├── corrected_network.png
│   ├── base_case_line_flows.png
│   ├── n1_contingency_summary.png
│   └── n1_violation_details.png
├── docs/
│   └── Power_System_Analysis_Report.pdf
└── powerworld/
    ├── base_case/
    ├── zero_cost_correction/
    └── shunt_capacitor_at_bus5/
```

## Opening the project files

1. Install a compatible version of **PowerWorld Simulator**.
2. Open the `.PWB` case file in the scenario folder you want to inspect.
3. Keep the companion `.pwd` file in the same folder.
4. Use the report in `docs/` to follow the modeled parameters, corrective actions, and reported results.

## Tools

- PowerWorld Simulator (Student Edition)
- Newton–Raphson load-flow analysis
- N−1 contingency analysis

---

*The bundled report copy has student-number identifiers redacted. The PowerWorld cases are provided as project files; no separate MATLAB or Python implementation was included in the supplied archive.*
