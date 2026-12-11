# What Makes a Kickstarter Campaign Succeed? Pre-Launch Risk Model

MGSC 661 final project (McGill MMA) · team project

## Question

Which factors a creator controls **before launch** (funding goal, duration, reward tiers, media) predict whether a Kickstarter campaign succeeds, and how should creators plan their campaigns?

## Approach

- **Part A: Data and main model.** Cleaned the campaign data, created a shared train/test split (training n = 12,004), and fitted a logistic regression with a goal × duration interaction.
- **Part B: Model comparison.** Compared a majority-class baseline, two nested logistic models and a random forest. Tested the interaction with a likelihood-ratio test, and chose failure thresholds on out-of-fold predictions before scoring the test set.
- **Part C: Interpretation.** Odds ratios, predicted probabilities and figures for five hypotheses.
- **Part D: Diagnostics and prototype.** VIF, calibration, influence and robustness checks, plus a browser-based pre-launch checker.

## Key findings

- Each doubling of the funding goal cuts the odds of success by 38% (OR 0.62). Each extra 10 days cuts them by 15% (OR 0.85).
- A previous successful campaign roughly triples the odds (OR 3.14). Each extra reward tier raises them by 10%. Images and video are not significant.
- The goal × duration interaction is significant in the main model (p = 0.004), but it is fragile: removing extreme goals raises p to 0.43.
- Test ROC AUC: 0.814 for the interaction logistic model vs 0.817 for the random forest. We kept the logistic model because it is interpretable. It is also well calibrated (Hosmer–Lemeshow p = 0.42).
- The riskiest 20% of test campaigns contain 55% of all failures (2.7× lift over random).

## Prototype

`Part D/prototype/pre_launch_checker.html` (inside `Part_D.zip`) estimates a campaign's success probability and risk tier, and shows how much halving the goal, shortening the campaign or adding reward tiers would help.

## Limitations

These are predictive associations, not causal effects. The data appears to include only campaigns with ≥ 10 backers, so absolute probabilities are likely optimistic. The relative effects and the risk ranking are more reliable.

## Repository structure

- `Part A/`: cleaning notebook, train/test data, model specification, odds-ratio table
- `Part_B_Model_Comparison.ipynb`: model comparison and evaluation
- `Part C/`: visualization notebook, figures, interpretation notes
- `Part_D.zip`: diagnostics notebook, figures, prototype
