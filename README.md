# Parametric Bootstrap for Goodness of Fit

**Project ID:** 202650
**Creators:** Piyush Karmhe and Prasiddhi Singh
**Course:** MSc Data Science for Economics and Health, University of Milan

## 1. Overview

This project investigates whether the number of paint defects observed on 20 cars is adequately described by a Poisson model, specifically with respect to the Poisson mean–variance relationship.

Observed data:

$$
\{0, 10, 1, 1, 1, 2, 1, 4, 11, 0, 5, 2, 5, 2, 0, 2, 0, 1, 3, 0\}.
$$

The sample size is

$$
n = 20,
$$

with

$$
\bar{x} = 2.55, \qquad s^2 = 9.839474.
$$

The observed variance-to-mean ratio is

$$
\hat{\phi}_{\text{obs}} = \frac{s^2}{\bar{x}} = 3.858617.
$$

For a Poisson random variable,

$$
X \sim \operatorname{Poisson}(\lambda),
$$

we have

$$
E[X] = \lambda, \qquad \operatorname{Var}(X) = \lambda.
$$

Hence the Poisson model implies

$$
\phi = \frac{\sigma^2}{\mu} = 1.
$$

The project asks whether an observed ratio as large as $3.858617$ would be unusual under the fitted Poisson null model. Because the exact finite-sample distribution of $S^2 / \bar{X}$ is difficult to derive analytically, a parametric bootstrap is used to approximate the null distribution and obtain a Monte Carlo p-value.

## 2. Statistical hypotheses

$$
H_0: \mu = \sigma^2
$$

versus

$$
H_1: \sigma^2 > \mu.
$$

Equivalently,

$$
H_0: \phi = 1, \qquad H_1: \phi > 1.
$$

The test statistic is

$$
\boxed{\hat{\phi} = \frac{S^2}{\bar{X}}}.
$$

Large values provide evidence for overdispersion, so this is an upper-tailed test.

## 3. Project flowchart

<div align="center">

**Observed data**<br/>
$\downarrow$<br/>
**Descriptive statistics**<br/>
$n = 20 \quad \cdot \quad \bar{x} = 2.55 \quad \cdot \quad s^2 = 9.839474$<br/>
$\downarrow$<br/>
**Observed ratio**<br/>
$\hat{\phi}_{\text{obs}} = \dfrac{S^2}{\bar{X}} = 3.858617$<br/>
$\downarrow$<br/>
**Null model**<br/>
$X_i \overset{\text{iid}}{\sim} \operatorname{Poisson}(\lambda)$<br/>
$\downarrow$<br/>
**Maximum likelihood estimation**<br/>
$\hat{\lambda} = \bar{X} = 2.55$<br/>
$\downarrow$<br/>
**Parametric bootstrap**<br/>
Generate $M = 100{,}000$ samples of size $n = 20$ from $\operatorname{Poisson}(2.55)$<br/>
$\downarrow$<br/>
**For each bootstrap sample**<br/>
Calculate $\bar{X}^*$, $S^{*2}$, and $\hat{\phi}^* = \dfrac{S^{*2}}{\bar{X}^*}$<br/>
$\downarrow$<br/>
**Empirical null distribution**<br/>
$\downarrow$<br/>
**Count exceedances**<br/>
$\hat{\phi}^* \geq \hat{\phi}_{\text{obs}}$<br/>
$\downarrow$<br/>
**Monte Carlo p-value**<br/>
$\hat{p} = \dfrac{B}{M}$<br/>
$\downarrow$<br/>
**Compare with significance level**<br/>
$\alpha = 0.05$<br/>
$\downarrow$<br/>
**Decision**<br/>
Reject / fail to reject $H_0$<br/>
$\downarrow$<br/>
**Interpretation + uncertainty + diagnostics + sensitivity + limitations**

</div>

## 4. Repository contents

