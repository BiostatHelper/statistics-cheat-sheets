# APA results templates (APA 7) for common statistical tests

Copy the sentence, fill the blanks ( __ ) with your numbers, change the words in [brackets].
Every template has a "significant" version. For a non-significant result, see the end of the page.

## APA number rules in 30 seconds

- Statistical symbols are *italic*: *M*, *SD*, *t*, *F*, *p*, *r*, *n*, *N*, *U*, *z*.
- **No leading zero** for values that can not be bigger than 1: *p* = .032, *r* = .45, η² = .12. But *M* = 0.85, *d* = 0.62.
- Give the exact *p* value with 2 or 3 decimals (*p* = .043). When it is very small write *p* < .001, never *p* = .000.
- Most statistics: 2 decimals. Always give the degrees of freedom.
- Always add an **effect size**, and a **95% CI** when you can.
- Use the mean and SD for t-tests and ANOVA. Use the median and IQR for non-parametric tests.

---

## Compare 2 groups

**Independent-samples t-test (Welch's)**
> Participants in the [group 1] group (*M* = __, *SD* = __) had significantly higher [outcome] than those in the [group 2] group (*M* = __, *SD* = __), *t*(__) = __, *p* = __, *d* = __, 95% CI [__, __].

**Paired-samples t-test**
> [Outcome] increased significantly from [time 1] (*M* = __, *SD* = __) to [time 2] (*M* = __, *SD* = __), *t*(__) = __, *p* = __, *d*<sub>z</sub> = __, 95% CI of the mean difference [__, __].

**Mann-Whitney U test**
> [Outcome] was significantly higher in the [group 1] group (*Mdn* = __, *IQR* = __) than in the [group 2] group (*Mdn* = __, *IQR* = __), *U* = __, *z* = __, *p* = __, *r* = __.

**Wilcoxon signed-rank test**
> A Wilcoxon signed-rank test showed that [outcome] was significantly higher at [time 2] (*Mdn* = __) than at [time 1] (*Mdn* = __), *z* = __, *p* = __, *r* = __.

## Compare 3 or more groups

**One-way ANOVA**
> There was a significant effect of [factor] on [outcome], *F*(__, __) = __, *p* = __, η² = __. Tukey post hoc tests showed that the [group A] group (*M* = __, *SD* = __) scored significantly higher than the [group B] group (*M* = __, *SD* = __), *p* = __.

**Welch's ANOVA** (when group SDs differ a lot)
> Welch's ANOVA showed a significant difference in [outcome] between the groups, *F*(__, __) = __, *p* = __. Games-Howell post hoc tests showed that ...

**Repeated-measures ANOVA**
> Mauchly's test showed that the assumption of sphericity was violated, χ²(__) = __, *p* = __, so Greenhouse-Geisser corrected results are reported (ε = __). [Outcome] changed significantly across [time points], *F*(__, __) = __, *p* = __, partial η² = __.

**Kruskal-Wallis test**
> A Kruskal-Wallis test showed a significant difference in [outcome] between the [k] groups, *H*(__) = __, *p* = __, η²<sub>H</sub> = __. Dunn's post hoc tests with Holm correction showed that [group A] (*Mdn* = __) differed from [group B] (*Mdn* = __), *p* = __.

**Friedman test**
> A Friedman test showed that [outcome] differed significantly across the [k] time points, χ²<sub>F</sub>(__) = __, *p* = __, Kendall's *W* = __.

## Categorical outcome

**Chi-square test of independence**
> There was a significant association between [variable 1] and [variable 2], χ²(__, *N* = __) = __, *p* = __, Cramér's *V* = __. [Outcome] was more common in the [group 1] group (__%) than in the [group 2] group (__%).

**Fisher's exact test**
> Because some expected counts were below 5, Fisher's exact test was used. [Outcome] was significantly more common in the [group 1] group (__/__, __%) than in the [group 2] group (__/__, __%), *p* = __, OR = __, 95% CI [__, __].

**McNemar test**
> A McNemar test showed a significant change in [outcome] from [time 1] (__%) to [time 2] (__%), χ²(1, *N* = __) = __, *p* = __.

## Relationship

**Pearson correlation** (df = *N* − 2)
> There was a strong, positive correlation between [variable 1] and [variable 2], *r*(__) = __, *p* = __, 95% CI [__, __].

**Spearman correlation**
> There was a moderate, negative correlation between [variable 1] and [variable 2], *r*<sub>s</sub>(__) = __, *p* = __.

## Regression

**Linear regression**
> The model explained __% of the variance in [outcome], *R*² = __, adjusted *R*² = __, *F*(__, __) = __, *p* = __. [Predictor] was a significant predictor, *b* = __, 95% CI [__, __], *t*(__) = __, *p* = __.

**Logistic regression**
> The model was significant, χ²(__) = __, *p* = __, Nagelkerke *R*² = __. [Predictor] was associated with higher odds of [outcome], OR = __, 95% CI [__, __], *p* = __.

---

## Non-significant results

Say what you found, not what you could not prove. Still give the numbers and the effect size.

> There was no significant difference in [outcome] between the [group 1] group (*M* = __, *SD* = __) and the [group 2] group (*M* = __, *SD* = __), *t*(__) = __, *p* = __, *d* = __, 95% CI [__, __].

Avoid: "the groups were the same", "the treatment had no effect", "a trend towards significance".

---

**Run the test and get the sentence automatically:** [free R examples](https://github.com/BiostatHelper/free-stats-r-examples) · [12 tests in R + SPSS, free](https://shopifea.gumroad.com/l/thesis-statistics-r-spss-templates?utm_source=github)
**Word templates for a thesis results chapter:** [Thesis Statistics Reporting Kit, free](https://shopifea.gumroad.com/l/thesis-statistics-reporting-kit?utm_source=github)
