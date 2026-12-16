# Data for Auburn University's Winter Capped Honey Bee Brood Monitoring Program

This repository is used to host and process raw data for Auburn University's [Winter Capped Honey Bee Brood Monitoring Program](https://aub.ie/winterbrood). It is set up as a Quarto manuscript, and the root directory will eventually house my manuscript written in markdown.

Data processing occurs in `notebooks/import-excel.qmd` . Running the script imports the raw Excel data housed in `/notebooks/data`, converts brood area percentages into decimal numbers of deep langstroth frames, then outputs the data as `csv` files for further analysis.

## Analysis using R version 4.6.0

Required packages:

| Package     | Version | Purpose                                                           |
| ----------- | ------- | ----------------------------------------------------------------- |
| `tidyverse` | 2.0.0   | Clean data manipulation and graphing                              |
| `readxl`    | 1.5.0   | Directly import `.xlsx` files into R                              |
| `janitor`   | 2.2.1   | Helps convert Excel dates encoded as serial numbers to Date class |
| `snakecase` | 0.11.1  | Makes syntactically valid and consistent dataframe column names   |


