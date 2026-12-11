# Political Geographies in R

Materials for a hands-on workshop I designed and taught at the Empirical Reasoning Center in April 2026. Participants turn county election returns into maps of how America's political geography shifted across the 2016, 2020 and 2024 presidential elections.

Workshop page with a step-by-step walkthrough: https://nouraangulo.github.io/workshop.html

## Files

| File | What it is |
|---|---|
| `Political Geographies (ERC).Rmd` | The workshop notebook, in the order we work through it |
| `countypres.csv` | County Democratic and Republican votes for 2016 and 2020 (used for the main map) |
| `fulldata.csv` | The same, with 2024 added (used in the "your turn" exercise) |
| `rawdata.csv` | The raw county returns the two files above were cleaned from |

## Running it

Open the `.Rmd` in RStudio with this folder as the working directory, install the packages, and run the chunks in order:

```r
install.packages(c("tidyverse", "tigris", "sf"))
```

County and state boundaries are downloaded from the US Census Bureau by `tigris` the first time you run it, so you need an internet connection.

## Data

County presidential election returns from the [MIT Election Data + Science Lab](https://electionlab.mit.edu/data). Boundary files from the US Census Bureau via `tigris`.
