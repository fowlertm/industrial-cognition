---
title: "Deep Learning: Foundations and Concepts — Comprehension Questions"
author: Christopher M. Bishop & Hugh Bishop
type: study-guide
created: 2026-03-13
tags: [deep-learning, textbook, comprehension-questions]
---

## Chapter 1: The Deep Learning Revolution

### Section 1.1: The Impact of Deep Learning

**Vocabulary**

1. Define *deep learning* as presented in the text. How does it relate to the broader field of *machine learning*?

2. What are *neural networks*, and what biological system originally inspired them?

3. Distinguish between *supervised learning*, *unsupervised learning*, and *reinforcement learning*. Give an example application of each.

4. What does Bishop mean by *generalization*? Why is it the central goal of machine learning rather than simply memorizing the training data?

5. What is the difference between *input variables* (also called *features*) and *target variables*? In supervised learning, which of these is provided during training and which must be predicted at test time?

6. What is a *training set* and how does it differ from a *test set*? Why is it important to evaluate a model on data it has not seen during training?

**Conceptual**

7. The text argues that deep learning solutions learned from data are "increasingly displacing traditional hand-crafted algorithms." What limitations of hand-crafted approaches make learned solutions preferable for tasks like image recognition or speech processing?

8. Bishop notes that the terms "machine learning" and "AI" are often used interchangeably today. What distinction, if any, does the text draw between them?

### Section 1.2: A Tutorial Example

#### 1.2.1 Polynomial Curve Fitting

**Vocabulary**

9. What is *polynomial curve fitting*? In the tutorial example, what is the form of the polynomial function y(x, **w**), and what role does the order *M* play?

10. Define the *sum-of-squares error function* (Equation 1.2). Why is minimizing this quantity a reasonable approach to fitting the polynomial to the data?

11. What is *overfitting*? Describe what happens to the polynomial fit as *M* increases — specifically, what goes wrong when M = 9 for a dataset of N = 10 points?

12. What is *root-mean-square (RMS) error*, and why does Bishop use it instead of the raw sum-of-squares error for comparing models of different complexity or datasets of different size?

13. Explain the key observation from Figure 1.6 (or its equivalent): how does training error behave as M increases versus test error? What does this divergence tell us about the model?

**Conceptual**

14. When fitting a high-order polynomial (M = 9) to N = 10 data points, the polynomial passes exactly through every training point yet performs terribly on test data. Explain in your own words why a perfect fit to the training data does not imply a good model.

15. The text shows that as the dataset size N increases, overfitting becomes less severe even for high-order polynomials. Why does more data help mitigate overfitting? Relate this to the ratio of parameters to data points.

16. Examine the coefficient values **w*** for polynomials of increasing order M. What pattern do you observe in the magnitude of the coefficients as M grows large, and why is this a symptom of overfitting?

#### 1.2.2 Regularization

**Vocabulary**

17. What is *regularization* in the context of polynomial curve fitting? Write out the modified error function that includes a regularization term (Equation 1.4).

18. What role does the *regularization coefficient* (lambda, or equivalently ln(lambda)) play? What happens when lambda is too large? Too small?

19. The text uses the term *shrinkage* (from statistics) and *weight decay* (from neural networks) for this technique. What do both terms refer to?

**Conceptual**

20. The regularization term penalizes large coefficient values. Explain intuitively why discouraging large coefficients helps prevent overfitting.

21. Compare the fitted curves for ln(lambda) = -18 (mild regularization) and ln(lambda) = 0 (strong regularization). Which produces a better fit and why? What does this tell you about the need to tune the regularization strength?

#### 1.2.3 Model Complexity

**Vocabulary**

22. What is a *validation set* (also called a *hold-out set*), and how is it used to select between models of different complexity?

23. Define *cross-validation*. Why might it be preferred over a simple train/validation split, especially when data is scarce?

**Conceptual**

24. The chapter presents two approaches to controlling model complexity: (a) choosing the polynomial order M, and (b) fixing a high M but using regularization. Compare these two approaches. Are they fundamentally different strategies, or two sides of the same coin?

