# Avaneesh Anand

I'm an electrochemist with an MS in Chemistry (electrochemistry focus) from the University of Oregon and a BS in Chemical Engineering from the University of Delaware. I work on batteries, electrolyzers and fuel cells, and I use Python to turn test data into results.

[LinkedIn](https://www.linkedin.com/in/avaneesh-anand) | avaneeshanand1204@gmail.com

## Projects

### Battery R&D at Enzinc (2026)

I developed Enzinc's second-generation zinc anode for nickel-zinc batteries. I led its preliminary design review, which ended in a GO decision to scale up the design.

- Raised cell cycle life by 30% with a new anode surface treatment.
- Raised cycle life by 8% by reformulating the electrolyte, using hydrogen-suppressing additives and testing different concentrations.
- Raised cycle life by about 5% with a vent that recombines hydrogen and oxygen, which keeps the cell from drying out.
- Cut rejected anodes by about 30% and coating thickness variation by 35%.
- Built and tested 200+ cells and took apart 50+ of them to find out why they failed.
- Built a model that predicts maximum discharge power. It was within 2% on 10 new cells.
- Built a rig that maps anode sheet thickness in about 5 minutes. By hand it took 45. A laser measures the thickness, a wheel connected to an Arduino tracks the position, and my Python code draws the map and flags unusable areas.
- Wrote a Python pipeline that flags abnormal cycles and cut test data reporting from 3 hours to under 5 minutes.

The code and data belong to Enzinc, so they are not in this repository.

### Zinc corrosion in alkaline electrolyte, University of Oregon (2026)

I led a 4-person university and industry team that studied why zinc anodes corrode at rest.

- Found that hydroxide drives zinc corrosion more than dissolved oxygen does.
- Designed two ways to measure the hydrogen released by corrosion, GC-MS and a dual working electrode. They agreed within 5%.
- Presented the work as first author of the poster "Electrochemical Quantification of ZnO Dissolution from 3D Sponge Anodes".

### Lithium-ion, fuel cell and electrolyzer labs, University of Oregon (2025 to 2026)

- Built and cycled NMC532 and graphite coin cells, then studied them with EIS, GITT and dQ/dV.
- Tested a 4-cell PEM fuel cell stack at 3 gas flow rates to separate its kinetic, ohmic and mass transport losses.
- Reached 2.1 A/cm² at 2.0 V on a PEM electrolyzer.

### Electrochemical CO₂ capture, Yan Lab, University of Delaware (2024 to 2025)

- Raised CO₂ capture electron efficiency from 39% to 64%, a lab record.
- Used a Python model and Bayesian optimization to choose the next interlayer thickness to test.
- Compared 45+ coated membranes made by 5 coating methods.

### Hydrogen and renewable power for a 5 GW data center, University of Delaware (2025)

Senior design project, team of 3.

- Sized solar, wind and battery storage in NREL SAM, and 60 MW of alkaline electrolyzers.
- Showed a positive NPV in 5 years and a 30% IRR over 15 years.

## Tools

Python (pandas, NumPy, SciPy, matplotlib), MATLAB, COMSOL, Aspen, JMP, SQL, Arduino, Autodesk Fusion
