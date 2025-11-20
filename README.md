# bayesian_ab_test


This project implements a Bayesian approach to A/B testing. Unlike frequentist methods that rely on p-values to reject a null hypothesis, Bayesian inference allows us to directly calculate the probability that one variation performs better than another given the observed data.

This analysis uses the Beta-Binomial conjugate model. We model the conversion rate as a Beta distribution, which is updated from a Prior (initial belief) to a Posterior (updated belief) as we observe successes (conversions) and failures (non-conversions).

## 1. Data Generation

The first step involves simulating traffic for two variations: Control (Group A) and Treatment (Group B). We define "true" underlying conversion rates to verify if the model can correctly identify the winner.

## 2. Bayesian Analysis & Visualization

In this stage, we aggregate the raw data and apply the Beta distribution. We use an "uninformative prior" $\text{Beta}(1,1)$ , representing a uniform belief that the conversion rate could be anything from 0% to 100% before seeing data.The posterior distribution is calculated analytically:

$$\text{Beta}(\alpha_{prior} + \text{successes}, \beta_{prior} + \text{failures})$$

We then visualize the Posterior Distributions. If the distributions perform cleanly, we will see the Treatment (B) shifted to the right of the Control (A).

## 3. Calculating Probability of Uplift

A distinct advantage of the Bayesian method is the ability to answer the business question: "How likely is it that B is actually better than A?"

We calculate this using Monte Carlo simulation: sampling randomly from both posterior distributions and calculating the percentage of times the sample from B is greater than the sample from A.

## Interpretation of Results

The Plot: The visualization shows the probability density function (PDF) for both variations. The separation between the red (Control) and blue (Treatment) curves visually indicates the confidence in the difference. The narrower the curve, the more data we have and the more certain we are about the true conversion rate.

Probability B > A: This metric provides a direct confidence score. For example, a result of 98% implies a very high likelihood that the changes in the Treatment group had a positive effect. Unlike a p-value, this percentage is intuitive for stakeholders to understand.

## In depth Analysis

To deepen the analysis, we need to move beyond simply asking "Who won?" (binary probability) and answer "How much did we win by?" and "What is the risk of being wrong?"

Here are the advanced Bayesian concepts implemented to provide a robust business analysis:

Posterior Difference Distribution (The Uplift): Instead of looking at the rates of A and B in isolation, we analyze the distribution of $B - A$. This gives us the most probable range of the effect size.

Highest Density Interval (HDI): This is the Bayesian equivalent of a Confidence Interval. It tells us, for example, "We are 95% sure the true improvement lies between 1.5% and 3.0%."

Expected Loss (Risk): This quantifies the cost of a mistake. If the model says B is better, but it's wrong, how many conversions do we lose?

Region of Practical Equivalence (ROPE): Sometimes a result is statistically significant but not practically significant (e.g., a 0.001% increase). ROPE defines a "zone of indifference" where the effect is too small to matter.

### The 95% HDI (Highest Density Interval)

Unlike frequentist confidence intervals, the HDI has a very intuitive interpretation. If the interval is $[0.01, 0.03]$, it means there is a 95% probability that the true increase in conversion rate is between 1% and 3%. If this entire interval is above zero, we have a very strong signal.

### ROPE (Region of Practical Equivalence)

The grey shaded area in the plot represents the "ROPE." If the majority of the purple distribution falls inside this grey area, it means that even if B is technically better, the difference is likely too small to justify the engineering effort of switching. If the distribution is far to the right of the grey area, the win is impactful.

### Expected Loss

This is the "Risk" metric. It answers: * "If I am wrong and I switch to B, how much conversion rate am I dragging down on average?"*

Low Loss: We can proceed safely.
High Loss: Even if probability is high, the downside risk might be too severe (e.g., B is usually better, but when it fails, it crashes the site).
