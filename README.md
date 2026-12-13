# Air-Sentinel-Data-and-Code

# Air-Sentinel: Data and Code

Data and code for the ventilation analysis of school rooms in San Luis Potosí, Mexico.

## Contents (`A2/`)

| File | Description |
|---|---|
| `A2.ipynb` | Analysis notebook |
| `dataset/anonymized_schools_sample.csv` | Input data: room characteristics and air changes per hour (ACH) from five sensors |
| `per_room_ACH.csv` | ACH statistics, required ACH and score for each room |
| `table1_recomputed.csv` | Descriptive statistics for classrooms (N = 73) and other rooms (N = 33) |
| `score_categories.csv` | Number and percentage of rooms in each score class |

## How to run

Requires Python 3 with `numpy` and `pandas` (checked with numpy 2.5.3 and pandas 3.0.5).

1. Download or clone the repository.
2. Open `A2/A2.ipynb` in Jupyter Lab.
3. Run all cells. The three output CSV files are written to the `A2` folder.

## Main input variables

| Column | Description |
|---|---|
| `type` | 1 = classroom, 2 = other room |
| `ocupation` | Number of occupants |
| `volume (m3)` | Room volume |
| `sensor_1_ACH` to `sensor_5_ACH` | ACH measured by each sensor (h⁻¹) |

`SpaceMinACH` and `SpaceMaxACH` are not used. All ACH statistics are calculated from the sensor readings. Zero sensor readings are treated as non-physical and excluded.

## Method

Required ACH is obtained from a steady-state, well-mixed CO₂ mass balance:

`ACH_req = N · G / (V · ΔC)`

- `N`: number of occupants
- `G`: CO₂ generation rate, 0.231 L/min per person (converted to m³/h)
- `V`: room volume (m³)
- `ΔC`: 575 ppm as a volume fraction (1000 ppm indoors minus 425 ppm outdoors, assumed)

`G` corresponds to ages 6 to <11 years at 1.2 met, corrected to 22 °C and 80.8 kPa (altitude 1,864 m).

**Score** = minimum measured ACH in the room / `ACH_req`

| Score | Class |
|---|---|
| < 1 | Poor: required ACH not met |
| 1 to 2 | Acceptable |
| > 2 | Excellent |

The limit at 2 is descriptive and is not a validated health-based threshold.

## Reference

Persily, A., & de Jonge, L. (2017). Carbon dioxide generation rates for building occupants. *Indoor Air, 27*(5), 868–879. https://doi.org/10.1111/ina.12383
