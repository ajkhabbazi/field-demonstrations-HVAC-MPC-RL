# Field demonstrations of MPC and RL for HVAC

**Lessons learned from field demonstrations of model predictive control and reinforcement learning for residential and commercial HVAC: A review**

*Applied Energy, 399, 126459 (2025)*

Arash J. Khabbazi · Elias N. Pergantis · Levi D. Reyes Premer · Panagiotis Papageorgiou · Alex H. Lee · James E. Braun · Gregor P. Henze · Kevin J. Kircher

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.apenergy.2025.126459-blue)](https://doi.org/10.1016/j.apenergy.2025.126459)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

---

![Field demonstrations of MPC and RL for HVAC](field-demonstrations-HVAC-MPC-RL.gif)

---

> **TL;DR** Despite thousands of simulation studies, field demonstrations of model predictive control (MPC) and reinforcement learning (RL) account for fewer than 4% of heating, ventilation, and air conditioning (HVAC) control publications — and 71% of those use experiment protocols that may overestimate savings. This repo provides the dataset and experiment checklist from the most comprehensive review to date of 104 peer-reviewed field studies.

---

## Overview

Heating, ventilation, and air conditioning (HVAC) systems account for roughly 15% of global greenhouse gas emissions and approximately $1 trillion per year in energy costs. MPC and RL have shown strong promise in simulation, yet widespread real-building deployment remains elusive. This paper systematically reviews all known peer-reviewed field demonstrations of MPC and RL for HVAC published between 1997 and 2025 — 104 papers reporting 206 field tests across residential and commercial buildings on multiple continents.

Beyond cataloguing existing work, the review critically evaluates the experiment protocols used in each study and introduces a checklist of recommended practices for future field research. The goal is to provide a rigorous, reproducible foundation for the research community and accelerate the path from simulation to deployment.

---

## Key findings

- **Field research is rare.** Only ~4% of MPC and RL publications for HVAC include a field test. Bridging the simulation-to-deployment gap requires a substantial increase in real-building experiments.

- **Most experiment protocols introduce bias.** 71% of reviewed field demonstrations used protocols that may lead to unreliable savings estimates — most commonly benchmarking against a simulation rather than a measured baseline, or controlling only a fraction of the building's thermal zones.

- **Reliable savings are meaningful but modest.** Among the 29% of tests that used measurement-based benchmarks and whole-building (or properly accounted) control, the duration-weighted average utility bill savings are **16% for residential** and **13% for commercial** buildings.

- **Commercial buildings dominate the literature.** 80 of the 104 papers studied commercial buildings; only 24 studied residential buildings — a gap that limits understanding in the sector with the fastest-growing electrification demand.

- **Deployment costs are nearly invisible.** Only 13 of 104 papers reported any information on deployment, operation, or maintenance costs — the most critical gap for building the economic case for advanced HVAC control.

- **Emerging opportunities are underexplored.** Grid services, peak shaving, and multi-resource coordination — electric vehicles (EVs), water heaters, and batteries — appear in fewer than 10% of field studies, despite being among the most commercially relevant near-term applications.

---

## Repository contents

| File | Description |
|------|-------------|
| `Field-Demonstration-Raw-Data-v1.xlsx` | Raw data extracted from all 104 reviewed papers: study characteristics, experiment scope, building type, location, HVAC system, control method, test duration, benchmarking approach, and reported outcomes |
| `Field-Demonstration-Checklist-v1.xlsx` | A checklist of recommended experiment protocols for the design and reporting of future MPC and RL field demonstrations |

---

## Citation

> Khabbazi, A.J., Pergantis, E.N., Reyes Premer, L.D., Papageorgiou, P., Lee, A.H., Braun, J.E., Henze, G.P., & Kircher, K.J. (2025). **Lessons learned from field demonstrations of model predictive control and reinforcement learning for residential and commercial HVAC: A review.** *Applied Energy*, 399, 126459. https://doi.org/10.1016/j.apenergy.2025.126459

```bibtex
@article{khabbazi2025lessons,
  title   = {Lessons learned from field demonstrations of model predictive control
             and reinforcement learning for residential and commercial {HVAC}: {A} review},
  author  = {Khabbazi, Arash J. and Pergantis, Elias N. and {Reyes Premer}, Levi D.
             and Papageorgiou, Panagiotis and Lee, Alex H. and Braun, James E.
             and Henze, Gregor P. and Kircher, Kevin J.},
  journal = {Applied Energy},
  volume  = {399},
  pages   = {126459},
  year    = {2025},
  doi     = {10.1016/j.apenergy.2025.126459}
}
```

---

## License

This dataset is released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/) license. You are free to share and adapt the material for any purpose, provided appropriate credit is given.

---

## Contact

**Arash J. Khabbazi** — School of Mechanical Engineering, Purdue University  
[arashjkh@gmail.com](mailto:arashjkh@gmail.com)
