# Predicting HPV vaccine acceptance among parents in Bangladesh

*A Bayesian model tested on unseen parents and unseen divisions.*

Group 1, CSE445 Machine Learning, North South University, December 2026. **[Read the report (PDF)](report/report.pdf)**

We predict whether a parent in Bangladesh will vaccinate a daughter against HPV, from the answers of 2,147 parents in a nationwide convenience survey (Hawlader et al., PLOS ONE 2024). Our main model is a **Bayesian softmax regression** fitted with NUTS in PyMC. We compare it with eight classical models, on parents the models never saw and on a whole division they never saw.

**Start here:** [`notebooks/05_final_project.ipynb`](notebooks/05_final_project.ipynb) runs the whole project from the raw file: cleaning, EDA, the split, ten models, comparison, explanations, and five questions answered with the Bayesian model.

## The task

| Class | Meaning | Parents | Share |
|---|---|---|---|
| **Will vaccinate** | The parent will give the daughter the vaccine | 1,509 | 70.3% |
| **Only if free** | Only if the government gives it for free | 354 | 16.5% |
| **Undecided or no** | Not sure, or no | 284 | 13.2% |

A model that always says "Will vaccinate" is right 70.3% of the time. This is our **baseline**, and every score below stands next to it.

The authors of the study fitted their model on all parents and reported how well it fits the same parents. We test every model twice:

| Test | How | What it answers |
|---|---|---|
| 80/20 split | Train on 1,717 parents, test on 430 | Does the model work on new parents from the same places? |
| Leave one division out | Train on seven divisions, test on the eighth, eight times | Does the model work in a place it has never seen? |

## Results

Main features (92, without the five barrier statements). All scores in %. The baseline is 70.5 on the 430 test parents and 70.3 on all parents.

| Model | Member | 80/20 accuracy | 80/20 macro F1 | 80/20 ROC AUC | New division accuracy | New division macro F1 |
|---|---|---|---|---|---|---|
| **Bayesian, with division shift** | Sajid | **84.0** | **73.7** | 90.9 | **71.3** | 41.7 |
| Support vector machine | Avishek | 82.1 | 72.6 | 88.9 | 66.3 | 43.0 |
| k-nearest neighbours | Uday | 80.0 | 69.0 | 88.4 | 64.0 | 38.2 |
| Gradient boosting | Punno | 81.6 | 68.9 | 89.2 | 65.7 | 42.9 |
| AdaBoost | Sajid | 80.2 | 67.6 | 86.0 | 66.9 | 40.0 |
| Decision tree | Rio | 77.0 | 66.7 | 84.4 | 59.7 | 33.0 |
| Random forest | Rio | 80.9 | 66.6 | **91.8** | 68.6 | 31.7 |
| Logistic regression | Sajid | 80.0 | 66.2 | 89.5 | 69.5 | 46.2 |
| Bayesian, flat | Sajid | 79.8 | 65.0 | 90.1 | 69.6 | 43.9 |
| Naive Bayes | Uday | 54.2 | 51.2 | 82.8 | 52.0 | **48.4** |

What we found:

1. **Unseen parents.** The Bayesian division model is best (84.0 accuracy, 73.7 macro F1). It knows the parent's division, which the others do not. Without it, the support vector machine is best (82.1, 72.6).
2. **Unseen divisions.** Every model loses accuracy. With the main features only the division model beats the baseline (71.3 against 70.3), and it finds only 7.1% of the "Only if free" parents there. With the barrier statements added, it reaches 75.5 accuracy and 53.7 macro F1, the best of all models.
3. **Answers with a range.** With the same answers, moving a parent from Khulna to Dhaka lowers the chance of "Will vaccinate" by 12.6 points (89% interval 5.8 to 19.5). The effect of having heard of HPV, +1.3 points (-3.8 to +6.2), cannot be told from zero.
4. **Healthy sampling.** All 36 Bayesian fits: 0 divergences, r_hat below 1.01, at least 702 effective draws.

The full tables (precision, the share of each class right, every division) are in [`results/05_all_models.csv`](results/05_all_models.csv) and in the final notebook.

## The Bayesian model in short

For each parent the model computes a score for "Only if free" and for "Undecided or no" ("Will vaccinate" is fixed at 0) and turns the three scores into probabilities with the softmax. Every weight has a Normal(0, sigma) prior, and the data chooses sigma, the job that C does in logistic regression. The division version adds a shift for each division, Normal(0, tau), and the data chooses tau too. NUTS draws 4,000 believable sets of weights; a prediction is the average over the draws, and the spread over the draws says how sure the model is. For a division the model never saw, each draw gives it a fresh shift from Normal(0, tau).

## Repository

```
README.md                    this file
requirements.txt             the Python packages
data/
  raw/                       the files from the paper: s003.csv, the paper, the questionnaire
  hpv_clean.csv              the one clean file (2,147 rows)
  split.csv                  the one split (1,717 train, 430 test)
docs/
  dataset_guide.md           what is in the data, what we found, the rules for the models
notebooks/
  01_clean.ipynb             how we made the clean file, with the reason for every decision
  02_eda.ipynb               EDA of all 97 features
  03_split.ipynb             how we made the split
  04_models_<name>.ipynb     each member's classical models
  04_bayesian_sajid.ipynb    the Bayesian model, both versions
  05_final_project.ipynb     the whole project in one notebook
results/
  04_*.csv                   the result file of each model notebook
  05_all_models.csv          all ten models, both tests, both feature sets
checks/                      16 checks of the clean file against the raw file
report/report.pdf            the report
```

## How to run

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter lab notebooks/05_final_project.ipynb
```

The final notebook takes about 3 hours on an 8-core laptop, most of it the Bayesian sampling. The member notebooks take a few minutes each, except `04_bayesian_sajid.ipynb`.

We ran everything with Python 3.12, scikit-learn 1.9.1, PyMC 6.4.0 and ArviZ 1.3.0. Gradient boosting was first trained in Google Colab with an older scikit-learn, and gives slightly different numbers there (81.4 accuracy and 68.5 macro F1 instead of 81.6 and 68.9). All other result rows match exactly.

## Team

| Member | Models |
|---|---|
| Sumayer Khan Sajid (Sajid) | Logistic regression, AdaBoost, the Bayesian model; the final notebook |
| S M Safiul Mahbub (Rio) | Decision tree, random forest |
| Golam Mohiuddin Chowdhury (Punno) | Gradient boosting |
| Imrul Kayes Uday (Uday) | k-nearest neighbours, naive Bayes |
| Avishek Mallick (Avishek) | Support vector machine |

## Limits

- We did not give the division to the classical models; with it, some of them may also improve.
- The survey reached parents who were easy to reach, and each division had its own interviewers. Part of a division shift can be an interviewer effect.
- Parents said what they would do. We do not know whether they vaccinated.
- Every effect is "linked to", not "causes". A survey taken once cannot show a cause.

## Source of the data

Hawlader MDH et al. (2024). Acceptance of Human Papillomavirus (HPV) vaccine among the parents of eligible daughters (9-15 years) in Bangladesh: A nationwide study using Health Belief Model. PLOS ONE 19(11): e0310779. https://doi.org/10.1371/journal.pone.0310779

The paper and its data files are published under the Creative Commons Attribution License (CC BY 4.0). The files in `data/raw/` are the authors' work. We did not collect this data.
