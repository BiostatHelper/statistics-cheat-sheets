# Which statistical test should I use?

Answer 3 questions, then find your row below.

1. **What is your goal?** Compare groups, look at a relationship, or predict an outcome?
2. **What type is your outcome?** Numeric (e.g. blood pressure), ordinal (e.g. pain 0-10, one Likert item) or categorical (e.g. yes/no)?
3. **Independent or paired?** Different people in each group (independent), or the same people measured more than once (paired / repeated)?

---

## 1. Compare groups: numeric outcome

| Groups | Independent groups | Same people (paired / repeated) |
|---|---|---|
| **2 groups** | Independent t-test (Welch's) <br> *non-parametric:* **Mann-Whitney U** | Paired t-test <br> *non-parametric:* **Wilcoxon signed-rank** |
| **3+ groups** | One-way ANOVA (Welch's ANOVA if group SDs differ a lot) + post hoc <br> *non-parametric:* **Kruskal-Wallis** + Dunn | Repeated-measures ANOVA <br> *non-parametric:* **Friedman** |
| **2 factors** (e.g. group × time) | Two-way ANOVA | Mixed ANOVA, or a linear mixed model |
| **1 group vs a known value** | One-sample t-test <br> *non-parametric:* one-sample Wilcoxon | |

## 2. Compare groups: categorical outcome

| Situation | Test |
|---|---|
| 2+ independent groups, outcome yes/no or categories | **Chi-square test of independence** |
| Same, but small numbers (expected count < 5 in a 2 × 2 table) | **Fisher's exact test** |
| Same people, yes/no before and after | **McNemar test** |
| Same people, yes/no measured 3+ times | Cochran's Q |
| One variable vs expected proportions | Chi-square goodness-of-fit, or binomial test |

## 3. Relationship between two variables

| Variables | Test |
|---|---|
| Two numeric, linear, no big outliers | **Pearson's r** |
| Ordinal, skewed or with outliers | **Spearman's rho** (or Kendall's tau for small samples with many ties) |
| Two categorical | Chi-square test (+ Cramér's V) |
| Agreement between 2 raters, categories | Cohen's kappa |
| Agreement / reliability, numeric scores | Intraclass correlation (ICC) |
| Internal consistency of a scale | Cronbach's alpha (or McDonald's omega) |

## 4. Predict an outcome (regression)

| Outcome | Model |
|---|---|
| Numeric | **Linear regression** |
| Yes/no (binary) | **Logistic regression** |
| Ordered categories | Ordinal logistic regression |
| Counts (number of events) | Poisson or negative binomial regression |
| Time until an event | Kaplan-Meier + log-rank test, **Cox regression** |
| Repeated measures / clustered data | Linear mixed model, GEE |

---

## Parametric or non-parametric?

- Normality is about **each group** (or the residuals), not the whole variable mixed together.
- Do not decide only by the Shapiro-Wilk test. With a large sample it flags tiny, harmless deviations. With a small sample it misses big ones. **Look at a histogram or Q-Q plot too.**
- With about 30+ per group, t-tests and ANOVA are fairly robust to non-normal data, because the means become close to normal.
- Use a non-parametric test when the outcome is ordinal, very skewed, has strong outliers, or the median is what you really care about.
- Welch's t-test is a safe default for 2 independent groups. It does not need equal variances and loses almost nothing when they are equal.
- One Likert item (1-5) is ordinal. A total score from many Likert items is usually treated as numeric.

## Common mistakes

- **Many t-tests instead of one ANOVA.** Each extra test raises the chance of a false positive.
- **An independent test on paired data** (or the other way round).
- **Writing "p = .000".** Software rounds. Write *p* < .001.
- **Chi-square on percentages.** It needs counts.
- **Only a p value.** Always report an effect size and a 95% confidence interval. See the [effect size guide](effect-sizes.md).
- **"p > .05 so the groups are the same."** No: it means you could not show a difference. It is not proof of no difference.
- **Correlation means cause.** It does not. And always look at the scatter plot.

---

**Next:** [How to write each result in APA style](apa-results-templates.md) · [Run the test in R](https://github.com/BiostatHelper/free-stats-r-examples)

Prefer a 1-page PDF? Free: [Which Statistical Test? chooser + APA sentences](https://shopifea.gumroad.com/l/free-which-statistical-test?utm_source=github)
