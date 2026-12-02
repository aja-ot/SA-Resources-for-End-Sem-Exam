# Unit III — Probability Distributions and MGF — Complete Question Answers (Q51–Q75)
[Back to solution hub](SA_SOLUTION_HUB.html)

## Q51
**Question:** State binomial conditions and its PMF, mean and variance.

**Answer:**
Binomial needs fixed $n$, independent trials, constant $p$, success/failure.
   $P(X=r)=C(n,r)p^r(1-p)^{n-r}$, $E=np$, $\operatorname{Var}=np(1-p)$.

## Q52
**Question:** State Poisson PMF and explain why its mean equals its variance.

**Answer:**
For Poisson($\lambda$), $P(X=r)=e^{-\lambda}\lambda^r/r!$.
   The result $E=\lambda$ and $\operatorname{Var}=\lambda$ follows by summing
   the series; hence mean and variance equal.

## Q53
**Question:** Define the normal distribution and write the standard score formula.

**Answer:**
$X\sim N(\mu,\sigma^2)$, $Z=(X-\mu)/\sigma$. $Z=0$ is the mean,
   positive $Z$ is above the mean. Example: $\mu=60,\sigma=5,X=70$ gives $Z=2$.

## Q54
**Question:** State the exponential PDF, CDF, mean and variance.

**Answer:**
Exponential: $f(x)=\lambda e^{-\lambda x}$,
   $F(x)=1-e^{-\lambda x}$, mean $=1/\lambda$, variance $=1/\lambda^2$.

## Q55
**Question:** Define an MGF and state how its first two derivatives give moments.

