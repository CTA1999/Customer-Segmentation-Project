## Overview

This project simulates and evaluates the impact of a marketing campaign using retail transaction data. The analysis applies A/B testing concepts, customer-level treatment assignment, lift measurement, and statistical hypothesis testing to estimate campaign effectiveness.

The project was designed to explore how marketing analytics teams measure incremental customer behavior changes after a campaign intervention.

## Dataset

The dataset used in this project is the Online Retail II dataset from the UCI Machine Learning Repository.

Download link:
https://archive.ics.uci.edu/ml/datasets/Online+Retail+II

## Campaign Simulation

A synthetic campaign effect was applied only to treatment-group customers during the post-campaign period.

The treatment effect was simulated using a randomized uplift multiplier:

np.random.normal(1.15, 0.02)

This introduced realistic variation in customer response behavior.

## Statistical Testing

A two-sample Welch’s t-test was used to compare treatment and control group performance:

from scipy.stats import ttest_ind

The analysis evaluated whether observed differences were statistically significant.