25. Why is it invalid to use the test set for model selection (e.g., choosing M or lambda)? What problem arises if you do?

### Section 1.3: A Brief History of Machine Learning

**Vocabulary**

26. What is a *perceptron*, and who introduced it? What class of problems can a single perceptron solve, and what critical limitation did Minsky and Papert demonstrate?

27. Define *feed-forward neural networks*. What distinguishes them from networks with feedback connections?

28. What are *hidden units* in a neural network? Why are they called "hidden"?

29. What is an *activation function*? Why must it be differentiable for training via gradient-based methods?

30. Define *error backpropagation*. What problem does it solve, and who is credited with popularizing it for neural networks?

31. What is *stochastic gradient descent*? Why is it described as both the simplest and the most prevalent optimization algorithm in machine learning?

32. What are *prior knowledge* and *inductive biases*? Give an example of each — one explicit (built into the model architecture) and one implicit (arising from the mathematical framework).

33. What are *kernel methods* and *support vector machines (SVMs)*? Why did they become dominant in the 1990s and 2000s before deep learning's resurgence?

34. Distinguish between *feature extraction* (hand-crafted) and *representation learning* (learned). Why is the ability to learn features directly from raw data considered a major advantage of deep learning?

35. What is a *convolutional neural network (CNN)*? What architectural inductive bias does it encode, and why is this appropriate for image data?

36. What is *transfer learning*? How does it relate to the concept of *foundation models*?

37. What are *large language models (LLMs)* and *transformers*? What breakthrough capability enabled their rise?

**Conceptual**

38. The text describes a "winter" period for neural networks after Minsky and Papert's 1969 critique of perceptrons. What was the critique, and why did it take until the mid-1980s for the field to recover? What key insight resolved the limitation?

39. Bishop identifies three factors that drove the deep learning revolution starting around 2010: large datasets, powerful GPUs, and algorithmic advances. Explain why each of these was necessary — would any two of the three have been sufficient without the third?

40. The chapter notes that early neural network research was "originally inspired by mechanisms of learning and information processing in the human brain," but that the field later "moved beyond a focus on neurobiological inspiration and developed a more rigorous and principled foundation." What does Bishop mean by this shift? What replaced the biological analogy as the theoretical grounding?

41. The text claims that "although the field itself can be expected to continue its rapid advance, these foundations and concepts are likely to stand the test of time." What kinds of foundational ideas does Bishop have in mind? Why might the underlying principles be more stable than the specific architectures or models?

### Cross-Cutting Questions

43. Chapter 1 introduces the polynomial curve fitting example as a "tutorial" that previews themes developed throughout the rest of the book. Identify at least three themes from this example that you expect to recur in later chapters (e.g., the tension between model capacity and generalization, the role of regularization, the importance of probabilistic thinking).

44. Consider the progression from perceptrons (1950s-60s) to modern transformers and LLMs. What are the key conceptual continuities across this history? What fundamentally changed?

45. Bishop states that learning from data "involves background assumptions, sometimes called *prior knowledge* or *inductive biases*." Relate this idea to the polynomial curve fitting example: what assumptions are you implicitly making when you choose a polynomial of order M to fit the data?

## Chapter 2: Probabilities

### Section 2.1: The Rules of Probability

#### 2.1.1 A Medical Screening Example

**Vocabulary**

46. What is a *false positive*? What is a *false negative*? In the cancer screening example, what are the specific rates for each?

**Conceptual**

47. Before deriving any rules, Bishop sets up two questions about the cancer screening scenario: (1) What is the probability someone will test positive? (2) Given a positive test, what is the probability they actually have cancer? Why does he emphasize that these are *different* questions — what makes the second one harder than the first?

#### 2.1.2 The Sum and Product Rules

**Vocabulary**

48. What is a *random variable* (or *stochastic variable*)? In the cancer example, what two random variables are introduced?

49. Define the *joint probability* p(X = xᵢ, Y = yⱼ). In terms of the counting argument Bishop uses (Figure 2.4), how is it computed from nᵢⱼ and N?

