**Air-Sentinel: data and code for the reviewers' comments**

## Figure 1: air pollution sources in the SLPMA ([folder](https://github.com/Youi-Lab/Air-Sentinel-Data-and-Code/blob/main/Figure1))

* Code: `Figure1.ipynb`. Data: `dataset/` (INEGI 2023 urban AGEB boundaries, DENUE-INEGI stationary pollution sources and emission records). Output: `Figure1.pdf`.
* Map of the San Luis Potosí Metropolitan Area: urban areas of San Luis Potosí (028) and Soledad de Graciano Sánchez (035).
* Points from state 24 are kept when they fall inside the rectangle around these urban areas. Dots: pollution sources. Triangles: sources with emission data.
* Density: Epanechnikov kernel density estimate on the sphere (haversine distance), bandwidth 0.0007 rad (about 4.5 km), evaluated on a 500 × 500 grid, scaled to a maximum of 1 and drawn in 8 bands inside the urban areas.
* Sources: INEGI Marco Geoestadístico 2023 (https://www.inegi.org.mx/temas/mg/) and DENUE-INEGI (https://www.inegi.org.mx/app/mapa/denue/default.aspx).


**A2: ACH statistics and ventilation score** ([folder](A2))
- Code: `A2.ipynb`. Data: `dataset/`.
- Outputs: per-room results, descriptive statistics and score classes (CSV).
- ACH statistics come from the five sensor readings; zero readings are excluded.
- Required ACH = N·G/(V·ΔC), with G = 0.231 L/min per person and ΔC = 575 ppm.
- Score = minimum ACH / required ACH: <1 poor, 1–2 acceptable, >2 excellent (the limit at 2 is descriptive).

**Figure S2: ventilation score by room type** ([folder](FigureS2))
- Code: `FigureS2.ipynb`. Data: `dataset/`. Output: `FigureS2.pdf`.
- Box plots of the score, calculated as in A2.

## Figures S3 and S4: ventilation maps ([folder](https://github.com/Youi-Lab/Air-Sentinel-Data-and-Code/blob/main/FigureS3-FigureS4))

* Code: `FigureS3_S4.ipynb`. Data: `dataset/` (room locations and the INEGI 2023 municipal geometry). Outputs: `FigureS3.pdf` (classrooms) and `FigureS4.pdf` (other rooms).
* Maps of the San Luis Potosí metropolitan area (San Luis Potosí and Soledad de Graciano Sánchez). Each room is coloured by its score class and marker size is proportional to its score.
* Score and classes calculated as in A2.

**Reference**
Persily, A., & de Jonge, L. (2017). Carbon dioxide generation rates for building occupants. *Indoor Air, 27*(5), 868–879. https://doi.org/10.1111/ina.12383
