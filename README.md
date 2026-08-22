# Golf-Course Water Sustainability Through Alternative Data

An environmental time-series case study that triangulates site-level evapotranspiration (ET), NOAA climate observations, land-cover comparisons, and cross-region benchmarks to investigate seasonal water-demand signals around golf courses.

The project treats ET as **alternative data**: a useful but incomplete proxy for water transferred from land and vegetation to the atmosphere. It does not equate ET with metered irrigation withdrawals or claim to measure operational water efficiency directly.

## Decision question

Can fragmented environmental observations be combined into a defensible early signal of when and where golf-course landscapes may face elevated water demand?

That framing is relevant to sustainability research, resource planning, and operational benchmarking—but the current study remains exploratory.

## Triangulation design

| Evidence source | Signal contributed | Important limitation |
|---|---|---|
| Site-level ET time series | Seasonal atmospheric water-loss patterns | Does not isolate irrigation from rainfall, soil storage, or vegetation response |
| NOAA temperature | Climatic demand context | Station observations may not represent exact site microclimates |
| NOAA precipitation | Natural water-supply context | Monthly aggregation can hide timing and intensity |
| Forest, urban, residential, and desert-adjacent sites | Comparison groups for interpreting golf-course ET | Sites differ in vegetation, soil, management, and measurement conditions |
| New York and Arizona golf courses | Cross-climate stress test | Two regions are insufficient for broad generalization |

The value comes from agreement—or disagreement—across these signals, rather than from treating any single source as ground truth.

## Research questions

1. How do observed ET levels and seasonal patterns differ across nearby land-cover types?
2. How does a New York golf course compare with an Arizona golf course?
3. Do monthly temperature and precipitation explain short-run departures from decomposed ET trend and seasonal components?
4. Which conclusions remain stable across climate context and comparison group?

## Analytical workflow

- Clean and standardize six ET time series
- Decompose monthly observations into trend, seasonal, and irregular components
- Aggregate daily NOAA temperature and precipitation records to monthly values
- Join climate observations to site-level decomposition results by location, year, and month
- Compare distributions and summary statistics across golf-course and non-golf benchmarks
- Examine correlations between climate variables and the irregular ET component
- Separate direct measurements from proxy-based interpretation

## Quantitative skills demonstrated

- Multi-source data integration
- Temporal aggregation and time-series decomposition
- Alternative-data and proxy evaluation
- Benchmark and comparison-group construction
- Distributional analysis and correlation
- Provenance-aware interpretation
- Explicit separation of exploratory, causal, and operational claims

## Tools

The project uses R with `dplyr`, `ggplot2`, `lubridate`, and `forecast`.

## Reproducibility status

[`ESFinal Project.R`](ESFinal%20Project.R) contains the complete analysis logic, but the source ET and NOAA files are not included in this repository and the import paths point to the original local project folder. The code is therefore an archived analysis rather than a one-command reproducible package.

To reproduce the study, add the six ET files and two NOAA files documented in the import section, replace the local paths with repository-relative paths, and run the script from top to bottom.

## Interpretation limits

- ET is a proxy for landscape water demand and atmospheric water loss, not direct irrigation consumption.
- The comparisons are observational and do not identify a causal effect of land cover, golf-course design, or management.
- Classical decomposition assumes a stable seasonal pattern and can be sensitive to missing values and series length.
- Simple correlations with the irregular component do not control for lagged weather, irrigation, site management, soil conditions, or spatial dependence.
- The site sample is too small to support general claims about golf-course sustainability.

The project is best viewed as an alternative-data case study and a foundation for a future panel or hierarchical model incorporating irrigation records, satellite vegetation indices, drought indicators, soil moisture, and water-price data.
