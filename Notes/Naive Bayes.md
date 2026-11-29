---
created: 2026-11-26
tags:
  - machine-learning
---
# Naive Bayes

Two naive assumptions about the data:
- All the features within a class are conditionally independent.
- Each of those features have a gausian distribution

Even though these assumptions are usually not true, this is still often useful.

Can be updated while the classifier runs!

Good when we have many features, and not a lot of data.

Very fast!!

##### Conditionally Independent
$$
p(x|y) = \prod_{j=1}^{d} p(x_{j}|y)
$$
$x$: A $d$-dimensional datapoint

##### Gaussian Distribution
$$
\begin{align}
\mu_{jy} &= \frac{1}{n_{y}}\sum_{i=1}^{\mu_{y}}x_{ij} \\
\sigma^{2} &= \frac{1}{n_{y}}\sum_{i=1}^{\mu_{y}}(x_{ij} - \mu_{ij})^{2} \\

\end{align}
$$

#### Bayes Rule
We use [[Bayes Theorem]] to get the classes from datapoints
$$
p(y|x) = \frac{p(x|y)p(y)}{p(x)}
$$

$p(y|x)$: Posterior
$p(x|y)$: Likelihood
$p(y)$: Prior
$p(x)$: Evidence