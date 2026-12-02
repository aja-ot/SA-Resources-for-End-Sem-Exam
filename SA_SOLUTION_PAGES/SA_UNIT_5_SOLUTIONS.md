# Unit V — Hypothesis Testing and ANOVA — Complete Question Answers (Q101–Q125)
[Back to solution hub](SA_SOLUTION_HUB.html)

## Q101
**Question:** Define null and alternative hypotheses with a testing example.

**Answer:**
$H_0$ states no difference/effect; $H_1$ states a difference/effect.
   Example: $H_0:\mu=50$, $H_1:\mu\ne50$. Example only: observed data can
   lead to rejection or failure to reject.

## Q102
**Question:** Define Type I and Type II errors and write their probabilities.

**Answer:**
Type I $\alpha=P(\text{reject }H_0\mid H_0\text{ true})$.
   Type II $\beta=P(\text{do not reject }H_0\mid H_1\text{ true})$.

## Q103
**Question:** Define significance level, confidence level and power.

**Answer:**
Significance level is $\alpha$; confidence level is $1-\alpha$;
   power is $1-\beta=P(\text{reject }H_0\mid H_1)$.

## Q104
**Question:** Define critical region and critical value.

**Answer:**
Critical region is the set of statistic values leading to rejection.
   The critical value is its boundary. Example: reject $H_0$ if
   $|z|>z_{\alpha/2}$.

## Q105
**Question:** State when a one-sample t-test is preferred to a z-test.

**Answer:**
Use one-sample t when population SD is unknown and data are approximately
   normal, especially for small $n$. Formula:
   $t=(\bar x-\mu_0)/(s/\sqrt n)$, $df=n-1$.

## Q106
**Question:** Write the chi-square goodness-of-fit statistic and its symbols.

**Answer:**
$\chi^2=\sum(O-E)^2/E$. $O$ is observed frequency, $E$ is expected
   frequency. Large differences make $\chi^2$ large.

## Q107
**Question:** Write the F statistic for comparing two variances.

**Answer:**
Place the larger variance in numerator:
   $F=s_1^2/s_2^2$. $H_0:\sigma_1^2=\sigma_2^2$.

## Q108
**Question:** State the Fisher Z transformation purpose.

**Answer:**
Fisher $Z=\frac12\ln[(1+r)/(1-r)]$. It converts correlation to an
   approximately normal statistic for inference on population correlation.

## Q109
**Question:** State one-way ANOVA hypotheses and the F-ratio.

**Answer:**
$H_0:\mu_1=\mu_2=\cdots=\mu_k$;
   $H_1:$ at least one mean differs. $F=MS_B/MS_W$.

## Q110
**Question:** State the two-way ANOVA factors and explain interaction.

**Answer:**
Two-way ANOVA has row and column factors and optionally interaction.
   Interaction means the effect of one factor changes across levels of the other.

## Q111
**Question:** Make a decision table for p-value versus alpha and interpret both rows.

**Answer:**
| p-value result | Decision | Meaning |
   |---|---|---|
   | $p<\alpha$ | reject $H_0$ | evidence against $H_0$ |
   | $p\ge\alpha$ | do not reject $H_0$ | insufficient evidence against $H_0$ |
   “Do not reject” is not proof that $H_0$ is true.

## Q112
**Question:** Compare z-test and t-test by variance knowledge, sample size and distribution.

**Answer:**
z-test uses known population variance and/or large-sample normal
   approximation. t-test uses unknown population variance and estimated $s$.
   z uses normal distribution; t uses $df=n-1$ for one mean.

## Q113
**Question:** Explain chi-square goodness-of-fit versus independence in a table.

**Answer:**
| Goodness of fit | Independence |
   |---|---|
   | one variable against known pattern | two variables in contingency table |
   | $df=k-1-s$ | $df=(r-1)(c-1)$ |
   | tests distribution | tests association |

## Q114
**Question:** Explain why expected frequencies are calculated before chi-square.

**Answer:**
Expected frequencies represent counts predicted by $H_0$.
   Independence expected cells are
   $E=(\text{row total})(\text{column total})/\text{grand total}$.
   They must be used before every $(O-E)^2/E$ term.

## Q115
**Question:** Write a one-way ANOVA table with SS, df, MS and F columns.

**Answer:**
One-way table:

   | Source | SS | df | MS | F |
   |---|---:|---:|---:|---:|
   | Between | $SS_B$ | $k-1$ | $SS_B/(k-1)$ | $MS_B/MS_W$ |
   | Within | $SS_W$ | $N-k$ | $SS_W/(N-k)$ | — |
   | Total | $SS_T$ | $N-1$ | — | — |

## Q116
**Question:** Explain between-group and within-group variation with a labelled flow.

**Answer:**
Between variation measures differences of group means from grand mean.
   Within variation measures differences of observations from their own group mean.
   Flow: $SS_B,df_B,MS_B$ and $SS_W,df_W,MS_W$, then
   $F=MS_B/MS_W$.

## Q117
**Question:** Compare F-test and ANOVA even though both use an F ratio.

**Answer:**
F-test compares two variances; ANOVA compares several group means using
   between/within variance. F-test has two variances and two df values.
   ANOVA has group means and $k-1,N-k$ df.

## Q118
**Question:** Explain Fisher Z’s approximate normality and its use for testing correlation.

