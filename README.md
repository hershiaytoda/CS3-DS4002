# Studying Predictors on Housing Prices 

This repository consists of relevant materials and instructions necessary to complete a case study on analyzing the predictors of mortgage rate, housing listings, and unemployment rates on Housing Prices in Charlottesville using Time-Series data. This case study was created during the DS4002 course of Fall 2026.

## Hook Document
Provided here is the [Hook Document](Hook%20document%20CS3.pdf) in order to gain an overview of the context behind this project. The overall significance and relation to the reader is outlined here. 


## Rubric
Provided here is the [Rubric](Rubric%20CS3.pdf). This will provide you with a guidance of what to do for this project. This rubric outlines the necessary deliverables and values you should aim to achieve in order to answer the research question. 


## Data 
The data is all from FRED (Federal Reserve Bank of St. Louis). FRED provided us with our response variable of housing price index as well as the predictors of US Mortgage Rate, Unemployment Rate in Charlottesville, and the Active Listing Count in Charlottesville. These variable all span a different time frame and were measured in a different forms. However, this was addressed and balanced in our cleaned csv file. The data file contains a combined data csv as well as a cleaned csv. 

[1] U.S. Federal Housing Finance Agency, "All-Transactions House Price Index for Charlottesville, VA (MSA)," FRED, series ATNHPIUS16820Q. [Online]. Available: https://fred.stlouisfed.org/series/ATNHPIUS16820Q. [Accessed: Oct. 19, 2026].

[2] Freddie Mac, "30-Year Fixed Rate Mortgage Average in the United States," FRED, series MORTGAGE30US. [Online]. Available: https://fred.stlouisfed.org/series/MORTGAGE30US. [Accessed: Oct. 19, 2026].

[3] U.S. Bureau of Labor Statistics, "Unemployment Rate in Charlottesville City, VA," FRED, series VACHAR0URN. [Online]. Available: https://fred.stlouisfed.org/series/VACHAR0URN. [Accessed: Oct. 19, 2026].

[4] Realtor.com, "Housing Inventory: Active Listing Count in Charlottesville, VA (CBSA)," FRED, series ACTLISCOU16820. [Online]. Available: https://fred.stlouisfed.org/series/ACTLISCOU16820. [Accessed: Oct. 19, 2026].

[5] Federal Reserve Bank of St. Louis, "Legal Notices, Information and Disclaimers," FRED. [Online]. Available: https://fred.stlouisfed.org/legal/. [Accessed: Oct. 16, 2026, in the original MI2 documentation].


## Expected Outputs

Save these to an `OUTPUT/` folder:

- Time-series plot of the four year-over-year variables
- Table of lag correlations (0–4 quarters)
- Coefficient table for each model (estimates, 95% confidence intervals, p-values)
- Actual vs. fitted plot for each model
- Robustness comparison table

Also write a one-page PDF summary of your findings and save it to `RESULTS/`.

## Checkpoints

Use these to confirm your setup before interpreting results.

| Check | Long-run model | Recent model |
|---|---|---|
| Sample | 1991 Q2 – 2026 Q2 (140 quarters) | 2018 Q3 – 2026 Q2 (31 quarters) |
| R² / adjusted R² | 0.133 / 0.121 | 0.692 / 0.658 |

Small differences in the last decimal are fine. If your sample size differs,
check that you lagged the predictors before dropping missing rows.
