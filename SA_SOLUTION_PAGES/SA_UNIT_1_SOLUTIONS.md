# Unit I — Descriptive Statistics — Complete Question Answers (Q1–Q25)
[Back to solution hub](SA_SOLUTION_HUB.html)

## Q1
**Question:** Define arithmetic mean and state one property with a three-value example.

**Answer:**
**Arithmetic mean:** $\bar x=\sum x_i/n$ (ungrouped) or
   $\bar x=\sum fx/\sum f$ (grouped). It is the balance point. Example:
   $4,6,8$ gives $18/3=6$.

## Q2
**Question:** Distinguish population mean from sample mean and write both symbols.

**Answer:**
Population mean is $\mu=\sum x_i/N$; sample mean is
   $\bar x=\sum x_i/n$. Important: $N$ is population size, $n$ sample size.
   Example: $\mu=20/5=4$ for population $(2,3,4,5,6)$.

## Q3
**Question:** Define range and coefficient of range; state one limitation.

**Answer:**
Range $=L-S$; coefficient $=(L-S)/(L+S)$. Example: for $10,20,35,45$,
   range $=35$, coefficient $=35/55=0.636$. Limitation: only extremes matter.

## Q4
**Question:** Define variance and standard deviation and give a simple numerical example.

**Answer:**
Variance is average squared deviation; SD is the square root of variance.
   Example: for $2,4,6,8,10$, mean $=6$, $\sigma^2=8$, $\sigma=\sqrt8=2.828$.

## Q5
**Question:** State population and sample variance formulas and explain their denominators.

**Answer:**
Population: $\sigma^2=\sum(x-\mu)^2/N$. Sample:
   $s^2=\sum(x-\bar x)^2/(n-1)$. The sample formula uses $n-1$ because
   degrees of freedom remain after estimating the mean.

## Q6
**Question:** Define quartiles and identify the observation represented by Q2.

**Answer:**
Quartiles divide ordered data into four equal parts. $Q_1,Q_2,Q_3$ are
   lower quartile, median and upper quartile. Example: $1,3,5,7,9$ has
   $Q_2=5$.

## Q7
**Question:** Write grouped-data formulas for Q1 and Q3 and explain every symbol.

**Answer:**
$Q_k=L+[kN/4-CF]/f\times h$, $k=1,3$. Symbols: $L$ lower boundary,
   $CF$ cumulative frequency before class, $f$ class frequency,
   $h$ class width, $N$ total frequency.

## Q8
**Question:** Define mean deviation about the mean and write its grouped formula.

**Answer:**
$MD_A=\sum f_i|x_i-A|/\sum f_i$. It averages absolute distances from $A$.
   Example: deviations $1,0,1$ give $MD=2/3$.

## Q9
**Question:** Define covariance and explain what a negative sign indicates.

**Answer:**
$\operatorname{Cov}(X,Y)=\sum(x-\bar x)(y-\bar y)/(n-1)$. Negative covariance
   means larger $X$ tends with smaller $Y$. Example sign: paired movements
   $(-2,+1),(+2,-1)$ give negative total covariance.

## Q10
**Question:** Define coefficient of variation and state when it is useful.

**Answer:**
$CV=\sigma/\bar x\times100\%$. It compares relative consistency across
   different units or scales. Example: mean 100, SD 10 gives $CV=10\%$.

## Q11
**Question:** Compare range, quartile deviation and mean deviation in a three-row table.

**Answer:**
| Measure | Formula | When useful | Main limitation |
   |---|---|---|---|
   | Range | $L-S$ | quick check | ignores middle values |
   | QD | $(Q_3-Q_1)/2$ | middle 50% | ignores tails |
   | MD | $\sum f\vert x-A\vert/N$ | absolute average distance | signless absolute values |

## Q12
**Question:** Explain why variance is expressed in squared units but SD is not.

**Answer:**
$(x-\mu)^2$ changes variance's unit to $(unit)^2$; SD removes this by
   taking a square root. Example: heights in cm yield variance in cm² but SD in cm.

## Q13
**Question:** Find the mean and range of 6, 8, 11, 12, 13 and interpret both.

**Answer:**
Mean $=(6+8+11+12+13)/5=50/5=10$. Range $=13-6=7$.
   Interpretation: average 10 and observations span 7 units.

## Q14
**Question:** For 4, 6, 8, 10, calculate population variance and SD in a setup table.

**Answer:**
Mean $=(4+6+8+10)/4=7$. Squared deviations: $9,1,1,9$;
   population variance $=20/4=5$; SD $\sqrt5=2.236$.

## Q15
**Question:** Explain the effect of adding a constant to every observation on mean and SD.

**Answer:**
If each observation becomes $x+c$, mean becomes $\bar x+c$, while
   variance and SD are unchanged because deviations are unchanged. Example:
   $2,4,6$ to $12,14,16$ shifts mean $4$ to $14$, but SD stays $1.633$.