**Answer:**
Fisher Z changes correlation scale to an approximately normal scale.
   $Z_r=0.5\ln[(1+r)/(1-r)]$ and
   $SE(Z_r)=1/\sqrt{n-3}$. This supports confidence intervals and tests.

## Q119
**Question:** A sample has n=16, mean=52, s=4; test H0: μ=50 at 5% two-tailed using a t-test, showing type, symbols, substitution, df, decision and meaning.

**Answer:**
**Kind:** two-tailed one-sample t-test.
   Given $n=16,\bar x=52,s=4,\mu_0=50,\alpha=0.05$.
   $SE=4/\sqrt{16}=1$.
   $t=(52-50)/1=2.00,\ df=15$.
   Two-tailed critical value is approximately $2.131$.
   Since $|2.00|<2.131$, do not reject $H_0$.
   Insufficient evidence at 5% that the population mean differs from 50.
   If a changed sample mean becomes 53, t $=3$ and the decision would reject.

## Q120
**Question:** Observed counts are (18,22,20,20) under equal expected proportions. Perform a chi-square goodness-of-fit test, show E, each contribution, df, decision and interpretation.

**Answer:**
Equal expected count $=80/4=20$.

   | O | E | $(O-E)^2/E$ |
   |---|---|---|
   | 18 | 20 | 4/20=0.2 |
   | 22 | 20 | 4/20=0.2 |
   | 20 | 20 | 0 |
   | 20 | 20 | 0 |

   $\chi^2=0.4$, $df=4-1=3$.
   Critical chi-square at 5% is $7.815$. Since $0.4<7.815$, do not reject
   equal-proportion $H_0$. Changing observed counts changes every contribution.

## Q121
**Question:** Two independent samples have s1²=25, n1=10 and s2²=16, n2=12. Perform an F-test at 5%, placing the larger variance in the numerator and stating the changed-order rule.

**Answer:**
**Kind:** two-sample variance F-test.
   Larger variance $25$ is numerator:
   $F=25/16=1.5625$.
   $df_1=10-1=9,df_2=12-1=11$.
   Typical 5% upper critical value for $F(9,11)$ is about 2.90.
   Since $1.5625<2.90$, do not reject equal-variance $H_0$.
   If the larger variance belongs to the second sample, swap numerator and df.

## Q122
**Question:** Test a reported sample correlation r=0.6 from n=20 using Fisher Z at the 5% level; show transformation, standard error, statistic, decision and interpretation.

**Answer:**
Given $r=0.6,n=20$.
   $Z_r=0.5\ln(1.6/0.4)=0.5\ln4=0.693147$.
   $SE=1/\sqrt{20-3}=1/\sqrt17=0.242535$.
   Testing $H_0:\rho=0$: $Z=0.693147/0.242535=2.858$.
   At 5% two-tailed, critical value $=1.96$. Since $2.858>1.96$, reject
   $H_0$; sample evidence indicates nonzero population correlation.
   Testing a value other than zero requires transforming that value first.

## Q123
**Question:** Groups are A=(8,9,10), B=(5,6,7), C=(9,10,11). Complete one-way ANOVA, show group/grand means, SSB, SSE, df, MS, F and the conclusion.

**Answer:**
Group means: $A=9,B=6,C=10$; grand mean $=25/3=8.333$.
   $SS_B=3(9-8.333)^2+3(6-8.333)^2+3(10-8.333)^2=26$.
   Within deviations give $SS_W=2+2+2=6$.
   $df_B=3-1=2,df_W=9-3=6$.
   $MS_B=26/2=13,MS_W=6/6=1,F=13$.
   $F_{0.05}(2,6)\approx5.14$; reject equal-means $H_0$.
   Conclusion: at least one group mean differs. ANOVA does not identify which
   pair differs without a post-hoc test.

## Q124
**Question:** A 2×3 table of observed frequencies is supplied. Perform a chi-square independence test, calculate expected cells, contributions, df and decision.

**Answer:**
**Kind:** chi-square independence test. No observed contingency table is
   supplied, so exact expected cells cannot be calculated. Universal procedure:

   1. Row total, column total and grand total.
   2. $E_{ij}=R_iC_j/N$.
   3. Check $\chi^2=\sum(O-E)^2/E$.
   4. $df=(r-1)(c-1)$.
   5. Compare with $\chi^2_{\alpha,df}$.
   6. Reject independence if the statistic exceeds the critical value.

   For a $2\times3$ table, $df=(2-1)(3-1)=2$.
   Changed cell counts change all expected cells and contributions, but not the
   row/column formula or df.

## Q125
**Question:** For a two-way ANOVA table with replication supplied in the question, calculate row, column and interaction sums of squares, all df and F ratios; interpret each factor separately and state the interaction decision.

**Answer:**
**Kind:** two-way ANOVA with replication.
   For row factor $A$ and column factor $B$:

   $SS_T=SS_A+SS_B+SS_{AB}+SS_E$.
   $df_A=a-1,\ df_B=b-1,\ df_{AB}=(a-1)(b-1),\ df_E=ab(n-1)$.
   $MS_A=SS_A/df_A,\ MS_B=SS_B/df_B,$
   $MS_{AB}=SS_{AB}/df_{AB},\ MS_E=SS_E/df_E$.
   $F_A=MS_A/MS_E,\ F_B=MS_B/MS_E,\ F_{AB}=MS_{AB}/MS_E$.
   Compare each F with its factor-specific critical value. Significant
   interaction means main-factor interpretation can depend on the other factor.
   Without replication, interaction cannot be separated from error.
