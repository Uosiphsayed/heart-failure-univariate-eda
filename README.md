# Heart failure — univariate analysis

A systematic profile of the UCI heart-failure dataset: 918 patients, 12 clinical variables, every column examined on its own before anything is modelled.

Originally published on Kaggle: **https://www.kaggle.com/code/jookks101/heart-failure-univariate-analysis**

![Age distribution](images/plot_01.png)

## What the notebook does

For each of the five numeric columns — Age, RestingBP, Cholesterol, MaxHR, Oldpeak — it prints the full descriptive set (count, mean, standard deviation, quartiles, min, max), then plots a labelled histogram and a box plot for outlier detection.

For each of the seven categorical columns — Sex, ChestPainType, FastingBS, RestingECG, ExerciseAngina, ST_Slope and the target HeartDisease — it prints the value counts and plots the distribution.

Two quality checks run alongside: zero counts on RestingBP and Cholesterol, and missing-value counts. Those two checks turn out to be the most useful part of the analysis.

## What the profile shows

**Cholesterol is missing on 172 rows (18.7%), encoded as 0.** A cholesterol of 0 is not a measurement. The column's minimum is 0 and its mean is pulled down by those rows: the naive mean is 198.8 and the naive median 223, against a median of 237 across the 746 rows that actually have a value. Any model or average that uses this column as-is inherits that distortion.

**RestingBP has the same problem once** — a single row at 0 mm Hg — which is small enough to drop rather than impute.

**The dataset is 55.3% positive.** 508 of 918 patients carry the heart-disease label, so accuracy is a misleading metric here and a baseline that predicts "disease" for everyone already scores 55%.

Pulling the target column into the same view shows where the signal sits:

| Variable | Heart disease rate |
| --- | --- |
| Exercise angina = yes | 85.2% |
| Exercise angina = no | 35.1% |
| ST slope = flat | 82.8% |
| ST slope = up | 19.7% |
| Chest pain = asymptomatic | 79.0% |
| Chest pain = atypical angina | 13.9% |
| Male | 63.2% |
| Female | 25.9% |

Patients with the disease average 55.9 years against 50.6, and a maximum heart rate of 127.7 against 148.2 — the two numeric columns separate the classes on their own.

![Cholesterol distribution](images/plot_05.png)

![Chest pain type](images/plot_13.png)

## Files

```
notebook/heart_failure_univariate_analysis.ipynb   the notebook, executed top to bottom
data/heart.csv                                     the 918-row dataset (UCI, via Kaggle)
images/                                            the 19 plots exported from the run
```

## Notes

- The notebook was written and published on Kaggle against `fedesoriano/heart-failure-prediction`. The copy here is the same source, with the input path pointed at `../data/heart.csv` and the Kaggle-specific `kagglehub` boilerplate removed, so it runs locally with pandas and matplotlib alone.
- The dataset is the well-known UCI Cleveland-derived heart dataset (918 rows, 11 features plus the label).
