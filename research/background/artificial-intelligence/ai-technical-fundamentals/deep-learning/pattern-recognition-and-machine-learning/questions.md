---
type: study-questions
title: Pattern Recognition and Machine Learning — Comprehension Questions
source: Pattern Recognition and Machine Learning (Bishop, 2006)
chapter: 1
sections: [introduction, probability-theory]
tags: [deep-learning, prml, bishop, comprehension-questions]
---

# Pattern Recognition and Machine Learning — Comprehension Questions

## Chapter 1: Introduction (pp. 21-31)

### Key Terms and Definitions

1. What is **pattern recognition**? How does it differ from a hand-crafted rules approach, and why does Bishop argue the latter "invariably gives poor results"?

2. Define **training set**, **test set**, and **generalization**. Why is generalization described as "a central goal in pattern recognition"?

3. Distinguish between **supervised learning**, **unsupervised learning**, and **reinforcement learning**. Give an example of each.

4. Within supervised learning, what is the difference between **classification** and **regression**?

5. What are **clustering**, **density estimation**, and **visualization** in the context of unsupervised learning?

6. What is the **credit assignment problem** in reinforcement learning, and why does the exploration/exploitation trade-off matter?

7. What does Bishop mean by **feature extraction** (or **pre-processing**)? Why does he warn that it can hurt accuracy?

8. Define **dimensionality reduction**. How does the face detection example (Viola and Jones, 2004) illustrate the trade-off between computational speed and information loss?

### Polynomial Curve Fitting

9. Write out the polynomial model y(x, w) used in Section 1.1 (Eq. 1.1). In what sense is this model **nonlinear in x** but **linear in the coefficients w**? Why does the distinction matter?

10. What is the **sum-of-squares error function** (Eq. 1.2)? Why does Bishop include the factor of 1/2, and what does it mean geometrically (Figure 1.3)?

11. Why does minimizing E(w) for a polynomial have a unique, closed-form solution? What property of the error function guarantees this?

12. Explain what happens when you fit polynomials of order M = 0, 1, 3, and 9 to 10 data points drawn from sin(2*pi*x) + noise. Why does M = 9 give E(w*) = 0 yet perform terribly on new data?

### Overfitting

13. Define **overfitting** in your own words. How does Table 1.1 illustrate it — what happens to the magnitude of the coefficients as M increases?

14. Bishop says the M = 9 polynomial "contains all lower order polynomials as special cases," so it should be at least as good as M = 3. Why doesn't this argument hold in practice?

15. What is the **root-mean-square (RMS) error** (Eq. 1.3)? Why divide by N and take the square root rather than just using E(w*) directly?

16. How does increasing the size of the data set affect overfitting (Figure 1.6)? What is the rough heuristic Bishop mentions for the minimum ratio of data points to model parameters, and why does he say it's unsatisfying?

### Regularization

17. What is **regularization**? Write out the regularized error function (Eq. 1.4) and explain the role of the penalty term lambda/2 * ||w||^2.

18. Why is the bias coefficient w_0 often excluded from the regularizer?

19. What are the other names for this technique? Specifically, what is it called in statistics (**shrinkage**, **ridge regression**) versus in neural networks (**weight decay**)?

20. Look at Table 1.2. How do the coefficients change as lambda increases from 0 to e^0 = 1? What does this tell you about what regularization is doing mechanically?

21. Using Figure 1.8, describe the effect of lambda on training error versus test error. What value of lambda gives the best generalization, and what happens at the two extremes (lambda -> 0 and lambda too large)?

### Model Complexity and Looking Ahead

22. What is **model selection** (or **model comparison**)? What two quantities — M and lambda — control model complexity in the examples Bishop gives?

23. What is a **validation set** (or **hold-out set**)? Why does Bishop say this approach can be "too wasteful of valuable training data"?

