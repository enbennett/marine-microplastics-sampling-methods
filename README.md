# Are Sampling Methods Causing Us to Underestimate Microplastics?

I developed this project independently for my DS7040 data storytelling final at the University of Missouri in 2024. I chose the NOAA dataset, framed the question, explored the records in R, and designed the poster around what I found.

I wanted to know how the equipment used to collect marine microplastics might shape the concentrations we see in a public database. I used an export of 18,487 records from the [NOAA NCEI Global Marine Microplastics Data Collection](https://www.ncei.noaa.gov/products/microplastics) to compare sampling methods, map where they were used, and look more closely at a study in Tampa Bay.

## Poster

[![Original poster showing sampling-method distributions, a map of sampling locations by mesh group, a Tampa Bay comparison, and counts by mesh group](assets/poster-preview.jpg)](assets/marine-microplastics-poster.pdf)

[Open the original poster PDF](assets/marine-microplastics-poster.pdf)

### Reading the results

Coarse-mesh nets accounted for most records in the poster's sample-count chart. The concentration comparisons are exploratory because collection methods vary alongside study, location, depth, and processing protocol.

After preprocessing, the notebook's main analysis uses 12,412 records measured in pieces per cubic meter. The 5,800 timed survey records have blank values in the export's `Measurement` column and drop out during missing-value cleanup. The 275 dry-sediment records are kept separately. A third of the main records (3,901) report zero pieces per cubic meter. Zero can't go on a log axis, so the log-scale plots leave them out, and the notebook counts them by sampling method.

The original Tampa Bay panel labels the plankton tow “Small” and the Van Dorn samples “Unfiltered.” The study used a 330 µm plankton net and filtered the discrete Van Dorn samples in the lab. Read the panel as a comparison of two collection and processing protocols. [McEachern et al. (2019)](https://doi.org/10.1016/j.marpolbul.2019.07.068)

## Run the notebook

[The R notebook](marine-microplastics.ipynb) preserves the exploratory analysis and includes draft plots. I assembled the final poster separately in Canva.

1. Open the notebook in Jupyter with the [IRkernel](https://irkernel.github.io/installation/). Install the R packages once in your R environment:

   ```r
   install.packages(c("lubridate", "dplyr", "ggplot2", "gridExtra", "treemap", "maps"))
   ```

2. Place `Marine_Microplastic.csv` beside the notebook. For a fresh export, use NOAA's CSV export instructions. The notebook expects the 2024 export's column names, and a current export may have a different schema or record count. [NOAA download instructions](https://www.ncei.noaa.gov/products/microplastics/help)
3. Run the cells from the top. The exploratory Google basemap cells are optional. To enable them, install `ggmap` and set `GOOGLE_MAPS_API_KEY` in your local R environment before starting Jupyter.
