# Predicting registered unemployment in Estonia
Nikita Buksbaum, Kristian Kõivastik, Ats Piirsalu

## Data
Three CSV files:
- `unemployed.csv` - registered unemployed per month (end of month), by county, sex, age group, registration duration and benefit type (Jan 2003 - Oct 2024)
- `new_unemployed.csv` - newly registered unemployed per month (first day of month), by county, sex, age group and benefit type (Jan 2003 - Oct 2024)
- `reg. töötute trend_Full Data_data.csv` - registered unemployed per month (Jan 2024 - Oct 2026)

## Goal
Predict the monthly number of registered unemployed people in Estonia from past values and analyse benefit coverage.

## Motivation
Seeing and predicting unemployment trends can potentially help people prepare for harder times. It can be especially useful for university students to know how harsh finding a job might be when they graduate.

## How to repeat the analysis
- Clone the repository.
- For benefit analysis: Open `src/benefit_analysis.ipynb` and run all cells in order.
- For predicting the amount of registered unemployed: Open `src/project.ipynb` and run all cells in order.
