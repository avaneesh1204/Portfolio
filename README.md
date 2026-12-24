# Avaneesh Anand

I'm an electrochemist with an MS in Chemistry (electrochemistry focus) from the University of Oregon and a BS in Chemical Engineering from the University of Delaware. I work on batteries, electrolyzers and fuel cells, and I use Python to turn test data into results.

[LinkedIn](https://www.linkedin.com/in/avaneesh-anand) | avaneeshanand1204@gmail.com

## Projects

### Cell voltage and temperature model (2026)

I built an electrothermal model in Python and MATLAB that predicts a lithium-ion cell's voltage and temperature from the current, using public test data from Phillip Kollmeyer (2018).

- Tested once on a drive cycle it had never seen. The error (RMS) was 0.39 °C and 17.6 mV.
- Both versions give the same errors on that test.
- Used it to compare 2 battery sizes and 2 ways of charging for a made-up forklift shift. The 24 kWh battery only finished the shift if it was charged in the breaks.

Code and data: [cell-voltage-temperature-model](https://github.com/avaneesh1204/cell-voltage-temperature-model)

### Battery life prediction with machine learning (2026)

I built a scikit-learn model that predicts how many cycles a lithium-ion cell will last from its first 100 cycles, using the public Severson 2019 dataset.

- Trained on 41 cells and tested on 83 cells it had never seen.
- Average error was 14.4% on the first test set and 10.2% on a later batch. Giving every cell the same guess was off by 35% and 36%.

Code and data: [battery-life-prediction](https://github.com/avaneesh1204/battery-life-prediction)

### NASA battery aging analysis (2026)

I wrote a Python tool that turns NASA's aging tests on four lithium-ion cells into a full cycling report, with 12 metrics for every cycle.

- Finds each cell's fade rate and the cycle where it drops below 80% capacity, which ranged from 61 to 124.
- Flags abnormal cycles automatically. Many of them come after long rests, when a cell gets some capacity back.

Code and data: [nasa-battery-aging](https://github.com/avaneesh1204/nasa-battery-aging)

### Battery R&D at Enzinc (2026)

I developed Enzinc's second-generation zinc anode for nickel-zinc batteries. I led a 10-person team through its 6-month preliminary design review, which finished all 23 milestones 1 month early and ended in a GO decision to scale up the design.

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

Code and data: [zincate-cv-calibration](https://github.com/avaneesh1204/zincate-cv-calibration)

### PEM electrolyzer analysis, University of Oregon (2026)

My lab group built and tested PEM water electrolyzer cells with three platinum loadings, and I analyzed the data in Python.

- Reached 2.3 A/cm² at 2.0 V. Cells with 0.3 and 0.6 mg/cm² of platinum performed the same, and 0.9 was slightly worse.
- Separated the losses at 1 A/cm² into about 0.35 V of reaction kinetics and 0.19 V of ohmic resistance.
- Impedance and the Tafel slope gave the same charge transfer resistance, 0.28 ohm cm² at 1.5 V.

Code and data: [pem-electrolyzer-analysis](https://github.com/avaneesh1204/pem-electrolyzer-analysis)

### Rotating disk electrode analysis, University of Oregon (2025)

My lab group ran a rotating disk electrode at 5 speeds, and I analyzed the currents in Python to get diffusion coefficients.

- Measured ferricyanide, ferrocyanide and Fe(II) with Koutecký-Levich fits (R² of 0.999 or higher).
- The ferricyanide value was about 23% above the published one.

Code and data: [rotating-disk-electrode](https://github.com/avaneesh1204/rotating-disk-electrode)

### Lithium-ion and fuel cell labs, University of Oregon (2025 to 2026)

- Built and cycled NMC532 and graphite coin cells, then studied them with EIS, GITT and dQ/dV.
- Tested a 4-cell PEM fuel cell stack at 3 gas flow rates to separate its kinetic, ohmic and mass transport losses.

### Electrochemical CO₂ capture, Yan Lab, University of Delaware (2024 to 2025)

- Raised CO₂ capture electron efficiency from 39% to 64%, a lab record.
- Used a Python model and Bayesian optimization to choose the next interlayer thickness to test.
- Compared 45+ coated membranes made by 5 coating methods.
- My interlayer thickness experiments are acknowledged in the group's 2026 paper, J. Electrochem. Soc. 173, 074506.

### Hydrogen and renewable power for a 5 GW data center, University of Delaware (2025)

Senior design project, team of 3.

- Sized solar, wind and battery storage in NREL SAM, and 60 MW of alkaline electrolyzers.
- Showed a positive NPV in 5 years and a 30% IRR over 15 years.
- Designed a methanation loop in Aspen that turns captured CO₂ and stored hydrogen into about 743 kg/h of methane.

### Process design projects, University of Delaware (2024 to 2025)

- Distillation: my 5-person team ran a 12-tray pilot column that made 98.5 wt% methanol from a waste stream.
- Aspen Plus: with a partner, converged three plant models. A three-effect evaporator cut steam use by 67% against a single effect.
- Lithium extraction: my 4-person team designed a contactor to recover 90% of the lithium from Salton Sea brine.

### Water treatment chemistry, Metichem (2025)

- Ran jar tests on customer wastewater that led to 2 customer orders.
- Led on-site assessments of RO, boiler and cooling-tower plants and found 15+ risks, each with a fix.
- Set FTIR reference standards for 10 core products, used to check each new raw material lot.

### Oilfield chemicals, Oilplus (2022 to 2023)

- Reformulated 8 oilfield chemicals and compared them with the originals in 50+ tests, working with 3 engineers.
- Helped design the continuous blending plant used as the baseline for the company's 2023 scale-up, including its mass balances, PFD and P&ID.

## Tools

Python (pandas, NumPy, SciPy, scikit-learn, matplotlib), MATLAB, COMSOL, Aspen, JMP, SQL, Arduino, Autodesk Fusion