```text
.
├── dashboard.Rmd
├── Parametric_Bootstrap_Interactive.html
├── Parametric_Bootstrap.ipynb
├── Parametric_Bootstrap_Notebook.html
├── Parametric_Bootstrap_Notebook.pdf
├── Parametric_Bootstrap.Rmd
├── Parametric_Bootstrap.tex
├── Presentation.pdf
├── README.md
├── run.md
└── www/
    ├── favicon.html
    └── favicon.png
```

- `Parametric_Bootstrap.ipynb` — R Markdown Dashboard.
- `Parametric_Bootstrap.ipynb` — Jupyter notebook source.
- `Parametric_Bootstrap.Rmd` — R Markdown source.
- `Parametric_Bootstrap_Notebook.pdf` — static final report.
- `Parametric_Bootstrap_Notebook.html` — browser-readable report.
- `Parametric_Bootstrap_Interactive.html` — interactive Plotly version.
- `Parametric_Bootstrap.tex` — LaTeX source generated during PDF rendering.
- `Presentation.pdf` — Presentation
- `README.md` — This README file.
- `run.md` — README file for running the project.

## 5. Mathematical background

### 5.1 Count data

The observations are non-negative integer counts:

$$
X_i \in \{0, 1, 2, \ldots\}.
$$

The Poisson distribution is a standard model for counts.

### 5.2 Poisson distribution

$$
P(X = x) = \frac{e^{-\lambda}\lambda^x}{x!}, \qquad x = 0, 1, 2, \ldots
$$

with

$$
E[X] = \lambda, \qquad \operatorname{Var}(X) = \lambda.
$$

### 5.3 IID sampling

The model assumes

$$
X_1, \ldots, X_n \overset{\text{iid}}{\sim} \operatorname{Poisson}(\lambda).
$$

Independence means observations do not influence one another. Identical distribution means all observations share the same Poisson rate.

### 5.4 Sample mean

$$
\bar{X} = \frac{1}{n} \sum_{i=1}^n X_i.
$$

For the data,

$$
\bar{X} = 2.55.
$$

### 5.5 Sample variance

$$
S^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \bar{X})^2.
$$

The denominator $n - 1$ gives an unbiased estimator:

$$
E[S^2] = \sigma^2.
$$

The notebook derives

$$
E\left[\sum_{i=1}^n (X_i - \bar{X})^2\right] = (n - 1)\sigma^2.
$$

For the data,

$$
S^2 = 9.839474.
$$

### 5.6 Overdispersion

The dispersion ratio is

$$
\phi = \frac{\sigma^2}{\mu}.
$$

Poisson implies $\phi = 1$. Values above $1$ indicate overdispersion relative to the Poisson mean–variance relationship.

The observed statistic is

$$
\hat{\phi}_{\text{obs}} = 3.858617.
$$

## 6. Poisson likelihood and MLE

For independent observations,

$$
L(\lambda) = \prod_{i=1}^n \frac{e^{-\lambda}\lambda^{x_i}}{x_i!} = e^{-n\lambda}\lambda^{\sum x_i} \left(\prod x_i!\right)^{-1}.
$$

The log-likelihood is

$$
\ell(\lambda) = -n\lambda + \left(\sum x_i\right)\log \lambda - \sum \log(x_i!).
$$

Differentiating,

$$
\frac{d\ell}{d\lambda} = -n + \frac{\sum x_i}{\lambda}.
$$

Setting the derivative equal to zero gives

$$
\hat{\lambda} = \frac{\sum x_i}{n} = \bar{x}.
$$

Therefore,

$$
\boxed{\hat{\lambda} = 2.55}.
$$

The second derivative is

$$
\frac{d^2\ell}{d\lambda^2} = -\frac{\sum x_i}{\lambda^2} < 0,
$$

so the stationary point is the unique global maximum for this dataset. The notebook also verifies the result numerically with a likelihood grid.

## 7. Parametric bootstrap

The true $\lambda$ is unknown, so under the fitted null model we use

$$
\hat{\lambda} = 2.55.
$$

For bootstrap replication $b$,

