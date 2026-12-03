---
created: 2026-11-30
tags:
  - statistical-signal-processing
slides:
  - "[[Lecture Material/Semester 7/ssp/Lektion 10 slides.pdf]]"
---

# Frequency Domain System Identification


## Classical Methods
##### 1) Frequency Sweep
We sweep a sine wave across the spectrum and record the response. This needs to be slow to ensure that all transients have died out for each frequency.

##### 2) Measure Impulse Response
Very little energy in the output to estimate.


## Ideal Stochastic Method

**Input**: Zero mean white noise

$$
S_{xy}(f) = H(f) S_{xx}(f) \Rightarrow S_{yy}(f) = H(f)S_{xy}^{*}(f)
$$
$S_{xy}(f)$: Cross PSD from input to output

We end up with two estimators
$$
\begin{align}
\hat{H}_1 &= \frac{S_{xy}(f)}{S_{xx}(f)} \\
\hat{H}_2 &= \frac{S_{yy}(f)}{S_{xy}^{*}(f)} \\
\end{align}
$$
In an ideal scenario $\hat{H}_{1} = \hat{H}_{2}$.

##### Coherence Function
$$
\gamma_{xy}^{2} = \frac{|S_{xy}(f)|^{2}}{S_{xx}(f) S_{yy}(f)}, \quad 0 \leq \gamma_{xy}^{2} \leq 1
$$

$\gamma_{xy}^{2} < 1$: Non-linear filtering
$\gamma_{xy}^{2} = 1$: Linear filtering

## Input and Ouput Measurement Noise

![[Pasted image 20261130084857.png]]

$m$, $u$ are *uncorrelaated* $\Rightarrow G_{xx} = G_{uu} + G_{mm}$
$n$, $v$ are *uncorrelaated* $\Rightarrow G_{yy} = G_{nn} + G_{vv}$
$m$, $n$ are *uncorrelaated* $\Rightarrow G_{xy} = G_{nn} + G_{mm}$

$G$: [[One sided PSD]]

Noisy *output* measurements: use $H_{1}$ estimator
Noisy *input* measurements: use $H_{2}$ estimator
