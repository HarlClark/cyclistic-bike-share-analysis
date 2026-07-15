# Data Folder

## Dataset Notice

The original and cleaned Cyclistic datasets are **not included** in this repository because they exceed GitHub's recommended file size limits.

## Original Dataset

Download the original Cyclistic (Divvy) trip data from:

https://divvy-tripdata.s3.amazonaws.com/index.html

## Reproducing the Dataset

1. Download the required monthly CSV files.
2. Place all CSV files in a local `data/` folder.
3. Run the `data_cleaning.py` script included in this repository.
4. The script will:
   - Merge the 12 monthly datasets
   - Clean and preprocess the data
   - Create additional features (ride duration, day of week, month, hour, weekend indicator)
   - Export a consolidated dataset for Tableau analysis

## Note

This repository contains the code, Tableau dashboards, and case study report needed to reproduce the analysis without storing the large dataset in GitHub.