50. What is a *marginal probability*? Why is it called "marginal"? Write out the *sum rule of probability* (Equation 2.8) and explain what operation it describes.

51. Define *conditional probability* p(Y = yⱼ | X = xᵢ). Using the grid in Figure 2.4, explain how it is computed from nᵢⱼ and cᵢ. Why does Bishop divide by cᵢ rather than N?

52. Write out the *product rule of probability* (Equation 2.9). Show how it follows from the definitions of joint probability and conditional probability — specifically, how does the derivation chain nᵢⱼ/N = (nᵢⱼ/cᵢ) · (cᵢ/N)?

**Conceptual**

53. Bishop derives the sum and product rules from a frequentist counting argument (nᵢⱼ trials in a grid). He notes this implicitly assumes N → ∞. Why is this limit necessary — what goes wrong if N is small?

54. Verify that the conditional probabilities p(Y = yⱼ | X = xᵢ) are correctly normalized, i.e., that they sum to 1 over all values of j. Why is this normalization important?

55. Bishop introduces compact notation — writing p(X) instead of p(X = xᵢ) — and notes this is acceptable "provided that the interpretation is clear from the context." What ambiguity could arise from this shorthand? Can you think of a case where p(X) and p(X = xᵢ) might be confused?

#### 2.1.3 Bayes' Theorem

**Vocabulary**

56. State *Bayes' theorem* (Equation 2.10). Which quantities appear on each side, and what symmetry property of joint probability is used to derive it?

57. The denominator p(X) in Bayes' theorem can be expanded using the sum rule as p(X) = Σ_Y p(X|Y)p(Y) (Equation 2.11). Why does Bishop describe this denominator as a *normalization constant*? What does it ensure?

**Conceptual**

58. Bayes' theorem relates p(Y|X) to p(X|Y) — it "reverses" the direction of conditioning. Why is this reversal useful in practice? Think of a situation where p(X|Y) is easy to know but p(Y|X) is what you actually want.

59. In Figure 2.5, Bishop illustrates marginal and conditional distributions using a histogram of 60 data points. Explain in your own words how the marginal p(X) and the conditional p(X|Y=1) differ — what subset of the data does each one use?

#### 2.1.4 Medical Screening Revisited

**Conceptual**

60. Walk through the calculation of p(T=1) = 0.0387 (Equation 2.20). Identify where the sum rule and the product rule are each used. Why is the overall probability of a positive test (~4%) so much higher than the prevalence of cancer (1%)?

61. Walk through the Bayes' theorem calculation that yields p(C=1|T=1) ≈ 0.23 (Equation 2.22). Many people find it surprising that a "90% accurate" test yields only a 23% probability of cancer given a positive result. Explain in your own words why the posterior probability is so much lower than the test's sensitivity.

62. The text notes that the low prior probability of cancer (1%) is the key factor. If the prior prevalence were 10% instead of 1%, how would the posterior p(C=1|T=1) change? Would you expect the result to be closer to 90%? (You can compute this or reason qualitatively.)

#### 2.1.5 Prior and Posterior Probabilities

**Vocabulary**

63. Define *prior probability* and *posterior probability* in the context of Bayes' theorem. In the cancer example, which quantity is the prior and which is the posterior?

**Conceptual**

64. Bishop writes: "Although the test provides strong evidence of cancer, this has to be combined with the prior probability using Bayes' theorem to arrive at the correct posterior probability." Explain why evidence alone is insufficient — why must it always be weighed against the prior?

65. The prior p(C=1) = 0.01 represents our belief *before* seeing the test. After observing a positive test, the posterior rises to 0.23. If the person then took a *second* independent test and it was also positive, how would you update further? What would serve as the "prior" for the second update?

#### 2.1.6 Independent Variables

**Vocabulary**

66. What does it mean for two random variables X and Y to be *independent*? Write the condition in terms of the joint distribution.

67. If X and Y are independent, what does the product rule tell us about p(Y|X)? Explain why this makes intuitive sense.

