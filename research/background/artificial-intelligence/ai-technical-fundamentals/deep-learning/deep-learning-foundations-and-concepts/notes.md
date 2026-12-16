---
title: "Deep Learning: Foundations and Concepts — Notes"
author: Christopher M. Bishop & Hugh Bishop
type: study-notes
created: 2026-03-16
tags: [deep-learning, textbook, notes]
---

## Chapter 2: Probabilities

Everything in deep learning is uncertain — the data is noisy, the models are approximate, and predictions are never guaranteed. Probability is the language we use to reason precisely about uncertainty. This chapter builds up that language from scratch.

### Section 2.1: The Rules of Probability

All of probability theory rests on just two rules. Bishop derives them from a simple counting argument, then shows how powerful they are by solving a medical screening problem.

#### 2.1.1 A Medical Screening Example

Setup: 1% of a population has cancer. The test catches 90% of true cases but also falsely flags 3% of healthy people.

Two questions: (1) What's the chance of testing positive? (2) If you test positive, what's the chance you actually have cancer?

These sound similar but are fundamentally different. The first is straightforward arithmetic. The second requires "reversing" a conditional probability — which is what Bayes' theorem does.

**Key terms:**
- **False positive**: A positive test result when the person doesn't have the condition (here: 3%).
- **False negative**: A negative test result when the person does have the condition (here: 10%).

#### 2.1.2 The Sum and Product Rules

Imagine a big grid where each cell counts how many times two variables X and Y took on a particular pair of values. From this grid, you can read off everything you need.

- **Random variable** (or **stochastic variable**): A variable whose value is uncertain — it can take different values with different probabilities. In the cancer example, X = cancer status, Y = test result.
- **Joint probability** p(X, Y): The probability that X and Y simultaneously take specific values. Computed as the count in a cell divided by total trials: nᵢⱼ/N.
- **Marginal probability** p(X): The probability of X regardless of Y. You get it by summing the joint probability over all values of Y. Called "marginal" because you're collapsing the grid down to one margin (edge).
- **Conditional probability** p(Y|X): The probability of Y *given that X has a specific value*. You restrict attention to just the column (or row) for that value of X, then ask what fraction falls in each cell. Computed as nᵢⱼ/cᵢ — you divide by the column total, not the grand total.

The two rules:

- **Sum rule**: p(X) = Σ_Y p(X, Y). To get the probability of X alone, sum the joint over all values of Y. This operation is called **marginalization**.
- **Product rule**: p(X, Y) = p(Y|X) p(X). The joint probability factors into "the probability of X" times "the probability of Y given X."

These two rules, plus basic arithmetic, are all you need. Every other result in probability theory follows from them.

#### 2.1.3 Bayes' Theorem

Because p(X, Y) = p(Y, X) (the joint is symmetric), you can write the product rule two ways and set them equal:

> p(Y|X) = p(X|Y) p(Y) / p(X)

This is **Bayes' theorem**. It lets you reverse the direction of conditioning: if you know p(X|Y), you can compute p(Y|X).

The denominator p(X) can be expanded using the sum rule as p(X) = Σ_Y p(X|Y)p(Y). It's a **normalization constant** — it ensures the left side sums to 1 over all values of Y.

**Why this matters for deep learning**: In practice, what you can measure or model (e.g., "what does the data look like given a particular hypothesis") is often the reverse of what you actually want to know ("which hypothesis is most likely given the data"). Bayes' theorem bridges that gap.

#### 2.1.4 Medical Screening Revisited

Applying the rules to the cancer example:

**Question 1** (sum + product rules): p(T=1) = p(T=1|C=0)p(C=0) + p(T=1|C=1)p(C=1) = (3/100)(99/100) + (90/100)(1/100) = 387/10000 ≈ 3.87%. The positive rate is ~4% even though only 1% have cancer, because the false positive rate on the large healthy population dominates.

