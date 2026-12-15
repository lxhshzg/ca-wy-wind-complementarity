# Reproduction checklist

Run [Final_Analysis.ipynb](Final_Analysis.ipynb) with the six original files in `2019 data/`. See the [README](README.md) for setup.

- [x] Match six plant records on the 2019 UTC clock.
- [x] Verify 8,760 complete ERA5 hours and 8,731 shared model hours.
- [x] Calculate seasonal peaks, circular peak gaps and correlations before and after removing the daily profiles.
- [x] Compare equal-weight standard deviations with a perfectly correlated benchmark.
- [x] Compare ERA5, MERRA-2 and HRRR on identical hours.
- [x] Export five figures and six tables.

## Possible extensions

Test additional years, weight the plants by rated capacity and compare modeled estimates with metered generation.
