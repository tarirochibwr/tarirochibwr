# Daily electricity demand forecast

Forecasts Germany's electricity consumption one day ahead (2017 test year) and summarises the days the forecast missed most.

- **Data:** Open Power System Data, daily GWh, 2006 to 2017 (copy at github.com/jenfly/opsd)
- **Tools:** Python, Pandas, NumPy, Matplotlib, Gemini API
- **Method:** linear regression on yesterday, last week, weekday and month, compared with a "same as last week" baseline

## Run it
Open `demand_forecast.ipynb` in Google Colab, add a `GEMINI_API_KEY` secret and run all cells.

## Results
Baseline (last week): average error 54.1 GWh (4.0%)
Linear regression  : average error 30.3 GWh (2.3%)

## Limits
No weather or holiday data, so holidays are likely to be missed. The AI summary suggests causes and does not prove them.