**Question 2** (Bayes' theorem): p(C=1|T=1) = p(T=1|C=1)p(C=1) / p(T=1) = (90/100)(1/100) / (387/10000) = 90/387 ≈ 23%. A positive test means only a 23% chance of cancer.

This surprises most people. The test is "90% accurate" yet a positive result is more likely to be a false alarm than a true detection. The reason is the low **base rate** (prior): cancer is rare (1%), so even a small false positive rate generates many more false alarms than true positives.

#### 2.1.5 Prior and Posterior Probabilities

- **Prior probability** p(C): What you believe before seeing evidence. Here, 1% chance of cancer.
- **Posterior probability** p(C|T): What you believe after incorporating evidence. Here, 23% chance of cancer given a positive test.

Bayes' theorem is the mechanism for updating from prior to posterior. Evidence alone is never enough — it must always be weighed against how likely the hypothesis was in the first place.

This prior-to-posterior update is the conceptual backbone of Bayesian inference, which shows up throughout deep learning in regularization, probabilistic models, and the interpretation of loss functions.

#### 2.1.6 Independent Variables

Two variables X and Y are **independent** if knowing one tells you nothing about the other. Formally: p(X, Y) = p(X)p(Y), which implies p(Y|X) = p(Y).

A diagnostic test *must* violate independence to be useful — if the test outcome is independent of disease status, observing the test cannot change your belief about the disease.

### Section 2.2: Probability Densities

For discrete variables, you can assign a probability to each value. For continuous variables (like a drug dose, a pixel intensity, or a weight in a neural network), the probability of any *exact* value is zero. Instead, you work with **probability densities**.

- **Probability density** p(x): Not a probability itself, but a density — p(x)δx gives the probability that x falls in a tiny interval of width δx. A density *can* exceed 1; only the integral over an interval gives an actual probability, and that must be ≤ 1.
- Two requirements: p(x) ≥ 0 everywhere, and ∫p(x)dx = 1 over the entire domain.
- **Cumulative distribution function (CDF)** P(z) = ∫₋∞ᶻ p(x)dx: The probability that x falls below z. Its derivative is the density: P'(x) = p(x).

The sum rule, product rule, and Bayes' theorem all carry over — sums become integrals:

- Sum rule: p(x) = ∫ p(x, y) dy
- Product rule: p(x, y) = p(y|x) p(x)
- Bayes: p(y|x) = p(x|y) p(y) / p(x)

#### 2.2.1 Example Distributions

Several standard building blocks:

- **Improper distribution**: A constant p(x) = c over the entire real line. Can't be normalized (integral diverges), so it's not a valid density. But it's conceptually useful as a "know-nothing" prior.
- **Uniform distribution**: p(x) = 1/(d−c) for x in (c, d), zero elsewhere. All values in the range are equally likely.
- **Exponential distribution**: p(x|λ) = λ exp(−λx) for x > 0. Models waiting times, decay processes. λ controls the rate.
- **Laplace distribution**: p(x|µ, γ) = (1/2γ) exp(−|x−µ|/γ). Like the exponential but symmetric around a peak at µ. Shows up in sparse priors and L1 regularization.
- **Dirac delta function** δ(x−µ): An infinitely tall, infinitely narrow spike at µ with unit area. Not a function in the ordinary sense, but a useful idealization for placing all probability mass at a single point.
- **Empirical distribution**: p(x|D) = (1/N) Σ δ(x−xₙ). Represents a finite data set as a density — a spike at each observed data point, each weighted equally.

#### 2.2.2 Expectations and Covariances

**Expectation** E[f] is the most fundamental operation here, and variance and covariance are both defined in terms of it. The core idea: expectation is a *weighted average* of some function f(x), where the weights come from a probability distribution.

**Starting with a concrete example**: Suppose you roll a die and win $x² dollars, where x is the face value. What do you expect to win on average? You can't just compute f(3.5) = 12.25 using the "average face." Instead, you weight each outcome by its probability:

> E[x²] = (1/6)(1) + (1/6)(4) + (1/6)(9) + (1/6)(16) + (1/6)(25) + (1/6)(36) = 91/6 ≈ 15.17

That's the expectation. Each possible value of f(x) gets weighted by how likely x is to occur. Values of x that are more probable contribute more to the average.

**The general formulas**:
- Discrete: E[f] = Σ p(x) f(x) — sum over all possible values of x, weighting each f(x) by its probability.
- Continuous: E[f] = ∫ p(x) f(x) dx — the same idea, but integrated over a continuous range.
- From samples: E[f] ≈ (1/N) Σ f(xₙ) — if you have N data points drawn from the distribution, just average f evaluated at each point. This works because points from high-probability regions show up more often in the sample, so they naturally contribute more. Becomes exact as N → ∞.

**Why not just compute f at the average value of x?** Because in general E[f(x)] ≠ f(E[x]). The die example shows this: E[x] = 3.5, and f(3.5) = 12.25, but E[f(x)] = 15.17. The expectation of a function is not the function of the expectation. (They're equal only when f is linear, by definition of linearity.)

**Conditional expectation** E_x[f|y] is the same weighted average, but using the conditional distribution p(x|y) as the weights instead of the marginal p(x). You're asking: "given that Y has a specific value y, what's the expected value of f?" The result depends on which y you condition on, so the conditional expectation is a *function of y* — you've averaged out x but y is still free.

**Subscript notation**: When f depends on multiple variables, E_x[f(x,y)] means "average over x, hold y fixed." Without the subscript, it would be ambiguous which variable is being averaged over.

**Now: variance and covariance as special cases of expectation.** Once you have the concept of expectation, variance and covariance are just expectations of particular functions.

**Variance** var[f] asks: "how spread out is f(x) around its mean?" It's the expected value of the squared deviation from the mean:

> var[f] = E[(f(x) − E[f(x)])²]

Expanding the square gives the equivalent formula var[f] = E[f²] − (E[f])², which is often easier to compute because you just need two expectations (of f² and of f) rather than first computing E[f] and then computing the expectation of the squared deviation.

For the variable x itself: var[x] = E[x²] − (E[x])². A large variance means the distribution is spread out; a small variance means it's concentrated near the mean.

**Covariance** cov[x, y] asks: "when x is above its mean, does y tend to be above its mean too?" It's the expected value of the product of deviations:

> cov[x, y] = E[(x − E[x])(y − E[y])] = E[xy] − E[x]E[y]

- Positive covariance: x and y tend to move together.
- Negative covariance: they tend to move in opposite directions.
- Zero covariance: no *linear* relationship. But this does **not** guarantee independence — two variables can have zero covariance yet still be dependent in nonlinear ways. (Classic example: x uniform on [-1,1] and y = x². They're clearly dependent, but cov[x,y] = 0 because the relationship is symmetric.)

For vectors, the covariance is a **matrix** where entry (i,j) captures how component i of x co-varies with component j of y. The diagonal entries are the variances of each component individually.

**The chain of concepts**: Expectation is the primitive. Variance = expectation of squared deviations (how spread out). Covariance = expectation of paired deviations (how two things move together). Everything flows from the single idea of a probability-weighted average.

### Section 2.3: The Gaussian Distribution

The Gaussian (or **normal distribution**) is the single most important distribution in machine learning. It shows up everywhere: as a model for noise, as a prior, as an output distribution, and as the basis for loss functions.

> N(x|µ, σ²) = (1/√(2πσ²)) exp(−(x−µ)²/(2σ²))

- **Mean** µ: The center of the bell curve. Also the mode (peak) for a Gaussian.
- **Variance** σ²: Controls the width. Larger variance = wider, flatter curve.
- **Standard deviation** σ: Square root of variance. Same units as x.
- **Precision** β = 1/σ²: The reciprocal of variance. Higher precision = narrower, more concentrated distribution. Some formulations of the Gaussian use precision instead of variance because it simplifies certain expressions.

The Gaussian satisfies both requirements for a valid density: it's non-negative everywhere and integrates to 1.

Why the Gaussian is special: it arises naturally from the **central limit theorem** (the sum of many independent random effects tends toward a Gaussian regardless of the underlying distributions) and from **maximum entropy** (it's the "most uncertain" distribution for a given mean and variance). These results are covered in later sections.

#### 2.3.1 Mean and Variance

The **first-order moment** E[x] = µ confirms the parameter µ really is the mean.

The **second-order moment** E[x²] = µ² + σ² lets you recover the variance: var[x] = E[x²] − (E[x])² = σ².

These are concrete verifications that the parameters in the Gaussian formula do what their names suggest.

#### 2.3.2 Likelihood Function

Given N observations x = (x₁, ..., x_N) drawn i.i.d. from a Gaussian with unknown µ and σ², how do you estimate the parameters?

- **I.I.D.** (independent and identically distributed): Each data point is drawn independently from the same distribution. This lets you write the joint probability as a product: p(x|µ, σ²) = Π N(xₙ|µ, σ²).
- **Likelihood function**: The same expression as the joint probability, but viewed differently. Instead of treating the parameters as fixed and asking "how probable is this data?", you treat the data as fixed and ask "for which parameter values is this data most probable?"
- **Density estimation**: The general problem of estimating a distribution from finite data. Bishop emphasizes this is *ill-posed* without assumptions — infinitely many distributions could explain any finite data set. Constraining to a Gaussian family makes it well-defined.
- **Maximum likelihood**: Find the parameters that maximize the likelihood. In practice, you maximize the **log likelihood** instead, for two reasons: (1) it turns products into sums, which simplifies calculus, and (2) it avoids numerical underflow from multiplying many small numbers.

The log likelihood for a Gaussian is:

> ln p(x|µ, σ²) = −(1/2σ²) Σ(xₙ − µ)² − (N/2) ln σ² − (N/2) ln(2π)

Maximizing with respect to µ gives the **sample mean**: µ_ML = (1/N) Σxₙ.

Maximizing with respect to σ² gives the **sample variance**: σ²_ML = (1/N) Σ(xₙ − µ_ML)².

These are the intuitive answers — the best Gaussian fit uses the average and spread of the data. The solutions decouple: you can solve for µ first, then plug it into the variance formula.

#### 2.3.3 Bias of Maximum Likelihood

Maximum likelihood is the workhorse of deep learning, but it has a systematic flaw.

If you repeat the experiment — draw N points, compute µ_ML and σ²_ML — and average over many such experiments:

- E[µ_ML] = µ — the mean estimate is **unbiased**. On average, it hits the true mean.
- E[σ²_ML] = ((N−1)/N) σ² — the variance estimate is **biased**. It systematically *underestimates* the true variance.

**Why the bias happens**: σ²_ML measures spread around µ_ML, but µ_ML is itself fitted to the data. The sample mean is always a little closer to the data points than the true mean is, so measuring spread around it gives a number that's too small. Figure 2.10 illustrates this with three tiny data sets.

**The fix**: Divide by (N−1) instead of N — this gives the unbiased estimator σ̃² = (1/(N−1)) Σ(xₙ − µ_ML)². This is Bessel's correction, and it's why statistics software defaults to N−1 in variance calculations.

**Why this matters for deep learning**: For large N the bias is negligible ((N−1)/N ≈ 1). But in complex models with many parameters relative to the data, the bias is much worse. Bishop draws a direct line from maximum likelihood bias to overfitting: both arise from fitting too aggressively to a specific data set. This connection is developed further when Bayesian approaches are introduced.

### Anki Flashcards

**Card 1**
Front: According to Deep Learning Foundations and Concepts, what are the two fundamental rules of probability, and what does each one do?
Back: The **sum rule** gets the probability of one variable by summing (or integrating) the joint probability over all values of the other variable — this is called marginalization. The **product rule** expresses a joint probability as the product of a conditional and a marginal: p(X, Y) = p(Y|X) p(X). All other results in probability theory follow from these two rules.

**Card 2**
Front: According to Deep Learning Foundations and Concepts, what does Bayes' theorem do, and why is it important?
Back: Bayes' theorem reverses the direction of conditioning: it computes p(Y|X) from p(X|Y), p(Y), and p(X). This is important because in practice you often know the likelihood (how the data behaves given a hypothesis) but want the posterior (how likely a hypothesis is given the data).

**Card 3**
Front: According to Deep Learning Foundations and Concepts, what is the difference between a prior probability and a posterior probability?
Back: The **prior** is your belief about a quantity before observing evidence. The **posterior** is your updated belief after incorporating evidence via Bayes' theorem. In the cancer screening example, the prior probability of cancer is 1%, but after a positive test the posterior rises to 23%.

**Card 4**
Front: According to Deep Learning Foundations and Concepts, why does a "90% accurate" cancer test yield only a 23% chance of cancer given a positive result?
Back: Because the prior probability of cancer is very low (1%). The large healthy population generates many false positives (3% of 99%), which swamp the true positives (90% of 1%). Evidence must always be weighed against the base rate.

**Card 5**
Front: According to Deep Learning Foundations and Concepts, why do continuous variables require probability densities rather than plain probabilities?
Back: The probability of a continuous variable taking any exact value is zero. Instead, a probability density p(x) gives the probability of falling in a tiny interval: p(x)δx ≈ P(x in (x, x+δx)). Only integrals of the density over intervals give actual probabilities.

**Card 6**
Front: According to Deep Learning Foundations and Concepts, what is an expectation, and why is it not the same as evaluating a function at the average value?
Back: The expectation E[f] is the weighted average of f(x), where each value is weighted by its probability. In general E[f(x)] ≠ f(E[x]) — the expectation of a function is not the function of the expectation. They're equal only when f is linear.

**Card 7**
Front: According to Deep Learning Foundations and Concepts, how are variance and covariance related to expectation?
Back: Both are defined as expectations of specific functions. **Variance** is the expectation of the squared deviation from the mean: var[f] = E[(f − E[f])²]. **Covariance** is the expectation of the product of paired deviations: cov[x,y] = E[(x − E[x])(y − E[y])]. Expectation is the primitive; variance and covariance are built from it.

**Card 8**
Front: According to Deep Learning Foundations and Concepts, does zero covariance between two variables imply they are independent?
Back: No. Zero covariance means there is no *linear* relationship, but the variables can still be dependent in nonlinear ways. Independence implies zero covariance, but the converse is not true.

**Card 9**
Front: According to Deep Learning Foundations and Concepts, what is a likelihood function, and how does it differ from a probability distribution?
Back: A likelihood function is mathematically identical to the joint probability of the data, but viewed from the opposite direction. Instead of fixing the parameters and asking how probable the data is, you fix the data and ask which parameter values make the data most probable.

**Card 10**
Front: According to Deep Learning Foundations and Concepts, why do we maximize the log likelihood rather than the likelihood itself?
Back: Two reasons: (1) the log turns a product of probabilities into a sum, which is easier to differentiate, and (2) multiplying many small probabilities causes numerical underflow on a computer, while summing their logs does not.

**Card 11**
Front: According to Deep Learning Foundations and Concepts, what is the bias of maximum likelihood, and what causes it?
Back: The maximum likelihood estimate of the variance systematically underestimates the true variance. This happens because the variance is measured relative to the sample mean, which is itself fitted to the data — so it's always a little closer to the data points than the true mean, making the spread appear smaller than it really is.

**Card 12**
Front: According to Deep Learning Foundations and Concepts, how is maximum likelihood bias related to overfitting?
Back: Both arise from fitting too aggressively to a specific data set. Maximum likelihood bias means your parameter estimates are systematically off when averaged over possible data sets; overfitting means your model captures noise in the training data rather than the underlying pattern. Bishop argues they are two faces of the same problem, which becomes severe in complex models with many parameters.

**Card 13**
Front: According to Deep Learning Foundations and Concepts, what two properties make the Gaussian distribution special among all probability distributions?
Back: The **central limit theorem** says the sum of many independent random effects tends toward a Gaussian regardless of the underlying distributions. **Maximum entropy** says the Gaussian is the "most uncertain" (highest entropy) distribution for a given mean and variance. These properties explain why it appears so often in practice.

**Card 14**
Front: According to Deep Learning Foundations and Concepts, what does it mean for data to be i.i.d., and why does that matter?
Back: **I.I.D.** means independent and identically distributed — each data point is drawn independently from the same distribution. This assumption lets you write the joint probability of the entire data set as a simple product of individual probabilities, which is what makes maximum likelihood tractable.
