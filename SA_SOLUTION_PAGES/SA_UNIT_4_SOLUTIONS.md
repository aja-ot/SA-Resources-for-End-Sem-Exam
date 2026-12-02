# Unit IV — Curve Fitting, Correlation and Regression — Complete Question Answers (Q76–Q100)
[Back to solution hub](SA_SOLUTION_HUB.html)

## Q76
**Question:** State the least-squares principle and the quantity minimized.

**Answer:**
Least squares minimizes $S=\sum(y_i-\hat y_i)^2$. The fitted values are
   chosen to make residual squared distance minimum.

## Q77
**Question:** Write the two normal equations for y=a+bx and define a and b.

**Answer:**
$\sum y=na+b\sum x$, $\sum xy=a\sum x+b\sum x^2$.
   $a$ is intercept and $b$ is slope.

## Q78
**Question:** Write the three normal equations for y=a+bx+cx².

**Answer:**
$\sum y=na+b\sum x+c\sum x^2$,
   $\sum xy=a\sum x+b\sum x^2+c\sum x^3$,
   $\sum x^2y=a\sum x^2+b\sum x^3+c\sum x^4$.

## Q79
**Question:** Define Pearson correlation and state its range.

**Answer:**
Pearson $r=\sum dx\,dy/\sqrt{\sum dx^2\sum dy^2}$.
   It lies from $-1$ to $1$; sign is direction, magnitude is strength.

## Q80
**Question:** Write Spearman’s rank formula and define d and n.

**Answer:**
$\rho=1-6\sum d^2/[n(n^2-1)]$, where $d=R_X-R_Y$.
   $n$ is number of paired observations.

## Q81
**Question:** Explain why tied ranks are replaced by average ranks.

**Answer:**
Tied ranks receive their average rank, preventing arbitrary ordering.
   Example: ranks 1 and 2 tied become 1.5 and 1.5.

## Q82
**Question:** Define regression and distinguish prediction from association.

**Answer:**
Regression predicts one variable from another; correlation measures association.
   The Y-on-X line predicts Y and is not interchangeable with X-on-Y.

## Q83
**Question:** Write the Y-on-X regression equation and identify its slope.

**Answer:**
$y-\bar y=b_{yx}(x-\bar x)$, $b_{yx}=r\sigma_y/\sigma_x$.
   $b_{yx}$ is change in Y for one unit change in X.

## Q84
**Question:** Write the X-on-Y regression equation and identify its slope.

**Answer:**
$x-\bar x=b_{xy}(y-\bar y)$, $b_{xy}=r\sigma_x/\sigma_y$.

## Q85
**Question:** State the relationship $b_{xy}b_{yx}=r^2$ and its use as a check.

**Answer:**
$b_{xy}b_{yx}=r^2$. Both regression coefficients must have the same sign,
   and their product must lie between 0 and 1.

## Q86
**Question:** Compare correlation and regression by purpose, symmetry and units.

**Answer:**
| Correlation | Regression |
   |---|---|
   | symmetric association | directional prediction |
   | unit-free | slope has units |
   | no dependent variable | identifies Y or X to predict |

## Q87
**Question:** Explain positive, negative and zero correlation with a mini scatter diagram.

**Answer:**
Positive: points rise left to right. Negative: points fall.
   Zero: scatter has no linear trend. Example $r\approx0.8, -0.8,0$.

## Q88
**Question:** For three points (1,2), (2,4), (3,5), calculate the straight-line sums.

**Answer:**
$\sum x=6,\sum y=11,\sum xy=23,\sum x^2=14,n=3$.

## Q89
**Question:** Show how centering x reduces the straight-line normal equations.

**Answer:**
Center $X'=x-\bar x$. Then $\sum X'=0$, so normal equations separate:
   $\bar y=a+b\bar x$ in effect, and $b=\sum X'Y'/\sum X'^2$.

## Q90
**Question:** State the parabola fitting workflow and list every required sum.

**Answer:**
Prepare $x,x^2,x^3,x^4,y,xy,x^2y$, calculate each sum, solve the three normal
   equations, write $y=a+bx+cx^2$, and substitute the required $x$.

## Q91
**Question:** Rank two six-observation lists and explain how one tie is handled.

**Answer:**
Rank X and Y separately. If X scores tie at second and third, assign 2.5 to
   both and continue at rank 4. Compute $d=R_X-R_Y$.

## Q92
**Question:** Given r=0.8, sx=5 and sy=10, calculate both regression coefficients.

