# Effect size cheat sheet: which one, and is it small, medium or large?

A *p* value tells you if an effect is likely real. An **effect size** tells you **how big** it is. Journals and examiners expect both.

## Which effect size for which test?

| Test | Effect size | Small | Medium | Large |
|---|---|---|---|---|
| Independent t-test | Cohen's *d* (or Hedges' *g* for small samples) | 0.20 | 0.50 | 0.80 |
| Paired t-test | Cohen's *d*<sub>z</sub> | 0.20 | 0.50 | 0.80 |
| Mann-Whitney U, Wilcoxon | *r* = \|*z*\| / √*N* | .10 | .30 | .50 |
| Correlation | Pearson's *r*, Spearman's *r*<sub>s</sub> | .10 | .30 | .50 |
| ANOVA | η² or partial η² | .01 | .06 | .14 |
| ANOVA (for power analysis) | Cohen's *f* | .10 | .25 | .40 |
| Kruskal-Wallis | η²<sub>H</sub> = (*H* − *k* + 1) / (*N* − *k*) | .01 | .06 | .14 |
| Friedman | Kendall's *W* | .10 | .30 | .50 |
| Chi-square, smaller side has 2 categories (2 × 2, 2 × 3 ...) | φ (phi) or Cramér's *V* | .10 | .30 | .50 |
| Chi-square, smaller side has 3 categories | Cramér's *V* | .07 | .21 | .35 |
| Chi-square, smaller side has 4 categories | Cramér's *V* | .06 | .17 | .29 |
| Multiple regression | Cohen's *f*² | .02 | .15 | .35 |
| Logistic regression, 2 × 2 tables | Odds ratio (OR) | 1.68 | 3.47 | 6.71 |

The benchmarks come from Cohen (1988). The odds ratio values come from Chen, Cohen & Chen (2010) and hold when the outcome is rare (about 1%) in the reference group.

## Agreement and reliability

| Statistic | Interpretation |
|---|---|
| **Cohen's kappa** (Landis & Koch, 1977) | < .00 poor · .00–.20 slight · .21–.40 fair · .41–.60 moderate · .61–.80 substantial · .81–1.00 almost perfect |
| **ICC** (Koo & Li, 2016) | < .50 poor · .50–.75 moderate · .75–.90 good · > .90 excellent |
| **Cronbach's alpha** (common rule of thumb) | ≥ .70 acceptable · ≥ .80 good · ≥ .90 excellent (very high can mean repeated items) |

## Formulas

- Cohen's *d* = (*M*<sub>1</sub> − *M*<sub>2</sub>) / *SD*<sub>pooled</sub>, where *SD*<sub>pooled</sub> = √[((*n*<sub>1</sub> − 1)*SD*<sub>1</sub>² + (*n*<sub>2</sub> − 1)*SD*<sub>2</sub>²) / (*n*<sub>1</sub> + *n*<sub>2</sub> − 2)]
- Hedges' *g* = *d* × (1 − 3 / (4(*n*<sub>1</sub> + *n*<sub>2</sub>) − 9))
- Paired *d*<sub>z</sub> = mean of the differences / *SD* of the differences
- η² = *SS*<sub>effect</sub> / *SS*<sub>total</sub> · partial η² = *SS*<sub>effect</sub> / (*SS*<sub>effect</sub> + *SS*<sub>error</sub>)
- *r* (non-parametric) = \|*z*\| / √*N*, with *N* = total number of observations
- Cramér's *V* = √[χ² / (*N* × (min(rows, columns) − 1))]
- *f*² = *R*² / (1 − *R*²)

## Good to know

- These labels are **rough guides**, not laws. A "small" effect can matter a lot in medicine (e.g. mortality). Compare with earlier studies in your field when you can.
- In a one-way ANOVA, η² and partial η² are the same. In designs with more factors, say which one you report.
- Report the effect size **even when the result is not significant**. It helps the reader, and it is needed for meta-analyses and power analysis.

---

**Next:** [Which test should I use?](which-test.md) · [APA results templates](apa-results-templates.md) · [Free R examples that print the effect size for you](https://github.com/BiostatHelper/free-stats-r-examples)
