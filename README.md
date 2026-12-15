# Diurnal complementarity of wind power in California and Wyoming

Xinhao Li · EN.530.637 Energy Meteorology · Fall 2026

Combining three California and three Wyoming wind plants reduced the standard deviation of hourly modeled capacity factor by **17.7%** relative to a perfectly correlated benchmark in 2019 (ERA5). The combined series varied less than Wyoming’s and more than California’s. The hourly relationship changed direction between winter and summer.

[Final analysis notebook](Final_Analysis.ipynb) · [Results](results/) · [Figures](figures/) · [Checklist](CHECKLIST.md)

## Research question

Do the two groups peak at different hours, and does combining their output smooth hourly fluctuations? I expected larger differences in peak timing to correspond to stronger smoothing. The seasonal comparisons test that expectation.

![Four seasonal profiles with peak hours marked for California and Wyoming](figures/01_diurnal.png)

## Daily timing and hourly output

The dots mark each group's peak in its mean 24-hour profile. The gap is the shorter distance between the two peaks around the clock. Correlations use paired hourly observations across each season. The last column removes each group's seasonal mean at the corresponding UTC hour.

| 2019 ERA5 | CA peak (UTC) | WY peak (UTC) | Gap | Hourly r | Residual r |
|---|---:|---:|---:|---:|---:|
| Winter (Dec, Jan, Feb) | 21:00 | 09:00 | 12 h | −0.148 | −0.147 |
| Spring (Mar–May) | 00:00 | 21:00 | 3 h | −0.036 | −0.039 |
| Summer (Jun–Aug) | 01:00 | 22:00 | 3 h | +0.162 | +0.113 |
| Fall (Sep–Nov) | 21:00 | 20:00 | 1 h | −0.103 | −0.106 |

Winter had the widest peak separation, yet spring had the largest seasonal reduction in standard deviation (20.6% versus 18.0% in winter). Removing the daily cycle barely changed the winter correlation. Peak timing alone explains little of the winter relationship.

[Hourly scatter plot](figures/02_hourly.png) · [Seasonal correlations](figures/03_seasonal_r.png) · [Peak times](results/seasonal_timing.csv) · [Hourly profiles in fractions](results/diurnal_CF.csv)

## How much did combining the groups help?

Across 8,760 ERA5 hours, the Pearson correlation was −0.103. The standard deviations of capacity factor were 6.48 percentage points for California, 30.03 for Wyoming and 15.03 for the combined series.

The benchmark holds the two group standard deviations fixed and assumes a correlation of +1. For equal weights, its standard deviation is B = (SD_CA + SD_WY) / 2. The reduction is 100 × (1 − SD_combined / B). All calculations use unrounded sample standard deviations. Even positive correlations below +1 can yield a reduction.

![Annual ERA5 standard deviations and benchmark](figures/04_variability.png)

## Model sensitivity

All three models use the same 8,731 hours here. HRRR lacked valid coverage for 29 hours. Each model has its own benchmark.

| Model | Hourly r | CA mean CF | WY mean CF | Combined SD (pp) | Benchmark (pp) | Reduction |
|---|---:|---:|---:|---:|---:|---:|
| ERA5 | −0.103 | 5.8% | 32.2% | 15.03 | 18.25 | 17.7% |
| MERRA-2 | −0.007 | 13.8% | 32.2% | 15.01 | 20.21 | 25.7% |
| HRRR | −0.232 | 35.5% | 37.3% | 17.85 | 28.79 | 38.0% |

HRRR had the largest percentage reduction and the highest combined standard deviation. Its benchmark was also higher. The range in California mean capacity factors shows why model choice matters. These estimates describe six plants in one year. Assessing grid reliability would also require demand and transmission data.

[Model comparison figure](figures/05_models.png) · [Annual and seasonal statistics](results/ERA5_variability.csv) · [Model statistics](results/model_comparison.csv)

## Data and methods

[PLUSWIND](https://wdh.energy.gov/project/pluswind) provides modeled hourly estimates. The analysis uses the density- and loss-adjusted capacity factors for ERA5, MERRA2 and HRRR. Capacity factor is hourly average power divided by rated power. Within each group the three plants receive equal weight. The combined series averages the two groups equally. This represents an equal-weight portfolio, independent of installed MW.

| California plant | EIA ID | Wyoming plant | EIA ID |
|---|---:|---|---:|
| Solano Wind | 7526 | Glenrock | 56841 |
| Alta Wind Energy Center I | 57282 | High Plains | 57040 |
| Dillon Wind | 56791 | Happy Jack Windpower Project | 56960 |

The notebook aligns the six records by GMT (UTC), checks duplicate hours and excludes incomplete pairs and capacity factors outside [0, 1]. All seasons use months within calendar year 2019.

[Plant coverage](results/coverage.csv) · [Hours excluded from the model comparison](results/excluded_hours.csv)

## Reproduce the results

1. Download the repository and keep the six original CSVs in the existing `2019 data/` folder. To obtain another copy, sign in to [Wind Data Hub](https://wdh.energy.gov/ds/pluswind/plant.c0) and select the 2019 western files with the six IDs above. Keep names such as `plant.c0.2019.western.7526.csv`.
2. In Google Colab, open `Final_Analysis.ipynb`, choose **Runtime → Run all** and select all six CSVs when prompted. Colab outputs are in the session's Files panel.
3. Alternatively, in a local Jupyter environment, run `python -m pip install -r requirements.txt` from the repository root, then open the final notebook there and run all cells. The tested Python version was 3.12.
4. Check the hour counts above. The notebook regenerates five PNGs in `figures/` and six CSVs in `results/`. Earlier notebooks document preliminary work.

## Sources

- [PLUSWIND dataset, DOI 10.21947/1903602](https://doi.org/10.21947/1903602)
- [Millstein et al. (2023), Scientific Data, 10, 883](https://doi.org/10.1038/s41597-023-02804-w)
- [Fertig et al. (2012), Environmental Research Letters, 7, 034017](https://doi.org/10.1088/1748-9326/7/3/034017)
