# Forecasting traffic congestion one hour ahead in Riyadh, Jeddah and Dammam

A machine learning project for Challenge 15: developing the smart-roads system and linking it to a unified traffic management center.

## Problem
People travel to university and work every day through congestion that changes quickly: in the training data, Riyadh's average index rises from about 25 at 3 PM to about 43 at 5 PM. The challenge lists weak use of data and smart analytics (15.3) and the lack of a unified center (15.4), so the operator reacts to congestion after it happens.

**Question:** what will the congestion index `TrafficIndexLive` be in the city **one hour from now**? The predicted column is `target`: the index shifted one hour ahead (regression).

**User and decision:** the operator of the traffic management center. The forecast helps decide **which city to monitor or support in the field during the next hour**.

## Data
- **Source:** [JTRayes/saudi-traffic-weather-analysis](https://github.com/JTRayes/saudi-traffic-weather-analysis), version `7aa24e3`, files `traffic_dataset.xlsx` and `weather_dataset.xlsx`.
- Hourly readings for 2023 (16,100 rows in each file). Riyadh starts on 1 January, Jeddah and Dammam on 7 July, and all end on 15 December.
- **Note:** this is a student project repository with no declared license, and its README does not state the original source of the measurements.

| Found | Count | Treatment |
|---|---|---|
| Duplicate rows | 12 traffic, 14 weather | Dropped |
| Missing traffic readings | 42 rows | Not filled in the target; rows dropped |
| Dates stored in 1950 | 22 | Restored to 29 March 2023 after checking that they match the Riyadh gap exactly |
| Weather dates in 1983 | 24 | Dropped, real time unknown |
| Index negative or 2000 | 3 | Set to missing |
| Travel time = 0 | 403 | Set to missing |
| Impossible temperature (such as 290 and -34) | 28 | Set to missing |

Missing inputs are filled with the training median only, inside the Pipeline.

## Method
1. **Features:** the index now, one hour ago and two hours ago; the target hour yesterday and last week; jam measurements; weather; city, hour and day. All are known at prediction time.
2. **Split by time before training:** training to 30 September (10,068 rows), validation in October (2,229), test 1 November to 15 December (3,192).
3. **Models:** Ridge, decision tree and random forest, 13 settings. Selected by lowest MAE on **validation**, then retrained on training plus validation and evaluated on the test data.

**Why MAE?** This is regression, and MAE is in the units of the index, so it is easy to understand. RMSE is added because it highlights large errors.

## Results
Best setting of each model, all from the course (Lectures 4 and 6):

| Model | Train MAE | Validation MAE | Gap | Validation RMSE |
|---|---|---|---|---|
| **Random forest (leaf=2, max_features=0.3)** | 0.866 | **1.820** | 0.954 | **3.131** |
| Decision tree (depth 8) | 2.386 | 2.646 | 0.260 | 4.286 |
| Ridge (alpha=10) | 2.658 | 2.707 | 0.050 | 4.004 |
| Baseline: same hour last week | | 2.900 | | 6.209 |

- **Why the forest, although it cannot be read?** Its validation MAE is about 33% lower than Ridge, so the complexity earned its place. Ridge and the tree beat the last-week baseline in MAE only slightly.
- **Sign of partial memorizing:** the forest's validation error is more than twice its training error, yet it remained the best on unseen data.
- **Top columns:** JamsLength (0.240), TrafficIndexLive (0.221), same_hour_last_week (0.140). This is correlation, not causation.
- **Validation residuals:** the mean is 0.07, but the largest hourly mean is 3.79 at 4 PM: the model under-predicts the start of the peak, so a column describing it may be missing.

On the test data:

| | MAE | RMSE | R² |
|---|---|---|---|
| Training mean | 13.676 | 17.566 | -0.007 |
| Current value | 5.092 | 7.738 | 0.805 |
| Same hour last week | 5.190 | 8.741 | 0.751 |
| **Model** | **2.684** | **4.426** | **0.936** |

The model reduced MAE by **47.3%** compared with the strongest baseline.

For alerts above an index of 40, the model caught **349 of 397 hours (recall 87.9%)** with 46 false alarms out of 395 alerts (precision 88.4%). The current value caught 297 with 100 false alarms. (40 is an illustrative threshold we chose, not an official one.)

## Where does the model fail?
- **It under-predicts severe congestion:** above 40, MAE is 5.67 and the mean bias is -3.79. It missed 48 of 397 hours.
- **Jeddah is the hardest city:** MAE 3.43, versus 2.53 for Riyadh and 2.10 for Dammam.
- **It does not foresee sudden jumps:** in Jeddah on 15 November at 1 PM it predicted 14.9 and the real value was 69. There is no incident or event data to explain this.
- **It is not the best at every hour:** at 8 AM and 6 PM the current value had a lower error.
- **Error rose from 1.82 on validation to 2.68 on test,** so performance may change over time.
- The selected setting is at the edge of the grid (smallest leaf tried), so a better one may exist. We did not extend the grid after seeing the test result.

## Limits and who owns the decision
- **The decision stays with a human.** The model shows a forecast to the operator; it does not change signals or dispatch teams. The operator should compare it with cameras and reports.
- The index is at **city** level, so it does not identify a road or an intersection.
- The data covers less than one full year, with under six months for Jeddah and Dammam, and the test period includes neither Ramadan nor summer.
- The results are correlations, not causes, and do not prove that using the model would reduce congestion.
- Real use needs an official data source, a field trial and continuous monitoring.

## Model card
| Part | Content |
|---|---|
| What it does | Forecasts a city's congestion index one hour ahead |
| What it is not used for | Automatic signal control, judging a specific road, or other cities |
| What it learned from | January to October 2023 readings; the weakest group is Jeddah (MAE 3.43) |
| Decision threshold | 40, illustrative; to be agreed with operators based on the cost of misses and false alarms |
| What it was not tested on | Ramadan, summer, and anything after 15 December 2023 |
| Owner and review | To be assigned by the center before use; monitor the error monthly and retrain if it rises (drift) |

## How to run
Python 3.12 is required. From the project folder:

```powershell
python -m venv .venv
```
```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```
```powershell
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace traffic_forecast.ipynb
```

**Getting the data:** no manual download is needed. The notebook reads it directly from the declared source (internet required), or from a local copy in `data/` if present. The data is not uploaded here because its source has no declared license. Both ways were tested on Windows and gave the same result. It was also run in Google Colab without errors, with the same test results.

## Files
- `traffic_forecast.ipynb`: the full notebook with its outputs.
- `requirements.txt`: the libraries and their versions.
