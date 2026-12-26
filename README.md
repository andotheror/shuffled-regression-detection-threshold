# The Threshold for Detection and Estimation in High-Dimensional Shuffled Regression

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-threshold-for-detection-and-estimation-in-high-dimensional-shuffled-regression.html) | [DOI](https://doi.org/10.5281/zenodo.25645781)

When can a linear relationship be detected if the correspondence between covariates and responses has been lost?

In shuffled linear regression with n Gaussian covariates in dimension d and noise variance σ², this paper determines the noise level at which the data can be distinguished from independent samples. For growing d with d log d at least of order log n and d ≤ n^(1-ε), the detection threshold is σ² ≍ log n/(d log d)², which closes a gap left open by earlier work. The same threshold governs estimation of the regression direction: below it the direction can be estimated consistently up to sign, and above it every estimator is asymptotically orthogonal to it. The test compares clipped histograms over a net of directions and is not computationally efficient, and the lower bound truncates the likelihood ratio and controls the spectrum of an Ornstein–Uhlenbeck operator on an interval.

Keywords: shuffled linear regression, broken sample problem, detection threshold, unlabeled data, all-or-nothing transition
