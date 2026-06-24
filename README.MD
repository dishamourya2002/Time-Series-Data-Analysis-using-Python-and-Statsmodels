# Task 10 - Time Series Data Analysis

## Objective
Perform Time Series Analysis on Stock Market Data using Python and Statsmodels.

## Tools Used
- Python
- Pandas
- Matplotlib
- Statsmodels
- yFinance
- Google Colab

## Dataset
Apple Inc. (AAPL) Stock Market Data

## Analysis Performed

### 1. Data Collection
Downloaded stock market data using yFinance.

### 2. Time Series Visualization
Visualized stock closing prices over time.

### 3. Moving Average Analysis
Calculated and plotted the 30-Day Moving Average to identify trends.

### 4. Stationarity Check
Performed Augmented Dickey-Fuller (ADF) Test.

Results:
- ADF Statistic: -0.7084
- p-value: 0.8446

Conclusion:
The time series is Non-Stationary because p-value > 0.05.

### 5. Seasonal Decomposition
Separated the series into:
- Trend
- Seasonal Component
- Residual Component

### 6. Forecasting Plot
Created a forecasting plot using Moving Average.

## Deliverables
- Task10_TimeSeriesAnalysis.ipynb
- Forecasting_Plot.png
- Seasonal_Decomposition.png
- README.md
- Task10_Report.pdf

## Outcome
Learned Time Series Analysis concepts including trend analysis, moving averages, seasonality detection, and stationarity testing.