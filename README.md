# Golf Courses, Climate, and Water-Use Signals

I wanted to know whether evapotranspiration data could tell us something useful about golf-course water demand without pretending it was the same thing as measured irrigation.

I compared six sites across New York and Arizona: golf courses, forest, urban, residential, and desert-adjacent land. I then joined the ET series to monthly NOAA temperature and precipitation.

## Why I think this is an alternative-data project

No source answers the question by itself.

- ET shows water moving from land and vegetation into the atmosphere.
- Temperature gives context for atmospheric demand.
- Precipitation gives context for natural water supply.
- Nearby land-cover types act as comparison groups.
- New York and Arizona show how the pattern changes across very different climates.

The useful part is seeing where those signals agree and where they do not.

## Questions I asked

1. How do ET levels and seasonal patterns differ across land-cover types?
2. How do the New York and Arizona golf-course sites compare?
3. Are temperature and precipitation related to short-run movement outside the ET trend and seasonal pattern?

## What the R script does

- Cleans and standardizes six monthly ET series
- Splits each series into trend, seasonal, and irregular components
- Aggregates daily NOAA weather data to monthly values
- Joins weather and ET by location, year, and month
- Compares sites with plots, distributions, and summary statistics
- Tests simple correlations with the irregular ET component

The analysis is in [`ESFinal Project.R`](ESFinal%20Project.R).

## What the data cannot tell me

ET is not a meter reading for irrigation. It also reflects rainfall, vegetation, soil conditions, and stored water. The site sample is small, and the comparisons are observational, so I cannot claim that golf-course design or management caused the differences.

The correlation work is exploratory. It does not account for lagged weather, irrigation schedules, site management, soil, or spatial dependence.

## Reproducing the analysis

The original ET and NOAA files are not included, and the script still contains paths from the original project folder. To rerun it, add the six ET files and two NOAA files listed in the import section, replace those paths with repository-relative ones, and run the script from top to bottom.

A stronger next version would add irrigation records, satellite vegetation data, drought measures, soil moisture, and more sites.