$$
X_{b1}^*, \ldots, X_{bn}^* \overset{\text{iid}}{\sim} \operatorname{Poisson}(2.55).
$$

For each sample,

$$
\bar{X}_b^* = \frac{1}{n} \sum_{i=1}^n X_{bi}^*
$$

and

$$
S_b^{*2} = \frac{1}{n - 1} \sum_{i=1}^n (X_{bi}^* - \bar{X}_b^*)^2.
$$

Then

$$
\hat{\phi}_b^* = \frac{S_b^{*2}}{\bar{X}_b^*}.
$$

Repeating this $M = 100{,}000$ times gives an empirical approximation to the fitted-null distribution of the statistic.

The bootstrap sample size remains $n = 20$ because the original experiment contains 20 cars. Increasing $M$ increases numerical Monte Carlo precision; it does not create additional information about the original sample.

## 8. Monte Carlo p-value

Define

$$
I_b = I(\hat{\phi}_b^* \geq \hat{\phi}_{\text{obs}}).
$$

Then

$$
I_b \sim \operatorname{Bernoulli}(p)
$$

under the simulation model, and

$$
\hat{p}_M = \frac{1}{M} \sum_{b=1}^M I_b = \frac{B}{M}.
$$

Because

$$
E[I_b] = p,
$$

we obtain

$$
E[\hat{p}_M] = p.
$$

Because

$$
\operatorname{Var}(I_b) = p(1 - p),
$$

independent replications give

$$
\operatorname{Var}(\hat{p}_M) = \frac{p(1 - p)}{M}.
$$

Therefore,

$$
SE_{MC} = \sqrt{\frac{p(1 - p)}{M}}.
$$

The Law of Large Numbers gives

$$
\hat{p}_M \xrightarrow{p} p \qquad \text{as } M \to \infty.
$$

The usual Monte Carlo rate is

$$
O(M^{-1/2}).
$$

## 9. Choice of M

Since

$$
p(1 - p) \leq \frac{1}{4},
$$

we have

$$
SE_{MC} \leq \frac{1}{2\sqrt{M}}.
$$

Requiring

$$
SE_{MC} \leq 0.005
$$

gives

$$
M \geq 10{,}000.
$$

The project therefore uses the larger value

$$
\boxed{M = 100{,}000}
$$

and checks convergence empirically.

## 10. Final bootstrap results

The final run uses

$$
M = 100{,}000.
$$

The observed statistic is

$$
\hat{\phi}_{\text{obs}} = 3.858617.
$$

The bootstrap distribution has approximately:

| Quantity           |     Value |
| :----------------- | --------: |
| Mean               | 0.9985642 |
| Median             | 0.9642502 |
| Standard deviation | 0.3204153 |
| Minimum            | 0.1345029 |
| 2.5% quantile      | 0.4842105 |
| 25% quantile       | 0.7737962 |
| 75% quantile       | 1.1879700 |
| 97.5% quantile     | 1.7270502 |
| Maximum            | 3.8489703 |

Thus

$$
3.858617 > 3.848970.
$$

The observed statistic lies beyond all simulated bootstrap statistics in this run.

The number of exceedances is

$$
B = 0,
$$

so the raw Monte Carlo estimate is

$$
\boxed{\hat{p}_{MC} = 0}.
$$

This does **not** mean the exact theoretical p-value is zero. It means that zero exceedances were observed among 100,000 simulations.

The Monte Carlo resolution is

$$
\frac{1}{M} = 10^{-5}.
$$

For zero exceedances, the one-sided 95% upper confidence bound for the underlying exceedance probability is

$$
1 - (0.05)^{1/M} \approx 2.995687 \times 10^{-5}.
$$

## 11. Bootstrap validation

The notebook performs several diagnostics.

Under the fitted model,

$$
E[X^*] = 2.55
$$

and therefore

$$
E[\bar{X}^*] = 2.55.
$$

The empirical mean of the bootstrap sample means is approximately

$$
2.548897.
$$

