---
created: 2026-11-26
tags:
  - machine-learning
---
# Parametric vs Non-parametric Models
Both have hyperparameters.

### Parametric Models
We have an assumption of the model with defines what parameters are tuned by the learning process.

- [[K-means Algorithm]] (means are parameters)
- [[Gaussian Mixture Model Clustering]]
- [[Perceptron]]
- [[Multi-layer Perceptron]] (many parameters)
- [[Logistic Regression]]
- [[Linear Regression]]
- *Polynomial* [[Kernel Perceptron]]
- *Polynomial* [[Best Seperation (SVM)]]
- [[Naive Bayes]]

### Non-parametric Models
We only decide hyperparameters.

- [[Classification Trees]] (can be parametric if you limit the depth of branches)
- [[Classification Forrest]] (same as trees)
- *RBF* [[Kernel Perceptron]] (infinite dimensions -> cant collapse to weights)
- *RBF* [[Best Seperation (SVM)]]
- [[Gausian Process]]
- [[DBSCAN]]
