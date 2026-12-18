# Used Car Listings: Exploratory Data Analysis

## Dataset
- Source: Kaggle "Vehicle dataset" (CarDekho), file used: `Car details v3.csv`
- Author: Nehal Birla and 2 collaborators
- Licence: Kaggle lists "Database: Open Database, Contents: Database Contents" (see opendatacommons.org/licenses/dbcl/1-0/)
- Size: 8,128 rows originally, 6,926 rows after removing 1,202 duplicate rows

## What I did
- Loaded the data with pandas and checked column types and missing values
- Removed duplicates, converted mileage, engine and max_power to numbers, filled missing values with the median
- Summary statistics and value counts
- 6 charts: histogram, box plot, bar chart, scatter plot, correlation heatmap, count plot

## Key Insights
1. Diesel cars (3,755) have more listings than petrol cars (3,077).
2. About 90% of listings (6,218 of 6,926) are from individual sellers.
3. Manual cars (6,342) are far more common than automatic cars (584).
4. Max power has the strongest positive correlation with selling price (0.69).
5. Km driven has a weak negative correlation with selling price (-0.17). Correlation does not prove cause.

## Questions for Further Analysis
1. Does the price gap between automatic and manual cars remain after controlling for max power and year?
2. How much does the car brand (from the name column) affect selling price?
3. Some mileage and max_power values are 0 and may be missing data. Would correcting them change the results?

## Files
- `Car_Data_EDA.ipynb`: the full analysis notebook
