# London-Weather

Objective:
To develop and iteratively improve a Linear Regression model that predicts precipitation using various weather attributes, while exploring the impact of:
Data transformations (scaling, normalization, standardization)
Feature selection (based on Pearson correlation)
Outlier detection and removal (using Z-scores)

Methodology:
Baseline model:
Trained a Linear Regression model on the original dataset.
Recorded baseline R² performance for comparison.
Data transformation:
Tested multiple transformation techniques to standardize the feature space.
Feature selection:
Used pairwise Pearson correlation to remove highly correlated predictors that degraded model performance.
Outlier detection:
Identified and removed outlier instances based on multi-feature Z-scores.
Iterative improvement:
Compared R² performance after each operation on consistent test data.
Continued using modified datasets sequentially to reflect the cumulative impact of preprocessing.

Results:
Reported R² scores after each phase of modification.
Final model achieved improved predictive accuracy compared to the baseline.

Files Included:
project_notebook.ipynb: Complete Python code and modeling workflow.
report.pdf: Summary of transformation, feature selection, and outlier detection experiments with corresponding results.
london_weather.csv: Dataset used for training and testing (if publicly distributable).

Tools & Libraries:
Python 3.x
NumPy
Pandas
scikit-learn

Learning Outcomes:
This project demonstrates an understanding of:
Data preparation in predictive modeling pipelines
Effects of transformations and correlations on linear regression performance
Practical implementation of reproducible ML experiments with controlled randomness
