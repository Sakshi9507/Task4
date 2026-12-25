# PageLeaf Churn Baseline

Run `churn_baseline.ipynb` with `subscription-churn-sample.csv` in the same folder.

## What the results show
- Churn rate is 30.6% (245 of 800), so the classes are imbalanced.
- Churn is highest on Basic (37%), then Standard (29%) and Premium (18%).
- Churned customers had been away longer on average (11.4 vs 6.7 days since last login).
- Accuracy: 73.8% for logistic regression vs 69.4% for the baseline, a small gain.
- The baseline finds no churners (recall 0). The model finds 23 of 49 (recall 46.9%), with precision 59% (16 false alarms).

**Next steps:** try `class_weight="balanced"` or a lower threshold to raise recall (choose it with cross-validation on the training rows), and compare with a tree-based model.
