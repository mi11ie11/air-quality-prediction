# Does Today's Weather Help Forecast Tomorrow's Ozone? Evidence from Dallas, Texas

ECO 4354/6354 Forecasting, Final Project
Authors: Manuel Hernando Nova Fuentes and Minglei Li

This repository contains the report, the presentation, and everything needed to reproduce every table and figure in the report.

## Folder structure

```
Dallas_Ozone_Final_Project/
├── README.md                          this file
├── 1_Report/
│   ├── Dallas_Ozone_Report.docx       final report (Word)
│   ├── Dallas_Ozone_Report.html       final report (web version)
│   ├── Dallas_Ozone_Report.qmd        Quarto source of the report
│   └── img/                           figures and Table 1, written by the analysis (Step 11)
│       ├── ozone_timeseries.png       Figure 1
│       ├── acf_pacf.png               Figure 2
│       ├── var_irf.png                Figure 3
│       ├── fan_chart.png              Figure 4
│       └── table1_test_accuracy.csv   Table 1
├── 2_Code/
│   ├── Dallas_Ozone_Analysis.qmd      main document: runs the whole analysis
│   ├── Dallas_Ozone_Analysis.html     rendered output with all code, tables and figures
│   └── data/                          EPA zip files (not included; created and filled automatically)
└── 3_Presentation/
    └── Dallas_Ozone_Presentation.pptx presentation slides
```

## Requirements

- R (tested with R 4.5.1) and Quarto (tested with the version bundled with RStudio).
- R packages (tested versions in brackets): `data.table` (1.18.6), `ggplot2` (4.0.3), `tseries` (0.10-63), `ranger` (0.18.0), `vars` (1.6-1).

```r
install.packages(c("data.table", "ggplot2", "tseries", "ranger", "vars"))
```

## How to reproduce the results

There is one main document, and it runs everything in order.

1. Install the packages above.
2. Render the analysis:
   ```
   cd 2_Code
   quarto render Dallas_Ozone_Analysis.qmd
   ```
   The document runs Steps 0 to 11 in order: setup, data, exploration (training data only), forecast engine, model selection (validation period only), final test (test period, used once), stability, intervals and exceedance probabilities, pairwise tests, and finally Step 11, which writes the four report figures and Table 1 to `1_Report/img/`. A full run takes about 10 to 15 minutes on a laptop.
3. Optionally, rebuild the report from the new figures:
   ```
   cd 1_Report
   quarto render Dallas_Ozone_Report.qmd --to docx
   ```

## Data

- Source: U.S. EPA Air Quality System (AQS), pre-generated daily summary files, https://aqs.epa.gov/aqsweb/airdata/download_files.html#Daily
- Files used: ozone (`daily_44201_<year>.zip`), PM2.5 (`daily_88101_<year>.zip`), temperature (`daily_TEMP_<year>.zip`), relative humidity and dew point (`daily_RH_DP_<year>.zip`), and pressure (`daily_PRESS_<year>.zip`), for 2015 to 2026.
- Download dates of the files used in the report: ozone 7 October 2026; temperature, relative humidity and dew point, and pressure 17 October 2026; PM2.5 1 November 2026. The EPA revises these files, so a new download may give slightly different numbers.
- The raw files are about 650 MB and are not included in the repository. The analysis looks for them in `2_Code/data/`, `data/` (at the top of this folder), `~/Desktop/air-quality-prediction/data` or `~/Downloads/Data`. If it finds none, it creates `2_Code/data/` and downloads the files from the EPA automatically.
- Only monitors in the city of Dallas (Dallas County, Texas) are kept. The sample runs from 1 March 2016 to 20 February 2025, because the humidity and dew point records end on that date.

## Design (no look-ahead)

- Training period: March 2016 to December 2020, used for exploration and identification.
- Validation period: January 2021 to December 2022, used only to choose the model.
- Test period: January 2023 to February 2025, used once for the final comparison.
- All forecasts use an expanding window that is re-estimated every 30 days with only the data available on the forecast day.

## Use of generative AI

Claude (Anthropic) was used to assist with writing and debugging the R code and with drafting and editing the text. All results were checked by the authors, who take full responsibility for the content.
