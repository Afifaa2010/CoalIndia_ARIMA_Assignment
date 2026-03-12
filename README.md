# Coal India ARIMA Forecast Assignment

## Subject: Artificial Intelligence & Data Science

This assignment performs time series analysis on the stock price of COALINDIA using ARIMA model.

## 1. Dataset Details

Stock Name: COALINDIA  
Source: Yahoo Finance / NSE Historical Data  
Type of Data: Daily closing stock price (Time Series)  
Period: Last 1 year  

Dataset file:
data/coalindia.csv


## 2. Data Preprocessing

Steps performed:

- Converted Date column into datetime format
- Checked missing values
- Handled missing values if present
- Set Date as index
- Plotted closing price trend

Graph saved in:
output/graph1.png

Observation:
Stock price shows fluctuations over time and is not stationary.


## 3. Stationarity Test (ADF Test)

ADF test applied to check stationarity.

Result:
- Data was non-stationary
- Differencing applied


## 4. ACF and PACF Analysis

ACF and PACF plots used to find ARIMA parameters.

Selected model:
ARIMA(1,1,1)

## 5. ARIMA Model Implementation

ARIMA model fitted using statsmodels.

Model summary generated.

Result:
Model fits the data reasonably well.


## 6. Forecasting Future Prices

Next 30 days closing prices predicted using ARIMA model.

Forecast graph saved in:
output/forecast.png

Observation:
Forecast shows small fluctuations with stable trend.


## 7. Observations & Findings

- Stock data is non-stationary
- Differencing required
- ARIMA works well for short-term forecasting
- Forecast should not be used for real investment
- Model accuracy depends on past data

## 8. AI Ethics & Responsible Usage Declaration

- Dataset is publicly available stock market data
- No personal or sensitive data used
- No plagiarism
- Work done for educational purpose
- Ethics declaration form attached

File:
ethics_declaration.pdf


## 9. Repository Structure

CoalIndia_ARIMA_Assignment

data → dataset  
code → arima.ipynb  
output → graphs  
README.md → report  
ethics_declaration.pdf → ethics form


## 10. Tools Used

Python  
Pandas  
Matplotlib  
Statsmodels  
GitHub# Coal India ARIMA Forecast Assignment
