# Decision Trees (CART) — Wine Type Classification

A CART decision-tree classifier in **R** for the same red-vs-white wine problem, built with cross-validated pruning — then deliberately compared against logistic regression on the **accuracy vs interpretability** trade-off.

> Part of my data-analysis portfolio. Applied Informatics student targeting a **Business Analyst** role — this project shows model tuning (cross-validation), interpretable decision rules, and choosing a method based on the business objective, not just the metric.

## The Question

Can an interpretable tree match a black-box classifier — and when should a business prefer readable rules over raw accuracy?

## Dataset

- **Source:** [Wine Quality — UCI](https://archive.ics.uci.edu/dataset/186/wine+quality) (Cortez et al.).
- `winequality-red.csv` + `winequality-white.csv` (~6,500 samples; `;`-separated). 11 physicochemical features; target = wine type.

## Approach

**Stack:** R · `rpart` + `rpart.plot` · `caret` (cross-validation) · `caTools` · `ROCR`

1. Merge + label, 70/30 stratified split.
2. **Tune the complexity parameter (cp)** via 7-fold cross-validation to avoid both overfitting and an over-simplified tree.
3. Fit the pruned tree; visualise the decision rules.
4. Evaluate on test set: confusion matrix, accuracy, sensitivity, specificity, ROC/AUC.
5. **Compare** to the logistic regression model on the same data.

## Key Findings

- The tree splits first on **total sulfur dioxide / chlorides** — chemically sensible, and immediately readable as a rule a non-technical stakeholder can follow.
- Accuracy is **similar to, but slightly below**, logistic regression (~99.5%) — the expected price of interpretability.
- **The real insight is the trade-off:** for maximum predictive accuracy → logistic regression; for explaining the decision to a board in plain rules → CART. Method choice follows the objective.

**Why this matters:** a good analyst doesn't always pick the highest-accuracy model — they match the model to who has to *act* on it.

## Related

The logistic-regression counterpart: [logistic-regression-wine-quality](https://github.com/XEchosen/logistic-regression-wine-quality).

## Files

| File | Description |
|------|-------------|
| `decision-trees-wine-quality.Rmd` | Full analysis + model comparison |
| `winequality-red.csv`, `winequality-white.csv` | Datasets (read from repo root) |

## Reproduce

```r
# install.packages(c("rpart","rpart.plot","caret","caTools","ROCR","rmarkdown"))
rmarkdown::render("decision-trees-wine-quality.Rmd")
```

## Author

**Christoforos Evangelopoulos** — Applied Informatics, University of Macedonia (Thessaloniki). Aspiring Business Analyst · R · SQL · Data Analysis.
