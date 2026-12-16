---
type: study-notes
title: Pattern Recognition and Machine Learning — Reading Notes
source: Pattern Recognition and Machine Learning (Bishop, 2006)
chapter: 1
sections: [probability-theory]
tags: [deep-learning, prml, bishop, probability, study-notes]
---

# Pattern Recognition and Machine Learning — Reading Notes

## Section 1.2: Probability Theory

### The Rules of Probability (pp. 32-34, book pp. 14-16)

**Sum rule:** If you have a joint probability over two variables X and Y, you can get the probability of just X by summing (or integrating) over all possible values of Y:

p(X) = Σ_Y p(X, Y)

To find the probability of X alone, add up the joint probability across every possible value of Y. This "sums out" the variable you don't care about. The result is called a **marginal probability**.

**Product rule:** The joint probability of X and Y together can be written as a conditional probability times a marginal:

p(X, Y) = p(Y | X) · p(X)

The probability of X and Y both happening equals the probability of Y given X, multiplied by the probability of X on its own.

These two rules are the foundation from which everything else in probability (including Bayes' theorem) follows.

### Probability Densities

With discrete outcomes (like rolling a die), you can ask "what's the probability of rolling a 3?" and get a sensible answer (1/6). But with continuous variables — say, the exact height of a random person — the probability of being *exactly* 5.83291... feet tall is essentially zero. There are infinitely many possible values, so any single point gets zero probability.

Instead of asking "what's the probability of this exact value?", you ask **"what's the probability of falling in some range?"** — like between 5'8" and 5'10". That's always a well-defined, nonzero quantity.

A **probability density** p(x) is the function that lets you compute those range-probabilities. The probability of x landing between a and b is the *area under the curve* of p(x) from a to b (i.e., the integral). The density itself isn't a probability — it's more like a **probability per unit of x**. It tells you how concentrated the probability is at each point.

This is why p(x) can be greater than 1. If all the probability mass is squeezed into a tiny interval (say, width 0.01), the density has to be tall (up to 100) so that the area still sums to 1. What matters is that the *total area* under the curve equals 1, not that the height stays below 1.

Analogy: think of physical density (mass per unit volume). A steel ball has high density — lots of mass packed into a small space — but density isn't mass. You get mass by multiplying density by volume. Similarly, you get probability by multiplying density by interval width (integrating).

### Variance, Covariance, and Standard Deviation

**Variance** measures how spread out a distribution is — how far values typically land from the mean. If you have a distribution with mean μ, the variance is the average of (x - μ)², i.e., the average squared deviation. Squaring serves two purposes: it makes all deviations positive (so they don't cancel out), and it penalizes large deviations more heavily than small ones.

**Standard deviation** is the square root of variance. Variance is in squared units (if your data is in meters, variance is in meters²), which is hard to interpret. Taking the square root puts you back in the original units. Standard deviation is the "human-readable" version of variance — it tells you roughly how far a typical value is from the mean.

**Covariance** extends this idea to *two* variables. Instead of asking "how much does X spread around its mean?", you ask "when X is above its mean, does Y tend to be above its mean too?" Covariance is the average of (x - μ_x)(y - μ_y):

- If both variables tend to deviate in the *same* direction (both high together, both low together), the products are mostly positive → **positive covariance**
- If they tend to deviate in *opposite* directions → **negative covariance**
- If there's no consistent pattern → **covariance near zero**

Important subtlety: zero covariance does **not** imply independence. Two variables can have zero covariance but still be related in nonlinear ways. (Classic example: X is uniform on [-1,1] and Y = X². They're clearly dependent, but their covariance is zero because the relationship is symmetric.) Independence is a stronger condition — it means *no* relationship of any kind, not just no *linear* relationship.

**Correlation** is the normalized version of covariance (covariance divided by the product of the two standard deviations), giving a value between -1 and +1 that's easier to compare across different scales.