**Conceptual**

68. In the cancer screening example, Bishop notes that if the test result T were independent of cancer status C, then p(C|T) = p(C) — observing the test would tell us nothing. Explain why a diagnostic test *must* violate independence to be useful.

69. Independence means p(X,Y) = p(X)p(Y). Is the converse of independence — that p(X,Y) ≠ p(X)p(Y) implies dependence — always true? Can two variables be dependent yet have their marginals appear unrelated in certain ways?

### Section 2.2: Probability Densities

**Vocabulary**

70. Why can't we directly assign a probability to a specific value of a continuous variable? What concept does Bishop introduce instead, and how is it defined?

71. What is a *probability density* p(x)? Explain the relationship p(x)δx ≈ P(x falls in (x, x+δx)) for small δx. What two conditions (Equations 2.24-2.25) must any valid probability density satisfy?

72. What is the *cumulative distribution function* P(z) (Equation 2.26)? What is its relationship to the probability density — specifically, what does P'(x) = p(x) mean?

73. The text notes that probability densities can be greater than 1 for some values of x (unlike discrete probabilities). Why is this not a contradiction? What quantity must remain bounded by 1?

**Conceptual**

74. Bishop states that the sum and product rules, as well as Bayes' theorem, carry over to continuous variables — sums simply become integrals. He mentions that formal justification requires *measure theory* but offers an informal argument: divide the real line into intervals of width Δ, apply discrete rules, and take Δ → 0. Explain this limiting argument in your own words. What subtleties might this informal approach gloss over?

75. The text defines joint probability densities over vectors x = (x₁, ..., x_D). Write out the continuous versions of the sum rule (Equation 2.29) and product rule (Equation 2.30). How do they differ from their discrete counterparts?

#### 2.2.1 Example Distributions

**Vocabulary**

76. Why is a constant distribution p(x) = c over the entire real line called *improper*? What constraint does it violate?

77. Define the *uniform distribution* over (c, d) (Equation 2.33). Why must p(x) = 1/(d−c) in this interval?

78. Write out the *exponential distribution* (Equation 2.34). What constraint does it impose on x, and what role does the parameter λ play?

79. What is the *Laplace distribution* (Equation 2.35), and how does it differ from the exponential distribution? What do the parameters µ and γ control?

80. What is the *Dirac delta function* δ(x−µ) (Equation 2.36)? Why does Bishop describe it as "an infinitely narrow and infinitely tall spike"? In what sense is it a valid probability density?

81. Define the *empirical distribution* (Equation 2.37). How does it use the Dirac delta function to represent a finite data set D = {x₁, ..., x_N} as a probability density?

#### 2.2.2 Expectations and Covariances

**Vocabulary**

82. What is the *expectation* (or *expected value*) E[f] of a function f(x) under a distribution p(x)? Write the formula for both the discrete case (Equation 2.38) and the continuous case (Equation 2.39).

83. How can the expectation be approximated from a finite sample of N points (Equation 2.40)? Under what condition does this approximation become exact?

84. What is a *conditional expectation* E_x[f|y] (Equations 2.42-2.43)? Why is it a function of y rather than a single number?

85. Define the *variance* var[f] (Equation 2.44). What does it measure? Show that it can be rewritten as var[f] = E[f²] − (E[f])² (Equation 2.45).

86. Define the *covariance* cov[x, y] (Equation 2.47). What does it measure about the relationship between two variables? What does it equal when x and y are independent?

87. When x and y are vectors rather than scalars, the covariance becomes a *matrix* (Equation 2.48). What are the dimensions of this matrix, and what does each entry represent?

**Conceptual**

88. Bishop uses subscript notation E_x[f(x,y)] to clarify which variable is being averaged over. Why is this important — what would be ambiguous about simply writing E[f(x,y)]?

89. The variance formula var[f] = E[f²] − (E[f])² (Equation 2.45) is sometimes more convenient than the definition var[f] = E[(f − E[f])²]. In what practical situation might the alternative form be easier to compute?

