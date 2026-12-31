# Who Supervises This School?

Predicting and Profiling Israeli Educational Institutions. Data Mining course project, 2026.

**Team:** Yehudit Alemayo, Shirel Elmaleh

## The question

Can we predict the supervision stream of an Israeli school (State, State-Religious or Haredi) from its characteristics? And do schools form natural groups that match these streams?

## Data

Educational Institutions (Mosdot), Ministry of Education, [data.gov.il](https://data.gov.il/he/datasets/ministry_of_education/mosdot/5548fd63-5868-4053-ad81-98caddc5e232).
119,761 rows, 26 columns, years 2011-2015. The main experiments use the 22,610 school rows (4,921 schools).

## Main results

Two versions of the classifier are reported:

- **Structural:** school characteristics only, without the school name (Random Forest)
- **Extended:** the same characteristics and the name, after deleting words that state the stream (Gradient Boosting)

| Macro-F1 | Structural | Extended |
|---|---|---|
| Cross-validation (5 folds, grouped by school) | 0.814 ± 0.015 | 0.876 ± 0.013 |
| Final test, 984 held-out schools | 0.824 | 0.887 |
| Final test, Jewish-sector schools only | 0.796 | 0.873 |
| Train 2011-2014, test 2015, no shared schools (754 test schools) | 0.813 | 0.855 |

- State-Religious is the hardest stream (final test F1 0.654 and 0.764).
- Schools are never shared between train and test in any classification experiment. 99.2% of schools never changed their stream, so a shared school would give the answer away.
- Clustering of the 4,816 schools of 2015 gives three groups (k-means silhouette 0.427): veteran support-eligible schools, high schools, and other schools. They do not match the streams (ARI 0.02).

The final-test schools were never in a test set before, but they were part of the training data in earlier versions of the project, so the test is not fully independent.

## Folders

- `code/project.ipynb` - the whole project. Every step is a question, the code, and then the conclusion
- `data/mosdot.xlsx` - the dataset
- `figures/` - figures created by the notebook
- `outputs/` - result tables created by the notebook

## How to run

Extract the whole zip first. Python 3.10-3.14 is supported. In a terminal, inside the project folder:

```
python -m pip install -r requirements.txt
python -m notebook code/project.ipynb
```

Then choose Kernel → Restart & Run All. The full run took about 90 minutes on a 2-core machine.

## Use of GenAI

Code cells marked `### CODE BY CLAUDE (GenAI) ###`, the explanations and conclusions in the notebook, and this README were written or edited with Claude.
