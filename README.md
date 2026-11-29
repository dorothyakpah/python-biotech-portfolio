# Python for Biotechnology: Bioprocess Data Portfolio

I am a biotechnology graduate interested in how cells are grown to make medicines. In this portfolio, I am building my skills in using Python to study bioprocess data, with the goal of also applying machine learning.

## Project 1: CHO Cell Growth Analysis (Experiment 1)

**Question:** How did living cell density change over time in two reactors?

Chinese hamster ovary (CHO) cells are widely used to make protein medicines. This project explores Experiment 1, a batch culture, from a public CHO cell culture dataset.

### What I have done
- Added error bars showing mean ± SEM
- Loaded cell culture data with pandas
- Graphed viable (living) cell density over time with Matplotlib
- Compared two reactors
- Calculated a specific growth rate and doubling time for Reactor 1 with NumPy

### Key findings
- From 0 to about 71 hours, living cell density increased gradually and similarly in both reactors.
- Reactor 1 reached a higher measured peak (about 14 million cells/mL at 136 hours) than Reactor 2 (about 8.5 million cells/mL at 184 hours).
- After its peak, Reactor 1 declined, slowly at first and then sharply, to nearly zero by the last measurement.
- Reactor 2 dipped at about 136 hours, rose to its peak, then declined slightly.
- Between 71 and 91 hours, Reactor 1 had a specific growth rate of 0.0411 per hour. Its doubling time would be about 16.9 hours if that rate stayed the same.

### Limitations
- This analysis covers only two reactors in one experiment.
- The growth rate uses only two time points and applies to Reactor 1.
- The growth graphs do not explain why the reactors behaved differently. This needs further investigation.
- Error bars show mean ± SEM as supplied in the dataset. I have not yet checked what repeated measurements the SEM was calculated from.
- No statistical test was used to compare the reactors.

## Tools
Python, pandas, NumPy, Matplotlib and Google Colab

## How to run
1. Open `01_cho_cell_growth.ipynb` in Google Colab.
2. Choose **Runtime > Run all**.

The notebook downloads the dataset (about 228 MB), so an internet connection is needed.

## Data source
Uhlendorff, S., Fulek, R., Eimler, J., Pein-Hackelbusch, M. and Frahm, B. *Dataset Based on Chinese Hamster Ovary (CHO) Cultivations including Turbidity, Permittivity, O2 and CO2 Measurements.* Zenodo. https://doi.org/10.5281/zenodo.20829178

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). I did not create the data. My work selects, graphs and analyses part of it, without changing the original measured values.

## AI Assistance
AI assistance was used for guidance, code examples and editing. I ran the analysis and reviewed the results to learn how it works.

## Author
**Akpah Ojochegbe Dorothy**, BSc Biotechnology
