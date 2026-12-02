# Unit II — Random Variables and Probability — Complete Question Answers (Q26–Q50)
[Back to solution hub](SA_SOLUTION_HUB.html)

## Q26
**Question:** Define a random variable and distinguish discrete from continuous with examples.

**Answer:**
A random variable assigns a numerical value to an outcome. Discrete:
   number of heads; continuous: waiting time. Important: countable vs interval.

## Q27
**Question:** State the two conditions required for a valid PMF.

**Answer:**
Valid PMF must satisfy $p(x)\ge0$ for every $x$ and
   $\sum_{\text{all }x}p(x)=1$. Example: $0.2,0.3,0.5$ at three values.

## Q28
**Question:** Define a PDF and explain why a density value is not a point probability.

**Answer:**
A PDF is a density: $f(x)\ge0,\int f(x)dx=1$. A PDF value is not a point
   probability. Example: $P(a<X<b)=\int_a^bf(x)dx$.

## Q29
**Question:** Define CDF and state its monotonicity and limiting properties.

**Answer:**
CDF $F(x)=P(X\le x)$. It is non-decreasing, $F(-\infty)=0$,
   $F(\infty)=1$. Example: $F(x)=x/2$ for $0<x<2$.

## Q30
**Question:** Write E(X) and Var(X) for a discrete random variable with symbol meanings.

**Answer:**
Discrete: $E(X)=\sum xp(x)$,
   $\operatorname{Var}(X)=\sum x^2p(x)-[E(X)]^2$. Symbols are value $x$,
   probability $p(x)$.

## Q31
**Question:** Write E(X) and Var(X) for a continuous random variable.

**Answer:**
Continuous: $E(X)=\int xf(x)dx$,
   $\operatorname{Var}(X)=\int x^2f(x)dx-[E(X)]^2$.

## Q32
**Question:** State the relation between PMF and CDF for a discrete variable.

**Answer:**
Discrete CDF is the cumulative sum:
   $F(x)=\sum_{t\le x}p(t)$; PMF is the jump: $p(x)=F(x)-F(x^-)$.

## Q33
**Question:** State the relation between PDF and CDF for a continuous variable.

**Answer:**
Continuous: $f(x)=F'(x)$, $F(x)=\int_{-\infty}^xf(u)du$.

## Q34
**Question:** Explain why P(a<X<b)=F(b)-F(a).

**Answer:**
$F(b)-F(a)=P(X\le b)-P(X\le a)=P(a<X\le b)$; for continuous variables
   endpoint inclusion does not change probability.

## Q35
**Question:** Give one example each of a discrete and a continuous measurement.

**Answer:**
Discrete: number of defective items. Continuous: temperature or time.

## Q36
**Question:** Compare PMF, PDF and CDF in a table of domain, operation and probability use.

**Answer:**
| Object | Domain | Operation | Use |
   |---|---|---|---|
   | PMF | discrete | sum | exact/cumulative point probabilities |
   | PDF | continuous | integral | interval probabilities |
   | CDF | both | cumulative | $P(X\le x)$ and interval differences |

## Q37
**Question:** Check whether p(x)=(x+1)/6 for x=0,1,2 is a valid PMF.

**Answer:**
$p(0)=1/6,p(1)=2/6,p(2)=3/6$, all non-negative and sum $=6/6=1$.
   Therefore it is valid.

## Q38
**Question:** For P(X=x)={0.2,0.5,0.3} at x={1,2,3}, calculate E(X) and Var(X).

**Answer:**
$E(X)=0.2+1+0.9=2.1$.
   $E(X^2)=0.2+2+2.7=4.9$.
   $\operatorname{Var}=4.9-(2.1)^2=0.49$.

## Q39
**Question:** Explain the normalization process for f(x)=kx on 0<x<2.

**Answer:**
$\int_0^2kx\,dx=k[x^2/2]_0^2=2k=1\Rightarrow k=1/2$.
   The probability in $[a,b]$ is $\int_a^b(x/2)dx$.

## Q40
**Question:** Derive the CDF of a uniform density on (0,1) and sketch its two regions.

**Answer:**
Uniform $f(x)=1$, $0<x<1$.
   $F(x)=0$ for $x\le0$, $F(x)=x$ for $0<x<1$, $F(x)=1$ for $x\ge1$.

## Q41
**Question:** Explain expectation linearity using E(aX+b)=aE(X)+b.