**Answer:**
$M_X(t)=E(e^{tX})$. First derivative at zero gives mean; second derivative
   gives second moment. $\operatorname{Var}=M''(0)-[M'(0)]^2$.

## Q56
**Question:** Distinguish “exactly”, “at most” and “at least” in a binomial question.

**Answer:**
Exactly $r$: $P(X=r)$. At most $r$: $P(X\le r)$.
   At least $r$: $P(X\ge r)=1-P(X\le r-1)$.

## Q57
**Question:** State the Poisson rate conversion rule when the time interval changes.

**Answer:**
New $\lambda=\text{old rate}\times\text{new time length}$. Example:
   6/hour becomes $2$ for 20 minutes because $6\times20/60=2$.

## Q58
**Question:** State the memoryless property of the exponential distribution.

**Answer:**
$P(X>s+t\mid X>s)=P(X>t)=e^{-\lambda t}$. Past survival does not change
   future waiting probability.

## Q59
**Question:** Explain the meaning of Z=0 and Z=2 in a normal model.

**Answer:**
$Z=0$ is at the mean and $Z=2$ is 2 SDs above the mean. For $N(50,4^2)$,
   $X=58$ corresponds to $Z=2$.

## Q60
**Question:** Write the MGF of a Poisson random variable and identify its parameter.

**Answer:**
$M_X(t)=e^{\lambda(e^t-1)}$; $\lambda$ is the Poisson mean and variance.

## Q61
**Question:** Explain binomial versus Poisson selection using trials, p and interval rate.

**Answer:**
| Binomial | Poisson |
   |---|---|
   | fixed number $n$ of trials | count over fixed interval |
   | known constant $p$ | known rate $\lambda$ |
   | exact trial outcomes | rare events or arrivals |

## Q62
**Question:** Calculate P(X=2) for n=5, p=0.4 and state the binomial assumptions.

**Answer:**
$P(X=2)=C(5,2)(0.4)^2(0.6)^3=10(0.16)(0.216)=0.3456$.
   Assumptions are fixed $n$, independence, constant $p$, binary outcome.

## Q63
**Question:** A rate is 6 arrivals/hour; find the Poisson parameter for 20 minutes.

**Answer:**
$6$ calls/hour for 20 minutes is $\lambda=6\times20/60=2$.

## Q64
**Question:** Standardize X=72 for N(60,6²) and explain the table lookup.

**Answer:**
$Z=(72-60)/6=2$. It is 2 SD above the mean. The table gives
   $P(Z<2)=0.9772$; therefore a value above 72 is $0.0228$.

## Q65
**Question:** Compare normal and exponential distributions by shape, support and use.

**Answer:**
Normal is symmetric, continuous on all real values and is used for measurements.
   Exponential is right-skewed, continuous only for $x\ge0$, and is used for
   waiting times. Both use continuous intervals; exact points have probability zero.

## Q66
**Question:** Show the exponential memoryless equation \(P(X>s+t\mid X>s)=P(X>t)\).

**Answer:**
The memoryless property follows because
   $P(X>s+t\mid X>s)=\frac{P(X>s+t)}{P(X>s)}=\frac{e^{-\lambda(s+t)}}{e^{-\lambda s}}=e^{-\lambda t}=P(X>t)$.

## Q67
**Question:** Differentiate M(t)=e^{3(e^t-1)} once and state E(X).

**Answer:**
$M'(t)=3e^t e^{3(e^t-1)}$, so $M'(0)=3e^0e^0=3$.
   This is Poisson mean 3.

## Q68
**Question:** Explain how a two-tailed normal probability is obtained from symmetry.

**Answer:**
For $|Z|>z$, calculate $P(Z<-z)+P(Z>z)=2[1-\Phi(z)]$.
   Symmetry makes the two tails equal.

## Q69
**Question:** A machine succeeds with p=0.7 in 8 independent trials. Find P(X=5), P(X≥5), mean and variance, showing complement selection and arithmetic.

**Answer:**
$P(X=5)=C(8,5)(0.7)^5(0.3)^3$
   $=56(0.16807)(0.027)=0.2541$.
   $P(X\ge5)=P5+P6+P7+P8$:
   $0.2541+0.2965+0.1977+0.0576=0.8059$.
   Mean $=5.6$, variance $=1.68$.
   Changed $n$ or $p$ requires new combination and powers; do not reuse 56 or 0.8059.

## Q70
**Question:** Calls arrive at 3 per hour. For a 30-minute interval find P(X=0), P(X=2) and P(X≥1), explaining the rate conversion.

**Answer:**
$\lambda=3(0.5)=1.5$.
   $P(X=0)=e^{-1.5}=0.2231$.
   $P(X=2)=e^{-1.5}(1.5)^2/2=0.2510$.
   $P(X\ge1)=1-P0=0.7769$.
   For a 1-hour interval use $\lambda=3$, not 1.5.

## Q71
**Question:** For X~N(70,10²), calculate P(60<X<85), showing both Z values, table areas, subtraction and interpretation as a percentage.

**Answer:**
$Z_a=(60-70)/10=-1$, $Z_b=(85-70)/10=1.5$.
   $\Phi(-1)=0.1587,\Phi(1.5)=0.9332$.
   Probability $=0.9332-0.1587=0.7745$, or 77.45%.
   Interpretation: about 77.45% lies between 60 and 85.
   A changed limit requires a new $Z$ and either subtraction or complement.

## Q72
**Question:** Waiting time is exponential with mean 4 minutes. Find P(X>6), P(X≤3), median waiting time and variance, stating the survival formula.

**Answer:**
$\lambda=1/4=0.25$.
   $P(X>6)=e^{-1.5}=0.2231$.
   $P(X\le3)=1-e^{-0.75}=0.5276$.
   Median $=\ln2/0.25=2.7726$ minutes.
   $\operatorname{Var}=1/(0.25)^2=16$.
   Common error: using $1-e^{-6/4}$ for $P(X>6)$.

## Q73
**Question:** Given M_X(t)=e^{5(e^t-1)}, obtain E(X), E(X²) and Var(X), showing differentiation at zero and identifying the distribution.

**Answer:**
$M'(t)=5e^tM(t)$, $M'(0)=5$.
   $M''(t)=5e^tM(t)+25(e^t)^2M(t)$, hence $M''(0)=5+25=30$.
   $E(X)=5,\ E(X^2)=30,\ \operatorname{Var}(X)=30-25=5$.
   It is Poisson($\lambda=5$).

## Q74
**Question:** A binomial process has n=12 and p=0.25. Calculate P(X≤2), SD and the most likely count, showing each probability term and a changed-n rule.

**Answer:**
$P(X=0)=(0.75)^12=0.0317$.
   $P(X=1)=12(0.25)(0.75)^11=0.1267$.
   $P(X=2)=66(0.25)^2(0.75)^10=0.2336$.
   Sum $=0.3920$.
   Mean $=3$, SD $=\sqrt{12(0.25)(0.75)}=\sqrt2.25=1.5$.
   Mode $=\lfloor(n+1)p\rfloor=\lfloor3.25\rfloor=3$.
   For changed $n$, recompute all combination terms and new mode.

## Q75
**Question:** A normal test score has mean 50 and SD 8. Find the score cutting off the top 10%, showing inverse standardization and interpretation. ## Unit IV — Curve fitting, correlation and regression (Q76–Q100)

**Answer:**
Top 10% begins at $Z=1.2816$.
   $X=50+1.2816(8)=50+10.2528=60.2528$.
   A student score about 60.25 or higher is in the top 10% (normal model).
   For top 5% change $Z$ to 1.645, then recompute.
