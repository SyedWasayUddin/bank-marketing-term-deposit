# Bank Marketing Term Deposit Prediction

This project predicts whether a customer will subscribe to a term deposit, using account details and past campaign history. A bank's outbound marketing team could use the scores to prioritize calls.

![Held-out results: random forest confusion matrix](images/confusion_matrix.png)

## What's in this repository

| File | Purpose |
| --- | --- |
| `Bank_Marketing.ipynb` | The full project: data inspection, EDA, baseline, pipeline, model comparison, test evaluation and error analysis |
| `Bank_Marketing_Presentation.pptx` | Seven-slide, five-minute presentation with speaker notes |
| `requirements.txt` | Package versions used to reproduce the results |
| `images/` | Charts from the notebook, used in this README |

## Run the notebook

**Google Colab:** open `Bank_Marketing.ipynb` and select **Runtime → Run all**. The notebook downloads the dataset from UCI automatically.

**Locally** (Python 3.12), from the project folder:

```bash
python -m pip install -r requirements.txt
jupyter notebook Bank_Marketing.ipynb
```

For an offline run, extract `bank.csv` from `bank.zip` inside the official dataset archive and place it beside the notebook.

## Data and method

The `bank.csv` sample contains 4,521 records from historical phone campaigns at a Portuguese bank. The label `y` records whether the customer subscribed (`yes` or `no`), and 11.5% of training records did. Features are limited to information available before the current campaign's calls, so fields such as call duration are excluded. About 82% of records have no previous campaign outcome. In the training rows, every one of them has `pdays = -1` (not contacted in an earlier campaign), so the pipeline keeps them as their own `Unavailable` category. [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) · [Moro, Laureano and Cortez (2011)](https://hdl.handle.net/1822/14838)

The notebook splits the data first (stratified 80/20, `random_state=42`) so exploration and model choice use training rows only. It compares logistic regression and a random forest with a majority-class baseline using five-fold stratified cross-validation on the training set. Imputation, scaling, and one-hot encoding are fitted inside each training fold.

![Exploratory charts: label balance and subscription rate by previous campaign outcome](images/eda_overview.png)

Subscription rates also differ by customer type: students (26.2%), retired customers (23.1%) and customers aged 60 and over (31.6%) subscribed most often, against 11.5% overall. Those groups are small (n=65 and n=133 in the training rows), so these are hints, not firm rules.

![Subscription rate by job and by age group](images/eda_job_age.png)

## Results

| Model | Mean validation accuracy | Mean validation F1 for subscriptions |
| --- | ---: | ---: |
| Majority baseline | 88.5% | 0.0% |
| Logistic regression | 68.7% | 28.6% |
| Random forest | 82.2% | **34.1%** |

![Model comparison on five validation folds](images/model_comparison.png)

The random forest was selected because it had the highest mean validation F1. The gap over logistic regression is modest compared with fold-to-fold variation, so the choice rests on that rule, set before looking at the test set. On 905 held-out records, the forest achieved **82.1% accuracy, 30.9% precision, 45.2% recall, and 36.7% F1**. It caught 47 of 104 subscribers, missed 57, and flagged 105 customers who did not subscribe.

The notebook includes exploratory charts, a confusion matrix, and an analysis of how errors varied with previous campaign outcomes. Most missed subscribers had no recorded previous campaign outcome, and the highest-scoring false alarms all had a previous campaign success. The random split measures performance on similar historical records. A later campaign would be needed to assess how well the model generalizes over time.
