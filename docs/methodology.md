# Methodology Notes — Credit Risk Analysis

## Why three models?

A single model gives you a prediction. Three models compared on a holdout set give you a defensible choice. In a credit-risk setting, the cost of a false positive (approving a bad loan) and a false negative (rejecting a good applicant) are asymmetric — the model comparison report lets you inspect AUC and lift to choose the model that best fits the institution's risk appetite, not just the one with the highest raw accuracy.

## Why Logistic Regression as a baseline?

Logistic Regression is interpretable — coefficients map directly to odds ratios, which a credit officer can explain to a regulator. If the ensemble models outperform it substantially, the gain is worth the interpretability trade-off. If not, the simpler model is the right choice.

## Categorical consolidation rationale

The German Credit dataset uses numeric codes for categorical variables. Several categories had very few observations, creating noise rather than signal. Consolidation reduces overfitting risk:

- **Payment Status** codes 0 and 1 both represent some form of payment problem — merged to "Some Problems".
- **Value Savings** codes 3 and 4 both represent meaningful savings — merged to "£100–£1000+".
- **Purpose** codes 3–6 all relate to home or durable goods — merged to "Home Related"; codes 8–10 and 0 are miscellaneous — merged to "Other".

## 60/20/20 split

The 60/20/20 split with a fixed random seed (10) ensures reproducibility. All three models used default Alteryx settings, so the holdout set provides a clean, unbiased estimate of out-of-sample performance.

## Boosted Model settings

4,000 trees with a shrinkage rate of 0.002 is a conservative, slow-learning configuration. This reduces variance at the cost of computation time but typically generalises better on datasets of this size. 5-fold cross-validation on the estimation set was used to find the optimal number of trees.
