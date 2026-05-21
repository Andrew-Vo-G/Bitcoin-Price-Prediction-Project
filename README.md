# Bitcoin Price Prediction Project

## Introduction
This project uses historical Bitcoin price data to build and compare two prediction models: ARIMA and LSTM. The goal is to evaluate the performance of each model on a real dataset and compare them using quantitative metrics such as MAE, RMSE, and MAPE.

## Main Content
- Preprocessing Bitcoin historical price data
- Time series analysis and stationarity testing using ADF
- Selecting ARIMA parameters and training the model
- Building an LSTM model based on normalized price data
- Comparing ARIMA and LSTM forecast results
- Displaying forecast results and evaluating performance

## Data Used
The main dataset is currently available in the following folders:
- `Bitcoin_Historical_Data_Reversed.csv`
- `Bitcoin_Historical Data3.csv`
- `bitcoin_ticker.csv`
- `bitcoin_USD_close_data-2017-02-09_2018-02-09.csv`
- `bitcoin_USD_close_data-2017-02-16_2018-02-16.csv`

In the notebook, the main data is The file used is `Bitcoin_Historical_Data_Reversed.csv`.

## System Requirements
- Python 3.8+ (or equivalent)
- Recommended virtual environment

## Libraries to Install
Main libraries:
- pandas
- numpy
- matplotlib
- statsmodels
- scikit-learn
- keras or tensorflow

Example installation using pip:
```bash
pip install pandas numpy matplotlib statsmodels scikit-learn keras tensorflow```

## How to Run
1. Activate the virtual environment if available:

- Windows PowerShell:

```powershell

.\.venv\Scripts\Activate.ps1

```
- Windows CMD:

```cmd

.\.venv\Scripts\activate.bat

```
2. Open the notebook `BTC Prediction - LSTM - ARIMA.ipynb` using Jupyter or VS Code.

3. Run the cells in the notebook sequentially.

## Notebook Description
The `BTC Prediction - LSTM - ARIMA.ipynb` notebook includes the following sections:
1. Importing libraries and reading data
2. Data preprocessing (removing NaN, converting numbers, normalizing formats)
3. ADF testing to determine the required difference level
4. Plotting ACF/PACF graphs to determine the `p` and `q` parameters
5. Grid search ARIMA and selecting the best model according to AIC
6. Training the ARIMA model and forecasting the next 7 days
7. Building and training the LSTM model on price data
8. Forecasting using LSTM and comparing with actual prices
9. Calculating performance indicators: MAE, RMSE, MAPE

## Performance Evaluation Indicators
The notebook has calculated and compared the following indicators for both models:
- `MAE` (Mean Absolute Error)
- `RMSE` (Root Mean Squared Error)
- `MAPE` (Mean Absolute Percentage Error)

## Note
- The data in the notebook is being truncated for the last 7 days for forecasting and out-of-sample testing.

- The current LSTM model uses a simple structure with 1 LSTM layer and 1 output node.

- Consider adjusting hyperparameters and preprocessing formulas for better optimization when applied to real-world data.

## Suggestions for Extension
- Experiment with other ARIMA models such as SARIMA or Prophet
- Increase the LSTM network size, add dropouts, or change the number of time steps
- Use additional data (volume, open/high/low price) to improve accuracy
- Perform cross-validation for the time series

## Contact
- If further extension or refinement is needed, you can continue to modify the notebook or add Python scripts to automate the training and evaluation process.