The theoretical variance of the bootstrap sample mean is

$$
\operatorname{Var}(\bar{X}^*) = \frac{2.55}{20} = 0.1275,
$$

while the empirical value is approximately

$$
0.1284818.
$$

Pooling all simulated observations gives an empirical mean of approximately

$$
2.548897
$$

and empirical variance approximately

$$
2.546404,
$$

again close to the theoretical Poisson value $2.55$.

These are simulation diagnostics, not additional hypothesis tests.

## 12. Monte Carlo convergence

The notebook computes cumulative estimates at

$$
M \in \{100, 500, 1000, 2500, 5000, 10000, 25000, 50000, 75000, 100000\}.
$$

For the fixed simulation sequence, no exceedance occurs at any checkpoint, so

$$
\hat{p}_M = 0
$$

throughout.

This demonstrates stability of the observed exceedance count for this simulation sequence. It does not prove that the exact tail probability is zero.

## 13. Random-seed sensitivity

The bootstrap is repeated using seeds

```text
1
42
2024
202650
999999
```

with

$$
n = 20, \qquad \hat{\lambda} = 2.55, \qquad M = 100{,}000
$$

fixed.

Observed results:

|   Seed | Exceedances | Raw p-value |
| -----: | ----------: | ----------: |
|      1 |           0 |       $0$ |
|     42 |           0 |       $0$ |
|   2024 |           1 | $10^{-5}$ |
| 202650 |           0 |       $0$ |
| 999999 |           1 | $10^{-5}$ |

The variation is at most one Monte Carlo resolution unit, and every estimate is far below

$$
\alpha = 0.05.
$$

Thus the inferential decision is stable across the tested seeds.

The random seed is a computational reproducibility device, not a statistical assumption.

## 14. Exact p-value versus bootstrap p-value

The ideal p-value is

$$
p = P_{H_0}(\hat{\phi} \geq \hat{\phi}_{\text{obs}}).
$$

An exact analytical calculation would require the finite-sample distribution of

$$
\frac{S^2}{\bar{X}}
$$

under the Poisson null, which is difficult to derive.

The parametric bootstrap introduces two approximations:

1. The unknown $\lambda$ is replaced by
   $$
   \hat{\lambda} = 2.55.
   $$
2. The tail probability is approximated using a finite number $M$ of simulations.

Therefore the reported value is a **Monte Carlo parametric-bootstrap p-value**, not an exact analytical p-value.

## 15. Underdispersion

The present alternative is

$$
H_1: \sigma^2 > \mu.
$$

If the scientific question instead concerned

$$
\sigma^2 < \mu,
$$

the relevant evidence would lie in the lower tail:

$$
P_{H_0}(\hat{\phi} \leq \hat{\phi}_{\text{obs}}).
$$

A two-sided test should be constructed carefully because the ratio statistic is not generally symmetric around $1$. One should not automatically double a one-sided p-value.

## 16. Limitations

1. Mean–variance equality is not sufficient to characterize the full Poisson distribution.
2. The statistic $S^2 / \bar{X}$ focuses on dispersion and does not directly test every aspect of distributional shape.
3. Independence of observations is assumed.
4. A common Poisson rate $\lambda$ is assumed for all cars.
5. The original sample contains only 20 cars.
6. The null parameter is estimated rather than known.
7. The p-value is subject to finite Monte Carlo error.
8. Rejecting the Poisson mean–variance relationship does not identify the cause of overdispersion.

## 17. Final decision

At

$$
\alpha = 0.05,
$$

the decision rule is

$$
\hat{p} < \alpha \quad \Longrightarrow \quad \text{reject } H_0.
$$

The final result is

$$
\boxed{\text{Reject } H_0}.
$$

The appropriate interpretation is:

> There is statistically significant evidence of overdispersion relative to the mean–variance relationship implied by the fitted Poisson model.

This does **not** mean:

- the probability that the Poisson model is true is zero;
- the exact p-value is zero;
- the data are definitely not Poisson;
- the cause of overdispersion has been identified.