**Answer:**
$E(aX+b)=aE(X)+b$ and $\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$.
   The constant shift cancels from variance.

## Q42
**Question:** Calculate P(1<X<3) from a supplied CDF and show the subtraction step.

**Answer:**
Important: use same CDF scale. $P(1<X<3)=F(3)-F(1)$.
   Subtract $F(1)$ from $F(3)$; without a supplied formula, no numerical value
   can be calculated.

## Q43
**Question:** Draw a discrete PMF stem/table and a continuous PDF curve, labelling probability.

**Answer:**
Discrete PMF: make an $x/p(x)$ table or vertical bars summing to 1.
   Continuous PDF: draw a non-negative area whose total integral is 1.

## Q44
**Question:** Given p(x)=k(x+1) for x=0,1,2, find k, verify the PMF, and calculate E(X) and Var(X) with a full probability table.

**Answer:**
$\sum k(x+1)=k(1+2+3)=6k=1$, so $k=1/6$.
   Probabilities are $1/6,2/6,3/6$.
   $E(X)=(1+4+9)/6=14/6=7/3$.
   $E(X^2)=(1+8+27)/6=36/6=6$.
   $\operatorname{Var}=6-(7/3)^2=5/9$.
   Common error: omitting $k$ in the second moment.

## Q45
**Question:** For f(x)=kx^2, 0<x<1, find k, derive F(x), calculate P(1/4<X<3/4) and obtain E(X) and Var(X) by integration.

**Answer:**
$\int_0^1kx^2dx=k/3=1\Rightarrow k=3$.
   $F(x)=x^3$. $P(1/4<X<3/4)=27/64-1/64=26/64=13/32$.
   $E(X)=3/4,\ E(X^2)=3/5$, $\operatorname{Var}=3/5-9/16=3/80$.
   Changed limits require recomputing $F(b)-F(a)$.

## Q46
**Question:** A CDF is 0 for x<0, x/2 for 0≤x<2 and 1 for x≥2. Derive its PDF, calculate P(0.5<X<1.5), and explain continuity at the endpoints.

**Answer:**
$f(x)=F'(x)=1/2$ for $0<x<2$, and 0 outside.
   $P(0.5<X<1.5)=F(1.5)-F(0.5)=0.75-0.25=0.50$.
   $F$ is continuous at 0 and 2, although PDF may jump.

## Q47
**Question:** For a PMF on x=0,1,2,3 with probabilities k,2k,3k,4k, find k, E(X), E(X²) and Var(X), showing normalization before moments.

**Answer:**
$k+2k+3k+4k=10k=1\Rightarrow k=0.1$.
   Probabilities are $0.1,0.2,0.3,0.4$.
   $E(X)=0.1+0.4+0.9+1.6=3$.
   $E(X^2)=0.1+0.8+2.7+6.4=10$.
   $\operatorname{Var}=10-9=1$.

## Q48
**Question:** If f(x)=3x² on (0,1), calculate P(X>0.8), E(X), Var(X), and interpret the right-tail probability.

**Answer:**
$P(X>0.8)=1-\int_0^{0.8}3x^2dx=1-0.512=0.488$.
   $E(X)=\int_0^1x(3x^2)dx=3/4$.
   $E(X^2)=\int_0^1x^2(3x^2)dx=3/5$.
   $\operatorname{Var}=3/5-9/16=3/80=0.0375$.

## Q49
**Question:** A random variable takes values -1, 0, 1 with probabilities 0.25, 0.5, 0.25. Calculate E(X), Var(X), E(2X+3), and explain symmetry.

**Answer:**
$E(X)=(-1)(0.25)+0+0.25=0$.
   $E(X^2)=0.25+0+0.25=0.5$, so variance $=0.5$.
   $E(2X+3)=2(0)+3=3$.
   Symmetry about zero explains mean zero.

## Q50
**Question:** Given F(x)=1-e^{-2x} for x≥0, find the PDF, P(X≤2), P(X>2), mean and variance, identifying the continuous-distribution method used. ## Unit III — Probability distributions and MGF (Q51–Q75)

**Answer:**
$f(x)=F'(x)=2e^{-2x},x\ge0$.
   $P(X\le2)=1-e^{-4}=0.9817$.
   $P(X>2)=e^{-4}=0.0183$.
   Mean $=1/2$, variance $=1/4$. This is an exponential distribution with
   $\lambda=2$.