24. Bishop says the sum-of-squares error function is a special case of **maximum likelihood**, and that overfitting "can be understood as a general property of maximum likelihood." What does this foreshadow about the Bayesian approach?

25. What does Bishop mean when he says that in a Bayesian model, "the effective number of parameters adapts automatically to the size of the data set"? Why is this a more satisfying solution than the heuristic of requiring 5-10x more data points than parameters?

### Mathematical Structure

26. The polynomial y(x, w) = sum(w_j * x^j) is a **linear model** despite being a nonlinear function of x. What is the general definition of a linear model, and why does linearity in the parameters make optimization tractable?

27. The error function E(w) is quadratic in w. What does this imply about the shape of the error surface, the number of minima, and the existence of a closed-form solution?

28. Regularization adds a term proportional to ||w||^2. How does this change the geometry of the optimization problem? (Hint: think about the level curves of the penalty term versus the level curves of the error function.)

---

## Section 1.2: Probability Theory (pp. 32-52)

### The Rules of Probability

29. Bishop introduces probability through the example of two boxes (red and blue) containing colored fruit. What are the two **fundamental rules of probability** he derives from this example? Write them out.

> The two rules are the **sum rule** and the **product rule**. In the box/fruit example, Bishop imagines picking a box at random then picking a fruit from it, and counts frequencies across many trials. From the resulting joint probability table he derives:
>
> - **Sum rule:** p(X) = Σ_Y p(X, Y)
> - **Product rule:** p(X, Y) = p(Y|X) · p(X)
>
> Every other result in probability theory (including Bayes' theorem) follows from just these two rules.

30. What is the **sum rule** of probability? What does it mean to **marginalize** — i.e., what is a **marginal probability** and how is it obtained from a joint distribution?

> The sum rule says that if you have a joint distribution p(X, Y), you can recover the probability of X alone by summing (or integrating, for continuous variables) over all possible values of Y:
>
> p(X) = Σ_Y p(X, Y)
>
> The result p(X) is called a **marginal probability** because you have "marginalized out" Y — effectively collapsing the joint table by summing across one dimension. It tells you the overall probability of X regardless of what Y is doing.

31. What is the **product rule** of probability? How does it relate the **joint probability** p(X, Y) to the **conditional probability** p(Y|X) and the **marginal probability** p(X)?

> The product rule decomposes a joint probability into a conditional and a marginal:
>
> p(X, Y) = p(Y|X) · p(X)
>
> This says: the probability of X and Y occurring together equals the probability of X, times the probability of Y given that X has already occurred. It connects three objects — the **joint** p(X,Y), the **conditional** p(Y|X), and the **marginal** p(X). By symmetry you can also write p(X, Y) = p(X|Y) · p(Y).

32. Derive **Bayes' theorem** from the product rule. Identify each term: **prior**, **posterior**, **likelihood**, and the normalizing constant (sometimes called the **evidence**).

> From the product rule written two ways:
>
> - p(X, Y) = p(Y|X) · p(X)
> - p(X, Y) = p(X|Y) · p(Y)
>
> Set them equal and solve for p(Y|X):
>
> p(Y|X) = p(X|Y) · p(Y) / p(X)
>
> The terms:
> - **p(Y)** — the **prior**: what we believe about Y before seeing X
> - **p(X|Y)** — the **likelihood**: how probable the observed X is under each value of Y
> - **p(Y|X)** — the **posterior**: our updated belief about Y after observing X
> - **p(X)** — the **evidence** (normalizing constant): ensures the posterior sums to 1. Can be computed via the sum rule as p(X) = Σ_Y p(X|Y) · p(Y)

33. In the fruit box example, Bishop computes the probability that a piece of fruit is an orange and that the box was the blue box, given that we picked an orange. Walk through this calculation using Bayes' theorem. Why does the posterior differ from the prior?

> Setup: red box has 2 apples + 6 oranges; blue box has 3 apples + 1 orange. Boxes are chosen 40%/60% (red/blue). We pick an orange — what's the probability we chose the blue box?
>
> - Prior: p(blue) = 0.6, p(red) = 0.4
> - Likelihood: p(orange|blue) = 1/4, p(orange|red) = 6/8 = 3/4
> - Evidence: p(orange) = p(orange|red)·p(red) + p(orange|blue)·p(blue) = (3/4)(0.4) + (1/4)(0.6) = 0.3 + 0.15 = 0.45
> - Posterior: p(blue|orange) = p(orange|blue)·p(blue) / p(orange) = (0.25 × 0.6) / 0.45 = 0.15/0.45 = 1/3
>
> The posterior (1/3) is lower than the prior (0.6) because oranges are much more common in the red box, so observing an orange is evidence *against* the blue box.

34. What does Bishop mean when he says the denominator of Bayes' theorem "can be viewed as the normalization constant required to ensure that the sum of the conditional probability on the left-hand side... over all values of Y equals one"?

> The denominator p(X) ensures that when you sum the posterior p(Y|X) over all possible values of Y, the result is 1 (as any valid probability distribution must). You don't need to compute it independently — it's whatever constant makes the numerator sum to 1. This is why Bayes' theorem is often written as p(Y|X) ∝ p(X|Y) · p(Y), with the denominator treated as "just the normalizing constant."

35. Two variables X and Y are said to be **independent** if p(X, Y) = p(X)p(Y). What does independence imply for the conditional probability p(Y|X)? Why is independence such a powerful simplifying assumption?

> Two variables are **independent** if p(X, Y) = p(X)·p(Y). Substituting into the product rule gives p(Y|X) = p(Y) — knowing X tells you *nothing* about Y. Independence is powerful because it lets you factor joint distributions into simpler pieces. Instead of needing to model the full joint (which grows exponentially in the number of variables), you can work with each variable separately. In practice, true independence is rare, but conditional independence assumptions (as in Naive Bayes or graphical models) make complex problems tractable.

### Probability Densities

36. What is a **probability density** p(x) for a continuous variable? How does it differ from a probability — specifically, why can p(x) > 1 for some values of x?

37. The probability that x falls in an interval (a, b) is given by integrating p(x) from a to b. What two conditions must any valid probability density satisfy?

38. What is the **cumulative distribution function** P(x)? How is it related to the probability density p(x)?

39. If you perform a nonlinear change of variable x = g(y), how does the density transform? Why does Bishop emphasize that "the concept of the maximum of a probability density is dependent on the choice of variable"? What is the role of the **Jacobian factor**?

### Expectations and Covariances

40. Define the **expectation** (or **expected value**) of a function f(x) under a distribution p(x), for both discrete and continuous variables. How is it approximated in practice using a finite set of samples?

41. What is the **variance** var[f] of a function f(x)? Show that it can be written as E[f(x)^2] - E[f(x)]^2. Intuitively, what does the variance measure?

42. Define the **covariance** between two random variables x and y. What does it mean for two variables to have zero covariance, and how does this relate to (but differ from) independence?

### Bayesian Probabilities

43. Bishop distinguishes the **classical** (or **frequentist**) interpretation of probability from the **Bayesian** interpretation. What is the key philosophical difference? Why does Bishop argue the Bayesian view is more general?

44. In the Bayesian framework, how do we express uncertainty about model parameters (like w in curve fitting)? What is the role of the **prior** p(w), and how is it updated to give the **posterior** p(w|D) after observing data D?

45. State **Bayes' theorem** in the form used for parameter inference: p(w|D) = p(D|w)p(w) / p(D). What is the **likelihood function** p(D|w), and why does Bishop emphasize that it is "not a probability distribution over w"?

46. What does Bishop mean by the critique that frequentists make of the Bayesian approach — that the prior introduces subjectivity? How does he respond to this concern?

47. Bishop mentions that a common frequentist tool is the **bootstrap**. Briefly, what is the bootstrap and how does it estimate uncertainty? How does this compare to the Bayesian approach?

### The Gaussian Distribution

48. Write down the **Gaussian (normal) distribution** for a single continuous variable x, identifying the **mean** (mu) and **variance** (sigma^2). What is the **precision** (beta), and why is it sometimes preferred over the variance?

49. What are the key properties of the Gaussian? Specifically: it is always positive, it is normalized, and E[x] = mu, E[x^2] = mu^2 + sigma^2, var[x] = sigma^2. Why does Bishop derive these from scratch?

50. Write down the **multivariate Gaussian** for a D-dimensional vector x. What roles do the **mean vector** mu and **covariance matrix** Sigma play? What is |Sigma| in the normalization constant?

51. Explain the **maximum likelihood** procedure for estimating the parameters mu and sigma^2 of a Gaussian from observed data {x_1, ..., x_N}. What are the ML estimators mu_ML and sigma^2_ML?

52. What is the **bias** of the maximum likelihood estimator for sigma^2? Specifically, show (or state) that E[sigma^2_ML] = ((N-1)/N) * sigma^2. Why does this matter, and how is it corrected?

53. Bishop says the bias of the ML variance estimator is "an example of a phenomenon called bias and is related to the problem of over-fitting." Explain this connection. How does this bias behave as N grows?

### Curve Fitting Re-visited (Bayesian Lens)

54. In Section 1.2.5, Bishop re-derives polynomial curve fitting as a **maximum likelihood** problem. What probability model is assumed for the target variable t given x, w, and beta? Write out the likelihood function for a data set of N observations.

55. Show that maximizing the log-likelihood under a Gaussian noise model is equivalent to minimizing the sum-of-squares error function (Eq. 1.2). Why is this an important result?

56. Once w_ML is determined, how does Bishop also find the ML estimate for the noise precision beta? What does this tell you about the relationship between model fit and estimated noise?

57. Having obtained w_ML and beta_ML, how do we form the **predictive distribution** p(t|x, w_ML, beta_ML)? What is the form of this distribution?

### Bayesian Curve Fitting

58. In Section 1.2.6, Bishop introduces a **prior** distribution over the polynomial coefficients w. What form does this prior take, and what role does the hyperparameter alpha play?

59. Write out the **posterior** p(w|x, t, alpha, beta) proportional to the likelihood times the prior. Bishop says that for curve fitting we can determine w by finding the most probable value of w given the data — this is called **maximum a posteriori** (MAP). How does MAP relate to regularized least squares?

60. Show that taking a Gaussian prior over w and maximizing the posterior is equivalent to minimizing the regularized error function (Eq. 1.4) with lambda = alpha/beta. Why is this a profound connection?

61. In the fully Bayesian approach, Bishop says we should marginalize (integrate) over w rather than making point estimates. The resulting **predictive distribution** p(t|x, x, t) is obtained by integrating over all values of w weighted by their posterior probability. Why is this preferable to just using w_ML or w_MAP?

### Broader Themes and Practitioner Advice

62. Bishop argues that probability theory provides a "precise and quantitative" framework for handling uncertainty. Give two concrete examples from Section 1.2 where a non-probabilistic approach would fail or mislead.

63. Why does Bishop spend so much time connecting maximum likelihood to the sum-of-squares error function and Bayesian MAP to regularization? What is the pedagogical point about seemingly ad hoc techniques having principled foundations?

64. Bishop notes that the maximum likelihood estimate of the variance is biased, and connects this to overfitting more broadly. As a practitioner, what lesson should you draw about trusting maximum likelihood estimates from small data sets?

65. The progression in Chapter 1 goes: ad hoc curve fitting -> maximum likelihood -> MAP -> full Bayesian. Each step adds sophistication. Summarize the key benefit gained at each step and the cost (computational or conceptual) of moving to the next.
