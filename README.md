# Golf Courses, Climate, and Water-Use Signals

I wanted to know whether evapotranspiration (ET) could tell me something about water demand on golf courses. I compared six sites across New York and Arizona, then joined monthly ET to NOAA temperature and precipitation. I used nearby forest, urban, residential, and desert-adjacent sites for comparison.

The [R script](ESFinal%20Project.R) separates each ET series into trend, seasonal, and irregular components. It then looks for an association between weather and the irregular component. ET measures water moving from land and vegetation into the atmosphere. Rainfall, vegetation, and stored soil water also affect it, so these comparisons cannot establish how much water a course used for irrigation.

## Reproduce the analysis

Install `dplyr`, `forecast`, `ggplot2`, and `lubridate`. The original input CSVs are needed to reproduce the results. Put them in `data/` or set `ET_DATA_DIR` to their folder, then run:

```sh
Rscript 'ESFinal Project.R'
```

The filenames are listed in the script’s ET and weather import sections.
