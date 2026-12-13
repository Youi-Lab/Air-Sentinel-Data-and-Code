**Air-Sentinel: data and code for the reviewers' comments**

Ventilation analysis of school rooms in San Luis Potosí, Mexico. Requires Python 3, `numpy` and `pandas`. Open each notebook from its own folder and run all cells.

**A2: ACH statistics and ventilation score** ([folder](A2))
- Code: `A2.ipynb`. Data: `dataset/`
- Outputs: per-room results, descriptive statistics and score classes (CSV)
- ACH statistics come from the five sensor readings; zero readings are excluded
- Required ACH = N·G/(V·ΔC), with G = 0.231 L/min per person and ΔC = 575 ppm
- Score = minimum ACH / required ACH: <1 poor, 1–2 acceptable, >2 excellent (the limit at 2 is descriptive)

**Reference**
Persily, A., & de Jonge, L. (2017). Carbon dioxide generation rates for building occupants. *Indoor Air, 27*(5), 868–879. https://doi.org/10.1111/ina.12383

The limit at 2 is descriptive and is not a validated health-based threshold.

## Reference

Persily, A., & de Jonge, L. (2017). Carbon dioxide generation rates for building occupants. *Indoor Air, 27*(5), 868–879. https://doi.org/10.1111/ina.12383