## 18. How to view the project

### PDF

Open:

```text
Parametric_Bootstrap_Notebook.pdf
```

No R installation is required.

### Static HTML

Open:

```text
Parametric_Bootstrap_Notebook.html
```

in a modern browser.

### Interactive HTML

Open:

```text
Parametric_Bootstrap_Interactive.html
```

in a modern browser. Plotly visualisations can be explored interactively where supported.

## 19. How to run on Windows

Install R and optionally RStudio.

Verify R:

```bash
R --version
```

Install the required packages from the R console:

```r
install.packages(c(
  "ggplot2",
  "plotly",
  "dplyr",
  "tidyr",
  "htmltools",
  "htmlwidgets"
))
```

Open `Parametric_Bootstrap.Rmd` in RStudio and use **Knit**.

For Jupyter, install Jupyter and an R kernel, then open `Parametric_Bootstrap.ipynb`.

## 20. How to run on macOS

Install R and optionally RStudio.

Verify:

```bash
R --version
```

Install packages:

```r
install.packages(c(
  "ggplot2",
  "plotly",
  "dplyr",
  "tidyr",
  "htmltools",
  "htmlwidgets"
))
```

Open `Parametric_Bootstrap.Rmd` and use **Knit**, or open the `.ipynb` in Jupyter with an R kernel.

## 21. How to run on Linux

Install R using the package manager appropriate for the Linux distribution.

Verify:

```bash
R --version
```

Install packages:

```r
install.packages(c(
  "ggplot2",
  "plotly",
  "dplyr",
  "tidyr",
  "htmltools",
  "htmlwidgets"
))
```

Then open `Parametric_Bootstrap.Rmd` in RStudio or run the Jupyter notebook with an R kernel.

## 22. Reproducibility

The primary analysis fixes the seed:

```r
set.seed(202650)
```

and uses

```r
M <- 100000
```

for the final bootstrap.

A clean reproducibility check should be:

1. restart the R/Jupyter kernel;
2. clear the session;
3. run the notebook from the beginning;
4. verify all validation checks;
5. verify the final numerical results;
6. render the PDF/HTML.

The seed makes the primary simulation reproducible. The separate seed-sensitivity experiment demonstrates that the statistical conclusion is not dependent on one particular pseudorandom realization.

## 23. Technologies

The project uses:

- R
- R Markdown
- Jupyter
- ggplot2
- Plotly
- dplyr
- tidyr
- htmltools
- htmlwidgets
- LaTeX

## 24. Important Concepts

The most important concepts to understand are:

1. Why Poisson implies $E[X] = \operatorname{Var}(X) = \lambda$.
2. Why sample variance uses $n - 1$.
3. Why $S^2 / \bar{X}$ is the chosen statistic.
4. Why the test is one-sided.
5. Why the Poisson MLE is $\hat{\lambda} = \bar{X}$.
6. Why bootstrap samples come from $\operatorname{Poisson}(\hat{\lambda})$.
7. Why each bootstrap sample contains 20 observations.
8. Why $M$ is large.
9. Why the Monte Carlo p-value is an estimator.
10. Why $E[\hat{p}] = p$ and $\operatorname{Var}(\hat{p}) = p(1 - p) / M$.
11. Why $\hat{p}_M \to p$ as $M \to \infty$.
12. Why a raw p-value of $0$ does not mean the exact p-value is zero.
13. What rejecting $H_0$ actually means.
14. Why increasing $M$ improves numerical accuracy but does not increase the original sample size.
15. Why the random seed is for reproducibility rather than a statistical assumption.

## 25. Authors

**Piyush Karmhe**
**Prasiddhi Singh**

**Project ID:** 202650

---

This repository is an academic statistics project demonstrating a complete parametric-bootstrap goodness-of-fit workflow for investigating Poisson overdispersion, from probability theory and maximum likelihood estimation through Monte Carlo inference, diagnostics, sensitivity analysis, and final statistical interpretation.