## Q16
**Question:** Compare covariance and correlation by units, bounds and interpretation.

**Answer:**
| Covariance | Correlation |
   |---|---|
   | has units and unbounded scale | unit-free, $-1\le r\le1$ |
   | positive/negative/zero direction | direction plus strength |
   | not directly comparable | directly comparable |
   Example: positive covariance with $r=0.8$ indicates strong positive association.

## Q17
**Question:** Given Q1=18 and Q3=42, calculate QD and its coefficient with an interpretation.

**Answer:**
$QD=(42-18)/2=12$.
   $C_{QD}=(42-18)/(42+18)=24/60=0.4$. The middle 50% has half-spread 12 units.

## Q18
**Question:** Show the cumulative-frequency flow used to locate a quartile class.

**Answer:**
Flow: list class boundaries → add frequencies to obtain cumulative frequency
   → calculate $N$ → locate $kN/4$ → select first class with $CF\ge kN/4$
   → substitute in $Q_k=L+[kN/4-CF]/f\times h$.

## Q19
**Question:** For classes 0–10, 10–20, 20–30, 30–40 with frequencies 3, 5, 7, 5, calculate grouped mean, variance, SD and CV with a complete midpoint table.

**Answer:**
**Given:** frequencies $3,5,7,5$; midpoints $5,15,25,35$.

   | $x_i$ | 5 | 15 | 25 | 35 |
   |---|---|---|---|---|
   | $f_i$ | 3 | 5 | 7 | 5 |

   $N=20,\sum fx=15+75+175+175=440,\bar x=22$.
   $\sum f(x-\bar x)^2=2020$.
   $\sigma^2=2020/20=101,\sigma=10.05$.
   $CV=10.05/22\times100=45.68\%$.
   Interpret: mean 22; relative dispersion about 45.68%; changed data require
   rebuilding the $fx$ and deviation table.

## Q20
**Question:** For classes 10–20, 20–30, 30–40, 40–50 with frequencies 4, 6, 8, 2, find Q1, Q3, QD and coefficient of QD, showing cumulative frequencies.

**Answer:**
**Given:** cumulative frequencies $4,10,18,20$, $N=20$.
   $Q_1$ position $=5$, so class $20-30$:
   $Q_1=20+(5-4)/6\times10=21.667$.
   $Q_3$ position $=15$, class $30-40$:
   $Q_3=30+(15-10)/8\times10=36.25$.
   $QD=(36.25-21.667)/2=7.2915$.
   $C_{QD}=14.583/57.917=0.252$. A changed class boundary changes $L,CF,h$.

## Q21
**Question:** For paired data X=(2,4,6,8), Y=(5,7,6,10), calculate sample covariance and interpret its sign and magnitude.

**Answer:**
$\bar x=5,\bar y=7$. Products $(x-\bar x)(y-\bar y)$:
   $6,0,-1,9$; sum $14$. Sample covariance $=14/3=4.667$.
   The positive result indicates same-direction tendency.
   Changed paired values require every deviation and product; do not divide by
   $n$ when using sample covariance.

## Q22
**Question:** Compare A=(12,15,18,21,24) and B=(30,32,35,39,44) using mean, SD and CV; state which is more consistent and why CV is selected.

**Answer:**
A: mean 18, population SD 6, CV $=33.33\%$.
   B: mean 36, population SD $\sqrt{25.2}=5.020$, CV $=13.94\%$.
   B is more consistent because lower relative dispersion; CV is chosen instead
   of raw SD because means differ. If means are negative or zero, CV comparison
   is not meaningful.

## Q23
**Question:** Calculate mean deviation about the median for 3, 5, 7, 9, 12, showing ordered data, absolute deviations and interpretation.

**Answer:**
Ordered median $=7$. Absolute deviations from 7:
   $4,2,0,2,5$; sum $13$. $MD=13/5=2.6$.
   A changed median or observation must change both the chosen average and the
   absolute deviation table.

## Q24
**Question:** A frequency table has x=1,2,3,4 and f=2,3,4,1. Find mean, variance and coefficient of variation, explaining population versus sample choice.

**Answer:**
$N=10,\sum fx=24,\bar x=2.4$.
   $\sum f(x-\bar x)^2=8.4$.
   Population $\sigma^2=0.84,\sigma=0.9165,CV=38.19\%$.
   Sample $s^2=0.9333,s=0.9661,CV=40.25\%$.
   Choose population only when all units are available.

## Q25
**Question:** For two groups with means 40 and 50 and SDs 6 and 9, compute CVs, compare relative spread, and state how the conclusion changes if the means are negative. ## Unit II — Random variables and probability (Q26–Q50)

**Answer:**
$\mathrm{CV}_A=6/40\times100=15\%$;
   $\mathrm{CV}_B=9/50\times100=18\%$. A is more consistent. For negative
   means, use absolute mean for magnitude; if one mean is close to/at zero,
   stop comparison and state that CV is unstable/undefined.
