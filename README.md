# Predicting registered unemployment in Estonia
Nikita Buksbaum, Kristian Kõivastik, Ats Piirsalu

## Data
Two CSV files (Estonian unemployment benefit coverage, Jan 2003 - Oct 2024):
- `unemployed.csv` - registered unemployed per month (end of month), by county, sex, age group, registration duration and benefit type
- `new_unemployed.csv` - newly registered unemployed per month (first day of month), by county, sex, age group and benefit type

## Goal
Predict the monthly number of registered unemployed people in Estonia from past values.

## Motivation
Seeing and predicting unemployment trends can potentially help people prepare for harder times. It can be especially useful for university students to know how harsh finding a job might be when they graduate.

## Requirements
Python with: `pandas`, `numpy`, `scikit-learn`, `matplotlib`

## How to repeat the analysis
- Clone the repository and install the requirements.
- (Currently) Open `IDS2026_HW10.ipynb` and run all cells in order.
The notebook does the following:
   1. **Data preparation** - converts dates, sorts by date
   2. **Split** - first 90% of months for training, last 10% for testing (by time, not random).
   3. **Baseline** - predicts this month = previous month.
   4. **Models** - linear, ridge and lasso regression using last month's and last year's value.
   5. **Evaluation** - mean absolute error (MAE) on the test period.
