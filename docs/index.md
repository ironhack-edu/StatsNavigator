# Statistical Test Navigator

*One inferential workflow. Many statistical tests.*

All classical hypothesis tests follow the same workflow.

Once you understand that workflow, learning a new statistical test becomes much easier.

## The common hypothesis-testing workflow

```mermaid
flowchart TD;
    QUESTION["Research question"];
    PARAMETER["Identify the parameter of interest"];
    HYPOTHESES["Formulate H₀ and H₁"];
    ALPHA["Choose α"];
    STATISTIC["Compute the test statistic"];
    DISTRIBUTION["Identify its null distribution"];
    DECISION_METHOD{"Choose a decision method"};
    CRITICAL["Compare with critical value(s)"];
    PVALUE["Calculate the p-value"];
    DECISION["Make a statistical decision"];
    CONCLUSION["Draw a scientific conclusion"];

    QUESTION --> PARAMETER;
    PARAMETER --> HYPOTHESES;
    HYPOTHESES --> ALPHA;
    ALPHA --> STATISTIC;
    STATISTIC --> DISTRIBUTION;
    DISTRIBUTION --> DECISION_METHOD;
    DECISION_METHOD -->|"Critical-region approach"| CRITICAL;
    DECISION_METHOD -->|"p-value approach"| PVALUE;
    CRITICAL --> DECISION;
    PVALUE --> DECISION;
    DECISION --> CONCLUSION;

    classDef step fill:#e8f1fb,stroke:#2463a6,stroke-width:2px,color:#111;
    classDef choice fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111;
    classDef result fill:#e7f4ea,stroke:#2e7d32,stroke-width:2px,color:#111;

    class QUESTION,PARAMETER,HYPOTHESES,ALPHA,STATISTIC,DISTRIBUTION,CRITICAL,PVALUE step;
    class DECISION_METHOD choice;
    class DECISION,CONCLUSION result;
```

Although statistical tests differ in their assumptions, test statistics,
and probability distributions, they all follow the same inferential
workflow.

### What remains constant and what changes?

| Common to every hypothesis test                    | Depends on the statistical test               |
| -------------------------------------------------- | --------------------------------------------- |
| Define the research question                       | Test statistic                                |
| Formulate the null and alternative hypotheses      | Null distribution (t, z, F, χ², ...)          |
| Choose the significance level (\(\alpha\))         | Assumptions                                   |
| Compute the test statistic                         | Type of data                                  |
| Obtain either the critical value(s) or the p-value | Conditions under which the test is applicable |
| Make a statistical decision                        | Interpretation specific to the method         |

The goal of **StatNavigator** is to show that hypothesis tests share a
common inferential workflow. What changes from one method to another is
the test statistic, its null distribution, the underlying assumptions,
and the situations in which the method is appropriate.

Use the decision diagram to identify an appropriate statistical method,
then explore the method cards and conceptual guides to understand how
and why each procedure works.

## Choose a statistical method

```mermaid
%%{init: {"themeVariables": {"fontSize": "30px"}}}%%
flowchart LR
    START{"What do you want to analyse?"};

    START -->|"Mean"| MEAN{"How many samples or groups?"};
    START -->|"Proportion"| PROP{"How many groups?"};

    MEAN -->|"One sample"| ONE["One-sample t-test"];
    MEAN -->|"Two groups"| TWO{"What is the study design?"};
    MEAN -->|"Multiple groups"| MULTI{"How many factors?"};

    TWO -->|"Independent"| WELCH["Welch's t-test"];
    TWO -->|"Paired / related"| PAIRED["Paired t-test"];

    MULTI -->|"One factor"| ANOVA1["One-way ANOVA"];
    MULTI -->|"Two factors"| ANOVA2["Two-way ANOVA"];

    PROP -->|"Two independent groups"| PROP2["Two-proportions z-test"];

    click ONE "tests/one-sample-t-test/" "Open the One-sample t-test card";
    click PAIRED "tests/paired-t-test/" "Open the Paired t-test card";
    click WELCH "tests/welch-t-test/" "Open the Welch's t-test card";
    click ANOVA1 "tests/one-way-anova/" "Open the One-way ANOVA card";
    click ANOVA2 "tests/two-way-anova/" "Open the Two-way ANOVA card";
    click PROP2 "tests/two-proportions-z-test/" "Open the Two-proportions z-test card";

    classDef question fill:#e8f1fb,stroke:#2463a6,stroke-width:2px,color:#111;
    classDef feature fill:#fff3e0,stroke:#ef6c00,stroke-width:2px,color:#111;
    classDef method fill:#e7f4ea,stroke:#2e7d32,stroke-width:2px,color:#111;

    class START question;
    class MEAN,PROP,TWO,MULTI feature;
    class ONE,PAIRED,WELCH,ANOVA1,ANOVA2,PROP2 method;
```