**Answer:**
$b_{yx}=0.8(10/5)=1.6$;
   $b_{xy}=0.8(5/10)=0.4$.

## Q93
**Question:** Explain why regression lines pass through (x-bar, y-bar).

**Answer:**
Every least-squares regression line passes through $(\bar x,\bar y)$
   because the normal equation $\sum(y-a-bx)=0$ gives
   $\bar y=a+b\bar x$.

## Q94
**Question:** Fit y=a+bx to (1,2), (2,3), (3,5), (4,7), show the complete calculation table, equation, prediction at x=5 and slope interpretation.

**Answer:**
$\sum x=10,\sum y=17,\sum xy=51,\sum x^2=30,n=4$.
   $b=(4(51)-10(17))/(4(30)-100)=34/20=1.7$.
   $\bar x=2.5,\bar y=4.25$, so $a=4.25-1.7(2.5)=0$.
   Equation $y=1.7x$. At $x=5,\hat y=8.5$.
   Slope means a unit increase in X predicts 1.7 units increase in Y.

## Q95
**Question:** Fit y=a+bx+cx² to x=-2,-1,0,1,2 and y=5,2,1,2,5, showing the normal equations, solution, fitted curve and residual interpretation.

**Answer:**
Symmetry gives $\sum x=\sum x^3=0,\sum x^2=10,\sum x^4=34$,
   $\sum y=15,\sum x^2y=44$.
   Equations are $15=5a+10c$ and $44=10a+34c$.
   From $a=3-2c$, $44=10(3-2c)+34c=30+14c$, giving $c=1,a=1$.
   Equation $y=1+x^2$. At $x=-2,-1,0,1,2$, predictions are
   $5,2,1,2,5$; every residual is zero. Good correction.
   Residual each observation is zero.

## Q96
**Question:** Calculate Pearson r for X=(2,4,5,7,9), Y=(1,3,4,8,10), showing deviation columns, substitution, range check and interpretation.

**Answer:**
$X=(2,4,5,7,9)$, mean $5.4$; $Y=(1,3,4,8,10)$, mean $5.2$.
   $\sum dxdy=39.6,\sum dx^2=29.2,\sum dy^2=54.8$.
   $r=39.6/\sqrt{29.2(54.8)}=39.6/40.001=0.990$.
   Strong positive linear association.

## Q97
**Question:** Calculate Spearman rho for rankings X=(1,2,3,4,5,6), Y=(2,1,4,3,6,5), showing d and d² columns and rank-association interpretation.

**Answer:**
With $Y=(2,1,4,3,6,5)$, $d=(-1,1,-1,1,-1,1)$, $\sum d^2=6$.
   $\rho=1-6(6)/(6(36-1))=1-36/210=0.8286$.
   Strong positive rank association.

## Q98
**Question:** For x-bar=20, y-bar=50, sx=4, sy=10 and r=0.6, write both regression lines and predict Y at X=25 and X at Y=65.

**Answer:**
$b_{yx}=0.6(10/4)=1.5$;
   $y-50=1.5(x-20)$, so $y=1.5x+20$.
   $b_{xy}=0.6(4/10)=0.24$;
   $x-20=0.24(y-50)$, so $x=0.24y+8$.
   At $x=25,\hat y=57.5$. At $y=65,\hat x=23.6$.

## Q99
**Question:** A dataset contains tied scores. Assign average ranks, calculate corrected Spearman correlation, and explain why the no-tie shortcut is unsafe.

**Answer:**
Rank X and Y separately. Replace tied observations by average ranks.
   Compute new $d=R_X-R_Y$, $\sum d^2$, then
   $\rho=1-6\sum d^2/[n(n^2-1)]$. When ties are substantial use tied-rank
   correction; the no-tie formula can still be used as an approximation.

## Q100
**Question:** Fit a straight line to monthly advertising and sales data supplied in a table; state the question type, formula choice, all symbols, setup, result, prediction and one changed-data rule. ## Unit V — Hypothesis testing and ANOVA (Q101–Q125)

**Answer:**
Because no advertising-sales table is supplied, the exact equation cannot be
   stated. The required result is $\hat y=a+bx$, obtained from the sums
   $n,\sum x,\sum y,\sum xy,\sum x^2$.
   Substitute $b=(n\sum xy-\sum x\sum y)/(n\sum x^2-(\sum x)^2)$,
   $a=\bar y-b\bar x$. Predict at the requested $x$.
   Changed numbers require recomputing the four sums only.