90. The text states that if x and y are independent, their covariance is zero. Is the converse true — does zero covariance imply independence? If not, what does zero covariance actually tell you?

### Section 2.3: The Gaussian Distribution

**Vocabulary**

91. Write out the formula for the *Gaussian* (or *normal*) distribution N(x|µ, σ²) (Equation 2.49). Identify the two parameters and their names: *mean* and *variance*.

92. What is the *standard deviation* σ? What is the *precision* β, and how does it relate to the variance?

93. What is the *mode* of a distribution? For a Gaussian, how does the mode relate to the mean?

**Conceptual**

94. Bishop states that the Gaussian distribution "arises naturally from the concept of maximum entropy and from the perspective of the central limit theorem." Without going into detail (these are covered later), explain intuitively why a distribution that arises from summing many independent random effects might tend toward a bell curve.

#### 2.3.1 Mean and Variance

**Vocabulary**

95. What is the *first-order moment* of a distribution? The *second-order moment*? Show how the variance σ² follows from the relationship var[x] = E[x²] − (E[x])² applied to the Gaussian (Equations 2.52-2.54).

#### 2.3.2 Likelihood Function

**Vocabulary**

96. What does it mean for data points to be *independent and identically distributed* (*i.i.d.* or *IID*)? Why does the i.i.d. assumption allow us to write the joint probability of the data set as a product (Equation 2.55)?

97. What is the *likelihood function* (Equation 2.55)? How does it differ conceptually from a probability distribution — what are we treating as fixed and what as variable?

98. What is *maximum likelihood*? Bishop notes it might seem strange to maximize "the probability of the data given the parameters" rather than "the probability of the parameters given the data." What is the alternative he alludes to, and why does he defer it?

99. What is the *log likelihood* (Equation 2.56), and why is it used instead of the likelihood itself? Bishop gives two reasons — one mathematical and one numerical. What are they?

100. What is *density estimation*? Why does Bishop say it is "fundamentally ill-posed" without constraints on the form of the distribution?

**Conceptual**

101. Derive (or verify) the maximum likelihood estimate for the mean, µ_ML = (1/N)Σxₙ (Equation 2.57). Why is it intuitive that the best estimate of the mean is the sample average?

102. The maximum likelihood estimate for the variance, σ²_ML = (1/N)Σ(xₙ − µ_ML)² (Equation 2.58), uses µ_ML rather than the true mean µ. Bishop notes that the solution for µ "decouples" from that for σ². What does he mean — why can you solve for µ first and then plug it in to solve for σ²?

103. Figure 2.9 illustrates the likelihood as a product of density values at each data point. Explain why maximizing this product is equivalent to finding the Gaussian that "best explains" the observed data. What would happen to the likelihood if the Gaussian were centered far from the data?

#### 2.3.3 Bias of Maximum Likelihood

**Vocabulary**

104. What is *bias* in the context of an estimator? State the key results: E[µ_ML] = µ (Equation 2.59) and E[σ²_ML] = ((N−1)/N)σ² (Equation 2.60). Which estimator is biased and in which direction?

105. What is the *unbiased* variance estimator σ̃² (Equation 2.63)? Why does dividing by (N−1) instead of N correct the bias?

**Conceptual**

106. Figure 2.10 provides the intuition for why σ²_ML is biased: the variance is measured relative to µ_ML, which is itself fitted to the data. Explain in your own words why measuring spread around a fitted center systematically underestimates the true spread. (Hint: think about what happens when the sample mean lands slightly off from the true mean.)

107. Bishop states that the bias becomes less significant as N increases and that for large N it is not a serious problem for the Gaussian case. Why does the factor (N−1)/N approach 1 for large N? In what sense is this bias "much more severe" for complex models with many parameters?

108. The text notes that "the issue of bias in maximum likelihood is closely related to the problem of over-fitting." Explain this connection. How does a model that fits its parameters too closely to a specific data set (overfitting) relate to an estimator that systematically gets the wrong answer when averaged over data sets (bias)?