The navigator is being progressively redesigned around the
**feature of interest**, the study design and the statistical
conditions required by each method.

The **Mean** branch is the first step in this redesign.
Further refinements, assumption checks and additional branches
will be incorporated progressively.

## Available methods

### Means

* [One-sample t-test](tests/one-sample-t-test.md)  
  Compare a sample mean against a reference value.

* [Paired t-test](tests/paired-t-test.md)  
  Compare the mean difference between two related measurements.

* [Welch's t-test](tests/welch-t-test.md)  
  Compare the means of two independent groups without assuming equal variances.

* [One-way ANOVA](tests/one-way-anova.md)  
  Compare the means of three or more independent groups defined by a single categorical factor.

* [Two-way ANOVA](tests/two-way-anova.md)  
  Evaluate the effects of two categorical factors simultaneously and determine whether they interact.

### Proportions

* [Two-proportions z-test](tests/two-proportions-z-test.md)  
  Compare the success probabilities of two independent groups.

---

## Concepts

Statistical methods are easier to apply correctly when their underlying
ideas are understood.

* [Statistical hypotheses](concepts/hypotheses.md)  
  Learn how to formulate null and alternative hypotheses, what rejecting
  or failing to reject a hypothesis means, and why the claim to be
  supported is normally placed in \(H_1\).

* [One-sided and two-sided tests](concepts/one-sided-and-two-sided-tests.md)  
  Learn how the alternative hypothesis determines the rejection region,
  the direction of the statistical test and the interpretation of the
  p-value.

* [Probability distributions](concepts/probability-distributions.md)  
  Learn why every test statistic is a random variable, why hypothesis
  tests require a null distribution, and how different probability
  distributions arise in statistical inference.

* [Computing probabilities with the CDF](concepts/computing-probabilities-with-cdf.md)  
  Learn how to compute probabilities to the left, to the right and
  between two values using the cumulative distribution function (CDF).

* [Computing critical values with the PPF](concepts/computing-critical-values-with-ppf.md)  
  Learn how to compute critical values for left-tailed, right-tailed and
  two-sided tests using the Percent Point Function (PPF).

* [Computing p-values](concepts/computing-p-values.md)  
  Learn how to compute and interpret p-values, and how they are used
  together with the significance level to make statistical decisions.

* [Computing confidence intervals](concepts/computing-confidence-intervals.md)  
  Learn how confidence intervals are constructed from a point estimate,
  the standard error and critical values obtained from the appropriate
  probability distribution.

* [Central Limit Theorem (CLT)](concepts/central-limit-theorem.md)  
  Learn how the Central Limit Theorem makes statistical inference
  possible by describing the sampling distribution of the sample mean.

* [Standard Error of the Mean (SEM)](concepts/standard-error-of-the-mean.md)  
  Learn how the Standard Error of the Mean quantifies the variability of
  sample means across repeated random samples.

* [Bessel's Correction](concepts/bessel-correction.md)  
  Learn why sample variance is divided by (n-1) instead of (n), and
  how Bessel's correction reduces the bias when estimating population
  variability.

* [Statistical Power](concepts/statistical-power.md)  
  Learn how statistical power measures the ability of a hypothesis test
  to detect real effects, and how it is influenced by sample size, effect
  size, variability and the significance level.

* [Statistical versus Practical Significance](concepts/statistical-versus-practical-significance.md)  
  Learn how to distinguish between statistical evidence and practical
  importance when interpreting the results of hypothesis tests.

* [Equivalence and Non-Inferiority](concepts/equivalence-and-non-inferiority.md)  
  Learn how equivalence and non-inferiority tests provide evidence that a
  difference is small enough to be practically acceptable.

*StatNavigator is under active development. Additional statistical methods
and conceptual guides will be added progressively.*

