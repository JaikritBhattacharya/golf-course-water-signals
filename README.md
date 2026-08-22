# Evapotranspiration Across Climate and Land-Cover Contexts

An environmental time-series project comparing monthly evapotranspiration (ET) across golf-course, forest, urban, residential, and desert-adjacent sites in New York and Arizona.

## Research questions

1. How do observed ET levels and seasonal patterns differ across nearby land-cover types?
2. How does a New York golf course compare with an Arizona golf course?
3. Do monthly temperature and precipitation explain short-run departures from the decomposed ET trend and seasonal components?

## Analytical workflow

- Clean and standardize six ET time series
- Decompose monthly observations into trend, seasonal, and irregular components
- Aggregate daily NOAA temperature and precipitation records to monthly values
- Join climate observations to site-level decomposition results by location, year, and month
- Compare distributions and summary statistics across sites
- Examine correlations between climate variables and the irregular ET component

## Tools

The project uses R with `dplyr`, `ggplot2`, `lubridate`, and `forecast`.

## Reproducibility status

[`ESFinal Project.R`](ESFinal%20Project.R) contains the complete analysis logic, but the source ET and NOAA files are not included in this repository and the import paths point to the original local project folder. The code is therefore an archived analysis rather than a one-command reproducible package.

To reproduce the study, add the six ET files and two NOAA files documented in the import section, replace the local paths with repository-relative paths, and run the script from top to bottom.

## Interpretation limits

- The comparisons are observational and do not identify a causal effect of land cover or golf-course design.
- Classical decomposition assumes a stable seasonal pattern and can be sensitive to missing values and series length.
- Simple correlations with the irregular component do not control for lagged weather, irrigation, site management, or spatial dependence.

The project is best viewed as an exploratory time-series study and a foundation for a more formal panel or hierarchical model.
