# pipeline-that-predicts-next-year-high-cost-m
end-to-end pipeline that predicts next-year high-cost members from this year's claims, and test it on synthetic data since none is attached.
igh_cost_claimants.py predicts which members will be in the top 1% of cost next year, using this year's medical claims, pharmacy claims and enrollment. It runs end to end on built-in synthetic data.

How it works

Timing: it uses 12 months of claims, then allows a 3-month runout gap, then predicts the following 12 months. Only claims paid by the prediction date count as inputs.
Validation: it trains on one year and tests on the next.
Models: logistic regression and gradient boosting, compared against simply ranking members by last year's cost.
Outputs: accuracy among the top 1% flagged, calibration overall and by age and sex, the strongest predictors, and a ranked member list in hcc_scores.csv.

Test run (synthetic data)

Model	AUROC (ranking accuracy, 1.0 is perfect)	Flagged top 1% who became high-cost
Last year's cost	0.871	31%
Logistic regression	0.907	43%
Gradient boosting	0.887	42%
