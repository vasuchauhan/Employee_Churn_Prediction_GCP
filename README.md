# Employee Churn Prediction Using Google Cloud

Predicts which employees are likely to leave, using scikit-learn for the model, BigQuery for storage and Looker Studio for the dashboard.

## Results

Measured on 3,598 held-out employees, 597 of whom left (gradient boosting, threshold 0.5):

| Metric | Model | 95% interval | Predicting "stays" for everyone |
|---|---|---|---|
| **Precision** (of those flagged, how many left) | **0.972** | 0.957 – 0.984 | undefined |
| **Recall** (of those who left, how many were flagged) | **0.921** | 0.898 – 0.941 | 0 |
| F1 | 0.946 | 0.931 – 0.957 | 0 |
| Average precision | 0.964 | 0.951 – 0.973 | 0.166 |
| Balanced accuracy | 0.958 | 0.946 – 0.968 | 0.5 |
| Accuracy | 0.982 | 0.978 – 0.986 | 0.834 |

**Class balance:** 16.6% of employees left (1,991 of 11,991 after cleaning). Doing nothing already scores 83% accuracy, so read precision and recall first. Class weighting was tested and did not help the tree models.

**What is associated with leaving:** satisfaction, years at the company, number of projects, last evaluation and monthly hours. The pattern is not a straight line. Churn is high with 2 projects, low with 3 to 4, and 100% with 7. It rises up to year 5 and falls afterwards. These are associations, not causes.

## Correction to earlier results

An earlier version of this README reported 93% accuracy. That number was not valid:

- **It came from the pilot list, which has no real outcomes.** `Quit_the_Company` is a placeholder 0 for all 100 pilot employees. The model flagged 7 of them, and 93% was the share it did not flag.
- **The real hold-out score at the time (99.0% accuracy, 96.7% recall) was inflated.** About 3,000 of the 15,004 rows are repeated records, so 28% of the test rows also appeared in the training data. On the rows the model had not seen, recall was 91.4%.

The notebook now removes repeated and incomplete rows before splitting.

## Limitations

- **The pilot predictions are a demonstration only.** 48 of the 100 pilot employees have values outside the range the model was trained on, and salaries and accident rates differ sharply from the training data. Nothing can be validated until real outcomes exist.
- **The table is a snapshot with no dates.** The test shows how well the model separates leavers from stayers in the same snapshot, not how far ahead it can predict.
- **The data looks artificially clean.** Expect lower scores on real HR records.
- **The dashboard and its screenshot show the earlier model's output.** They have not been refreshed. Its text also says that longer tenure and more projects make people more likely to stay, and that work accidents have little effect. The data does not support that: churn peaks at year 5 and at 7 projects, and is 6% among employees with an accident against 19% for the rest.

## Running it

Open the [notebook in Colab](https://colab.research.google.com/github/vasuchauhan/Employee_Churn_Prediction_GCP/blob/main/employee_churn_analysis.ipynb), or run it locally:

```bash
pip install -r requirements.txt
jupyter notebook employee_churn_analysis.ipynb
```

It reads the CSVs in this repository by default. With `USE_BIGQUERY = True` (Colab only) it reads from BigQuery and **replaces** the `pilot_predictions` and `feature_table` tables behind the dashboard.

The first version used PyCaret. It was replaced with scikit-learn because PyCaret 3.3.2 does not run on Python 3.12 or later, which current Colab runtimes use.

## Files

| File | Contents |
|---|---|
| `employee_churn_analysis.ipynb` | Cleaning, model comparison, evaluation and pilot scoring |
| `tbl_hr_data.csv` | 15,004 employee rows with outcomes |
| `tbl_new_employees.csv` | 100 pilot employees, no known outcomes |
| `dashboard_screenshot.png` | Looker Studio dashboard (earlier model) |

[Looker Studio dashboard](https://lookerstudio.google.com/reporting/f2562a68-16b7-46e7-8111-bf82b7554b59)
