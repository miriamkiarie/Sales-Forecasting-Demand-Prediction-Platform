# Sales forecasting: which method would you trust with 48 months of data?

I took four years of retail orders, added them up by month, hid the last 12 months, and asked four forecasting methods to predict them. Then I compared all four with the laziest forecast there is: "the same as this month last year".

**Short answer:** Prophet was the best of the four models. It makes smaller dollar errors than the lazy forecast, but on percentage error the lazy forecast still wins narrowly. The more complex models did not earn their place on a series this short.

## Results

Trained on 36 months (2014 to 2016), tested on 12 months (2017). Lower is better.

| Method | MAPE | RMSE | MAE |
|---|---:|---:|---:|
| Same month last year (baseline) | **24.5%** | $18,986 | $15,468 |
| Prophet | 25.6% | **$15,228** | **$12,680** |
| SARIMA | 28.9% | $16,677 | $13,853 |
| SARIMA + XGBoost on the leftovers | 30.1% | $17,133 | not shown |
| LightGBM | 35.0% | $29,794 | $21,689 |

MAPE is the average miss as a percentage of the month's sales. RMSE and MAE are the miss in dollars, and RMSE punishes big misses harder.

The model rows come from the saved notebook outputs. The baseline is not in the notebooks. I worked it out separately from the same monthly totals.

## What I learned

- **Prophet beats the baseline in dollars, not in percent.** Percentage error is harsh on small months, where a modest dollar miss looks huge. If the goal is planning cash or stock value, I would use Prophet. If someone only wants a quick percentage guide, last year's figure is hard to beat.
- **LightGBM learned nothing here.** Once the lag features were built, only 23 training rows were left for 18 features. The final model is a single tree with no splits, so it predicts the training average every month. That is a data size problem, and tuning would not fix it.
- **The hybrid made things worse.** XGBoost fitted the SARIMA leftovers almost perfectly in training (average miss of $61) and then added error on the test year. That is overfitting.

## Why these methods

| Choice | Reason |
|---|---|
| Monthly totals | Daily sales are too noisy and full of gaps. Monthly planning is a realistic use. |
| Split by time, never at random | A random split would let the model see the future. |
| SARIMA first | It is the standard method for a short series with a yearly pattern, and it is easy to explain. The order was picked by AIC on the training months only. |
| Prophet | It handles a changing trend, a yearly pattern and US holidays without much tuning. |
| LightGBM | A fair test of whether lag features add anything. With this little data they do not. |
| Hybrid | A check on whether SARIMA leaves a pattern behind that a tree model can use. It did not here. |

## What is in this repo

| File | What it does | State |
|---|---|---|
| `01_EDA_decomposition.ipynb` | Loads the orders, builds the monthly series, looks at trend and season | Run |
| `02_SARIMA.ipynb` | Picks, fits and tests SARIMA | Run |
| `03_prophet.ipynb` | Fits and tests Prophet | Run |
| `04_ML_forecasting.ipynb` | Lag features, LightGBM, comparison of three models | Run, except the cell that saves the model |
| `05_hybrid_model.ipynb` | SARIMA plus XGBoost on the leftovers | Run |
| `06_deep_learning_LSTM.ipynb` | PyTorch LSTM | Written, not run. No results claimed. |
| `07_dataset_switcher.ipynb`, `08_dataset_loader.ipynb` | Reuse the same steps on other datasets | Written, not run |
| `app.py` | Small Streamlit page: upload a CSV or Excel file and see its columns, missing values, summary statistics and a histogram | It explores data. It does not forecast. |

## Data

The Superstore sample dataset: 9,994 order lines from January 2014 to December 2017, with $2,297,201 in total sales. It is a well known practice dataset, not a real client's records. The file is not included here. The copy I used is on Kaggle as `vivek468/superstore-dataset-final`.

## Run it

```
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn prophet lightgbm xgboost joblib kagglehub jupyter streamlit openpyxl
```

Download the CSV and open the notebooks in order, 01 to 05. Some cells still point to the file on my own computer, so change those paths to wherever you saved it.

For the upload page:

```
streamlit run app.py
```

## Limits

- One series and one test year. A different year could change the order of the top three.
- The LightGBM test uses the real previous month as an input, which is an easier job than forecasting all 12 months ahead. It still came last.
- Total sales only. It says nothing about which product to restock.

## Next

- Put the baseline inside the notebooks, so every model has to beat it.
- Test over several start dates instead of one.
- Forecast by category, where there is more data to learn from.

I took the restocking question further in [retailpulse](https://github.com/miriamkiarie/retailpulse), which uses daily sales per item and decides how much to order.

## Author

Miriam Kiarie
