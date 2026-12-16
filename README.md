# Data for Auburn University's Winter Capped Honey Bee Brood Monitoring Program

**Authors:** Ben DeMoras, Ashtyn Gluck, Stephanie Rogers, Geoff Williams

This repository is used to host and process raw data for Auburn University's [Winter Capped Honey Bee Brood Monitoring Program](https://aub.ie/winterbrood). It is set up as a Quarto manuscript, and the root directory will eventually house my manuscript written in markdown.

Data processing occurs in `notebooks/import-excel.qmd` . Running the script imports the raw Excel data housed in `/notebooks/data`, converts brood area percentages into decimal numbers of deep langstroth frames, then outputs the data as `csv` files for further analysis.
