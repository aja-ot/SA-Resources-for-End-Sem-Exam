# Statistical Analysis — Compact End-Semester Exam Resource

**Use:** understand → select formula → substitute → interpret.  
**Coverage:** all five syllabus units, 2/3/5-mark answers, solved examples, formula map, predicted paper.

## Sir's study roadmap

Recommended order: **Unit II → Unit IV → Unit I → Unit III → Unit V**.

1. **Unit II:** understand random variables, PMF/PDF/CDF and expectation.
2. **Unit IV:** learn least-squares fitting, correlation and regression.
3. **Unit I:** revise descriptive measures and grouped-data calculations.
4. **Unit III:** practise distributions, Z-scores and MGFs.
5. **Unit V:** finish with tests of hypotheses and ANOVA.

### Clickable table of contents — recommended study sequence

- [Unit II — Random Variables and Probability](#unit-2-random-variables-and-probability)
- [Unit IV — Curve Fitting, Correlation and Regression](#unit-4-curve-fitting-correlation-and-regression)
- [Unit I — Descriptive Statistics](#unit-1-descriptive-statistics)
- [Unit III — Probability Distributions and MGF](#unit-3-probability-distributions-and-mgf)
- [Unit V — Testing of Hypothesis and ANOVA](#unit-5-testing-of-hypothesis-and-anova)
- [Full worked numericals, answer keys and tables](#missing-worked-numericals-and-statistical-tables)

## Quick navigation

- [Formula decision map](#formula-decision-map)
- [Unit 2 — Random Variables and Probability](#unit-2-random-variables-and-probability)
- [Unit 4 — Curve Fitting, Correlation and Regression](#unit-4-curve-fitting-correlation-and-regression)
- [Unit 1 — Descriptive Statistics](#unit-1-descriptive-statistics)
- [Unit 3 — Probability Distributions and MGF](#unit-3-probability-distributions-and-mgf)
- [Unit 5 — Testing of Hypothesis and ANOVA](#unit-5-testing-of-hypothesis-and-anova)
- [Solved examples](#solved-examples)
- [Predicted paper](#predicted-end-semester-paper)
- [Revision checklist](#last-day-checklist)
- [Unit-wise question-pattern bank](#unit-wise-question-pattern-bank)
- [Mobile study method](#mobile-study-method)
- Use this single file for formula selection, numericals, answer writing and predicted-paper practice.

---

# Formula decision map

| If the question asks for ... | Use |
|---|---|
| average and spread of observations | mean, variance, standard deviation |
| relative consistency between datasets | coefficient of variation |
| middle 50% spread | quartiles / quartile deviation |
| average absolute distance | mean deviation |
| relation between paired variables | covariance or correlation |
| probability of one discrete value | PMF |
| interval probability for continuous variable | PDF integration |
| cumulative probability | CDF: F(x) = P(X ≤ x) |
| exact number of successes | binomial |
| rare independent events in an interval | Poisson |
| natural continuous measurement | normal distribution |
| waiting time / reliability decay | exponential distribution |
| line/parabola fitted to data | least squares |
| linear association | Pearson r |
| ranks or non-quantitative relationship | Spearman rank correlation |
| predicting Y from X | regression |
| goodness of fit or independence | chi-square |
| mean with small sample / unknown population SD | t-test |
| equality of variances | F-test |
| comparing several means | ANOVA |

# Answer-writing patterns

## 2 marks
**Definition → formula/property → one example/use.**  
Write 3–5 complete lines. Do not derive.

## 3 marks
**Definition → 2–3 points/comparison/steps → example/calculation → mini diagram or table.**  
Write about half a page.

## 5 marks
**Meaning and assumptions → data/Given → formula → substitution/calculation → labelled diagram/table → result with interpretation.**  
For numericals write every intermediate value.

---

# Unit 1 — Descriptive Statistics

**Difficulty:** Advanced. **Main output:** grouped-data tables, variance, quartiles, covariance and CV.

## U1.1 Mean and dispersion

### 2 marks

**Arithmetic mean:** The arithmetic mean is the sum of observations divided by their number.

**Formula:** x̄ = Σxᵢ/n (ungrouped); x̄ = Σfᵢxᵢ/Σfᵢ (grouped).  
**Example:** Scores 4, 6, 8: x̄ = 18/3 = 6.

**Dispersion:** Dispersion measures the extent to which observations differ from a central value or from each other.  
**Example:** Data A: 49,50,51 is less dispersed than 10,50,90.

### 3 marks

**Range and coefficient of range**

- Range R = L − S.
- Coefficient of range Cᵣ = (L − S)/(L + S).
- Example: 10,20,35,45 gives R = 35 and Cᵣ = 35/55 = 0.636.
- Limitation: only extreme values are used.

**Variance and standard deviation**

- Variance is the mean of squared deviations.
- Population variance: σ² = Σ(xᵢ−μ)²/N.
- Sample variance: s² = Σ(xᵢ−x̄)²/(n−1).
- Standard deviation = √variance.
- Example formula: SD = √25 = 5.

### 5 marks

**Calculate variance and SD for 2,4,6,8,10.**

Given: N = 5. Mean = 30/5 = 6.

| x | x−μ | (x−μ)² |
|---:|---:|---:|
| 2 | −4 | 16 |
| 4 | −2 | 4 |
| 6 | 0 | 0 |
| 8 | 2 | 4 |
| 10 | 4 | 16 |

$$
\sigma^2=\frac{40}{5}=8,\qquad \sigma=\sqrt{8}=2.828
$$

**Interpretation:** average dispersion around 6 is 2.828 units.

## U1.2 Quartiles and mean deviation

### 2 marks

**Quartiles:** Q₁, Q₂ and Q₃ divide ordered data into four equal parts. Q₂ is the median.

**Formula for grouped data:**

$$
Q_k=L+\frac{kN/4-CF}{f}h,\qquad k=1,3
$$

**Quartile deviation:** QD = (Q₃−Q₁)/2.  
**Coefficient:** C_QD = (Q₃−Q₁)/(Q₃+Q₁).  
**Mean deviation:** MD(A) = Σfᵢ|xᵢ−A|/Σfᵢ.

### 3 marks

| Measure | Use | Formula |
|---|---|---|
| Range | quick extreme spread | L−S |
| Quartile deviation | middle 50% spread | (Q₃−Q₁)/2 |
| Mean deviation | average absolute distance | \(\sum f_i\lvert x_i-A\rvert/N\) |

**Flow:** arrange data or prepare cumulative frequencies → locate class/value → substitute → interpret.

**Example:** If Q₁ = 20 and Q₃ = 30, QD = 5 and C_QD = 10/50 = 0.20.

### 5 marks

For grouped quartile calculation:

1. State class boundaries and frequencies.
2. Compute cumulative frequency and N.
3. Locate kN/4.
4. Identify quartile class.
5. Apply Q_k formula.
6. Find QD and coefficient.
7. Interpret: larger QD means greater middle-50% variability.

**Common error:** do not use class midpoint as the quartile-class lower boundary.

## U1.3 Covariance and coefficient of variation

### 2 marks

**Covariance:** Cov(X,Y) = Σ(xᵢ−x̄)(yᵢ−ȳ)/(n−1) for a sample.  
**Property:** positive covariance indicates same-direction tendency; negative indicates opposite direction; zero does not by itself prove independence.

<p><strong>Algebraic properties of covariance:</strong> \(\operatorname{Cov}(X,X)=\operatorname{Var}(X)\); \(\operatorname{Cov}(X,Y)=\operatorname{Cov}(Y,X)\); \(\operatorname{Cov}(aX+b,cY+d)=ac\,\operatorname{Cov}(X,Y)\) (independent of change of origin, affected by change of scale); and \(\operatorname{Cov}(X,Y)=E(XY)-E(X)E(Y)\).</p>

**Coefficient of variation:** CV = (σ/x̄)×100%. Use the absolute/positive mean.  
**Example:** Data with mean 100 and SD 10 has CV = 10%; lower CV means more consistent relative to mean.

### 3 marks

**Covariance vs correlation**

| Covariance | Correlation |
|---|---|
| scale/units remain | dimensionless |
| not bounded | lies in [−1,1] |
| direction only and scale-dependent | direction and strength |

**Example:** height and weight usually have positive covariance.

### 5 marks

**Use CV to compare two data sets.**

$$
CV_A=\frac{\sigma_A}{\bar{x}_A}\times100,\qquad
CV_B=\frac{\sigma_B}{\bar{x}_B}\times100
$$

1. Calculate mean and SD for each set.
2. Convert SD to percentage of mean.
3. Compare values.
4. Lower CV = more consistent; higher CV = more variable.
5. Do not compare CV when means are negative, zero or close to zero.

**Method table:**

```text
Get complete population -> population formulas
Get sample -> n-1 denominator
Compare consistency -> CV
Middle 50% -> QD
Average absolute distance -> MD
Paired same-direction tendency -> covariance
```

---

# Unit 2 — Random Variables and Probability

**Difficulty:** Advanced. **Main output:** PMF/PDF/CDF, expectation and variance.

## U2.1 Random variables

### 2 marks

**Discrete random variable:** takes countable values.  
**Continuous random variable:** takes values over an interval.

**Example:** number of heads is discrete; temperature or time is continuous.

### 3 marks

| Discrete | Continuous |
|---|---|
| P(X=x) can be positive | P(X=x)=0 |
| sum = 1 | integral = 1 |
| PMF used | PDF used |

### 5 marks

1. Define the random variable X.
2. State its possible values.
3. Select PMF/PDF/CDF.
4. Check normalization.
5. Calculate expectation and variance.
6. Interpret result.

## U2.2 PMF

**Definition:** p(x)=P(X=x), p(x)≥0, Σp(x)=1.

**2 marks:** PMF gives probability at each possible discrete value. Example: fair die p(x)=1/6 for x=1,...,6.

**3 marks:** show value/probability table, validate sum, then find P(a≤X≤b).

**5 marks:** construct PMF, verify normalization, calculate E(X), E(X²), and variance.

## U2.3 PDF and CDF

**PDF:** f(x)≥0 and ∫₋∞∞f(x)dx=1.  
**Interval probability:** P(a≤X≤b)=∫ₐᵇf(x)dx.

**CDF:** F(x)=P(X≤x); P(a<X≤b)=F(b)−F(a).

**2 marks:** PDF is density, not probability at one exact point.

**3 marks:** PDF → CDF: F(x)=∫₋∞ˣf(t)dt. CDF → PDF: f(x)=dF(x)/dx where differentiable.

**5 marks:** prove normalization, derive CDF, calculate an interval probability, and verify 0≤F(x)≤1.

## U2.4 Expectation and variance

**Discrete:**

$$
E(X)=\sum x p(x),\qquad E(X^2)=\sum x^2p(x)
$$

**Continuous:**

$$
E(X)=\int xf(x)\,dx,\qquad E(X^2)=\int x^2f(x)\,dx
$$

**Variance:**

$$
\operatorname{Var}(X)=E(X^2)-[E(X)]^2
$$

**Properties:** E(aX+b)=aE(X)+b; Var(aX+b)=a²Var(X); independent X,Y: E(XY)=E(X)E(Y), Var(X+Y)=Var(X)+Var(Y).

**Worked five-mark flow:** define x/p(x) or f(x) → calculate E(X) → calculate E(X²) → subtract square of mean → state units and interpretation.

---

# Unit 3 — Probability Distributions and MGF

**Difficulty:** Intermediate. **Main output:** choose distribution and substitute correctly.

## U3.1 Binomial distribution

**Use:** fixed n independent trials, exactly two outcomes, constant p.

$$
P(X=r)=\binom nr p^r(1-p)^{n-r},\quad r=0,\ldots,n
$$

- Mean = np.
- Variance = npq, SD = √npq, q=1−p.
- MGF = (q+peᵗ)ⁿ.

**2 marks:** definition + formula + condition.

**3 marks:** state n,p,q; calculate one probability; compare mean and variance.

**5 marks:** identify n,p,q, convert wording to r range, sum required probabilities, interpret.

**Example:** 10 coins, P(exactly 3 heads) = C(10,3)(1/2)¹⁰ = 120/1024.

## U3.2 Poisson distribution

**Use:** counts of rare independent events in fixed time/space interval.

$$
P(X=r)=e^{-\lambda}\frac{\lambda^r}{r!},\quad r=0,1,2,\ldots
$$

- Mean = λ.
- Variance = λ.
- SD = √λ.
- MGF = exp(λ(eᵗ−1)).

**3 marks:** convert rate: 3 calls/hour, 30-minute interval gives λ=1.5.

**5 marks:** sum P(0)+P(1)+... for at most n, or 1−P(0)−... for at least n.

## U3.3 Normal distribution

**Use:** symmetric bell-shaped continuous measurements.

$$
X\sim N(\mu,\sigma^2),\qquad Z=\frac{X-\mu}{\sigma}
$$

- P(a<X<b)=P((a−μ)/σ<Z<(b−μ)/σ).
- Mean = μ, variance = σ², MGF = exp(μt+σ²t²/2).
- Empirical: about 68%, 95%, 99.7% within 1,2,3 SD.

**5-mark normal solution:** convert limits to Z, use Z-table area, add/subtract areas, interpret.

**Common error:** subtract wrong tail areas and confuse Z = (X−μ)/σ with Z = (X−μ)/σ².

## U3.4 Exponential distribution

**Use:** waiting time between Poisson events or failure time.

$$
f(x)=\lambda e^{-\lambda x},\ x\geq0;\qquad
F(x)=1-e^{-\lambda x}
$$

- Mean = 1/λ.
- Variance = 1/λ².
- MGF = λ/(λ−t), t<λ.
- Memoryless property: P(X>s+t|X>s)=P(X>t).

**Example:** mean 5 hours implies λ=0.2.

## U3.5 Moment-generating function

**Definition:** M_X(t)=E(eᵗˣ).

**Discrete:** Σeᵗˣp(x). **Continuous:** ∫eᵗˣf(x)dx.

**Properties:** M′(0)=E(X); M″(0)=E(X²); moments derive by differentiation.

**5 marks:** define MGF → substitute distribution → differentiate once for mean and twice for second moment → variance by E(X²)−[E(X)]².

---

# Unit 4 — Curve Fitting, Correlation and Regression

**Difficulty:** Advanced. **Main output:** normal equations, correlation table and two regression lines.

## U4.1 Least-squares principle

**Definition:** fitted values minimize Σ[yᵢ−ŷᵢ]².

**2 marks:** residual = observed minus fitted value.

**3 marks:** list normal equations and explain “least squares”.

**5 marks:** prepare data table, solve normal equations, substitute fitted parameters, report equation and interpret.

## U4.2 Straight line y=a+bx

**Normal equations:**

$$
\sum y=na+b\sum x,\qquad
\sum xy=a\sum x+b\sum x^2
$$

**Alternative:**

$$
b=\frac{n\sum xy-\sum x\sum y}{n\sum x^2-(\sum x)^2},
\qquad a=\bar y-b\bar x
$$

**Worked example:** for (1,3),(2,5),(3,7):

Σx=6, Σy=15, Σxy=34, Σx²=14, n=3.

$$
b=(3(34)-6(15))/(3(14)-36)=12/6=2,
\qquad a=5-2(2)=1
$$

**Fit:** y=1+2x. At \(x=4\), \(\hat y=1+2(4)=9\).

## U4.3 Parabola y=a+bx+cx²

**Normal equations:**

$$
\sum y=na+b\sum x+c\sum x^2
$$

$$
\sum xy=a\sum x+b\sum x^2+c\sum x^3
$$

$$
\sum x^2y=a\sum x^2+b\sum x^3+c\sum x^4
$$

**Exam flow:** prepare x, y, xy, x², x³, x⁴, x²y columns → solve three equations → fit curve → substitute one x-value if requested.

## U4.4 Pearson correlation coefficient

$$
r=\frac{\sum(x-\bar x)(y-\bar y)}
{\sqrt{\sum(x-\bar x)^2\sum(y-\bar y)^2}}
$$

**Range:** −1≤r≤1. r close to +1 or −1 = strong linear relation; r≈0 = weak linear relation.

**3 marks:** separate correlation vs causation and compare positive/negative/zero.

**5 marks:** calculate means, deviations, sums, substitute, interpret.

## U4.5 Spearman rank correlation

**No tied ranks:**

$$
\rho=1-\frac{6\sum d_i^2}{n(n^2-1)},\qquad d_i=R_{X_i}-R_{Y_i}
$$

**Tied ranks:** average the tied ranks, then use Pearson correlation on ranks or apply the faculty-approved tied-rank correction.

**5 marks:** rank X and Y, calculate d, d², sum, substitute, interpret monotonic association.

## U4.6 Regression

**Regression Y on X:** \(y - \bar{y} = b_{yx}(x - \bar{x})\).

$$
b_{yx}=r\frac{s_y}{s_x}
=\frac{\sum(x-\bar x)(y-\bar y)}
{\sum(x-\bar x)^2}
$$

**Regression X on Y:**

$$
b_{xy}=r\frac{s_x}{s_y}
=\frac{\sum(x-\bar x)(y-\bar y)}
{\sum(y-\bar y)^2}
$$

<p><strong>Properties of regression coefficients:</strong> both lines pass through \((\bar{x},\bar{y})\); \(b_{yx}\) and \(b_{xy}\) have the same sign as \(r\); \(r=\pm\sqrt{b_{yx}b_{xy}}\) (geometric mean); if one regression coefficient is greater than 1, the other must be less than 1; and both are independent of change of origin but dependent on change of scale.</p>

**Common error:** use Y-on-X when predicting Y and X-on-Y when predicting X.

---

# Unit 5 — Testing of Hypothesis and ANOVA

**Difficulty:** Advanced for calculations. **Main output:** state hypotheses, test statistic, critical value, decision.

## U5.1 Hypothesis-testing language

**Null hypothesis H₀:** no effect/difference. **Alternative H₁:** effect/difference exists.

- Type I error α: reject true H₀.
- Type II error β: fail to reject false H₀.
- Power = 1−β.
- Level of significance α = probability of Type I error.
- Confidence level = 1−α.
- Critical value separates acceptance/rejection regions.
- p-value ≤ α: reject H₀.

<p><strong>2-mark definitions:</strong> <strong>Sampling Distribution:</strong> the probability distribution of a sample statistic across all possible samples of size \(n\). <strong>Standard Error:</strong> the standard deviation of a sampling distribution, e.g., \(SE(\bar{x})=\sigma/\sqrt{n}\).</p>

**3-mark comparison**

| Decision | H₀ true | H₀ false |
|---|---|---|
| Accept H₀ | correct | Type II error |
| Reject H₀ | Type I error | correct/power |

## U5.2 Chi-square tests

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

**Goodness of fit:** test observed frequencies against expected frequencies. df=n−1−k for k estimated parameters.

**Independence:** Eᵢⱼ=(row total×column total)/grand total; df=(r−1)(c−1).

**Conditions:** independent observations, sufficiently large expected frequencies (usually each E≥5 or combine categories).

**Decision:** χ²calculated > χ²critical or p≤α → reject H₀.

## U5.3 t-test

**One-sample mean:**

$$
t=\frac{\bar x-\mu_0}{s/\sqrt n},\qquad df=n-1
$$

**Two independent sample means (equal variances):**

$$
t=\frac{\bar x_1-\bar x_2}{\sqrt{s_p^2(1/n_1+1/n_2)}},\qquad
s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}
$$

**Paired t:** apply t-test to dᵢ=xᵢ−yᵢ with mean d̄ and SD d.

**Use t when:** sample mean problem, population variance unknown and sample size small. Use Z when population variance is known or conditions justify normal approximation.

## U5.4 F-test and Fisher Z

**F-test for variance comparison:**

$$
F=s_1^2/s_2^2
$$

Place larger variance in numerator. df₁=n₁−1, df₂=n₂−1.

**Fisher Z transformation:**

$$
Z_F=\frac12\ln\frac{1+r}{1-r}
$$

Used to test or construct an inference for a population correlation under normality assumptions.

**SE of transformed correlation:** 1/√(n−3).

<p><strong>Fisher's z-statistic for population variance ratio:</strong> \(z=\frac{1}{2}\ln(s_1^2/s_2^2)=\frac{1}{2}\ln F\), where \(F=s_1^2/s_2^2\).</p>

## U5.5 One-way ANOVA

**Hypotheses:** H₀: μ₁=μ₂=...=μk; H₁: at least one mean differs.

**ANOVA table:**

| Source | SS | df | MS | F |
|---|---:|---:|---:|---:|
| Between groups | SSB | k−1 | MSB=SSB/(k−1) | MSB/MSE |
| Within/error | SSE | N−k | MSE=SSE/(N−k) | |
| Total | SST | N−1 | | |

**Decision:** F_calculated > F_(k−1,N−k,α) → reject equal-means null hypothesis.

**Flow:** data table → group totals and grand total → SST, SSB, SSE → degrees of freedom → MS → F → critical value → conclusion.

## U5.6 Two-way ANOVA

**Factors:** A and B, and optionally interaction.

- H₀A: no factor-A effect.
- H₀B: no factor-B effect.
- H₀AB: no interaction, if replication exists.

**Basic structure:** partition total variation into SSA, SSB, SSAB and SSE. Compute corresponding MS and F ratios, then compare with factor-specific critical values.

**Two-way ANOVA layout (with replication):** \(a\) row levels, \(b\) column
levels and \(n\) observations per cell.

| Source | SS | df | MS | F |
|---|---|---|---|---|
| Rows (A) | \(SS_A\) | \(a-1\) | \(SS_A/(a-1)\) | \(MS_A/MS_E\) |
| Columns (B) | \(SS_B\) | \(b-1\) | \(SS_B/(b-1)\) | \(MS_B/MS_E\) |
| A×B interaction | \(SS_{AB}\) | \((a-1)(b-1)\) | \(SS_{AB}/[(a-1)(b-1)]\) | \(MS_{AB}/MS_E\) |
| Error | \(SS_E\) | \(ab(n-1)\) | \(SS_E/[ab(n-1)]\) | — |
| Total | \(SS_T\) | \(abn-1\) | — | — |

**Two-way ANOVA layout (without replication):**

| Source | df |
|---|---:|
| Rows (A) | \(a-1\) |
| Columns (B) | \(b-1\) |
| Error | \((a-1)(b-1)\) |
| Total | \(ab-1\) |

Use the interaction row only when there is replication; without replication,
interaction and error cannot be estimated separately.

**Do not reduce a two-way ANOVA to a one-way table:** include both row and column factors and interaction if the syllabus/example asks for it.

---

# Unit-wise question-pattern bank

Use this section before numericals. First decide **question family**, then select
formula. Values, names and data may change; the first few steps normally do not.

## Common recognition routine

```text
Read command word
  -> define/property -> theory pattern
  -> compare -> table pattern
  -> calculate/find/test/fit -> numerical pattern

Find quantities
  -> frequency table / raw data / paired data
  -> probability distribution
  -> normal or waiting-time data
  -> fitted curve or correlation
  -> hypothesis, sample, variance or several means

State assumptions and formula
Substitute step by step
State final result with unit/percentage/decision
Interpret and mention one common error
```

## Unit I — Descriptive statistics

### 2-mark question types

| Type | Example command | Core answer |
|---|---|---|
| Definition | Define range, variance or mean deviation | exact meaning + formula/property |
| Formula identification | Write formula for quartile deviation | formula + symbol meanings |
| Property | State covariance properties | sign, units and interpretation |
| Comparison | Range vs quartile deviation | limitation vs middle-50% resistance |
| Direct calculation | Find coefficient of variation | SD/mean ×100 |

**Step-by-step universal numerical order**

```text
Arrange/identify data
Check whether population or sample
Calculate total and mean
Prepare deviation/frequency table
Apply variance, quartile or covariance formula
Take square root only for SD
Interpret and use units
```

**Main traps:** population denominator \(N\), sample denominator \(n-1\);
class midpoint for grouped mean; absolute signs for mean deviation;
CV uses positive mean and relative percentage.

### 3-mark question types

1. Compare range, quartile deviation and mean deviation.
2. Explain variance and standard deviation with a small example.
3. Find quartiles or quartile deviation from a frequency distribution.
4. Calculate covariance and explain its sign.
5. Compare consistency using coefficient of variation.

**3-mark writing sequence:**

```text
Definition
Formula
Three key properties/calculation steps
Small substitution or result
Interpretation
```

### 5-mark question types

**Type A — Grouped dispersion:** calculate mean, variance, SD and CV.

```text
1. Write class intervals and frequencies.
2. Take midpoint x.
3. Calculate N, fx and mean.
4. Add f(x-x̄)² column.
5. σ²=sum/N.
6. σ=square root.
7. CV=σ/x̄×100.
8. Name the more consistent set.
```

**Type B — Quartile distribution:** calculate Q₁, Q₃ and QD.

```text
1. Find N and cumulative frequency.
2. Locate N/4 and 3N/4.
3. Identify both quartile classes.
4. Apply Qk=L+[kN/4-CF]/f ×h.
5. QD=(Q3-Q1)/2.
6. Compute coefficient if requested.
```

**Type C — Covariance/CV:** calculate paired or two-dataset measures and interpret.

**Complexity change rule:** changing class size or observations changes the table,
not the method.

## Unit II — Random variables and probability

### 2-mark question types

| Type | Core answer |
|---|---|
| Discrete vs continuous variable | countable values vs interval values |
| PMF/PDF/CDF definition | formula and normalization condition |
| Expectation formula | weighted sum or integral |
| Variance formula | E(X²)−[E(X)]² |
| Distribution-function property | non-decreasing, \(F(-∞)=0,F(∞)=1\) |

### 3-mark question types

1. Compare PMF and PDF.
2. Derive CDF from PDF.
3. Check a PMF or PDF for normalization.
4. Find expectation and variance from a small table.
5. Calculate an interval probability by integration.

**Discrete PMF steps:**

```text
Check p(x)>=0
Check sum p(x)=1
Make x/p(x) table
Find sum xp(x)
Find sum x²p(x)
Variance=second moment-first moment²
```

**Continuous PDF steps:**

```text
Check f(x)>=0
Integrate from all limits
Set integral=1 if k is unknown
Integrate a to b for probability
Differentiate CDF for PDF if needed
```

### 5-mark question types

**Type A — Unknown PMF constant:** solve normalization, table, mean and variance.

**Type B — PDF:** find \(k\), CDF, interval probability and moments.

**Type C — CDF:** derive PDF and calculate interval probability.

**Method check:**

```text
discrete -> sum
continuous -> integral
point probability continuous -> 0
cdf interval -> F(b)-F(a)
```

## Unit III — Probability distributions and MGF

### 2-mark question types

| Distribution | Formula or property to write |
|---|---|
| Binomial | C(n,r)pʳqⁿ⁻ʳ, mean np, variance npq |
| Poisson | e⁻λ λʳ/r!, mean=variance=λ |
| Normal | Z=(X−μ)/σ, mean μ, variance σ² |
| Exponential | f(x)=λe⁻λx, mean 1/λ |
| MGF | M_X(t)=E(eᵗˣ), M′(0)=E(X) |

### 3-mark question types

1. State conditions and solve one binomial probability.
2. Convert a Poisson rate to a new time interval.
3. Standardize one normal value.
4. Explain exponential memoryless property.
5. Find mean/variance from MGF.

**Distribution selection:**

```text
fixed n, p constant, success/failure -> binomial
rare event count over interval -> Poisson
bell-shaped continuous measurement -> normal
waiting time/reliability -> exponential
moments required by differentiating E(e^tx) -> MGF
```

### 5-mark question types

**Binomial:**

```text
Identify n,p,q
Identify exact/at least/at most
Convert at-least r to 1-P(X<r)
Substitute combination and powers
Add required probabilities
State mean and variance
```

**Poisson:**

```text
Find event rate
Multiply rate by time/length
Set lambda
Write formula
Sum or subtract tail probabilities
Mean and variance
```

**Normal:**

```text
Write X~N(mu,sigma²)
Convert each limit to Z
Use Z-table
Subtract area for interval
Subtract tail for right-side probability
Interpret percentage
```

**Exponential:**

```text
Find lambda from mean or given rate
Write F(x)=1-e^-lambda x
Use F for at most
Use survival e^-lambda x for at least
Give mean and variance
```

**MGF:**

```text
Write M_X(t)
Substitute distribution
Differentiate once for mean
Differentiate twice for second moment
Variance=second moment-mean²
```

## Unit IV — Curve fitting, correlation and regression

### 2-mark question types

| Type | Core answer |
|---|---|
| Least-squares principle | minimize Σ(y−ŷ)² |
| Straight line normal equations | Σy=na+bΣx and Σxy=aΣx+bΣx² |
| Pearson r | formula and range −1≤r≤1 |
| Spearman rho | 1−6Σd²/[n(n²−1)] |
| Regression coefficient | formula or slope meaning |

### 3-mark question types

1. Fit a straight line from three/few data points.
2. State and solve normal equations for a parabola.
3. Compare Pearson and Spearman correlation.
4. Explain positive, negative and zero correlation.
5. Distinguish Y-on-X and X-on-Y regression.

### 5-mark question types

**Least squares straight line:**

```text
Prepare x,y,xy,x² columns
Calculate sums
Solve normal equations or slope formula
Find a=ȳ-bx̄
Write y=a+bx
Predict one value if asked
Interpret slope
```

**Parabola:**

```text
Prepare x,x²,x³,x⁴,y,xy,x²y
Write three normal equations
Solve for a,b,c
Write y=a+bx+cx²
Substitute requested x
```

**Pearson correlation:**

```text
Calculate x̄ and ȳ
Calculate deviations
Calculate Σdx², Σdy², Σdxdy
Substitute r
Check range
Interpret sign and strength
```

**Spearman correlation:**

```text
Rank X and Y
Average ties
Find d and d²
Sum d²
Substitute formula
Interpret rank association
```

**Regression lines:**

```text
Identify prediction variable
Use Y-on-X for Y
Use X-on-Y for X
Calculate coefficient
Write line through (x̄,ȳ)
Test b_yx b_xy=r²
```

## Unit V — Hypothesis testing and ANOVA

### 2-mark question types

| Type | Core answer |
|---|---|
| H₀/H₁ | no effect vs effect/difference |
| Type I/II error | reject true H₀ / accept false H₀ |
| Level of significance | probability α of Type I error |
| Confidence level | 1−α |
| Power | 1−β |
| Critical value | boundary of rejection region |
| Chi-square/ t/F formula | exact formula and use |

### 3-mark question types

1. Construct hypothesis-testing decision table.
2. Explain confidence, significance and critical region.
3. Compare z-test and t-test.
4. Explain chi-square goodness of fit or independence.
5. Write one-way ANOVA hypotheses and F-ratio.

**Test selection:**

```text
one mean, population variance known -> z
one/two mean(s), population variance unknown -> t
two variances -> F
observed vs expected frequency -> chi-square
several group means -> ANOVA
relationship inference for population correlation -> Fisher Z
```

### 5-mark question types

**t-test sequence:**

```text
State H0 and H1
Choose one-sample, two-sample or paired test
Calculate means and SD(s)
Calculate t
Find df
Find critical/p-value
Reject or fail to reject
Interpret in original language
```

**Chi-square sequence:**

```text
Write H0 and H1
Calculate expected frequencies
Check expected-frequency conditions
Calculate sum (O-E)²/E
Find df
Compare statistic with critical/p
Conclude
```

**F-test/Fisher Z sequence:**

```text
State hypotheses
Place larger variance in numerator for F
Find both df values
Compare critical F
For Fisher Z, transform r, standardize, and interpret correlation
```

**One-way ANOVA sequence:**

```text
H0: all means equal
Calculate group totals and grand total
Calculate SST, SSB and SSE
Find df=k-1 and N-k
Calculate MSB and MSE
F=MSB/MSE
Compare critical F
Conclude at least one mean differs
```

**Two-way ANOVA sequence:**

```text
Identify row factor and column factor
Calculate SSA, SSB and SSE
Add interaction SS if replication and syllabus example require it
Calculate factor-specific df and MS
Calculate factor F values
Compare each result separately
Interpret main effects and interaction
```

# Solved examples

## High-quality problem set

The goal is **problem recognition**, not memorizing every variant. Solve these 12
problem types; changing values or wording will not require a new method.

| # | Problem type | How to recognize it | Exam approach | Result to obtain |
|---:|---|---|---|---|
| 1 | Grouped variance and CV | class intervals plus frequency | midpoint → Σf → mean → Σf(x−x̄)² | variance, SD, CV |
| 2 | Quartile from grouped data | Q₁/Q₃ or middle 50% asked | cumulative frequencies → quartile class → formula | Q₁, Q₃, QD |
| 3 | Covariance from paired data | x and y columns | deviations and Σ(x−x̄)(y−ȳ) | covariance sign |
| 4 | PMF normalization | individual discrete probabilities | unknown k table or sum p(x)=1 | k and probabilities |
| 5 | Continuous PDF | density function with limits | ∫f(x)=1, then ∫ interval | k, CDF or interval probability |
| 6 | Discrete expectation | x/p(x) table | Σxp(x), Σx²p(x) | mean and variance |
| 7 | Binomial at least/exact/at most | n fixed, p constant | identify r range and sum | required probability |
| 8 | Poisson interval conversion | “per hour” with different time | λ=rate×interval | P(X=r) or tail |
| 9 | Normal Z probability | continuous measurement, mean, SD | standardize both limits | Z-table area |
| 10 | Exponential waiting time | time until event | λ or 1/mean, use survival 1−F | probability |
| 11 | Curve/correlation/regression | paired or fitted data | select least squares/r/rank/regression | equation or coefficient |
| 12 | Hypothesis test/ANOVA | compare mean, frequency or several groups | select test, H₀/H₁, statistic, df | reject/accept decision |

## Q1. Grouped-data variance and coefficient of variation

**Recognize:** frequency table with class intervals.

**Given:** class intervals and frequencies.

**Approach:**
1. Find midpoint \(x_i\).
2. Calculate \(N=\sum f_i\), \(\bar x=\sum fx/N\).
3. Form columns \(fx\), \(f(x-\bar x)^2\).
4. Use \(\sigma^2=\sum f(x-\bar x)^2/N\).
5. \(\sigma=\sqrt{\sigma^2}\), \(CV=\sigma/\bar x\times100\%\).

**Reasoning trap:** do not use class width or number of classes in the variance denominator.

## Q2. PMF unknown constant

**Given:** \(P(X=x)=kx\) for \(x=1,2,3,4\).

**Approach:**

$$
\sum kx=k(1+2+3+4)=10k=1
\Rightarrow k=0.1
$$

| x | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| P(X=x) | 0.1 | 0.2 | 0.3 | 0.4 |

$$
E(X)=0.1+0.4+0.9+1.6=3.0
$$

$$
E(X^2)=0.1+0.8+2.7+6.4=10.0,\qquad
Var(X)=10-9=1
$$

## Q3. Continuous PDF normalization

**Given:** \(f(x)=kx\), \(0\le x\le2\), otherwise 0.

**Approach:**

$$
\int_0^2kx\,dx=k[x^2/2]_0^2=2k=1\Rightarrow k=1/2
$$

Then:

$$
P(1<X<2)=\int_1^2\frac{x}{2}dx
=\frac{1}{4}[x^2]_1^2=\frac34
$$

**CDF:**

$$
F(x)=\int_0^x t/2\,dt=x^2/4,\qquad 0<x<2
$$

**Reasoning trap:** a PDF value is not a point probability.

## Q4. Binomial “at least” probability

**Recognize:** fixed \(n\), independent trials, constant success probability.

**Approach:** for \(P(X\ge r)\), calculate \(1-P(X\le r-1)\).

Example: \(n=10,p=0.2,P(X\ge3)=1-\sum_{x=0}^{2}C(10,x)(0.2)^x(0.8)^{10-x}\).

End with whether the event is exact, at most or at least.

## Q5. Poisson rate conversion

**Given:** 4 calls/hour. For 15 minutes, \(\lambda=4\times15/60=1\).

$$
P(X=k)=e^{-1}\frac{1^k}{k!}
$$

**Reasoning trap:** do not use the original \(\lambda=4\) for a 15-minute interval.

## Q6. Normal probability

**Given:** \(X\sim N(100,16)\); find \(P(X>108)\).

**Approach:**

$$
Z=(108-100)/4=2,\qquad P(X>108)=P(Z>2)
$$

Use the Z-table tail area. If the table gives \(\Phi(2)=0.9772\), then the answer is \(1-0.9772=0.0228\).

For interval \(a<X<b\), calculate \(Z_a,Z_b\) and use \(\Phi(Z_b)-\Phi(Z_a)\).

## Q7. Exponential waiting time

**Given:** mean waiting time \(=5\) hours.

$$
\lambda=1/5=0.2,\qquad
P(X>x)=e^{-\lambda x}
$$

For a wait beyond 10 hours:

$$
P(X>10)=e^{-2}=0.1353
$$

## Q8. Straight-line least squares

**Given table:** x=1,2,3 and y=3,5,7.

**Approach:** calculate \(\sum x,\sum y,\sum xy,\sum x^2,n\); solve normal equations or use:

$$
b=\frac{n\sum xy-\sum x\sum y}{n\sum x^2-(\sum x)^2},
\qquad a=\bar y-b\bar x
$$

Here \(\sum xy=3+10+21=34\), so
\(b=[3(34)-6(15)]/[3(14)-6^2]=12/6=2\), and
\(a=\bar y-b\bar x=5-2(2)=1\).
The resulting fitted line is \(y=1+2x\); at \(x=4,\hat y=9\).

## Q9. Spearman rank correlation

**Approach:**
1. Rank X and Y separately.
2. Average tied ranks.
3. Compute \(d=R_X-R_Y\).
4. Compute \(\sum d^2\).
5. Apply \(\rho=1-6\sum d^2/[n(n^2-1)]\).
6. Interpret sign and strength.

**Reasoning trap:** do not rank all combined values; rank each variable independently.

## Q10. Regression direction

**If Y must be predicted from X:** use Y-on-X.

$$
b_{yx}=r(s_y/s_x),\qquad y-\bar y=b_{yx}(x-\bar x)
$$

**If X must be predicted from Y:** use X-on-Y.

**Reasoning trap:** the two regression lines are generally not identical.

## Q11. Chi-square decision

**Goodness of fit:**

$$
\chi^2=\sum(O-E)^2/E
$$

**Independence:** \(E=(\text{row total})(\text{column total})/\text{grand total}\).

**Decision:**

```text
Write H0 and H1
Calculate E
Calculate chi-square
Find df
Compare with critical value or p
Reject/accept and interpret
```

## Q12. t-test or ANOVA

**Use t-test** for one/two mean values, especially with unknown population SD and small samples.  
**Use F-test** for variance comparison.  
**Use one-way ANOVA** for several independent group means.

**Final ANOVA flow:**

```text
SSB -> df=k-1 -> MSB
SSE -> df=N-k -> MSE
F=MSB/MSE
Compare F-calculated with F-critical
```

## S1. Raw-data variance

Data: 2,4,6,8,10.

1. Mean = 6.
2. Squares of deviations = 16,4,0,4,16.
3. σ²=40/5=8.
4. σ=√8=2.828.

**Check:** sample variance would use 40/4=10.

## S2. Binomial

10 independent trials, p=0.2.

- P(X=3)=C(10,3)(0.2)³(0.8)⁷.
- Mean=2.
- Variance=1.6.
- SD≈1.265.

## S3. Normal

X~N(100,15²). P(X>130):

Z=(130−100)/15=2.

P(Z>2)=1−0.9772=0.0228.

**Answer:** 2.28%.

## S4. Straight line

For (1,3),(2,5),(3,7), \(\sum xy=3+10+21=34\), giving
\(y=1+2x\). At \(x=4\), predicted \(y=1+2(4)=9\).

## S5. Rank correlation

If Σd²=8 and n=6:

$$
\rho=1-\frac{6(8)}{6(35)}
=1-\frac{48}{210}=0.771
$$

This indicates strong positive rank association.

## S6. t-test

Given n=16, x̄=52, s=4, μ₀=50:

$$
t=\frac{52-50}{4/\sqrt{16}}
=\frac2{1}=2.00,\qquad df=15
$$

Compare with t₀.₀₅,15. If 2.00 is greater than the two-tailed critical value, reject H₀; otherwise do not reject.

---

# Predicted End-Semester Paper

> This is a probability-based practice paper derived from the supplied syllabus and existing resource bank. It is not an official or guaranteed paper.

**Time:** 3 hours | **Maximum marks:** 70

## Mark-wise pattern list

### Unit I — possible 2-mark questions

- Define mean deviation and give its formula.
- Define quartile deviation and coefficient of quartile deviation.
- State the population and sample variance formulas.
- Define covariance and state its sign property.
- Define coefficient of variation and state where it is used.
- Numerical possibility: mean, range, variance, SD or CV from 4–8 simple observations.

### Unit I — possible 3-mark questions

- Compare range, quartile deviation and mean deviation.
- Calculate variance and standard deviation and interpret.
- Compare sample and population variance.
- Calculate quartiles/quartile deviation from grouped data.
- Compare consistency using CV.

### Unit I — possible 5-mark questions

- Complete grouped mean/variance/SD/CV problem.
- Complete quartile problem.
- Calculate covariance and explain properties.
- Solve a 5-mark mixed data-comparison problem.

### Unit II — possible 2-mark questions

- Define discrete/continuous random variable.
- Define PMF, PDF or CDF.
- State normalization conditions.
- Write expectation/variance formula.
- State properties of random-variable expectation.

### Unit II — possible 3-mark questions

- Compare PMF and PDF.
- Derive CDF from PDF.
- Find PMF unknown constant and verify normalization.
- Calculate expectation and variance from a table.
- Calculate a continuous interval probability.

### Unit II — possible 5-mark questions

- Complete PMF problem with normalization, mean and variance.
- Complete PDF problem with normalization, CDF and interval probability.
- Find expectation and variance for continuous distribution.
- Derive CDF/PDF and answer interval probability.

### Unit III — possible 2-mark questions

- Write binomial or Poisson formula and mean/variance.
- Define normal distribution and Z-score.
- Write exponential PDF/CDF or MGF.
- State moment-generation property.

### Unit III — possible 3-mark questions

- Solve exact binomial probability.
- Solve at least/at most probability.
- Convert Poisson rate to a different interval.
- Standardize normal value.
- Compute exponential tail probability.
- Find moments from MGF.

### Unit III — possible 5-mark questions

- Full binomial probability with mean/variance.
- Full Poisson probability over a stated interval.
- Full normal interval/tail probability using Z-table.
- Full exponential waiting-time probability.
- MGF differentiation for mean and variance.

### Unit IV — possible 2-mark questions

- State least-squares principle.
- Write straight-line/parabola normal equations.
- Write Pearson or Spearman formula.
- State correlation range.
- Define regression coefficients.

### Unit IV — possible 3-mark questions

- Fit y=a+bx for a 3–5 row table.
- State normal equations for parabola.
- Calculate Pearson or Spearman correlation.
- Compare correlation and regression.
- State Y-on-X/X-on-Y equation and coefficient.

### Unit IV — possible 5-mark questions

- Complete straight-line/parabola least-squares fit.
- Complete Pearson correlation table.
- Complete Spearman rank-correlation table including ties.
- Complete both regression lines and coefficient interpretation.
- Predict one value and distinguish prediction direction.

### Unit V — possible 2-mark questions

- Define null/alternative hypothesis.
- Define Type I and Type II error.
- Define significance level, confidence level or power.
- Define critical value and ANOVA F-ratio.
- State chi-square or t-test formula.

### Unit V — possible 3-mark questions

- Explain hypothesis-testing decision table.
- Compare t-test and F-test.
- Explain chi-square goodness-of-fit.
- Explain chi-square independence.
- Write one-way ANOVA table and F-ratio.
- Explain Fisher Z use.

### Unit V — possible 5-mark questions

- Complete t-test for one/two/paired means.
- Complete chi-square goodness-of-fit or independence test.
- Complete F-test of population variance.
- Complete Fisher Z correlation inference.
- Complete one-way ANOVA table and decision.
- Complete two-way ANOVA factor effects.

## Core answer-complexity ladder

| Level | What to produce | Typical time |
|---|---|---|
| 2 marks | Definition + formula/property + one example/use | 3–4 minutes |
| 3 marks | Definition + key points/comparison + one example/calculation + mini table/flow | 5–7 minutes |
| 5 marks | Meaning + given data + formula + complete table/substitution + final result + interpretation | 10–12 minutes |

For the Medi-Caps 7/14-mark answer style, combine two or more 5-mark patterns:

- 7 marks: one complete numerical or one complete diagram/table plus explanation.
- 14 marks: one large problem plus one alternative/sub-topic or a two-part 5+5+4 structure.

## Section A — Short answers

1. Define mean deviation and coefficient of variation.
2. State properties of covariance.
3. Define discrete and continuous random variables.
4. Write PMF and PDF conditions.
5. State formula and mean/variance of Poisson distribution.
6. Define moment-generating function and state MGF moments.
7. Write normal equation for y=a+bx.
8. Distinguish correlation and regression.
9. Define Type I and Type II errors.
10. State the ANOVA F-ratio.

## Section B — Unit-wise 5/7-mark alternatives

**Unit I (Choose one):**

(a) Calculate variance and standard deviation from grouped or raw data and coefficient of variation.  
(b) Define quartiles and calculate quartile deviation from grouped data.

**Unit II (Choose one):**

(a) Test normalization of a PDF and calculate an interval probability and variance.  
(b) Construct a discrete PMF and calculate expectation and variance.

**Unit III (Choose one):**

(a) Solve a binomial or Poisson probability problem with mean and variance.  
(b) Standardize and solve a normal probability problem, or solve an exponential waiting-time problem.

**Unit IV (Choose one):**

(a) Fit y=a+bx or y=a+bx+cx² by least squares.  
(b) Calculate Karl Pearson correlation, Spearman correlation, or regression lines.

**Unit V (Choose one):**

(a) Perform a chi-square goodness-of-fit or independence test.  
(b) Perform a t-test and state decision or complete a one-way/two-way ANOVA table.

## Predicted End-Sem Paper — Full Step-by-Step Solutions

### Section A — all 10 short answers with worked examples

Each item answers the corresponding 2-mark prompt and adds a small numerical
check so the formula and method remain clear when the values change.

1. **Mean deviation and coefficient of variation.** Mean deviation is the mean
   absolute distance from a stated center; coefficient of variation (CV) is
   relative standard deviation. For data 30, 40, 50, 60, 70, the mean and median
   are 50. Absolute deviations are 20, 10, 0, 10, 20, so
   \(MD=60/5=12\). Squared deviations sum to 1000, hence
   \(SD=\sqrt{1000/5}=\sqrt{200}=14.142\) and
   \(CV=100(14.142/50)=28.28\%\).
   **Answer:** \(MD=12\) units and \(CV=28.28\%\).
2. **Covariance properties.** Sample covariance is
   \(s_{xy}=\sum(x_i-\bar x)(y_i-\bar y)/(n-1)\). For
   \(X=(1,2,3)\), \(Y=(3,2,1)\), both means are 2 and the products of
   deviations are \(-1,0,-1\). Thus \(s_{xy}=-2/(3-1)=-1\); its negative
   sign indicates opposite-direction co-movement. Its magnitude depends on
   measurement units, and zero covariance does not prove independence.
   **Answer:** \(s_{xy}=-1\), negative association.
3. **Discrete versus continuous random variables.** A discrete variable has
   countable possible values; a continuous variable can take any value in an
   interval. For two coin tosses, the number of heads is \(X\in\{0,1,2\}\).
   A waiting time \(T\) can take any nonnegative real value. **Answer:** head
   count is discrete; waiting time is continuous.
4. **PMF and PDF conditions.** A PMF satisfies \(p(x)\ge0\) and
   \(\sum_xp(x)=1\); a PDF satisfies \(f(x)\ge0\) and
   \(\int f(x)dx=1\), with interval probabilities found by integration.
   Example PMF: \(0.2+0.5+0.3=1\). Example PDF:
   \(f(x)=1/2\) on \(0<x<2\), since \(\int_0^2(1/2)dx=1\).
   **Answer:** use sums for PMFs and integrals for PDFs.
5. **Poisson distribution.** For \(X\sim Pois(2)\),
   \(P(X=r)=e^{-2}2^r/r!\), and both mean and variance equal \(\lambda=2\).
   For exactly two events,
   \(P(X=2)=e^{-2}2^2/2!=2e^{-2}=0.2707\).
   **Answer:** \(E(X)=Var(X)=2\), \(P(X=2)=0.2707\).
6. **Moment-generating function.** \(M_X(t)=E(e^{tX})\),
   \(M'_X(0)=E(X)\), and \(Var(X)=M''_X(0)-[M'_X(0)]^2\).
   For Poisson \(\lambda=2\), \(M(t)=e^{2(e^t-1)}\),
   \(M'(t)=2e^tM(t)\) and \(M'(0)=2\). Also
   \(M''(0)=2+2^2=6\), so \(Var(X)=6-2^2=2\).
   **Answer:** mean 2, variance 2.
7. **Straight-line normal equations.** Fit \(y=a+bx\) to
   \((1,3),(2,5),(3,7)\). The required sums are
   \(n=3,\sum x=6,\sum y=15,\sum x^2=14\), and
   \(\sum xy=3+10+21=34\). Normal equations:
   \(15=3a+6b\), \(34=6a+14b\). From the first, \(a=5-2b\);
   substitution gives \(34=30+2b\), hence \(b=2,a=1\).
   At \(x=4\), \(\hat y=1+2(4)=9\).
   **Answer:** \(\boxed{\sum xy=34,\ y=1+2x,\ \hat y(4)=9}\).
8. **Correlation and regression.** Correlation is a unit-free symmetric
   association measure; regression gives a directional prediction. For
   \(X=(1,2,3)\), \(Y=(3,5,7)\), each point lies on \(y=1+2x\), so
   \(r=1\), \(\bar x=2\), \(\bar y=5\), and the Y-on-X slope is 2.
   Predicting at \(x=4\) gives \(\hat y=1+2(4)=9\).
   **Answer:** perfect positive correlation and fitted line \(y=1+2x\).
9. **Type I and Type II errors.** For \(H_0:\mu=50\) versus
   \(H_1:\mu\ne50\), Type I error rejects a true \(H_0\) (probability
   \(\alpha\)); Type II error fails to reject a false \(H_0\) (probability
   \(\beta\)). At \(\alpha=0.05\), the test's long-run Type I risk is 5%.
   **Answer:** state which hypothesis is true before naming the error; failure
   to reject is not proof that \(H_0\) is true.
10. **ANOVA F-ratio.** \(F=MS_B/MS_W\) compares between-group and
    within-group variation. For \(A=(1,2)\), \(B=(3,4)\), group means are
    1.5 and 3.5 and the grand mean is 2.5. Thus \(SS_B=4\), \(SS_W=1\),
    \(df_B=1,df_W=2\), \(MS_B=4,MS_W=0.5\), and \(F=8\).
    At 5%, \(F_{1,2}=18.513\), so do not reject equal means.
    **Answer:** \(F=8\); this example is not significant at 5%.

### Section B — 10 full step-by-step long-answer alternatives

The question paper immediately above gives five OR choices. Solve both alternatives for practice; each has its own data and checked final result.

## Unit I (a) — grouped mean, variance, SD and CV

**Question data:** classes \(0-10,10-20,20-30,30-40\), frequencies \(3,5,7,5\).
Treat these as a population frequency distribution.

**Formula choice:** grouped midpoint method; population denominator \(N\).

| Class | \(f\) | Midpoint \(x\) | \(fx\) | \(x-\bar x\) | \(f(x-\bar x)^2\) |
|---|---:|---:|---:|---:|---:|
| 0–10 | 3 | 5 | 15 | -17 | 867 |
| 10–20 | 5 | 15 | 75 | -7 | 245 |
| 20–30 | 7 | 25 | 175 | 3 | 63 |
| 30–40 | 5 | 35 | 175 | 13 | 845 |
| **Total** | **20** | | **440** | | **2020** |

\[
N=20,\quad \bar x=440/20=22,\quad
\sigma^2=2020/20=101,\quad \sigma=\sqrt{101}=10.050
\]
\[
CV=(10.050/22)100=45.68\%
\]

**Answer/interpretation:** mean 22, variance 101, SD 10.05 and CV 45.68%.
Changing the frequencies requires recomputing \(N,\sum fx,\bar x\) and the last
column; retain population denominator only when the table represents the whole group.

**Boxed result:** $\boxed{\bar x=22,\ \sigma^2=101,\ \sigma=10.050,\ CV=45.68\%}$

## Unit I (b) — grouped quartiles

**Question data:** class frequencies \(10–20:4,\ 20–30:6,\ 30–40:8,\
40–50:2\). Cumulative frequencies \(4,10,18,20\), hence \(N=20\).

For \(Q_1\), position \(N/4=5\), class 20–30:
\(L=20,CF=4,f=6,h=10\).
\[
Q_1=20+\frac{5-4}{6}(10)=21.667
\]
For \(Q_3\), position \(3N/4=15\), class 30–40:
\(L=30,CF=10,f=8,h=10\).
\[
Q_3=30+\frac{15-10}{8}(10)=36.25
\]
\[
QD=(36.25-21.667)/2=7.292,\quad
C_{QD}=(36.25-21.667)/(36.25+21.667)=0.252
\]

**Interpretation:** middle-half spread has semi-interquartile width about 7.292.
Re-locate both positions if frequencies change.

**Boxed result:** $\boxed{Q_1=21.667,\ Q_3=36.25,\ QD=7.292,\ C_{QD}=0.252}$

## Unit II (a) — PDF normalization, CDF and moments

Let \(f(x)=kx^2\) for \(0\le x\le1\), zero elsewhere.
\[
\int_0^1kx^2dx=1\Rightarrow k/3=1\Rightarrow k=3
\]
\[
F(x)=
\begin{cases}
0&x<0\\
x^3&0\le x\le1\\
1&x>1
\end{cases}
\]
\[
E(X)=\int_0^1x(3x^2)dx=3/4,\quad
E(X^2)=\int_0^1x^2(3x^2)dx=3/5
\]
\[
\operatorname{Var}(X)=3/5-(3/4)^2=3/80=0.0375
\]
For \(P(1/4<X<3/4)\), subtract CDF values:
\(F(3/4)-F(1/4)=27/64-1/64=13/32=0.40625\).

**Boxed result:** $\boxed{k=3,\ F(x)=x^3\ (0\le x\le1),\ P=13/32,\ E(X)=3/4,\ Var(X)=3/80}$

## Unit II (b) — PMF normalization and moments

Let \(P(X=x)=k(x+1)\), \(x=0,1,2\).
\[
k(1+2+3)=1\Rightarrow k=1/6
\]

| \(x\) | \(p(x)\) | \(xp(x)\) | \(x^2p(x)\) |
|---:|---:|---:|---:|
| 0 | 1/6 | 0 | 0 |
| 1 | 2/6 | 2/6 | 2/6 |
| 2 | 3/6 | 6/6 | 12/6 |
| **Sum** | **1** | **8/6** | **14/6** |

\[
E(X)=8/6=4/3,\quad E(X^2)=14/6=7/3
\]

\[
\operatorname{Var}(X)=7/3-(4/3)^2=5/9
\]

**Boxed result:** $\boxed{k=1/6,\ E(X)=4/3,\ E(X^2)=7/3,\ Var(X)=5/9}$

## Unit III (a) — binomial probability

Let \(X\sim Bin(8,0.7)\). Then \(q=0.3\), \(E(X)=np=5.6\),
\(\operatorname{Var}(X)=npq=1.68\).
\[
P(X=5)=\binom85(0.7)^5(0.3)^3
=56(0.16807)(0.027)=0.2541
\]
For at least 5:
\[
P(X\ge5)=P_5+P_6+P_7+P_8
=0.2541+0.2965+0.1977+0.0576=0.8059
\]
If \(n,p\) change, recompute each binomial term; keep the complement shortcut
for at-least questions when it is shorter.

**Boxed result:** $\boxed{P(X=5)=0.2541,\ P(X\ge5)=0.8059,\ E(X)=5.6,\ Var(X)=1.68}$

## Unit III (b) — Normal interval and exponential tail

For \(X\sim N(70,10^2)\), find \(P(60<X<85)\).
\[
Z_1=(60-70)/10=-1,\quad Z_2=(85-70)/10=1.5
\]
\[
P= \Phi(1.5)-\Phi(-1)=0.9332-0.1587=0.7745
\]
Thus 77.45% lie in the interval.

If an exponential waiting time has mean 4 minutes, \(\lambda=1/4=0.25\):
\[
P(X>6)=e^{-0.25(6)}=e^{-1.5}=0.2231
\]
New limits require new Z values or new exponential exponent.

**Boxed result:** $\boxed{P(60<X<85)=0.7745,\ P(T>6)=0.2231}$

## Unit IV (a) — fit a parabola

Fit \(y=a+bx+cx^2\) to \((-1,2),(0,1),(1,2),(2,5)\).

| \(x\) | \(x^2\) | \(x^3\) | \(x^4\) | \(y\) | \(xy\) | \(x^2y\) |
|---:|---:|---:|---:|---:|---:|---:|
| -1 | 1 | -1 | 1 | 2 | -2 | 2 |
| 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 2 | 2 | 2 |
| 2 | 4 | 8 | 16 | 5 | 10 | 20 |
| **Sum** | **6** | **8** | **18** | **10** | **10** | **24** |

Normal equations:
\[
10=4a+2b+6c,\quad10=2a+6b+8c,\quad24=6a+8b+18c
\]
Solving gives \(a=1,b=0,c=1\), so \(\hat y=1+x^2\).
At \(x=3,\hat y=10\). Residual is observed minus fitted; all four supplied
points have zero residual.

**Boxed result:** $\boxed{\hat y=1+x^2,\ \hat y(3)=10}$

## Unit IV (b) — Pearson correlation and regression

For \(X=(2,4,5,7,9)\), \(Y=(1,3,4,8,10)\), means are
\(\bar x=5.4,\bar y=5.2\).

| \(dx\) | \(dy\) | \(dx^2\) | \(dy^2\) | \(dxdy\) |
|---:|---:|---:|---:|---:|
| -3.4 | -4.2 | 11.56 | 17.64 | 14.28 |
| -1.4 | -2.2 | 1.96 | 4.84 | 3.08 |
| -0.4 | -1.2 | 0.16 | 1.44 | 0.48 |
| 1.6 | 2.8 | 2.56 | 7.84 | 4.48 |
| 3.6 | 4.8 | 12.96 | 23.04 | 17.28 |
| **Sum** | | **29.20** | **54.80** | **39.60** |

\[
r=39.60/\sqrt{29.20(54.80)}=0.990
\]

Using \(r=0.990\), \(s_x=\sqrt{29.2/4}=2.702\),
\(s_y=\sqrt{54.8/4}=3.701\):
\[
b_{yx}=r(s_y/s_x)=1.356,\quad b_{xy}=r(s_x/s_y)=0.723
\]
Regression lines:
\[
y-5.2=1.356(x-5.4),\quad x-5.4=0.723(y-5.2)
\]
They pass through \((5.4,5.2)\); product of slopes is approximately \(r^2\).

**Boxed result:** $\boxed{r=0.990,\ y-5.2=1.356(x-5.4),\ x-5.4=0.723(y-5.2)}$

## Unit V (a) — \(2\times2\) chi-square independence

| | Pass | Fail | Total |
|---|---:|---:|---:|
| Method A | 30 | 10 | 40 |
| Method B | 20 | 20 | 40 |
| Total | 50 | 30 | 80 |

Expected counts \(E=RC/N\): 25,15,25,15.
\[
\chi^2=25/25+25/15+25/25+25/15=4.667,\quad df=1
\]
At \(\alpha=0.05,\chi^2_{.05,1}=3.841\); \(4.667>3.841\), reject
independence. Method and outcome are associated.

**Boxed result:** $\boxed{\chi^2=4.667,\ df=1,\ reject\ independence\ at\ \alpha=0.05}$

## Unit V (b) — one-way ANOVA

Groups \(A=(8,9,10),B=(5,6,7),C=(9,10,11)\).
Group means \(9,6,10\), grand mean \(25/3=8.333\).
\[
SS_B=3(9-8.333)^2+3(6-8.333)^2+3(10-8.333)^2=26
\]
Within SS \(=2+2+2=6\). Degrees of freedom \(df_B=2,df_W=6\).
\[
MS_B=26/2=13,\quad MS_W=6/6=1,\quad F=13
\]
At 5%, \(F_{2,6}=5.143\); \(13>5.143\), reject equal means. A post-hoc test
would be needed to determine which group pairs differ.

**Boxed result:** $\boxed{F=13,\ df=(2,6),\ reject\ equal\ means\ at\ 5\%}$


# Distinct SA question bank (125 questions)

This bank contains **25 distinct questions per unit**: ten 2-mark, eight
3-mark and seven 5-mark questions. The 5-mark numerical questions require:
question type, formula choice and reason, symbol meanings, given data, setup,
substitution, arithmetic, final answer, interpretation, one common error and a
changed-data rule. For 2 marks use definition + formula/property + example; for
3 marks use definition + key points/comparison + example/calculation + a
table, diagram or flow.

## Unit I — Descriptive statistics (Q1–Q25)

### 2-mark questions

1. Define arithmetic mean and state one property with a three-value example.
2. Distinguish population mean from sample mean and write both symbols.
3. Define range and coefficient of range; state one limitation.
4. Define variance and standard deviation and give a simple numerical example.
5. State population and sample variance formulas and explain their denominators.
6. Define quartiles and identify the observation represented by Q2.
7. Write grouped-data formulas for Q1 and Q3 and explain every symbol.
8. Define mean deviation about the mean and write its grouped formula.
9. Define covariance and explain what a negative sign indicates.
10. Define coefficient of variation and state when it is useful.

### 3-mark questions

11. Compare range, quartile deviation and mean deviation in a three-row table.
12. Explain why variance is expressed in squared units but SD is not.
13. Find the mean and range of 6, 8, 11, 12, 13 and interpret both.
14. For 4, 6, 8, 10, calculate population variance and SD in a setup table.
15. Explain the effect of adding a constant to every observation on mean and SD.
16. Compare covariance and correlation by units, bounds and interpretation.
17. Given Q1=18 and Q3=42, calculate QD and its coefficient with an interpretation.
18. Show the cumulative-frequency flow used to locate a quartile class.

### 5-mark questions

19. For classes 0–10, 10–20, 20–30, 30–40 with frequencies 3, 5, 7, 5,
calculate grouped mean, variance, SD and CV with a complete midpoint table.
20. For classes 10–20, 20–30, 30–40, 40–50 with frequencies 4, 6, 8, 2,
find Q1, Q3, QD and coefficient of QD, showing cumulative frequencies.
21. For paired data X=(2,4,6,8), Y=(5,7,6,10), calculate sample covariance and
interpret its sign and magnitude.
22. Compare A=(12,15,18,21,24) and B=(30,32,35,39,44) using mean, SD and CV;
state which is more consistent and why CV is selected.
23. Calculate mean deviation about the median for 3, 5, 7, 9, 12, showing
ordered data, absolute deviations and interpretation.
24. A frequency table has x=1,2,3,4 and f=2,3,4,1. Find mean, variance and
coefficient of variation, explaining population versus sample choice.
25. For two groups with means 40 and 50 and SDs 6 and 9, compute CVs, compare
relative spread, and state how the conclusion changes if the means are negative.

## Unit II — Random variables and probability (Q26–Q50)

### 2-mark questions

26. Define a random variable and distinguish discrete from continuous with examples.
27. State the two conditions required for a valid PMF.
28. Define a PDF and explain why a density value is not a point probability.
29. Define CDF and state its monotonicity and limiting properties.
30. Write E(X) and Var(X) for a discrete random variable with symbol meanings.
31. Write E(X) and Var(X) for a continuous random variable.
32. State the relation between PMF and CDF for a discrete variable.
33. State the relation between PDF and CDF for a continuous variable.
34. Explain why P(a<X<b)=F(b)-F(a).
35. Give one example each of a discrete and a continuous measurement.

### 3-mark questions

36. Compare PMF, PDF and CDF in a table of domain, operation and probability use.
37. Check whether p(x)=(x+1)/6 for x=0,1,2 is a valid PMF.
38. For P(X=x)={0.2,0.5,0.3} at x={1,2,3}, calculate E(X) and Var(X).
39. Explain the normalization process for f(x)=kx on 0<x<2.
40. Derive the CDF of a uniform density on (0,1) and sketch its two regions.
41. Explain expectation linearity using E(aX+b)=aE(X)+b.
42. For \(F(x)=0\) when \(x\le0\), \(F(x)=x^2/16\) when \(0<x<4\),
and \(F(x)=1\) when \(x\ge4\), calculate \(P(1<X<3)\) by subtraction.
43. Draw a discrete PMF stem/table and a continuous PDF curve, labelling probability.

### 5-mark questions

44. Given p(x)=k(x+1) for x=0,1,2, find k, verify the PMF, and calculate
E(X) and Var(X) with a full probability table.
45. For f(x)=kx^2, 0<x<1, find k, derive F(x), calculate P(1/4<X<3/4)
and obtain E(X) and Var(X) by integration.
46. A CDF is 0 for x<0, x/2 for 0≤x<2 and 1 for x≥2. Derive its PDF,
calculate P(0.5<X<1.5), and explain continuity at the endpoints.
47. For a PMF on x=0,1,2,3 with probabilities k,2k,3k,4k, find k,
E(X), E(X²) and Var(X), showing normalization before moments.
48. If f(x)=3x² on (0,1), calculate P(X>0.8), E(X), Var(X), and interpret
the right-tail probability.
49. A random variable takes values -1, 0, 1 with probabilities 0.25, 0.5,
0.25. Calculate E(X), Var(X), E(2X+3), and explain symmetry.
50. Given F(x)=1-e^{-2x} for x≥0, find the PDF, P(X≤2), P(X>2), mean and
variance, identifying the continuous-distribution method used.

## Unit III — Probability distributions and MGF (Q51–Q75)

### 2-mark questions

51. State binomial conditions and its PMF, mean and variance.
52. State Poisson PMF and explain why its mean equals its variance.
53. Define the normal distribution and write the standard score formula.
54. State the exponential PDF, CDF, mean and variance.
55. Define an MGF and state how its first two derivatives give moments.
56. Distinguish “exactly”, “at most” and “at least” in a binomial question.
57. State the Poisson rate conversion rule when the time interval changes.
58. State the memoryless property of the exponential distribution.
59. Explain the meaning of Z=0 and Z=2 in a normal model.
60. Write the MGF of a Poisson random variable and identify its parameter.

### 3-mark questions

61. Explain binomial versus Poisson selection using trials, p and interval rate.
62. Calculate P(X=2) for n=5, p=0.4 and state the binomial assumptions.
63. A rate is 6 arrivals/hour; find the Poisson parameter for 20 minutes.
64. Standardize X=72 for N(60,6²) and explain the table lookup.
65. Compare normal and exponential distributions by shape, support and use.
66. Show the exponential memoryless equation \(P(X>s+t\mid X>s)=P(X>t)\).
67. Differentiate M(t)=e^{3(e^t-1)} once and state E(X).
68. Explain how a two-tailed normal probability is obtained from symmetry.

### 5-mark questions

69. A machine succeeds with p=0.7 in 8 independent trials. Find P(X=5),
P(X≥5), mean and variance, showing complement selection and arithmetic.
70. Calls arrive at 3 per hour. For a 30-minute interval find P(X=0), P(X=2)
and P(X≥1), explaining the rate conversion.
71. For X~N(70,10²), calculate P(60<X<85), showing both Z values, table
areas, subtraction and interpretation as a percentage.
72. Waiting time is exponential with mean 4 minutes. Find P(X>6),
P(X≤3), median waiting time and variance, stating the survival formula.
73. Given M_X(t)=e^{5(e^t-1)}, obtain E(X), E(X²) and Var(X), showing
differentiation at zero and identifying the distribution.
74. A binomial process has n=12 and p=0.25. Calculate P(X≤2), SD and the
most likely count, showing each probability term and a changed-n rule.
75. A normal test score has mean 50 and SD 8. Find the score cutting off the
top 10%, showing inverse standardization and interpretation.

## Unit IV — Curve fitting, correlation and regression (Q76–Q100)

### 2-mark questions

76. State the least-squares principle and the quantity minimized.
77. Write the two normal equations for y=a+bx and define a and b.
78. Write the three normal equations for y=a+bx+cx².
79. Define Pearson correlation and state its range.
80. Write Spearman’s rank formula and define d and n.
81. Explain why tied ranks are replaced by average ranks.
82. Define regression and distinguish prediction from association.
83. Write the Y-on-X regression equation and identify its slope.
84. Write the X-on-Y regression equation and identify its slope.
85. State the relationship \(b_{xy}b_{yx}=r^2\) and its use as a check.

### 3-mark questions

86. Compare correlation and regression by purpose, symmetry and units.
87. Explain positive, negative and zero correlation with a mini scatter diagram.
88. For three points (1,2), (2,4), (3,5), calculate the straight-line sums.
89. Show how centering x reduces the straight-line normal equations.
90. State the parabola fitting workflow and list every required sum.
91. Rank \(X=(10,20,20,30,40,50)\) and
\(Y=(12,18,24,30,36,42)\); show how the tied X values are ranked.
92. Given r=0.8, sx=5 and sy=10, calculate both regression coefficients.
93. Explain why regression lines pass through (x-bar, y-bar).

### 5-mark questions

94. Fit y=a+bx to (1,2), (2,3), (3,5), (4,7), show the complete
calculation table, equation, prediction at x=5 and slope interpretation.
95. Fit y=a+bx+cx² to x=-2,-1,0,1,2 and y=5,2,1,2,5, showing the
normal equations, solution, fitted curve and residual interpretation.
96. Calculate Pearson r for X=(2,4,5,7,9), Y=(1,3,4,8,10), showing
deviation columns, substitution, range check and interpretation.
97. Calculate Spearman rho for rankings X=(1,2,3,4,5,6), Y=(2,1,4,3,6,5),
showing d and d² columns and rank-association interpretation.
98. For x-bar=20, y-bar=50, sx=4, sy=10 and r=0.6, write both regression
lines and predict Y at X=25 and X at Y=65.
99. For \(X=(10,20,20,30,40,50)\) and \(Y=(8,12,16,24,20,30)\),
assign average ranks and calculate Spearman correlation from the tied ranks.
Explain why the no-tie shortcut is unsafe.
100. Advertising spend \(x\) (in thousands) and monthly sales \(y\) (in
thousands) are shown below. Fit the least-squares line and predict sales at
\(x=45\); state the formula choice, symbols and changed-data rule.

| \(x\) | 10 | 20 | 30 | 40 | 50 |
|---:|---:|---:|---:|---:|---:|
| \(y\) | 20 | 25 | 31 | 34 | 40 |

## Unit V — Hypothesis testing and ANOVA (Q101–Q125)

### 2-mark questions

101. Define null and alternative hypotheses with a testing example.
102. Define Type I and Type II errors and write their probabilities.
103. Define significance level, confidence level and power.
104. Define critical region and critical value.
105. State when a one-sample t-test is preferred to a z-test.
106. Write the chi-square goodness-of-fit statistic and its symbols.
107. Write the F statistic for comparing two variances.
108. State the Fisher Z transformation purpose.
109. State one-way ANOVA hypotheses and the F-ratio.
110. State the two-way ANOVA factors and explain interaction.

### 3-mark questions

111. Make a decision table for p-value versus alpha and interpret both rows.
112. Compare z-test and t-test by variance knowledge, sample size and distribution.
113. Explain chi-square goodness-of-fit versus independence in a table.
114. Explain why expected frequencies are calculated before chi-square.
115. Write a one-way ANOVA table with SS, df, MS and F columns.
116. Explain between-group and within-group variation with a labelled flow.
117. Compare F-test and ANOVA even though both use an F ratio.
118. Explain Fisher Z’s approximate normality and its use for testing correlation.

### 5-mark questions

119. A sample has n=16, mean=52, s=4; test H0: μ=50 at 5% two-tailed
using a t-test, showing type, symbols, substitution, df, decision and meaning.
120. Observed counts are (18,22,20,20) under equal expected proportions.
Perform a chi-square goodness-of-fit test, show E, each contribution, df,
decision and interpretation.
121. Two independent samples have s1²=25, n1=10 and s2²=16, n2=12.
Perform an F-test at 5%, placing the larger variance in the numerator and
stating the changed-order rule.
122. Test a reported sample correlation r=0.6 from n=20 using Fisher Z at
the 5% level; show transformation, standard error, statistic, decision and
interpretation.
123. Groups are A=(8,9,10), B=(5,6,7), C=(9,10,11). Complete one-way ANOVA,
show group/grand means, SSB, SSE, df, MS, F and the conclusion.
124. Test independence for the observed 2×3 table; calculate expected cells,
each chi-square contribution, degrees of freedom and the 5% decision.

| Group | Category 1 | Category 2 | Category 3 |
|---|---:|---:|---:|
| A | 30 | 20 | 10 |
| B | 10 | 20 | 30 |

125. Complete a two-way ANOVA with replication for the observations below.
Calculate Rows, Columns, interaction, Error and Total SS; complete df, MS and
F; interpret each factor and the interaction at 5%.

| Factor A | Factor B1 | Factor B2 |
|---|---|---|
| A1 | 4, 6 | 8, 10 |
| A2 | 6, 8 | 10, 12 |

---

# Complete answer key for the 125-question bank

**How to read:** Every answer identifies the important formula, the calculation
steps and the interpretation. When a question is theoretical, the definition,
formula/property and example are shown explicitly.

## Unit I Complete Step-by-Step Answers (Q1–Q25)

1. **Arithmetic mean:** \(\bar x=\sum x_i/n\) (ungrouped) or
   \(\bar x=\sum fx/\sum f\) (grouped). It is the balance point. Example:
   \(4,6,8\) gives \(18/3=6\).
2. Population mean is \(\mu=\sum x_i/N\); sample mean is
   \(\bar x=\sum x_i/n\). Important: \(N\) is population size, \(n\) sample size.
   Example: \(\mu=20/5=4\) for population \((2,3,4,5,6)\).
3. Range \(=L-S\); coefficient \(=(L-S)/(L+S)\). Example: for \(10,20,35,45\),
   range \(=35\), coefficient \(=35/55=0.636\). Limitation: only extremes matter.
4. Variance is average squared deviation; SD is the square root of variance.
   Example: for \(2,4,6,8,10\), mean \(=6\), \(\sigma^2=8\), \(\sigma=\sqrt8=2.828\).
5. Population: \(\sigma^2=\sum(x-\mu)^2/N\). Sample:
   \(s^2=\sum(x-\bar x)^2/(n-1)\). The sample formula uses \(n-1\) because
   degrees of freedom remain after estimating the mean.
6. Quartiles divide ordered data into four equal parts. \(Q_1,Q_2,Q_3\) are
   lower quartile, median and upper quartile. Example: \(1,3,5,7,9\) has
   \(Q_2=5\).
7. \(Q_k=L+[kN/4-CF]/f\times h\), \(k=1,3\). Symbols: \(L\) lower boundary,
   \(CF\) cumulative frequency before class, \(f\) class frequency,
   \(h\) class width, \(N\) total frequency.
8. \(MD_A=\sum f_i|x_i-A|/\sum f_i\). It averages absolute distances from \(A\).
   Example: deviations \(1,0,1\) give \(MD=2/3\).
9. \(\operatorname{Cov}(X,Y)=\sum(x-\bar x)(y-\bar y)/(n-1)\). Negative covariance
   means larger \(X\) tends with smaller \(Y\). Example sign: paired movements
   \((-2,+1),(+2,-1)\) give negative total covariance.
10. \(CV=\sigma/\bar x\times100\%\). It compares relative consistency across
   different units or scales. Example: mean 100, SD 10 gives \(CV=10\%\).

11. | Measure | Formula | When useful | Main limitation |
   |---|---|---|---|
   | Range | \(L-S\) | quick check | ignores middle values |
   | QD | \((Q_3-Q_1)/2\) | middle 50% | ignores tails |
   | MD | \(\sum f_i\lvert x_i-A\rvert/N\) | average absolute distance | less algebraically convenient than variance |
12. \((x-\mu)^2\) changes variance's unit to \((unit)^2\); SD removes this by
   taking a square root. Example: heights in cm yield variance in cm² but SD in cm.
13. Mean \(=(6+8+11+12+13)/5=50/5=10\). Range \(=13-6=7\).
   Interpretation: average 10 and observations span 7 units.
14. Mean \(=(4+6+8+10)/4=7\). Squared deviations: \(9,1,1,9\);
   population variance \(=20/4=5\); SD \(\sqrt5=2.236\).
15. If each observation becomes \(x+c\), mean becomes \(\bar x+c\), while
   variance and SD are unchanged because deviations are unchanged. Example:
   \(2,4,6\) to \(12,14,16\) shifts mean \(4\) to \(14\), but SD stays \(1.633\).
16. | Covariance | Correlation |
   |---|---|
   | has units and unbounded scale | unit-free, \(-1\le r\le1\) |
   | positive/negative/zero direction | direction plus strength |
   | not directly comparable | directly comparable |
   Example: positive covariance with \(r=0.8\) indicates strong positive association.
17. \(QD=(42-18)/2=12\).
   \(C_{QD}=(42-18)/(42+18)=24/60=0.4\). The middle 50% has half-spread 12 units.
18. Flow: list class boundaries → add frequencies to obtain cumulative frequency
   → calculate \(N\) → locate \(kN/4\) → select first class with \(CF\ge kN/4\)
   → substitute in \(Q_k=L+[kN/4-CF]/f\times h\).

19. **Given:** frequencies \(3,5,7,5\); midpoints \(5,15,25,35\).

   | \(x_i\) | 5 | 15 | 25 | 35 |
   |---|---|---|---|---|
   | \(f_i\) | 3 | 5 | 7 | 5 |

   \(N=20,\sum fx=15+75+175+175=440,\bar x=22\).
   \(\sum f(x-\bar x)^2=2020\).
   \(\sigma^2=2020/20=101,\sigma=10.05\).
   \(CV=10.05/22\times100=45.68\%\).
   Interpret: mean 22; relative dispersion about 45.68%; changed data require
   rebuilding the \(fx\) and deviation table.

20. **Given:** cumulative frequencies \(4,10,18,20\), \(N=20\).
   \(Q_1\) position \(=5\), so class \(20-30\):
   \(Q_1=20+(5-4)/6\times10=21.667\).
   \(Q_3\) position \(=15\), class \(30-40\):
   \(Q_3=30+(15-10)/8\times10=36.25\).
   \(QD=(36.25-21.667)/2=7.2915\).
   \(C_{QD}=14.583/57.917=0.252\). A changed class boundary changes \(L,CF,h\).

21. \(\bar x=5,\bar y=7\). Products \((x-\bar x)(y-\bar y)\):
   \(6,0,-1,9\); sum \(14\). Sample covariance \(=14/3=4.667\).
   The positive result indicates same-direction tendency.
   Changed paired values require every deviation and product; do not divide by
   \(n\) when using sample covariance.

22. A: mean 18, population SD 6, CV \(=33.33\%\).
   B: mean 36, population SD \(\sqrt{25.2}=5.020\), CV \(=13.94\%\).
   B is more consistent because lower relative dispersion; CV is chosen instead
   of raw SD because means differ. Conventional CV comparisons require a
   meaningful positive ratio-scale mean; a zero or negative mean makes the
   usual relative-spread interpretation undefined or misleading.

23. Ordered median \(=7\). Absolute deviations from 7:
   \(4,2,0,2,5\); sum \(13\). \(MD=13/5=2.6\).
   A changed median or observation must change both the chosen average and the
   absolute deviation table.

24. **Given:** \(x=1,2,3,4\), \(f=2,3,4,1\). These frequencies describe the
   complete distribution, so use population variance (divide by \(N\)).

   | \(x\) | \(f\) | \(fx\) | \(fx^2\) |
   |---:|---:|---:|---:|
   | 1 | 2 | 2 | 2 |
   | 2 | 3 | 6 | 12 |
   | 3 | 4 | 12 | 36 |
   | 4 | 1 | 4 | 16 |
   | **Total** | **10** | **24** | **66** |

   \(N=\sum f=10\), \(\bar x=\sum fx/N=24/10=2.4\).
   \(E(X^2)=\sum fx^2/N=66/10=6.6\).
   \(\sigma^2=E(X^2)-\bar x^2=6.6-(2.4)^2=0.84\);
   \(\sigma=\sqrt{0.84}=0.9165\).
   \(CV=(0.9165/2.4)100=38.19\%\).
   If the values are a sample instead, \(\sum f(x-\bar x)^2=8.4\) and
   \(s^2=8.4/(10-1)=0.9333\); do not mix the population denominator \(N\)
   with sample data.

25. **Formula:** \(CV=100s/\bar x\), a unit-free comparison of relative
   dispersion when both means are meaningful and positive.

   | Group | Mean | SD | \(CV=100(SD/\text{mean})\) |
   |---|---:|---:|---:|
   | A | 40 | 6 | \(100(6/40)=15\%\) |
   | B | 50 | 9 | \(100(9/50)=18\%\) |

   Since \(15\%<18\%\), group A is more consistent relative to its mean.
   For negative means, do not silently take an absolute value: the conventional
   CV loses its ordinary relative-spread interpretation; report SDs or use an
   explicitly stated alternative only if the course defines one.

## Unit II Complete Step-by-Step Answers (Local Q1–Q25; Bank Q26–Q50)

26. A random variable assigns a numerical value to an outcome. Discrete:
   number of heads; continuous: waiting time. Important: countable vs interval.
27. Valid PMF must satisfy \(p(x)\ge0\) for every \(x\) and
   \(\sum_{\text{all }x}p(x)=1\). Example: \(0.2,0.3,0.5\) at three values.
28. A PDF is a density: \(f(x)\ge0,\int f(x)dx=1\). A PDF value is not a point
   probability. Example: \(P(a<X<b)=\int_a^bf(x)dx\).
29. CDF \(F(x)=P(X\le x)\). It is non-decreasing, \(F(-\infty)=0\),
   \(F(\infty)=1\). Example: \(F(x)=x/2\) for \(0<x<2\).
30. Discrete: \(E(X)=\sum xp(x)\),
   \(\operatorname{Var}(X)=\sum x^2p(x)-[E(X)]^2\). Symbols are value \(x\),
   probability \(p(x)\).
31. Continuous: \(E(X)=\int xf(x)dx\),
   \(\operatorname{Var}(X)=\int x^2f(x)dx-[E(X)]^2\).
32. Discrete CDF is the cumulative sum:
   \(F(x)=\sum_{t\le x}p(t)\); PMF is the jump: \(p(x)=F(x)-F(x^-)\).
33. Continuous: \(f(x)=F'(x)\), \(F(x)=\int_{-\infty}^xf(u)du\).
34. \(F(b)-F(a)=P(X\le b)-P(X\le a)=P(a<X\le b)\); for continuous variables
   endpoint inclusion does not change probability.
35. Discrete: number of defective items. Continuous: temperature or time.

36. | Object | Domain | Operation | Use |
   |---|---|---|---|
   | PMF | discrete | sum | exact/cumulative point probabilities |
   | PDF | continuous | integral | interval probabilities |
   | CDF | both | cumulative | \(P(X\le x)\) and interval differences |
37. \(p(0)=1/6,p(1)=2/6,p(2)=3/6\), all non-negative and sum \(=6/6=1\).
   Therefore it is valid.
38. \(E(X)=0.2+1+0.9=2.1\).
   \(E(X^2)=0.2+2+2.7=4.9\).
   \(\operatorname{Var}=4.9-(2.1)^2=0.49\).
39. \(\int_0^2kx\,dx=k[x^2/2]_0^2=2k=1\Rightarrow k=1/2\).
   The probability in \([a,b]\) is \(\int_a^b(x/2)dx\).
40. Uniform \(f(x)=1\), \(0<x<1\).
   \(F(x)=0\) for \(x\le0\), \(F(x)=x\) for \(0<x<1\), \(F(x)=1\) for \(x\ge1\).
41. \(E(aX+b)=aE(X)+b\) and \(\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)\).
   The constant shift cancels from variance.
42. \(P(1<X<3)=F(3)-F(1)=9/16-1/16=1/2\).
   The interval probability is the increase in the CDF from 1 to 3.
43. Discrete PMF: make an \(x/p(x)\) table or vertical bars summing to 1.
   Continuous PDF: draw a non-negative area whose total integral is 1.

44. \(\sum k(x+1)=k(1+2+3)=6k=1\), so \(k=1/6\).
   Probabilities are \(1/6,2/6,3/6\).
   \(E(X)=(1+4+9)/6=14/6=7/3\).
   \(E(X^2)=(1+8+27)/6=36/6=6\).
   \(\operatorname{Var}=6-(7/3)^2=5/9\).
   Common error: omitting \(k\) in the second moment.

45. \(\int_0^1kx^2dx=k/3=1\Rightarrow k=3\).
   \(F(x)=x^3\). \(P(1/4<X<3/4)=27/64-1/64=26/64=13/32\).
   \(E(X)=3/4,\ E(X^2)=3/5\), \(\operatorname{Var}=3/5-9/16=3/80\).
   Changed limits require recomputing \(F(b)-F(a)\).

46. \(f(x)=F'(x)=1/2\) for \(0<x<2\), and 0 outside.
   \(P(0.5<X<1.5)=F(1.5)-F(0.5)=0.75-0.25=0.50\).
   \(F\) is continuous at 0 and 2, although PDF may jump.

47. \(k+2k+3k+4k=10k=1\Rightarrow k=0.1\).
   Probabilities are \(0.1,0.2,0.3,0.4\).
   \(E(X)=0.1+0.4+0.9+1.6=3\).
   \(E(X^2)=0.1+0.8+2.7+6.4=10\).
   \(\operatorname{Var}=10-9=1\).

48. \(P(X>0.8)=1-\int_0^{0.8}3x^2dx=1-0.512=0.488\).
   \(E(X)=\int_0^1x(3x^2)dx=3/4\).
   \(E(X^2)=\int_0^1x^2(3x^2)dx=3/5\).
   \(\operatorname{Var}=3/5-9/16=3/80=0.0375\).

49. \(E(X)=(-1)(0.25)+0+0.25=0\).
   \(E(X^2)=0.25+0+0.25=0.5\), so variance \(=0.5\).
   \(E(2X+3)=2(0)+3=3\).
   Symmetry about zero explains mean zero.

50. \(f(x)=F'(x)=2e^{-2x},x\ge0\).
   \(P(X\le2)=1-e^{-4}=0.9817\).
   \(P(X>2)=e^{-4}=0.0183\).
   Mean \(=1/2\), variance \(=1/4\). This is an exponential distribution with
   \(\lambda=2\).

## Unit III Complete Step-by-Step Answers (Local Q1–Q25; Bank Q51–Q75)

51. Binomial needs fixed \(n\), independent trials, constant \(p\), success/failure.
   \(P(X=r)=C(n,r)p^r(1-p)^{n-r}\), \(E=np\), \(\operatorname{Var}=np(1-p)\).
52. For Poisson(\(\lambda\)), \(P(X=r)=e^{-\lambda}\lambda^r/r!\).
   The result \(E=\lambda\) and \(\operatorname{Var}=\lambda\) follows by summing
   the series; hence mean and variance equal.
53. \(X\sim N(\mu,\sigma^2)\), \(Z=(X-\mu)/\sigma\). \(Z=0\) is the mean,
   positive \(Z\) is above the mean. Example: \(\mu=60,\sigma=5,X=70\) gives \(Z=2\).
54. Exponential: \(f(x)=\lambda e^{-\lambda x}\),
   \(F(x)=1-e^{-\lambda x}\), mean \(=1/\lambda\), variance \(=1/\lambda^2\).
55. \(M_X(t)=E(e^{tX})\). First derivative at zero gives mean; second derivative
   gives second moment. \(\operatorname{Var}=M''(0)-[M'(0)]^2\).
56. Exactly \(r\): \(P(X=r)\). At most \(r\): \(P(X\le r)\).
   At least \(r\): \(P(X\ge r)=1-P(X\le r-1)\).
57. New \(\lambda=\text{old rate}\times\text{new time length}\). Example:
   6/hour becomes \(2\) for 20 minutes because \(6\times20/60=2\).
58. \(P(X>s+t\mid X>s)=P(X>t)=e^{-\lambda t}\). Past survival does not change
   future waiting probability.
59. \(Z=0\) is at the mean and \(Z=2\) is 2 SDs above the mean. For \(N(50,4^2)\),
   \(X=58\) corresponds to \(Z=2\).
60. \(M_X(t)=e^{\lambda(e^t-1)}\); \(\lambda\) is the Poisson mean and variance.

61. | Binomial | Poisson |
   |---|---|
   | fixed number \(n\) of trials | count over fixed interval |
   | known constant \(p\) | known rate \(\lambda\) |
   | exact trial outcomes | rare events or arrivals |

62. \(P(X=2)=C(5,2)(0.4)^2(0.6)^3=10(0.16)(0.216)=0.3456\).
   Assumptions are fixed \(n\), independence, constant \(p\), binary outcome.
63. \(6\) calls/hour for 20 minutes is \(\lambda=6\times20/60=2\).
64. \(Z=(72-60)/6=2\). It is 2 SD above the mean. The table gives
   \(P(Z<2)=0.9772\); therefore a value above 72 is \(0.0228\).
65. Normal is symmetric, continuous on all real values and is used for measurements.
   Exponential is right-skewed, continuous only for \(x\ge0\), and is used for
   waiting times. Both use continuous intervals; exact points have probability zero.
66. The memoryless property follows because
   \(P(X>s+t\mid X>s)=P(X>s+t)/P(X>s)
   =e^{-\lambda(s+t)}/e^{-\lambda s}=e^{-\lambda t}=P(X>t)\).
67. \(M'(t)=3e^t e^{3(e^t-1)}\), so \(M'(0)=3e^0e^0=3\).
   This is Poisson mean 3.
68. For \(|Z|>z\), calculate \(P(Z<-z)+P(Z>z)=2[1-\Phi(z)]\).
   Symmetry makes the two tails equal.

69. \(P(X=5)=C(8,5)(0.7)^5(0.3)^3\)
   \(=56(0.16807)(0.027)=0.2541\).
   \(P(X\ge5)=P5+P6+P7+P8\):
   \(0.2541+0.2965+0.1977+0.0576=0.8059\).
   Mean \(=5.6\), variance \(=1.68\).
   Changed \(n\) or \(p\) requires new combination and powers; do not reuse 56 or 0.8059.

70. \(\lambda=3(0.5)=1.5\).
   \(P(X=0)=e^{-1.5}=0.2231\).
   \(P(X=2)=e^{-1.5}(1.5)^2/2=0.2510\).
   \(P(X\ge1)=1-P0=0.7769\).
   For a 1-hour interval use \(\lambda=3\), not 1.5.

71. \(Z_a=(60-70)/10=-1\), \(Z_b=(85-70)/10=1.5\).
   \(\Phi(-1)=0.1587,\Phi(1.5)=0.9332\).
   Probability \(=0.9332-0.1587=0.7745\), or 77.45%.
   Interpretation: about 77.45% lies between 60 and 85.
   A changed limit requires a new \(Z\) and either subtraction or complement.

72. \(\lambda=1/4=0.25\).
   \(P(X>6)=e^{-1.5}=0.2231\).
   \(P(X\le3)=1-e^{-0.75}=0.5276\).
   Median \(=\ln2/0.25=2.7726\) minutes.
   \(\operatorname{Var}=1/(0.25)^2=16\).
   Common error: using \(1-e^{-6/4}\) for \(P(X>6)\).

73. \(M'(t)=5e^tM(t)\), \(M'(0)=5\).
   \(M''(t)=5e^tM(t)+25(e^t)^2M(t)\), hence \(M''(0)=5+25=30\).
   \(E(X)=5,\ E(X^2)=30,\operatorname{Var}(X)=30-25=5\).
   It is Poisson(\(\lambda=5\)).

74. \(P(X=0)=(0.75)^12=0.0317\).
   \(P(X=1)=12(0.25)(0.75)^11=0.1267\).
   \(P(X=2)=66(0.25)^2(0.75)^10=0.2336\).
   Sum \(=0.3920\).
   Mean \(=3\), SD \(=\sqrt{12(0.25)(0.75)}=\sqrt2.25=1.5\).
   Mode \(=\lfloor(n+1)p\rfloor=\lfloor3.25\rfloor=3\).
   For changed \(n\), recompute all combination terms and new mode.

75. Top 10% begins at \(Z=1.2816\).
   \(X=50+1.2816(8)=50+10.2528=60.2528\).
   A student score about 60.25 or higher is in the top 10% (normal model).
   For top 5% change \(Z\) to 1.645, then recompute.

## Unit IV Complete Step-by-Step Answers (Local Q1–Q25; Bank Q76–Q100)

76. Least squares minimizes \(S=\sum(y_i-\hat y_i)^2\). The fitted values are
   chosen to make residual squared distance minimum.
77. \(\sum y=na+b\sum x\), \(\sum xy=a\sum x+b\sum x^2\).
   \(a\) is intercept and \(b\) is slope.
78. \(\sum y=na+b\sum x+c\sum x^2\),
   \(\sum xy=a\sum x+b\sum x^2+c\sum x^3\),
   \(\sum x^2y=a\sum x^2+b\sum x^3+c\sum x^4\).
79. Pearson \(r=\sum dx\,dy/\sqrt{\sum dx^2\sum dy^2}\).
   It lies from \(-1\) to \(1\); sign is direction, magnitude is strength.
80. \(\rho=1-6\sum d^2/[n(n^2-1)]\), where \(d=R_X-R_Y\).
   \(n\) is number of paired observations.
81. Tied ranks receive their average rank, preventing arbitrary ordering.
   Example: ranks 1 and 2 tied become 1.5 and 1.5.
82. Regression predicts one variable from another; correlation measures association.
   The Y-on-X line predicts Y and is not interchangeable with X-on-Y.
83. \(y-\bar y=b_{yx}(x-\bar x)\), \(b_{yx}=r\sigma_y/\sigma_x\).
   \(b_{yx}\) is change in Y for one unit change in X.
84. \(x-\bar x=b_{xy}(y-\bar y)\), \(b_{xy}=r\sigma_x/\sigma_y\).
85. \(b_{xy}b_{yx}=r^2\). Both regression coefficients must have the same sign,
   and their product must lie between 0 and 1.

86. | Correlation | Regression |
   |---|---|
   | symmetric association | directional prediction |
   | unit-free | slope has units |
   | no dependent variable | identifies Y or X to predict |
87. Positive: points rise left to right. Negative: points fall.
   Zero: scatter has no linear trend. Example \(r\approx0.8, -0.8,0\).
88. \(\sum x=6,\sum y=11,\sum xy=23,\sum x^2=14,n=3\).
89. Center \(X'=x-\bar x\). Then \(\sum X'=0\), so normal equations separate:
   \(\bar y=a+b\bar x\) in effect, and \(b=\sum X'Y'/\sum X'^2\).
90. Prepare \(x,x^2,x^3,x^4,y,xy,x^2y\), calculate each sum, solve the three normal
   equations, write \(y=a+bx+cx^2\), and substitute the required \(x\).
91. Rank each list from smallest to largest:

   | Observation | 1 | 2 | 3 | 4 | 5 | 6 |
   | \(X\) | 10 | 20 | 20 | 30 | 40 | 50 |
   | \(R_X\) | 1 | 2.5 | 2.5 | 4 | 5 | 6 |
   | \(Y\) | 12 | 18 | 24 | 30 | 36 | 42 |
   | \(R_Y\) | 1 | 2 | 3 | 4 | 5 | 6 |

   The tied X observations occupy ranks 2 and 3, so each receives their mean,
   \((2+3)/2=2.5\); the next rank is 4.
92. \(b_{yx}=0.8(10/5)=1.6\);
   \(b_{xy}=0.8(5/10)=0.4\).
93. Every least-squares regression line passes through \((\bar x,\bar y)\)
   because the normal equation \(\sum(y-a-bx)=0\) gives
   \(\bar y=a+b\bar x\).

94. \(\sum x=10,\sum y=17,\sum xy=51,\sum x^2=30,n=4\).
   \(b=(4(51)-10(17))/(4(30)-100)=34/20=1.7\).
   \(\bar x=2.5,\bar y=4.25\), so \(a=4.25-1.7(2.5)=0\).
   Equation \(y=1.7x\). At \(x=5,\hat y=8.5\).
   Slope means a unit increase in X predicts 1.7 units increase in Y.
95. Symmetry gives \(\sum x=\sum x^3=0,\sum x^2=10,\sum x^4=34\),
   \(\sum y=15,\sum x^2y=44\).
   Equations are \(15=5a+10c\) and \(44=10a+34c\).
   From \(a=3-2c\), \(44=10(3-2c)+34c=30+14c\), giving \(c=1,a=1\).
   Equation \(y=1+x^2\). At \(x=-2,-1,0,1,2\), predictions are
   \(5,2,1,2,5\); every residual is zero. Good correction.
   Residual each observation is zero.
96. \(X=(2,4,5,7,9)\), mean \(5.4\); \(Y=(1,3,4,8,10)\), mean \(5.2\).
   \(\sum dxdy=39.6,\sum dx^2=29.2,\sum dy^2=54.8\).
   \(r=39.6/\sqrt{29.2(54.8)}=39.6/40.001=0.990\).
   Strong positive linear association.
97. With \(Y=(2,1,4,3,6,5)\), \(d=(-1,1,-1,1,-1,1)\), \(\sum d^2=6\).
   \(\rho=1-6(6)/(6(36-1))=1-36/210=0.8286\).
   Strong positive rank association.
98. \(b_{yx}=0.6(10/4)=1.5\);
   \(y-50=1.5(x-20)\), so \(y=1.5x+20\).
   \(b_{xy}=0.6(4/10)=0.24\);
   \(x-20=0.24(y-50)\), so \(x=0.24y+8\).
   At \(x=25,\hat y=57.5\). At \(y=65,\hat x=23.6\).
99. Assign midranks:

   | \(X\) | \(R_X\) | \(Y\) | \(R_Y\) | \(d=R_X-R_Y\) | \(d^2\) |
   |---:|---:|---:|---:|---:|---:|
   | 10 | 1 | 8 | 1 | 0 | 0 |
   | 20 | 2.5 | 12 | 2 | 0.5 | 0.25 |
   | 20 | 2.5 | 16 | 3 | -0.5 | 0.25 |
   | 30 | 4 | 24 | 5 | -1 | 1 |
   | 40 | 5 | 20 | 4 | 1 | 1 |
   | 50 | 6 | 30 | 6 | 0 | 0 |

   The mean of both rank lists is 3.5. Let \(u=R_X-3.5\) and \(v=R_Y-3.5\);
   then \(\sum uv=16,\ \sum u^2=17,\ \sum v^2=17.5\).
   With ties, use Pearson correlation of the average ranks:
   \(\rho=16/\sqrt{17(17.5)}=0.9276\), a strong positive association.
   The no-tie shortcut ignores the changed rank variances and is not exact.
100. **Kind:** least-squares straight-line prediction.
   Given \(n=5,\sum x=150,\sum y=150,\sum xy=4990,\sum x^2=5500\);
   \(\bar x=\bar y=30\). Use
   \(b=(n\sum xy-\sum x\sum y)/(n\sum x^2-(\sum x)^2)\), because both
   variables are paired and the required model is \(y=a+bx\).

   | \(x\) | \(y\) | \(x-30\) | \(y-30\) | \((x-30)(y-30)\) | \((x-30)^2\) |
   |---:|---:|---:|---:|---:|---:|
   | 10 | 20 | -20 | -10 | 200 | 400 |
   | 20 | 25 | -10 | -5 | 50 | 100 |
   | 30 | 31 | 0 | 1 | 0 | 0 |
   | 40 | 34 | 10 | 4 | 40 | 100 |
   | 50 | 40 | 20 | 10 | 200 | 400 |
   | **Sum** | | | | **490** | **1000** |

   Here \(n\) is the number of paired months, \(x\) is advertising spend and
   \(y\) is sales; the remaining \(\sum\) terms are the corresponding table totals.
   \(b=(5(4990)-150(150))/(5(5500)-150^2)=2450/5000=0.49\).
   \(a=\bar y-b\bar x=30-0.49(30)=15.3\), hence
   \(\hat y=15.3+0.49x\). At \(x=45\), \(\hat y=37.35\) thousand.
   New data require recomputing the sums before refitting.

## Unit V Complete Step-by-Step Answers (Local Q1–Q25; Bank Q101–Q125)

101. \(H_0\) states no difference/effect; \(H_1\) states a difference/effect.
   Example: \(H_0:\mu=50\), \(H_1:\mu\ne50\). Example only: observed data can
   lead to rejection or failure to reject.
102. Type I \(\alpha=P(\text{reject }H_0\mid H_0\text{ true})\).
   Type II \(\beta=P(\text{do not reject }H_0\mid H_1\text{ true})\).
103. Significance level is \(\alpha\); confidence level is \(1-\alpha\);
   power is \(1-\beta=P(\text{reject }H_0\mid H_1)\).
104. Critical region is the set of statistic values leading to rejection.
   The critical value is its boundary. Example: reject \(H_0\) if
   \(|z|>z_{\alpha/2}\).
105. Use one-sample t when population SD is unknown and data are approximately
   normal, especially for small \(n\). Formula:
   \(t=(\bar x-\mu_0)/(s/\sqrt n)\), \(df=n-1\).
106. \(\chi^2=\sum(O-E)^2/E\). \(O\) is observed frequency, \(E\) is expected
   frequency. Large differences make \(\chi^2\) large.
107. Place the larger variance in numerator:
   \(F=s_1^2/s_2^2\). \(H_0:\sigma_1^2=\sigma_2^2\).
108. Fisher \(Z=\frac12\ln[(1+r)/(1-r)]\). It converts correlation to an
   approximately normal statistic for inference on population correlation.
109. \(H_0:\mu_1=\mu_2=\cdots=\mu_k\);
   \(H_1:\) at least one mean differs. \(F=MS_B/MS_W\).
110. Two-way ANOVA has row and column factors and optionally interaction.
   Interaction means the effect of one factor changes across levels of the other.

111. | p-value result | Decision | Meaning |
   |---|---|---|
   | \(p<\alpha\) | reject \(H_0\) | evidence against \(H_0\) |
   | \(p\ge\alpha\) | do not reject \(H_0\) | insufficient evidence against \(H_0\) |
   “Do not reject” is not proof that \(H_0\) is true.
112. z-test uses known population variance and/or large-sample normal
   approximation. t-test uses unknown population variance and estimated \(s\).
   z uses normal distribution; t uses \(df=n-1\) for one mean.
113. | Goodness of fit | Independence |
   |---|---|
   | one variable against known pattern | two variables in contingency table |
   | \(df=k-1-s\) | \(df=(r-1)(c-1)\) |
   | tests distribution | tests association |
114. Expected frequencies represent counts predicted by \(H_0\).
   Independence expected cells are
   \(E=(\text{row total})(\text{column total})/\text{grand total}\).
   They must be used before every \((O-E)^2/E\) term.
115. One-way table:

   | Source | SS | df | MS | F |
   |---|---:|---:|---:|---:|
   | Between | \(SS_B\) | \(k-1\) | \(SS_B/(k-1)\) | \(MS_B/MS_W\) |
   | Within | \(SS_W\) | \(N-k\) | \(SS_W/(N-k)\) | — |
   | Total | \(SS_T\) | \(N-1\) | — | — |
116. Between variation measures differences of group means from grand mean.
   Within variation measures differences of observations from their own group mean.
   Flow: \(SS_B,df_B,MS_B\) and \(SS_W,df_W,MS_W\), then
   \(F=MS_B/MS_W\).
117. F-test compares two variances; ANOVA compares several group means using
   between/within variance. F-test has two variances and two df values.
   ANOVA has group means and \(k-1,N-k\) df.
118. Fisher Z changes correlation scale to an approximately normal scale.
   \(Z_r=0.5\ln[(1+r)/(1-r)]\) and
   \(SE(Z_r)=1/\sqrt{n-3}\). This supports confidence intervals and tests.

119. **Kind:** two-tailed one-sample t-test.
   Given \(n=16,\bar x=52,s=4,\mu_0=50,\alpha=0.05\).
   \(SE=4/\sqrt{16}=1\).
   \(t=(52-50)/1=2.00,\ df=15\).
   Two-tailed critical value is approximately \(2.131\).
   Since \(|2.00|<2.131\), do not reject \(H_0\).
   Insufficient evidence at 5% that the population mean differs from 50.
   If a changed sample mean becomes 53, t \(=3\) and the decision would reject.

120. Equal expected count \(=80/4=20\).

   | O | E | \((O-E)^2/E\) |
   |---|---|---|
   | 18 | 20 | 4/20=0.2 |
   | 22 | 20 | 4/20=0.2 |
   | 20 | 20 | 0 |
   | 20 | 20 | 0 |

   \(\chi^2=0.4\), \(df=4-1=3\).
   Critical chi-square at 5% is \(7.815\). Since \(0.4<7.815\), do not reject
   equal-proportion \(H_0\). Changing observed counts changes every contribution.

121. **Kind:** two-sample variance F-test.
   Larger variance \(25\) is numerator:
   \(F=25/16=1.5625\).
   \(df_1=10-1=9,df_2=12-1=11\).
   Typical 5% upper critical value for \(F(9,11)\) is about 2.90.
   Since \(1.5625<2.90\), do not reject equal-variance \(H_0\).
   If the larger variance belongs to the second sample, swap numerator and df.

122. Given \(r=0.6,n=20\).
   \(Z_r=0.5\ln(1.6/0.4)=0.5\ln4=0.693147\).
   \(SE=1/\sqrt{20-3}=1/\sqrt17=0.242535\).
   Testing \(H_0:\rho=0\): \(Z=0.693147/0.242535=2.858\).
   At 5% two-tailed, critical value \(=1.96\). Since \(2.858>1.96\), reject
   \(H_0\); sample evidence indicates nonzero population correlation.
   Testing a value other than zero requires transforming that value first.

123. Group means: \(A=9,B=6,C=10\); grand mean \(=25/3=8.333\).
   \(SS_B=3(9-8.333)^2+3(6-8.333)^2+3(10-8.333)^2=26\).
   Within deviations give \(SS_W=2+2+2=6\).
   \(df_B=3-1=2,df_W=9-3=6\).
   \(MS_B=26/2=13,MS_W=6/6=1,F=13\).
   \(F_{0.05}(2,6)\approx5.14\); reject equal-means \(H_0\).
   Conclusion: at least one group mean differs. ANOVA does not identify which
   pair differs without a post-hoc test.

124. **Kind:** chi-square independence test. \(O\) is observed frequency,
   \(E\) expected frequency, \(R_i\) row total, \(C_j\) column total and \(N\)
   grand total. Given row totals \(60,60\), column totals \(40,40,40\), and
   grand total \(120\). For every cell,
   \(E_{ij}=R_iC_j/N=60(40)/120=20\).

   | Cell | \(O\) | \(E\) | \((O-E)^2/E\) |
   |---|---:|---:|---:|
   | A, Category 1 | 30 | 20 | 5 |
   | A, Category 2 | 20 | 20 | 0 |
   | A, Category 3 | 10 | 20 | 5 |
   | B, Category 1 | 10 | 20 | 5 |
   | B, Category 2 | 20 | 20 | 0 |
   | B, Category 3 | 30 | 20 | 5 |
   | **Total** | **120** | | **20** |

   \(df=(2-1)(3-1)=2\). At 5%, \(\chi^2_{.05,2}=5.991\);
   \(20>5.991\), so reject independence. Category distribution differs by group.
   Changed counts require new margins, expected cells and contributions.

125. **Kind:** two-way ANOVA with replication. \(a\) is the number of row
   levels, \(b\) the number of column levels, \(n\) replications per cell and
   \(N=abn\) total observations; here \(a=b=2,n=2,N=8\).
   Grand total \(64\), grand mean \(8\). Cell means are 5, 9, 7 and 11;
   row means are 7 and 9; column means are 6 and 10.

   \(SS_T=\sum x^2-G^2/N=560-64^2/8=48\).
   \(SS_A=bn\sum(\bar A_i-\bar x)^2=4[(7-8)^2+(9-8)^2]=8\).
   \(SS_B=an\sum(\bar B_j-\bar x)^2=4[(6-8)^2+(10-8)^2]=32\).
   The cell means are additive, so \(SS_{AB}=0\). Within-cell deviations
   are \((-1,1)\) in each cell, giving \(SS_E=4(2)=8\).

   | Source | SS | df | MS | F |
   |---|---:|---:|---:|---:|
   | Rows (A) | 8 | 1 | 8 | 4 |
   | Columns (B) | 32 | 1 | 32 | 16 |
   | Interaction | 0 | 1 | 0 | 0 |
   | Error | 8 | 4 | 2 | — |
   | Total | 48 | 7 | — | — |

   At 5%, \(F_{1,4}=7.709\). Rows: \(4<7.709\), not significant.
   Columns: \(16>7.709\), significant. Interaction: \(0<7.709\), not significant.
   This separates each factor's effect from the replication error.

## Predicted paper — complete answer key (20 questions)

### Section A — 10 short answers

1. **Mean deviation and CV:** \(MD_A=\sum f|x-A|/N\);
   \(CV=100\sigma/\bar x\). Example mean 100, SD 10 gives CV 10%.
2. **Covariance properties:** sign indicates direction; positive means
   same-direction tendency, negative means opposite tendency, zero means no
   linear co-movement.
3. **Random variables:** discrete has countable values; continuous has values in
   an interval. Number of calls is discrete; waiting time is continuous.
4. **PMF/PDF:** PMF uses sums and requires non-negative values totaling 1;
   PDF uses integrals and requires non-negative area totaling 1.
5. **Poisson:** \(P(X=r)=e^{-\lambda}\lambda^r/r!\),
   \(E=\lambda,\operatorname{Var}=\lambda\). Example: \(\lambda=2\), \(P(X=1)=2e^{-2}\).
6. **MGF:** \(M_X(t)=E(e^{tX})\), \(M'(0)=E(X)\),
   \(M''(0)=E(X^2)\), \(\operatorname{Var}=M''(0)-[M'(0)]^2\).
7. **Straight line:** normal equations
   \(\sum y=na+b\sum x\), \(\sum xy=a\sum x+b\sum x^2\).
8. **Correlation vs regression:** correlation measures symmetric association;
   regression predicts a dependent variable with a directional equation.
9. **Errors:** Type I rejects true \(H_0\) with probability \(\alpha\);
   Type II fails to reject false \(H_0\) with probability \(\beta\).
10. **ANOVA F-ratio:** \(F=MS_B/MS_W=[SS_B/(k-1)]/[SS_W/(N-k)]\).
   Larger F indicates more between-group variation relative to within variation.

### Section B — 10 unit alternatives

1. **Unit I grouped dispersion:** prepare midpoint, frequency, \(fx\),
   \(f(x-\bar x)^2\); calculate mean, population variance, SD and CV.
2. **Unit I quartiles:** cumulative frequencies; locate \(N/4,3N/4\);
   apply \(Q_k=L+[kN/4-CF]/f\times h\); calculate QD and coefficient.
3. **Unit II PDF:** normalize \(\int f=1\); derive \(F\); integrate interval;
   calculate moments using integrals. Change limits before recalculating.
4. **Unit II PMF:** solve normalization; make \(x,p(x),xp(x),x^2p(x)\);
   calculate mean and variance.
5. **Unit III binomial/Poisson:** identify fixed trials or interval count;
   convert tail; substitute PMF; state mean/variance and interpretation.
6. **Unit III normal/exponential:** standardize \(Z=(X-\mu)/\sigma\) or use
   \(\lambda=1/\text{mean}\); apply CDF/tail formula and interpret units.
7. **Unit IV straight/parabola:** complete normal-equation sums; solve
   coefficients; write fitted equation; predict requested value; interpret slope.
8. **Unit IV correlation/regression:** deviation/rank table; Pearson or
   Spearman formula; select Y-on-X or X-on-Y for prediction and interpret sign.
9. **Unit V chi-square:** expected frequencies; \(\sum(O-E)^2/E\); df;
   critical value/p-value; reject or fail to reject and interpret independence.
10. **Unit V t/ANOVA:** state hypotheses and assumptions; calculate statistic,
   df and critical value; use t for mean comparison or ANOVA F for several means;
   interpret result.

## Cross-check of solved examples (18 problems)

- **Q1–Q12:** one answer procedure exists in [Solved examples](#solved-examples);
  each uses formula identification, setup, substitution and interpretation.
- **S1–S6:** quick solutions cover raw variance, binomial, normal, straight line,
  rank correlation and t-test.
- If numerical values change in Q1–S6, repeat the linked formula and table
  sequence; do not copy the previously calculated arithmetic.

### Important formulas cross-checked with standard references

- Mean/variance and ANOVA notation: standard formulas used in the textbook and
  common Statistics formula references.
- Binomial, Poisson, normal, exponential and MGF: standard moment formulas
  and distribution conditions listed in Statistics LibreTexts and Actuarial
  formula references.
- Pearson, covariance and Spearman: standard sample covariance and correlation
  formulas used by university statistics texts.

**External reference links used for formula verification:**
- [Statistics LibreTexts — common formulas](https://stats.libretexts.org/Courses/Taft_College/Behavioral_Statistics_2e/zz%3A_Back_Matter/01%3A_Common_Formulas)
- [Discrete distribution formula reference](https://www3.imperial.ac.uk/statistics)
- [Oxford Key Formulas appendix](https://learninglink.oup.com/protected/files/content/file/1527619846839-Noack-Online-Material_AppendixC.pdf)

These links supplement, not replace, the supplied official syllabus and textbook.

# Universal worked-topic guide: approach, one example and changed-data rule

Use this section for every numerical form: (1) identify the topic, (2) select
formula, (3) explain symbols, (4) prepare the table, (5) substitute, (6) do
step arithmetic, (7) state the result, (8) interpret, (9) change one data
value and predict the method change. The method remains the same unless the
data type or assumptions change.

## Unit I — worked approaches

### Mean, variance and standard deviation

**Formula choice:** use raw formulas for a raw list and frequency formulas for
grouped classes. Population \(\sigma^2=\sum(x-\mu)^2/N\); sample
\(s^2=\sum(x-\bar x)^2/(n-1)\).

**Example:** \(2,4,6,8,10\).

Given: \(N=n=5\), \(\sum x=30\), so \(\mu=\bar x=30/5=6\).
Deviations are \(-4,-2,0,2,4\); squared deviations are \(16,4,0,4,16\).

$$
\sigma^2=\frac{16+4+0+4+16}{5}=8,\qquad
\sigma=\sqrt8=2.828
$$

**Interpretation:** a typical observation lies about 2.828 units from 6.
**If values change:** recompute mean and deviations; do not reuse 40 or 8.
**If sample:** divide 40 by \(n-1=4\), giving \(s^2=10\).

### Grouped mean and grouped variance

**Approach:** midpoint \(x_i=(\text{lower boundary}+ \text{upper boundary})/2\),
then \(N=\sum f_i\), \(\bar x=\sum fx/N\),
\(\sigma^2=\sum f(x-\bar x)^2/N\).

**Example:** classes \(0-10,10-20,20-30\), frequencies \(2,3,5\).

| Class | \(f\) | \(x\) | \(fx\) | \(x-\bar x\) | \(f(x-\bar x)^2\) |
|---|---:|---:|---:|---:|---:|
| 0-10 | 2 | 5 | 10 | -10 | 200 |
| 10-20 | 3 | 15 | 45 | 0 | 0 |
| 20-30 | 5 | 25 | 125 | 10 | 500 |

\(N=10,\bar x=180/10=15\),
\(\sigma^2=700/10=70\), \(\sigma=\sqrt{70}=8.367\).

**Changed-data rule:** changing class width changes midpoints and frequency
weights, but not the table sequence. Use class boundaries consistently.

### Range and mean deviation

**Range:** \(R=L-S\); coefficient \(C_R=(L-S)/(L+S)\).
**Mean deviation:** \(MD_A=\sum f_i|x_i-A|/N\).

**Example:** for \(3,5,7,9,12\), median \(A=7\). Absolute deviations are
\(4,2,0,2,5\), sum 13, so \(MD=13/5=2.6\).

**Changed-data rule:** changing only the largest value changes range through
the new maximum, but median-based mean deviation must be recomputed from all
absolute deviations.

### Quartiles and quartile deviation

**Approach:** continuous ordered or grouped data; locate \(kN/4\), identify
the class whose cumulative frequency first reaches it, then substitute.

$$
Q_k=L+\frac{kN/4-CF}{f}h,\quad k=1,3
$$

**Example:** if \(Q_1=18,Q_3=42\),
\(QD=(42-18)/2=12\), and
\(C_{QD}=24/60=0.40\).

**Symbol meanings:** \(L\)=quartile-class lower boundary, \(CF\)=frequency
before class, \(f\)=quartile-class frequency, \(h\)=class width.

**Changed-data rule:** only the quartile class and all cumulative frequencies
before it change the interpolation. Do not use the class midpoint as \(L\).

### Covariance and coefficient of variation

**Covariance:** sample
\(\operatorname{Cov}(X,Y)=\sum(x-\bar x)(y-\bar y)/(n-1)\).

**Example:** \(X=(2,4,6,8)\), \(Y=(5,7,6,10)\). Here
\(\bar x=5,\bar y=7\); products are \(6,0,-1,9\), sum 14:

$$
\operatorname{Cov}=14/(4-1)=4.667
$$

Positive covariance indicates \(X,Y\) tend to rise together.

**CV:** \(CV=\sigma/\bar x\times100\%\). If \(\bar x=40,\sigma=6\),
\(CV=15\%\); if \(\bar x=50,\sigma=9\), \(CV=18\%\). The first dataset is
relatively more consistent.

**Changed-data rule:** CV is invalid for comparison when means are zero,
negative or very close to zero. Any change in mean or SD requires recalculation.

## Unit II — worked approaches

### PMF

**Approach:** test non-negativity and normalization. For unknown \(k\), solve
\(\sum p(x)=1\). Then make a value/probability table.

**Example:** \(P(X=x)=kx,\ x=1,2,3,4\).

\(k(1+2+3+4)=10k=1\Rightarrow k=0.1\).

| \(x\) | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|
| \(p(x)\) | .1 | .2 | .3 | .4 |

**Changed-data rule:** changing the allowed values or coefficients requires
recalculating all probabilities through normalization.

### PDF

**Approach:** find \(k\) by \(\int_{all}f(x)\,dx=1\); find interval probability
by integration; derive moments only after normalization.

**Example:** \(f(x)=kx,\ 0\le x\le2\).
\(k[x^2/2]_0^2=2k=1\), so \(k=1/2\).

$$
P(1<X<2)=\int_1^2 x/2\,dx=(4-1)/4=0.75
$$

**Changed-data rule:** if limits change, change both integration limits. At a
single point, \(P(X=x)=0\) for continuous variables.

### CDF

**Approach:** \(F(x)=P(X\le x)\). Discrete: cumulative sums. Continuous:
\(F(x)=\int_{-\infty}^xf(u)\,du\), and \(P(a<X<b)=F(b)-F(a)\).

**Example:** \(F(x)=x/2,\ 0\le x\le2\).

\(P(0.5<X<1.5)=F(1.5)-F(0.5)=0.75-0.25=0.50\).

**Changed-data rule:** for a new interval use the new \(a,b\); never add PDF
density values unless integration is intended.

### Expectation and variance

**Discrete:** \(E(X)=\sum xp(x)\),
\(Var(X)=\sum x^2p(x)-[E(X)]^2\).

**Example:** probabilities \(0.2,0.5,0.3\) at \(1,2,3\).

\(E(X)=0.2+1+0.9=2.1\).
\(E(X^2)=0.2+2+2.7=4.9\).
\(Var=4.9-4.41=0.49\).

**Continuous:** replace sums by integrals:
\(E(X)=\int xf(x)dx\).

**Changed-data rule:** changing probability distribution changes both moments;
if only an affine variable \(Y=aX+b\) is used, \(E(Y)=aE(X)+b\),
\(Var(Y)=a^2Var(X)\).

## Unit III — worked approaches

### Binomial

**Choose when:** fixed \(n\), constant success probability \(p\), independent
trials, two outcomes.

**Formula:** \(P(X=r)=C(n,r)p^r(1-p)^{n-r}\),
\(E(X)=np,\ Var=np(1-p)\).

**Example:** \(n=10,p=0.2\).
\(P(X=3)=C(10,3)(0.2)^3(0.8)^7\).
\(C(10,3)=120\), so \(P=120(0.008)(0.2097)\approx0.2013\).
\(mean=2,variance=1.6\).

**Changed-data rule:** for at least \(r\), use
\(1-P(X\le r-1)\); for at most \(r\), sum \(x=0\) to \(r\).

### Poisson

**Choose when:** count of rare independent events in a fixed interval.
\(P(X=r)=e^{-\lambda}\lambda^r/r!\), mean=variance=\(\lambda\).

**Example:** 4 calls/hour, for 15 minutes \(\lambda=4(15/60)=1\).
\(P(X=2)=e^{-1}/2=0.1839\).

**Changed-data rule:** first convert rate to the new interval:
\(\lambda_{\text{new}}=\text{rate}\times\text{new duration}\), then substitute.

### Normal

**Choose when:** continuous bell-shaped measurement.
\(Z=(X-\mu)/\sigma\).

**Example:** \(X\sim N(100,16)\) means \(\mu=100,\sigma=4\).
\(P(X>108)\): \(Z=(108-100)/4=2\),
\(P(Z>2)=1-0.9772=0.0228\), or 2.28%.

**Changed-data rule:** interval uses
\(\Phi(Z_b)-\Phi(Z_a)\); lower tail uses \(\Phi(Z)\); upper tail uses
\(1-\Phi(Z)\).

### Exponential

**Choose when:** waiting time or reliability decay.
\(f(x)=\lambda e^{-\lambda x},F(x)=1-e^{-\lambda x}\),
\(E(X)=1/\lambda,Var=1/\lambda^2\).

**Example:** mean \(=5\) hours, so \(\lambda=0.2\).
\(P(X>10)=e^{-0.2(10)}=e^{-2}=0.1353\).

**Changed-data rule:** “more than x” uses survival
\(e^{-\lambda x}\); “at most x” uses \(1-e^{-\lambda x}\).

### MGF

**Approach:** \(M_X(t)=E(e^{tX})\), mean \(=M'_X(0)\),
\(E(X^2)=M''_X(0)\), variance \(=M''(0)-[M'(0)]^2\).

**Example:** \(M_X(t)=e^{5(e^t-1)}\).
\(M'(t)=5e^tM(t)\), so \(M'(0)=5\).
\(M''(0)=25+5=30\).
\(\operatorname{Var}(X)=30-25=5\). It represents Poisson(\(\lambda=5\)).

**Changed-data rule:** differentiate twice, evaluate at \(t=0\), and subtract
the mean squared.

## Unit IV — worked approaches

### Least-squares straight line

**Formula:** \(b=[n\sum xy-\sum x\sum y]/[n\sum x^2-(\sum x)^2]\),
\(a=\bar y-b\bar x\), fitted \(y=a+bx\).

**Example:** points \((1,3),(2,5),(3,7)\).
\(n=3,\sum x=6,\sum y=15,\sum xy=34,\sum x^2=14\).
\(b=(102-90)/(42-36)=12/6=2\);
\(\bar x=2,\bar y=5,\ a=5-2(2)=1\).

Fitted line: \(y=1+2x\); at \(x=4,\hat y=9\).

**Changed-data rule:** recompute every sum; do not change the slope formula
when the \(y\)-values alone change. The slope means \(y\) changes by \(b\) for
one unit change in \(x\).

### Parabola

**Formula:** fit \(y=a+bx+cx^2\) using
\(\sum y=na+b\sum x+c\sum x^2\),
\(\sum xy=a\sum x+b\sum x^2+c\sum x^3\),
\(\sum x^2y=a\sum x^2+b\sum x^3+c\sum x^4\).

**Approach:** construct columns \(x,x^2,x^3,x^4,y,xy,x^2y\), calculate sums,
solve the three equations, substitute the requested \(x\).

**Changed-data rule:** a new coefficient column is not needed; only its sums
and the new normal equations change. Check whether the fitted curve predicts
within the observed range rather than extrapolating wildly.

### Pearson correlation

**Formula:**
\(r=\sum(x-\bar x)(y-\bar y)/\sqrt{\sum(x-\bar x)^2\sum(y-\bar y)^2}\).

**Example:** for \(X=(1,2,3)\), \(Y=(2,4,5)\), calculate means
\(\bar x=2,\bar y=11/3\), deviations and sums. \(\sum dxdy=3\),
\(\sum dx^2=2,\sum dy^2=4.667\):
\(r=3/\sqrt{9.334}=3/3.055=0.982\).

**Changed-data rule:** recompute deviations and use absolute signs carefully.
\(-1\le r\le1\); sign indicates direction and \(|r|\) indicates strength.

### Spearman rank correlation

**Formula:**
\(\rho=1-6\sum d^2/[n(n^2-1)]\), or tied-rank correction for ties.

**Example:** no tie, \(n=6,\sum d^2=8\).
\(\rho=1-48/210=0.7714\).

**Changed-data rule:** rank each variable separately from 1; average equal
ranks. A tie changes each repeated rank but not the process of computing \(d\).

### Regression

**Y-on-X:** \(y-\bar y=b_{yx}(x-\bar x)\),
\(b_{yx}=r\sigma_y/\sigma_x\).

**X-on-Y:** \(x-\bar x=b_{xy}(y-\bar y)\),
\(b_{xy}=r\sigma_x/\sigma_y\).

**Example:** \(\bar x=20,\bar y=50,\sigma_x=4,\sigma_y=10,r=0.6\).
\(b_{yx}=1.5,\ b_{xy}=0.24\).
Y-on-X: \(y-50=1.5(x-20)\).
X-on-Y: \(x-20=0.24(y-50)\).

**Changed-data rule:** predicting \(Y\) always uses Y-on-X; predicting \(X\)
uses X-on-Y. These lines are generally different.

## Unit V — worked approaches

### Hypothesis testing

**Approach:** state \(H_0,H_1,\alpha\), identify test, calculate statistic and
degrees of freedom, compare critical value or p-value, decide, interpret.
Type I error: reject true \(H_0\). Type II: fail to reject false \(H_0\).

**Decision rule:** p-value \(<\alpha\) \(\Rightarrow\) reject \(H_0\);
p-value \(\ge\alpha\) \(\Rightarrow\) do not reject \(H_0\).

### Chi-square goodness of fit

**Formula:** \(\chi^2=\sum(O-E)^2/E\),
\(df=k-1-s\), where \(s\) is number of estimated parameters.

**Example:** observed \(18,22,20,20\), equal expected \(20\) each.
\(\chi^2=(−2)^2/20+(2)^2/20+0+0=0.4\), \(df=3\).

**Changed-data rule:** changing observed counts changes each contribution;
changing expected proportions changes \(E=np\). Combine categories only if
valid and expected frequencies become adequate.

### Chi-square independence

**Formula:** \(E=(\text{row total})(\text{column total})/\text{grand total}\),
\(df=(r-1)(c-1)\).

**Approach:** make observed table, calculate every expected cell, apply
\((O-E)^2/E\), sum, compare critical \(\chi^2\).

**Changed-data rule:** a new row/column changes only its totals and expected
cells; \(df\) uses current row and column counts.

### One-sample and two-sample t-test

**One-sample:** \(t=(\bar x-\mu_0)/(s/\sqrt n)\), \(df=n-1\).

**Example:** \(n=16,\bar x=52,s=4,\mu_0=50\):
\(t=(52-50)/(4/4)=2.00,\ df=15\).

**Approach:** choose one-/two-/paired-sample form, state hypotheses,
substitute, compare with the correct t-critical value, decide and interpret.

**Changed-data rule:** unknown population variance and small samples require t;
known population variance usually uses z.

### F-test

**Approach:** place the larger sample variance in the numerator:
\(F=s_1^2/s_2^2\), \(df_1=n_1-1,df_2=n_2-1\).

**Example:** \(s_1^2=25,n_1=10,s_2^2=16,n_2=12\).
\(F=25/16=1.5625,\ df=(9,11)\).

**Changed-data rule:** if the variance sizes swap, swap the numerator and
its df as well.

### Fisher Z

**Approach:** transform \(r\) by
\(Z_r=\frac12\ln[(1+r)/(1-r)]\), then
\(Z=(Z_r-Z_{0})/\sqrt{1/(n-3)}\) for testing against a specified correlation.

**Example:** \(r=0.6,n=20\).
\(Z_r=0.5\ln(1.6/0.4)=0.5\ln4=0.6931\).
Standard error \(=1/\sqrt{17}=0.2425\).
For \(H_0:\rho=0.5\), also transform 0.5 to
\(Z_\rho=0.5\ln(1.5/0.5)=0.5493\), giving
\(Z=(0.6931-0.5493)/0.2425=0.593\).

**Changed-data rule:** Fisher Z tests correlation in approximately normal
form; use \(n-3\), not \(n\), in the standard-error denominator.

### One-way ANOVA

**Approach:** test \(H_0:\mu_1=\mu_2=\cdots=\mu_k\) using
\(F=MS_B/MS_W\).

| Source | SS | df | MS |
|---|---:|---:|---:|
| Between groups | \(SS_B=\sum n_j(\bar x_j-\bar x)^2\) | \(k-1\) | \(SS_B/(k-1)\) |
| Within groups | \(SS_W=\sum\sum(x_{ij}-\bar x_j)^2\) | \(N-k\) | \(SS_W/(N-k)\) |
| Total | \(SS_T=SS_B+SS_W\) | \(N-1\) | — |

**Example:** three groups:
A=(8,9,10), B=(5,6,7), C=(9,10,11).
Means 9,6,10; grand mean \(25/3=8.333\);
\(SS_B=26,SS_W=6\).
\(MS_B=26/2=13,MS_W=6/6=1,F=13\).
If \(F>F_{2,6,\alpha}\), reject equal-means \(H_0\).

**Changed-data rule:** new observations change both group sums and within SS;
add one more group and the between-group df becomes \(k-1\).

### Two-way ANOVA

**Approach:** partition variation into row factor, column factor, interaction
if replication is given, and error:
\(SS_T=SS_A+SS_B+SS_{AB}+SS_E\).

For factors with \(a\) rows and \(b\) columns,
\(df_A=a-1,df_B=b-1,df_{AB}=(a-1)(b-1),df_E=ab(n-1)\).

**Calculate:** \(MS=SS/df\), then separately obtain
\(F_A=MS_A/MS_E,\ F_B=MS_B/MS_E,\ F_{AB}=MS_{AB}/MS_E\).

**Changed-data rule:** no replication usually prevents a separate interaction
term. Compare every factor with its own critical F and interpret interaction
before overemphasizing main effects.

---

# Missing worked numericals and statistical tables

This chapter closes the gaps in the previous resource:

- complete numerical setup tables;
- full substitution and arithmetic;
- formula choice and symbol meanings;
- interpretation and changed-data rule;
- complete predicted-paper solutions;
- standard critical values for Z, t, chi-square and F.

## Unit I — complete missing worked numericals

### I-A. Quartiles and quartile deviation from grouped data

**Given table**

| Class | Frequency \(f_i\) | Cumulative frequency |
|---|---:|---:|
| 10–20 | 4 | 4 |
| 20–30 | 6 | 10 |
| 30–40 | 10 | 20 |
| 40–50 | 5 | 25 |
| 50–60 | 3 | 28 |

**Kind:** grouped-data quartile problem.

**Formula selected:** \(Q_k=L+\frac{kN/4-CF}{f}h\), \(k=1,3\).

| Symbol | Meaning |
|---|---|
| \(L\) | lower boundary of quartile class |
| \(N\) | total frequency |
| \(CF\) | cumulative frequency before the quartile class |
| \(f\) | frequency of quartile class |
| \(h\) | class width |

\(N=28\).

- \(N/4=7\): first cumulative frequency at least 7 is 10, so \(Q_1\) class is
  20–30. \(L=20,CF=4,f=6,h=10\).

\[
Q_1=20+\frac{7-4}{6}(10)=20+5=25
\]

- \(3N/4=21\): first cumulative frequency at least 21 is 25, so \(Q_3\) class is
  40–50. \(L=40,CF=20,f=5,h=10\).

\[
Q_3=40+\frac{21-20}{5}(10)=42
\]

\[
QD=\frac{42-25}{2}=8.5,\qquad
C_{QD}=\frac{42-25}{42+25}=0.2537
\]

**Final answer:** \(Q_1=25,Q_3=42,QD=8.5,C_{QD}=0.2537\).

**Interpretation:** the middle 50% spans about 17 units on average in half
width 8.5 units. **Changed-data rule:** a changed class width or frequency
changes \(CF,h,f\), so locate \(kN/4\) again.

### I-B. Mean deviation from an individual-data table

**Given:** \(3,5,7,9,12\).

**Kind:** mean deviation about the median.

**Formula:** \(MD=\frac{\sum |x_i-M|}{n}\).

| \(x_i\) | Absolute deviation \(\lvert x_i-7\rvert\) |
|---|---:|
| 3 | 4 |
| 5 | 2 |
| 7 | 0 |
| 9 | 2 |
| 12 | 5 |
| **Sum** | **13** |

Median \(M=7\). \(\sum|x_i-M|=13,n=5\).

\[
MD=\frac{13}{5}=2.6
\]

**Interpretation:** observations differ from the median by 2.6 units on average.
**Changed-data rule:** recompute the median first; if the new median changes,
all absolute deviations change.

### I-C. Sample covariance complete table

**Given:** \(X=(2,4,6,8)\), \(Y=(5,7,6,10)\).

**Kind:** sample covariance.

\[
\operatorname{Cov}_s(X,Y)=
\frac{\sum(x_i-\bar x)(y_i-\bar y)}{n-1}
\]

\(\bar x=20/4=5,\bar y=28/4=7\).

| \(x_i\) | \(y_i\) | \(x_i-\bar x\) | \(y_i-\bar y\) | Product |
|---:|---:|---:|---:|---:|
| 2 | 5 | -3 | -2 | 6 |
| 4 | 7 | -1 | 0 | 0 |
| 6 | 6 | 1 | -1 | -1 |
| 8 | 10 | 3 | 3 | 9 |
| **Sum** | | | | **14** |

\[
\operatorname{Cov}_s=\frac{14}{4-1}=4.667
\]

**Interpretation:** positive covariance indicates a same-direction tendency.
Covariance is scale-dependent and is not a bounded correlation. **Changed-data
rule:** if the dataset is a complete population, divide by \(n=4\), not \(n-1\).

## Unit II — complete missing worked numericals

### II-A. Continuous PDF, unknown \(k\), CDF and moments

**Given:** \(f(x)=kx^2,\ 0\le x\le1\); zero elsewhere.

**Kind:** continuous PDF normalization and moment calculation.

**Normalization**

\[
\int_0^1kx^2\,dx=k\left[\frac{x^3}{3}\right]_0^1=\frac{k}{3}=1
\]

\[
k=3
\]

**CDF**

For \(0<x<1\),

\[
F(x)=\int_0^x3t^2dt=x^3
\]

Piecewise:

\[
F(x)=
\begin{cases}
0,&x<0\\
x^3,&0\le x\le1\\
1,&x>1
\end{cases}
\]

**Probability**

\[
P(1/4<X<3/4)=F(3/4)-F(1/4)
=(27/64)-(1/64)=26/64=0.40625
\]

**Mean**

\[
E(X)=\int_0^1x(3x^2)dx
=3\left[\frac{x^4}{4}\right]_0^1=\frac34
\]

**Second moment**

\[
E(X^2)=\int_0^1x^2(3x^2)dx
=3\left[\frac{x^5}{5}\right]_0^1=\frac35
\]

\[
\operatorname{Var}(X)=\frac35-\left(\frac34\right)^2
=\frac35-\frac9{16}
=\frac{48-45}{80}
=\frac3{80}=0.0375
\]

**Changed-data rule:** if the upper limit changes from 1 to \(b\), normalize
through \(\int_0^bkx^2dx=1\), derive \(F(x)=x^3/b^3\), and recalculate limits.
Do not use PMF summation for this continuous variable.

## Unit III — complete missing worked numericals

### III-A. Binomial MGF and moments

**Given:** \(X\sim\operatorname{Binomial}(n=5,p=0.4)\).

\[
M_X(t)=(1-p+pe^t)^5=(0.6+0.4e^t)^5
\]

\[
M'_X(t)=5(0.6+0.4e^t)^4(0.4e^t)
\]

\[
M'_X(0)=5(1)^4(0.4)=2
\]

To find the second derivative without expanding:

\[
M''(0)=n(n-1)p^2+np=5(4)(0.16)+2=3.2+2=5.2
\]

\[
\operatorname{Var}(X)=M''(0)-[M'(0)]^2=5.2-4=1.2
\]

**Check:** \(np=2,\ npq=5(0.4)(0.6)=1.2\).

### III-B. Poisson MGF and moments

**Given:** \(X\sim\operatorname{Poisson}(\lambda=3)\).

\[
M_X(t)=e^{3(e^t-1)}
\]

\[
M'_X(t)=3e^t e^{3(e^t-1)},\qquad M'_X(0)=3
\]

\[
M''(0)=3+9=12
\]

\[
\operatorname{Var}(X)=12-3^2=3
\]

### III-C. Normal Z-score area diagram

**Given:** \(X\sim N(100,16)\), so \(\mu=100,\sigma=4\).

```text
area table:
Z < -2 : 0.0228
-2 < Z < 0 : 0.4772
0 < Z < 2 : 0.4772
Z > 2 : 0.0228
```

Find \(P(92<X<108)\).

\[
Z_1=(92-100)/4=-2,\qquad Z_2=(108-100)/4=2
\]

\[
P(-2<Z<2)=\Phi(2)-\Phi(-2)
=0.9772-0.0228=0.9544
\]

**Interpretation:** 95.44% of values lie in this interval.

**Changed-data rule:** for \(P(X>a)\), use \(1-\Phi(Z_a)\); for \(P(X<a)\),
use \(\Phi(Z_a)\); for intervals, subtract \(\Phi(Z_a)\) from \(\Phi(Z_b)\).

### III-D. Exponential MGF and tail probability

**Given:** mean 5 minutes, so \(\lambda=1/5=0.2\).

\[
M_X(t)=\frac{\lambda}{\lambda-t}
=\frac{0.2}{0.2-t},\qquad t<0.2
\]

\[
M'_X(t)=\frac{0.2}{(0.2-t)^2},\qquad M'(0)=5
\]

\[
M''(t)=\frac{0.4}{(0.2-t)^3},\qquad M''(0)=50
\]

\[
\operatorname{Var}(X)=50-25=25
\]

\[
P(X>10)=e^{-0.2(10)}=e^{-2}=0.1353
\]

**Interpretation:** about 13.53% waits exceed 10 minutes.

## Unit IV — complete missing worked numericals

### IV-A. Least-squares parabola

**Given:**

| \(x\) | -1 | 0 | 1 | 2 |
|---|---:|---:|---:|---:|
| \(y\) | 2 | 1 | 2 | 5 |

Fit \(y=a+bx+cx^2\).

| Row | \(x^2\) | \(x^3\) | \(x^4\) | \(y\) | \(xy\) | \(x^2y\) |
|---:|---:|---:|---:|---:|---:|---:|
| -1 | 1 | -1 | 1 | 2 | -2 | 2 |
| 0 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 2 | 2 | 2 |
| 2 | 4 | 8 | 16 | 5 | 10 | 20 |
| **Sum** | **6** | **8** | **18** | **10** | **10** | **24** |

\[
n=4,\ \sum x=2,\ \sum x^2=6,\ \sum x^3=8,\ \sum x^4=18
\]

Normal equations:

\[
10=4a+2b+6c
\]
\[
10=2a+6b+8c
\]
\[
24=6a+8b+18c
\]

Solving gives \(a=1,b=0,c=1\).

\[
y=1+x^2
\]

For \(x=3\), \(\hat y=1+9=10\).

**Changed-data rule:** recompute \(x^3,x^4,xy,x^2y\); then solve a \(3\times3\)
system. Never remove the intercept normal equation.

### IV-B. Karl Pearson correlation complete table

**Given:** \(X=(2,4,5,7,9)\), \(Y=(1,3,4,8,10)\).

\(\bar x=27/5=5.4,\bar y=26/5=5.2\).

| \(x\) | \(y\) | \(dx=x-\bar x\) | \(dy=y-\bar y\) | \(dx^2\) | \(dy^2\) | \(dxdy\) |
|---:|---:|---:|---:|---:|---:|---:|
| 2 | 1 | -3.4 | -4.2 | 11.56 | 17.64 | 14.28 |
| 4 | 3 | -1.4 | -2.2 | 1.96 | 4.84 | 3.08 |
| 5 | 4 | -0.4 | -1.2 | 0.16 | 1.44 | 0.48 |
| 7 | 8 | 1.6 | 2.8 | 2.56 | 7.84 | 4.48 |
| 9 | 10 | 3.6 | 4.8 | 12.96 | 23.04 | 17.28 |
| **Sum** | | | | **29.20** | **54.80** | **39.60** |

\[
r=\frac{39.60}{\sqrt{29.20(54.80)}}=
\frac{39.60}{39.999}=0.990
\]

**Interpretation:** strong positive linear correlation.

### IV-C. Spearman rank correlation with tied ranks

**Given:**

| Student | X score | Y score |
|---|---:|---:|
| A | 60 | 70 |
| B | 65 | 80 |
| C | 65 | 75 |
| D | 70 | 85 |
| E | 80 | 90 |

Rank \(X\): 60=1, tie 65 receives (2+3)/2=2.5 each, 70=4, 80=5.
Rank \(Y\): 70=1,75=2,80=3,85=4,90=5.

| Student | \(R_X\) | \(R_Y\) | \(d\) | \(d^2\) |
|---|---:|---:|---:|---:|
| A | 1 | 1 | 0 | 0 |
| B | 2.5 | 3 | -0.5 | 0.25 |
| C | 2.5 | 2 | 0.5 | 0.25 |
| D | 4 | 4 | 0 | 0 |
| E | 5 | 5 | 0 | 0 |
| **Sum** | | | | **0.5** |

\[
\rho=1-\frac{6(0.5)}{5(25-1)}
=1-\frac3{120}=0.975
\]

**Interpretation:** very strong positive rank agreement.
**Changed-data rule:** ties receive average ranks; never assign arbitrary
1 and 2 to tied observations.

### IV-D. Regression lines

**Given:** \(\bar x=20,\bar y=50,\sigma_x=4,\sigma_y=10,r=0.6\).

\[
b_{yx}=r\frac{\sigma_y}{\sigma_x}=0.6(10/4)=1.5
\]
\[
y-50=1.5(x-20)\Rightarrow y=1.5x+20
\]

\[
b_{xy}=r\frac{\sigma_x}{\sigma_y}=0.6(4/10)=0.24
\]
\[
x-20=0.24(y-50)\Rightarrow x=0.24y+8
\]

At \(x=25\), \(\hat y=1.5(25)+20=57.5\).
At \(y=65\), \(\hat x=0.24(65)+8=23.6\).

**Properties:** both lines pass through \((20,50)\);
\(b_{yx}b_{xy}=r^2=0.36\). The directions are not interchangeable.

## Unit V — complete missing worked numericals

### V-A. Chi-square goodness of fit

**Given:** observed \(18,22,20,20\); equal expected counts.

\[
E=80/4=20,\qquad df=4-1=3
\]

| Category | \(O\) | \(E\) | \((O-E)^2/E\) |
|---|---:|---:|---:|
| 1 | 18 | 20 | 0.2 |
| 2 | 22 | 20 | 0.2 |
| 3 | 20 | 20 | 0 |
| 4 | 20 | 20 | 0 |
| **Total** | | | **0.4** |

At \(\alpha=0.05\), critical \(\chi^2_{3}=7.815\).
Since \(0.4<7.815\), do not reject equal proportions.

### V-B. Chi-square independence \(2\times2\)

**Given:**

| | Pass | Fail | Row total |
|---|---:|---:|---:|
| Method A | 30 | 10 | 40 |
| Method B | 20 | 20 | 40 |
| **Column total** | 50 | 30 | 80 |

\[
E_{ij}=R_iC_j/N
\]

| Cell | \(O\) | \(E\) | \((O-E)^2/E\) |
|---|---:|---:|---:|
| A Pass | 30 | \(40(50)/80=25\) | 1 |
| A Fail | 10 | \(40(30)/80=15\) | 1.667 |
| B Pass | 20 | 25 | 1 |
| B Fail | 20 | 15 | 1.667 |
| **Total** | | | **4.667** |

\[
df=(2-1)(2-1)=1,\quad \chi^2_{0.05,1}=3.841
\]

Since \(4.667>3.841\), reject independence; method and result are associated.

### V-C. Two-sample t-test

**Given:** sample 1 \(n_1=10,\bar x_1=52,s_1=4\); sample 2
\(n_2=12,\bar x_2=48,s_2=5\). Assume independent samples and equal variances.

\[
s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}
=\frac{9(16)+11(25)}{20}
=21.55
\]

\[
s_p=\sqrt{21.55}=4.642
\]
\[
t=\frac{52-48}{4.642\sqrt{1/10+1/12}}
=\frac4{2.014}=1.986
\]

\[
df=n_1+n_2-2=20
\]

At two-tailed \(\alpha=0.05\), \(t_{0.025,20}=2.086\).
Since \(1.986<2.086\), do not reject equal population means.

### V-D. Paired t-test

**Given:** paired differences \(d=(2,1,-1,3,2)\).

\[
\bar d=7/5=1.4,\qquad
\sum(d-\bar d)^2=9.2
\]

\[
s_d=\sqrt{9.2/(5-1)}=1.517,\qquad
t=\frac{1.4}{1.517/\sqrt5}=2.064
\]

\[
df=5-1=4
\]

Two-tailed critical \(t_{0.025,4}=2.776\).
Since \(2.064<2.776\), do not reject the zero mean-difference hypothesis.

### V-E. F-test for equality of variances

**Given:** \(n_1=10,s_1^2=25\); \(n_2=12,s_2^2=16\).

\[
F=\frac{25}{16}=1.5625,\qquad df_1=9,\ df_2=11
\]

The upper 5% critical value is approximately \(F_{0.05}(9,11)=2.90\).
Since \(1.5625<2.90\), do not reject equal population variances.
If variances change, place the larger value in the numerator and swap df.

### V-F. Fisher Z-test

**Given:** \(r=0.6,n=20\). Test \(H_0:\rho=0\).

\[
Z_r=\frac12\ln\frac{1+r}{1-r}
=\frac12\ln4=0.693147
\]

\[
SE(Z_r)=\frac1{\sqrt{n-3}}=\frac1{\sqrt{17}}=0.242535
\]

\[
Z=\frac{0.693147}{0.242535}=2.858
\]

At two-tailed \(\alpha=0.05\), critical \(Z=\pm1.96\).
Since \(2.858>1.96\), reject zero population correlation.

### V-G. Two-way ANOVA complete table

**Given table** (three observations per cell):

| | B1 | B2 | B3 | A-row total |
|---|---:|---:|---:|---:|
| A1 | 5,7,6 | 7,9,8 | 8,10,9 | 69 |
| A2 | 4,6,5 | 6,8,7 | 9,11,10 | 66 |
| **B-column total** | **33** | **45** | **57** | **135** |

There are \(a=2,b=3,n=3,N=18\). Grand mean
\(\bar x=135/18=7.5\).

Complete cell-means table:

| | B1 | B2 | B3 |
|---|---:|---:|---:|
| A1 | 6 | 8 | 9 |
| A2 | 5 | 7 | 10 |

Row means are \(A1=69/9=7.667\) and \(A2=66/9=7.333\).
Column means are \(B1=33/6=5.5,\ B2=45/6=7.5,\ B3=57/6=9.5\).

**Sum-of-squares formulas**

\[
SSA=bn\sum_i(\bar A_i-\bar x)^2
\]
\[
SSB=an\sum_j(\bar B_j-\bar x)^2
\]
\[
SSAB= n\sum_i\sum_j(\bar x_{ij}-\bar A_i-\bar B_j+\bar x)^2
\]
\[
SSE=\sum_i\sum_j\sum_k(x_{ijk}-\bar x_{ij})^2
\]

**Step calculations**

\[
SSA=3(3)[(7.667-7.5)^2+(7.333-7.5)^2]=1.0
\]

\[
SSB=2(3)[(5.5-7.5)^2+(7.5-7.5)^2+(9.5-7.5)^2]=48.0
\]

Using every cell mean in the interaction formula:

\[
SSAB=3(0.1111+0.1111+0.4444+0.1111+0.1111+0.4444)=4.0
\]

Within each cell, deviations are \(-1,0,1\) around the cell mean, so
each cell contributes 2:

\[
SSE=6(2)=12
\]

**Final two-way ANOVA table**

| Source | SS | df | MS | F |
|---|---:|---:|---:|---:|
| Rows (Factor A) | 1 | \(2-1=1\) | 1 | 1 |
| Columns (Factor B) | 48 | \(3-1=2\) | 24 | 24 |
| A×B interaction | 4 | 1(2)=2 | 2 | 2 |
| Error | 12 | \(2(3)(3-1)=12\) | 1 | — |
| Total | 65 | 17 | — | — |

At \(\alpha=0.05\), \(F_{1,12}=4.75\), \(F_{2,12}=3.89\).

- Factor A: \(1<4.75\), no significant row effect.
- Factor B: \(24>3.89\), significant column effect.
- Interaction: \(2<3.89\), no significant interaction.

**Interpretation:** column levels differ significantly, row levels do not,
and no interaction is detected.

## Statistical critical value and reference table

| Distribution | Common critical values |
|---|---|
| Standard Normal | \(z_{0.10}=1.282,\ z_{0.05}=1.645,\ z_{0.025}=1.960,\ z_{0.01}=2.326,\ z_{0.005}=2.576\) |
| t, two-tailed | df 10: 2.228 at \(\alpha=0.05\); df 15: 2.131; df 20: 2.086; df 30: 2.042 |
| t, two-tailed | df 10: 3.169 at \(\alpha=0.01\); df 15: 2.947; df 20: 2.845; df 30: 2.750 |
| chi-square upper tail | df 1: 3.841 (\(\alpha=.05\)), 6.635 (.01); df 2: 5.991,9.210; df 3: 7.815,11.345; df 4: 9.488,13.277 |
| chi-square upper tail | df 5: 11.070,15.086; df 10: 18.307,23.209 |
| F upper tail | approximately \(F_{.05}(9,11)=2.90\), \(F_{.05}(2,6)=5.14\), \(F_{.01}(2,6)=10.92\) |

**Exam use:** for Z, t and F specify the tail; for chi-square use the upper-tail
critical value. Values vary slightly between tables. Use the table supplied in
the exam when available.

### External formula and table cross-check

- [NIST — probability distribution tables](https://www.itl.nist.gov/div898/handbook/eda/section3/eda367.htm)
- [NIST — chi-square critical values](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3674.htm)
- [Statistics LibreTexts — common formulas](https://stats.libretexts.org/Courses/Taft_College/Behavioral_Statistics_2e/zz%3A_Back_Matter/01%3A_Common_Formulas)
- [Oxford key formulas appendix](https://learninglink.oup.com/protected/files/content/file/1527619846839-Noack-Online-Material_AppendixC.pdf)

# Last-day checklist

- [ ] Arrange grouped data and calculate cumulative frequencies.
- [ ] Write population vs sample variance correctly.
- [ ] Use CV only for meaningful positive means.
- [ ] Normalize PMF/PDF before probabilities.
- [ ] Integrate PDF and subtract CDF limits correctly.
- [ ] Check Binomial conditions and identify n,p,q,r range.
- [ ] Convert Poisson interval rates correctly.
- [ ] Standardize normal values to Z.
- [ ] Add exponential tail probabilities correctly.
- [ ] Differentiate MGF correctly and evaluate at t=0.
- [ ] Prepare least-squares tables with all required columns.
- [ ] Predict Y using Y-on-X and X using X-on-Y.
- [ ] Rank tied data consistently.
- [ ] State H₀, H₁, α, statistic, df and critical region.
- [ ] End every numerical answer with interpretation and units.

## Common marks-losing errors

1. Using sample variance formula for a complete population.
2. Using PMF formulas for continuous variables.
3. Forgetting normalization.
4. Taking eᵗ times wrong in MGF differentiation.
5. Reading normal Z-table area for wrong tail.
6. Fitting regression Y on X in the wrong direction.
7. Squaring correlation before defining both regression coefficients.
8. Computing ANOVA F with wrong degrees of freedom.
9. Rejecting H₀ from a large p-value.
10. Giving formula without symbols or units.

## Canonical sources

- Detailed source notes: `Statistical_Analysis_Notes.md`
- Official syllabus: `Project work college/SA/CS3020T Syllabus.pdf`
- S.C. Gupta and V.K. Kapoor textbook: `FUNDAMENTAL OF MATHEMATICAL STATISTICS-S C GUPTA & V K KAPOOR.pdf`

# Mobile study method

For a mobile phone, open the HTML file and use:

1. Your browser's **Find** feature for a topic name.
2. The Quick Navigation links to jump between units.
3. Unit 1 first: only 2-mark definitions and formula tables.
4. Unit 2–5: use 3-mark recognition tables, then solved 5-mark flows.
5. Before sleep: formula decision map, then the last 12 numerical examples.
6. Before the exam: only Unit-wise 2/3/5 pattern sections and the predicted paper.

Recommended mobile use:

```text
Morning: Unit I + Unit II patterns
Midday: Unit III distributions
Afternoon: Unit IV curve/correlation/regression
Evening: Unit V test/ANOVA
Night: predicted paper
```

Do not print or memorize every variation. Learn the recognition column, the
formula, and the five-step calculation sequence. Changing numbers or dataset
size should change substitution only.

---

# Compact numerical answer key — calculation questions in the 125-question bank

| Q | Formula / key steps | Final answer |
|---:|---|---|
| 13 | \(\bar x=\sum x/n;\ R=L-S\) | Mean 10; range 7 |
| 14 | \(\sigma^2=\sum(x-\bar x)^2/N\) | Variance 5; SD 2.236 |
| 17 | \(QD=(Q_3-Q_1)/2;\ C=(Q_3-Q_1)/(Q_3+Q_1)\) | QD 12; coefficient 0.40 |
| 19 | Midpoints 5,15,25,35; grouped moments | Mean 22; variance 101; SD 10.05; CV 45.68% |
| 20 | Grouped quartile interpolation | Q1 21.667; Q3 36.25; QD 7.292; coefficient 0.252 |
| 21 | Sample covariance \(\sum dxdy/(n-1)\) | 4.667 |
| 22 | CV comparison | A: 33.33%; B: 13.94%; B more consistent |
| 23 | \(\sum\lvert x-M\rvert/n\) | Mean deviation about the median = 2.6 |
| 24 | Frequency mean and population variance | Mean 2.4; variance 0.84; SD 0.9165; CV 38.19% |
| 25 | \(100s/\bar x\) | CVs 15%, 18%; A more consistent |
| 37 | Check nonnegative and sum 1 | Valid PMF; sum 1 |
| 38 | \(E=2.1;\ E(X^2)=4.9\) | Variance 0.49 |
| 39 | \(\int_0^2kx\,dx=1\) | \(k=0.5\) |
| 42 | \(F(3)-F(1)=9/16-1/16\) | \(P(1<X<3)=0.5\) |
| 44 | \(6k=1;\ E=7/3\) | \(k=1/6;\ Var=5/9\) |
| 45 | Normalize/integrate \(3x^2\) | \(k=3;\ F=x^3;\ P=13/32;\ E=3/4;\ Var=3/80\) |
| 46 | Differentiate CDF; subtract endpoints | PDF \(1/2\); interval probability 0.5 |
| 47 | Normalize \(10k=1\) | \(k=.1;\ E=3;\ Var=1\) |
| 48 | Integrate tail and moments | Tail .488; mean .75; variance .0375 |
| 49 | Discrete moments | Mean 0; variance .5; \(E(2X+3)=3\) |
| 50 | Exponential \(\lambda=2\) | PDF \(2e^{-2x}\); \(P(X\le2)=.9817\); tail .0183; mean .5; variance .25 |
| 62 | \(C(5,2).4^2.6^3\) | 0.3456 |
| 63 | \(6(20/60)\) | Poisson \(\lambda=2\) |
| 64 | \(Z=(72-60)/6\) | \(Z=2;\Phi(2)=.9772\) |
| 67 | MGF derivative at zero | Mean 3 |
| 69 | Binomial PMF and tail sum | \(P(X=5)=.2541;P(X\ge5)=.8059;E=5.6;Var=1.68\) |
| 70 | Rate \(3/hour\), interval 0.5h | \(\lambda=1.5;P0=.2231;P2=.2510;P(X\ge1)=.7769\) |
| 71 | Two Z limits; CDF subtraction | \(P=.7745\) |
| 72 | Exponential \(\lambda=.25\) | Tail .2231; \(P(X\le3)=.5276\); median 2.773; variance 16 |
| 73 | Differentiate Poisson MGF | Mean 5; second moment 30; variance 5 |
| 74 | Sum \(P_0+P_1+P_2\) | \(P(X\le2)=.3920;SD=1.5;mode=3\) |
| 75 | Inverse normal \(50+1.2816(8)\) | Top-10% cutoff 60.25 |
| 88 | Required sums | \(\sum x=6,\sum y=11,\sum xy=23,\sum x^2=14\) |
| 91 | Assign average ranks to tied X values | \(R_X=(1,2.5,2.5,4,5,6);\ R_Y=(1,2,3,4,5,6)\) |
| 92 | \(b_{yx}=r s_y/s_x;\ b_{xy}=r s_x/s_y\) | 1.6 and 0.4 |
| 94 | Straight-line normal sums | \(y=1.7x;\ \hat y(5)=8.5\) |
| 95 | Parabola normal equations | \(y=1+x^2\) |
| 96 | Pearson deviation sums | \(r=.990\) |
| 97 | Spearman no-tie computation | \(\rho=.8286\) |
| 98 | Regression coefficient formulas | \(y=1.5x+20;\ x=.24y+8;\) predictions 57.5 and 23.6 |
| 99 | Pearson correlation of average ranks | \(\rho=16/\sqrt{17(17.5)}=0.9276\) |
| 100 | Least-squares slope \(b=2450/5000\); \(a=30-b(30)\) | \(\hat y=15.3+0.49x;\ \hat y(45)=37.35\) thousand |
| 119 | One-sample t | \(t=2.00,df=15\); do not reject at 5% two-tail |
| 120 | Goodness-of-fit contributions | \(\chi^2=.4,df=3\); do not reject |
| 121 | Larger variance numerator | \(F=1.5625,df=(9,11)\); do not reject at 5% |
| 122 | Fisher Z transform | \(Z=2.858\); reject \(\rho=0\) at 5% two-tail |
| 123 | One-way ANOVA | \(F=13,df=(2,6)\); reject equal means |
| 124 | \(E=60(40)/120=20;\ \chi^2=\sum(O-E)^2/E\) | \(\chi^2=20,\ df=2\); reject independence at 5% |
| 125 | \(SS_T=SS_A+SS_B+SS_{AB}+SS_E\) | Rows \(F=4\), Columns \(F=16\), interaction \(F=0\); only Columns significant at 5% |

## Formula rendering and notation checks

\[
C_R=\frac{L-S}{L+S},\quad
\sigma^2=\frac{\sum(x_i-\mu)^2}{N},\quad
QD=\frac{Q_3-Q_1}{2}
\]
\[
Cov_s(X,Y)=\frac{\sum(x_i-\bar x)(y_i-\bar y)}{n-1},\quad
M_{Bin}(t)=(q+pe^t)^n
\]
\[
Z=\frac{X-\mu}{\sigma},\quad
M_{Exp}(t)=\frac{\lambda}{\lambda-t},\quad
y-\bar y=b_{yx}(x-\bar x)
\]
\[
P(a<X<b)=\Phi(Z_b)-\Phi(Z_a),\quad
\sum_i f_i|x_i-A|,\quad \text{“expected frequency”}
\]

## Statistical critical-value mini-tables

Values below are upper-tail values; two-tailed t tests split \(\alpha\) into
\(\alpha/2\) in each tail. Tables are rounded to three decimals.

### Standard normal

| Test | \(\alpha=.05\) | \(\alpha=.01\) |
|---|---:|---:|
| One-tailed \(z_{1-\alpha}\) | 1.645 | 2.326 |
| Two-tailed \(z_{1-\alpha/2}\) | 1.960 | 2.576 |

#### Standard normal cumulative areas \(\Phi(z)\)

| \(z\) | \(\Phi(z)\) | \(z\) | \(\Phi(z)\) | \(z\) | \(\Phi(z)\) | \(z\) | \(\Phi(z)\) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 0.5000 | 0.8 | 0.7881 | 1.6 | 0.9452 | 2.4 | 0.9918 |
| 0.1 | 0.5398 | 0.9 | 0.8159 | 1.7 | 0.9554 | 2.5 | 0.9938 |
| 0.2 | 0.5793 | 1.0 | 0.8413 | 1.8 | 0.9641 | 2.6 | 0.9953 |
| 0.3 | 0.6179 | 1.1 | 0.8643 | 1.9 | 0.9713 | 2.7 | 0.9965 |
| 0.4 | 0.6554 | 1.2 | 0.8849 | 2.0 | 0.9772 | 2.8 | 0.9974 |
| 0.5 | 0.6915 | 1.3 | 0.9032 | 2.1 | 0.9821 | 2.9 | 0.9981 |
| 0.6 | 0.7257 | 1.4 | 0.9192 | 2.2 | 0.9861 | 3.0 | 0.9987 |
| 0.7 | 0.7580 | 1.5 | 0.9332 | 2.3 | 0.9893 | | |

Key areas: \(\Phi(1.28)=0.8997,\ \Phi(1.645)=0.9500,\ \Phi(1.96)=0.9750,\ \Phi(2.33)=0.9901,\ \Phi(2.58)=0.9951\).

### Student t, two-tailed

| df | \(\alpha=.05\) | \(\alpha=.01\) |
|---:|---:|---:|
| 5 | 2.571 | 4.032 |
| 10 | 2.228 | 3.169 |
| 15 | 2.131 | 2.947 |
| 20 | 2.086 | 2.845 |
| 30 | 2.042 | 2.750 |

### Chi-square, upper-tail

| df | \(\alpha=.05\) | \(\alpha=.01\) |
|---:|---:|---:|
| 1 | 3.841 | 6.635 |
| 2 | 5.991 | 9.210 |
| 3 | 7.815 | 11.345 |
| 4 | 9.488 | 13.277 |
| 5 | 11.070 | 15.086 |
| 10 | 18.307 | 23.209 |

### F, upper-tail — \((df_1,df_2)\)

| \(df_1\) | \(df_2\) | \(\alpha=.05\) | \(\alpha=.01\) |
|---:|---:|---:|---:|
| 1 | 5 | 6.608 | 16.258 |
| 1 | 10 | 4.965 | 10.044 |
| 1 | 20 | 4.351 | 8.096 |
| 2 | 6 | 5.143 | 10.925 |
| 2 | 12 | 3.885 | 6.927 |
| 2 | 30 | 3.316 | 5.390 |
| 5 | 10 | 3.326 | 5.636 |
| 5 | 20 | 2.711 | 4.103 |

Source verification: NIST distribution tables for Z, t, F and chi-square;
numerical quantiles cross-checked with SciPy `scipy.stats`.

# One-page master formula cheat sheet — study order II → IV → I → III → V

## Unit II — Random variables and probability

\[
PMF:\ p(x)\ge0,\ \sum p(x)=1;\quad
PDF:\ f(x)\ge0,\ \int f(x)dx=1
\]
\[
F(x)=P(X\le x),\quad P(a<X<b)=F(b)-F(a)
\]
\[
E(X)=\sum xp(x)\ \text{or}\ \int xf(x)dx
\]
\[
\operatorname{Var}(X)=E(X^2)-[E(X)]^2,\quad
E(aX+b)=aE(X)+b,\quad\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)
\]

## Unit IV — fitting, correlation and regression

\[
Line:\ b=\frac{n\sum xy-\sum x\sum y}{n\sum x^2-(\sum x)^2},\quad
a=\bar y-b\bar x,\quad \hat y=a+bx
\]
\[
Parabola:\ y=a+bx+cx^2
\]
\[
r=\frac{\sum dxdy}{\sqrt{\sum dx^2\sum dy^2}},\quad
\rho=1-\frac{6\sum d^2}{n(n^2-1)}
\]
\[
b_{yx}=r\frac{s_y}{s_x},\quad
b_{xy}=r\frac{s_x}{s_y},\quad b_{yx}b_{xy}=r^2
\]

## Unit I — descriptive statistics

\[
\bar x=\frac{\sum fx}{N},\quad
\sigma^2=\frac{\sum f(x-\bar x)^2}{N},\quad
s^2=\frac{\sum(x-\bar x)^2}{n-1}
\]
\[
SD=\sqrt{variance},\quad CV=100\frac{SD}{\bar x},\quad
R=L-S,\quad C_R=\frac{L-S}{L+S}
\]
\[
Q_k=L+\frac{kN/4-CF}{f}h,\quad
QD=\frac{Q_3-Q_1}{2},\quad
MD_A=\frac{\sum f|x-A|}{N}
\]
\[
Cov_s(X,Y)=\frac{\sum(x-\bar x)(y-\bar y)}{n-1}
\]

## Unit III — distributions and MGF

\[
Bin(n,p):\ P(X=r)=\binom nrp^rq^{n-r},\quad E=np,\ Var=npq,\ M(t)=(q+pe^t)^n
\]
\[
Poisson(\lambda):\ P(X=r)=e^{-\lambda}\lambda^r/r!,\
E=Var=\lambda,\ M(t)=e^{\lambda(e^t-1)}
\]
\[
Normal:\ Z=\frac{X-\mu}{\sigma},\quad
M_{Normal}(t)=e^{\mu t+\sigma^2t^2/2},\quad
Exponential:\ f(x)=\lambda e^{-\lambda x},\
F(x)=1-e^{-\lambda x},\ E=1/\lambda,\ Var=1/\lambda^2,\
M(t)=\frac{\lambda}{\lambda-t}
\]
\[
MGF:\ E(X)=M'(0),\quad Var(X)=M''(0)-[M'(0)]^2
\]

## Unit V — testing and ANOVA

\[
z=\frac{\bar x-\mu_0}{\sigma/\sqrt n},\quad
t=\frac{\bar x-\mu_0}{s/\sqrt n},\quad df=n-1
\]
\[
\chi^2=\sum\frac{(O-E)^2}{E},\quad
F=\frac{s_1^2}{s_2^2},\quad
F_{ANOVA}=\frac{MS_{between}}{MS_{within}}
\]
\[
Fisher\ Z_r=\frac12\ln\frac{1+r}{1-r},\quad SE=\frac1{\sqrt{n-3}}
\]

**Decision:** \(p<\alpha\Rightarrow\) reject \(H_0\);
\(p\ge\alpha\Rightarrow\) fail to reject \(H_0\). Report assumptions,
statistic, degrees of freedom, critical value and practical interpretation.

