# Pricing a Credit Default Swap from a Credit Curve
### From Par Spreads to Hazard Rates and Back

*Companion notebook: [`notebooks/cds_pricing_walkthrough.ipynb`](../notebooks/cds_pricing_walkthrough.ipynb). Every number, table and figure in this article comes from it, and each notebook step names the section it illustrates.*

---

## 0. Overview

The CDS market quotes prices as **spreads** at a handful of standard maturities. A spread is not a default probability, and it does not directly tell you what an existing contract is worth. To get from quotes to values, we build a **credit curve**: a term structure of default intensities (hazard rates) that, combined with discount factors, reprices every quoted CDS exactly.

Once that curve exists, everything else follows from two formulas, one for each leg of the swap. They let us value a seasoned trade, price a maturity nobody quotes, measure spread, rate and recovery risk, and convert between the "par spread" and "standard coupon plus upfront" ways of quoting. This article builds the whole chain step by step on an illustrative curve. 

---

## 1. Introduction

A **credit default swap** is a bilateral contract that transfers the default risk of a *reference entity*, such as a company or a sovereign, from one party to another. The **protection buyer** pays a regular premium. If the reference entity suffers a **credit event**, the **protection seller** compensates the buyer for the loss on a reference bond. Economically it is insurance against default, except that the buyer does not need to own the bond. That is why CDS are used to hedge, to take outright credit views, and to trade the basis against bonds.

Pricing a *new* CDS at the market is trivial, because the market tells you the spread. The work starts when the contract you need to value is **not** the one being quoted:

- **Mark-to-market of seasoned trades.** A position put on a year ago at 150bp has a contract spread, maturity and coupon schedule that no longer match anything on the screen.
- **Unwinds and novations** need a cash price for exactly that position.
- **Off-the-run maturities.** A hedge for a 4.5-year bond needs a 4.5-year spread, which nobody quotes.
- **Relative value.** Comparing CDS-implied default probabilities with bond prices, ratings or equity-implied measures requires probabilities, not spreads.

All four need the same object: a model of *when* the reference entity defaults, calibrated to the quotes. The rest of this article builds that object (§3–§5), uses it to price (§6) and to measure risk (§7), and then adds the market conventions that real CDS trade under (§8).

---

## 2. CDS Mechanics

A single-name CDS is defined by a **reference entity**, a **notional** $N$, a **maturity** $T$, the list of **credit events** that trigger it (bankruptcy, failure to pay and, depending on the contract, restructuring) and a **seniority** of the debt it references.

It has two legs:

- **Premium (fee) leg.** The buyer pays $s \cdot \Delta_i \cdot N$ on each quarterly payment date $t_i$, where $s$ is the contract spread and $\Delta_i$ the accrual fraction, for as long as the reference entity survives. If default happens between two payment dates, the buyer also pays the premium **accrued** since the last payment.
- **Protection (contingent) leg.** If a credit event happens at $\tau \le T$, the seller pays $(1-R)\,N$, where $R$ is the **recovery rate**. Today this is settled in cash, with $R$ set by an industry auction after the event.

![CDS cash flows to the protection buyer](figures/fig1_cashflows.png)

*Figure 1. Cash flows for one default path. The buyer's premiums (blue) stop at default; a partial accrued premium is paid; the seller pays $(1-R)N$ (orange).*

Since the 2009 "Big Bang" and "Small Bang" protocols introduced by the International Swaps and Derivatives Association (“ISDA”) following the financial crisis in 2008, contracts are heavily standardised. Maturities fall on fixed quarterly dates, and the running premium is a **fixed coupon**, typically 100bp or 500bp. The difference between that coupon and the fair spread is paid as an **upfront**. We first build the pricing machinery in a stripped-down setting, then add these conventions in §8.

---

## 3. From Spreads to a Credit Curve: the Hazard Rate Model

### Default as the first jump of a Poisson process

We model default time $\tau$ through its **hazard rate**, or default intensity, $\lambda(t)$: the probability of defaulting in the next instant, given survival so far,

$$\Pr\left(\tau \in [t, t+dt) \mid \tau > t\right) = \lambda(t)\,dt.$$

To turn this into a **survival probability** $Q(t) = \Pr(\tau > t)$, with $Q(0) = 1$, write the conditional probability as a ratio of survival probabilities, divide by $dt$, and solve the resulting ordinary differential equation:

$$\lambda(t)\,dt = \frac{Q(t) - Q(t+dt)}{Q(t)} \;\Longrightarrow\; \frac{dQ}{dt} = -\lambda(t)\,Q(t) \;\Longrightarrow\; Q(t) = \exp\!\left(-\int_0^t \lambda(u)\,du\right).$$

This is the **reduced-form** approach. It does not explain *why* firms default, as structural (Merton-type) models try to, but it fits market prices exactly and is the industry standard for CDS.

The middle step also gives the default density, $-dQ/dt = \lambda(t)\,Q(t)$: survive to $t$, then default at rate $\lambda(t)$. The derivation only uses the definition of $\lambda$, so it holds for any default time with a density. 

This is similar to the concept of interest-rate curves, in which $\lambda(t)$ plays the role of an instantaneous forward rate, and $Q(t)$ is a "credit discount factor". A defaultable payment of 1 at $t$, with zero recovery, is worth $P(t)\,Q(t)$, provided that interest rates and default are **independent**. We assume that independence throughout.

### The credit triangle

Suppose $\lambda$ is constant and the premium is paid continuously. Over the next instant the buyer pays $s\,dt$ and expects to receive $(1-R)\,\lambda\,dt$. Setting the two equal gives the **credit triangle**:

$$s = \lambda\,(1-R) \qquad\Longleftrightarrow\qquad \lambda = \frac{s}{1-R}.$$

A 5-year spread of 100bp with 40% recovery implies a default intensity of 1.67% a year, or about an **8% probability of default within five years**. 

### Piecewise-constant hazards

The market quotes several maturities, so one flat $\lambda$ cannot fit them all. The standard choice is a **piecewise-constant** hazard curve, with one value $\lambda_k$ per interval $(T_{k-1}, T_k]$ between quoted maturities:

$$Q(t) = \exp\!\Big(-\Big(\sum_{j<k} \lambda_j\,(T_j - T_{j-1}) + \lambda_k\,(t - T_{k-1})\Big)\Big), \qquad t \in (T_{k-1}, T_k].$$

It has exactly one parameter per quote, so the fit is exact and unique. It is the credit counterpart of "flat forwards" in rates, where the instantaneous forward rate is held constant between curve points (equivalently, discount factors are interpolated log-linearly), and it is what the ISDA Standard Model uses.

---

## 4. Valuing the Two Legs

Let $P(t)$ be the risk-free discount factor. Our illustrative zero curve runs from 2.5% to 3.5%, interpolated log-linearly in discount factors. We value each leg per unit notional.

![Discount factors](figures/fig_discount_factors.png)

*Figure 2. Discount factors $P(t)$ from the illustrative zero curve. Log-linear interpolation keeps the forward rate constant between knots, so the curve is a chain of exponential segments, falling from 1 to about 0.70 at ten years.*

### Premium leg: the risky annuity

The PV of paying 1 unit of spread a year, the **risky PV01** or **RPV01**, is

$$\text{RPV01} = \underbrace{\sum_{i=1}^{n} \Delta_i\, P(t_i)\, Q(t_i)}_{\text{premiums paid if alive at } t_i} \;+\; \underbrace{\sum_{i=1}^{n} \frac{\Delta_i}{2}\, P(t_i)\,\big[Q(t_{i-1}) - Q(t_i)\big]}_{\text{accrued premium on default}}.$$

The first term is a sum of survival-weighted, discounted coupons. The second term approximates the premium accrued at default. It sums over mutually exclusive scenarios (default in period 1, 2, …, $n$), of which at most one can actually happen. If default falls in period $i$, which happens with probability $Q(t_{i-1}) - Q(t_i)$, then on average half the period's premium has accrued. The premium leg is worth $s \cdot \text{RPV01}$.

### Protection leg

The seller pays $(1-R)$ at the moment of default, so

$$\text{Prot} = (1-R)\int_0^T P(t)\,\lambda(t)\,Q(t)\,dt = (1-R)\int_0^T P(t)\,\big(-dQ(t)\big).$$

The intuitive way to compute it is to cut $[0,T]$ into small steps, find the default probability in each step and discount it. On each interval where both the hazard $\lambda$ and the forward rate $f$ are constant, the integral has a **closed form** (Appendix A):

$$\int_{t_a}^{t_b} P\,\lambda\,Q\,dt = \frac{\lambda}{\lambda+f}\,P(t_a)\,Q(t_a)\left(1 - e^{-(\lambda+f)(t_b-t_a)}\right).$$

The notebook implements both versions. 

### Mark-to-market and par spread

For a protection buyer paying contract spread $s_c$:

$$\text{MTM} = N\left[\text{Prot} - s_c \cdot \text{RPV01}\right].$$

The **par spread** is the contract spread that makes a new trade worth zero:

$$s_{\text{par}} = \frac{\text{Prot}}{\text{RPV01}}.$$

Substituting gives a very useful identity:

$$\text{MTM} = N\,(s_{\text{par}} - s_c)\cdot\text{RPV01}.$$

The value of an existing CDS is the spread difference times the risky annuity. RPV01 is to a CDS what duration is to a bond.

---

## 5. Bootstrapping the Hazard Curve from Par Spreads

The inputs are a recovery rate, the discount curve, and par spreads for the standard tenors. Our example uses an investment-grade name:

| Tenor | 1Y | 2Y | 3Y | 5Y | 7Y | 10Y |
|---|---|---|---|---|---|---|
| Par spread (bp) | 45 | 60 | 75 | 100 | 115 | 125 |

with $R = 40\%$.

**The algorithm** is the credit analogue of stripping a yield curve:

1. Find $\lambda_1$ on $(0, 1\text{Y}]$ such that the 1Y CDS has $\text{Prot} - s_1 \cdot \text{RPV01} = 0$.
2. Holding $\lambda_1$ fixed, find $\lambda_2$ on $(1\text{Y}, 2\text{Y}]$ so that the 2Y CDS prices at par.
3. Continue to the last tenor.

Each step is a one-dimensional root search; the notebook uses Brent's method. The function whose root we want is the value of the $k$-th CDS to the protection buyer, as a function of the one unknown hazard:

$$g(\lambda_k) = \text{Prot}_k(\lambda_k) - s_k \cdot \text{RPV01}_k(\lambda_k).$$

**Why $g$ increases with $\lambda_k$.** Raising $\lambda_k$ only changes the curve after $T_{k-1}$, and it moves both legs in the buyer's favour:

- **The protection leg rises.** By the closed form in §4, the new bucket contributes $\frac{\lambda_k}{\lambda_k+f}\,P(T_{k-1})\,Q(T_{k-1})\big(1 - e^{-(\lambda_k+f)h}\big)$ for each piece of length $h$, and both factors increase with $\lambda_k$. A higher hazard means more chance of a payout.
- **The premium leg falls.** Every $Q(t_i)$ after $T_{k-1}$ falls, so the coupon terms in RPV01 fall. The accrued-on-default term rises, but it is only half a period's premium. For each period the coupon and accrued terms together are $\frac{\Delta_i}{2}P(t_i)\big[Q(t_{i-1}) + Q(t_i)\big]$, which still falls. Premiums stop sooner when default comes sooner.

So $g$ is continuous and strictly increasing, and it has at most one root: the bootstrapped hazard is **unique**. For very large $\lambda_k$ the name is almost certain to default just after $T_{k-1}$, the protection leg dominates and $g$ is positive. A root therefore exists exactly when $g(0) < 0$, and Brent's method can search the bracket $[0, \lambda_{\max}]$ safely. If not, the quotes would need a negative hazard rate, meaning survival probability that increases with time, which is an arbitrage. The code raises an error rather than return such a curve.

**What $g(0) < 0$ means.** Appendix B shows that the condition is a floor on each spread, set by the one before it:

$$s_k \;>\; s_{k-1}\cdot\frac{\text{RPV01}_{k-1}}{\text{RPV01}_k(\lambda_k = 0)}.$$

The ratio is below one, so a spread curve can fall, but not by more than this. Problems appear only for steeply inverted curves.

| Tenor | Par spread (bp) | $s/(1-R)$ | Forward hazard $\lambda_k$ | Survival $Q(T_k)$ | Cumulative PD |
|---|---|---|---|---|---|
| 1Y | 45 | 0.750% | 0.748% | 0.9926 | 0.74% |
| 2Y | 60 | 1.000% | 1.255% | 0.9802 | 1.98% |
| 3Y | 75 | 1.250% | 1.777% | 0.9629 | 3.71% |
| 5Y | 100 | 1.667% | 2.366% | 0.9184 | 8.16% |
| 7Y | 115 | 1.917% | 2.668% | 0.8707 | 12.93% |
| 10Y | 125 | 2.083% | 2.600% | 0.8054 | 19.46% |

*The bootstrapped credit curve.*

![Survival, default probability and hazard curve](figures/fig2_fig3_curves.png)

*Figure 3 (left): survival and cumulative default probability. Figure 4 (right): bootstrapped forward hazards against the credit-triangle values $s_k/(1-R)$.*

Two observations:

- **Forward vs average.** The credit-triangle values $s_k/(1-R)$ behave like *average* hazard rates out to $T_k$. The bootstrapped $\lambda_k$ are *forward* hazards for each bucket. With an upward-sloping spread curve the forwards sit above the averages, just as forward rates sit above zero rates on a rising yield curve.
- **Curve shape carries information.** The 10Y bucket hazard (2.60%) is slightly *below* the 7Y bucket (2.67%), even though the 10Y spread is higher. The spread curve flattens, rising only 10bp from 7Y to 10Y, so the marginal default intensity beyond seven years is a little lower. This is invisible in the spreads but obvious in the hazards. A steeply *inverted* curve, typical of distressed names, can push a forward hazard towards zero, and that is where the arbitrage check matters.

The market-implied probability that this name defaults within ten years is about **19.5%**. That is a risk-neutral probability, which includes compensation for bearing default and liquidity risk, so it is typically well above historical default rates for the same rating.

---

## 6. Pricing a CDS off the Curve

### A seasoned trade

Suppose we bought 10mm of 5-year protection at **150bp** when the name looked riskier. Today the 5Y par spread is 100bp. The curve gives:

| Quantity | Value |
|---|---|
| RPV01 | 4.486 years |
| Protection leg PV | 448,602 |
| Premium leg PV at 150bp | 672,904 |
| Par spread | 100.00bp |
| **MTM to the buyer** | **−224,301** |

### RPV01 

The trade has 20 quarterly periods ($\Delta_i = 0.25$). Each contributes a coupon term $\Delta_i P(t_i) Q(t_i)$ and an accrued-on-default term $\frac{\Delta_i}{2} P(t_i)\,[Q(t_{i-1}) - Q(t_i)]$. A selection of rows as examples:

| $t_i$ | Hazard | $P(t_i)$ | $Q(t_i)$ | Default prob. in period | Coupon term | AoD term |
|---|---|---|---|---|---|---|
| 0.25 | 0.748% | 0.993769 | 0.998133 | 0.001867 | 0.247978 | 0.000232 |
| 1.00 | 0.748% | 0.974335 | 0.992552 | 0.001857 | 0.241770 | 0.000226 |
| 1.25 | 1.255% | 0.967297 | 0.989443 | 0.003110 | 0.239271 | 0.000376 |
| 2.25 | 1.777% | 0.938943 | 0.975828 | 0.004344 | 0.229062 | 0.000510 |
| 3.25 | 2.366% | 0.908918 | 0.957234 | 0.005678 | 0.217512 | 0.000645 |
| 5.00 | 2.366% | 0.856415 | 0.918414 | 0.005448 | 0.196636 | 0.000583 |
| **All 20** | | | | **0.081586** | **4.476716** | **0.009309** |

*The full table is in notebook Step 8.*

To see how one row is built, take the first period. The 0.5Y zero rate of 2.5% and log-linear interpolation give $P(0.25) = e^{-0.00625} = 0.993769$. The 1Y bucket hazard gives $Q(0.25) = e^{-0.007476 \times 0.25} = 0.998133$. The coupon term is then $0.25 \times 0.993769 \times 0.998133 = 0.247978$. Later rows chain the survival probabilities across buckets. For example, $Q(1.25) = Q(1) \times e^{-0.012552 \times 0.25} = 0.989443$.

Summing all the coupon terms and the AoD terms gives $\text{RPV01} = 4.476716 + 0.009309 = 4.486$. 

### Breaking down the two legs

**Premium leg.** This is the RPV01 scaled by notional and contract spread, $N \cdot s_c \cdot \text{RPV01} = 10\text{mm} \times 0.015 \times 4.486025 = 672,904$. Each row of the table above contributes its RPV01 term times 150,000. The 20 coupon terms give 671,507 and accrued on default adds 1,396. Even the first quarter's coupon is worth 37,197 rather than its face amount of 37,500, because it is both discounted and paid only if the name survives.

**Protection leg.** The integral $N(1-R)\int_0^5 P\lambda Q\,dt$ is split wherever either curve has a knot: 0.5, 1, 2, 3 and 5Y. On each piece $\lambda$ and the forward rate $f$ are constant, so the closed form from §4 applies:

| Piece | $\lambda$ | $f$ | $P(t_a)$ | $Q(t_a)$ | Default prob. | $\frac{\lambda}{\lambda+f}$ | $1-e^{-(\lambda+f)h}$ | Integral | × $(1-R)N$ |
|---|---|---|---|---|---|---|---|---|---|
| 0–0.5 | 0.748% | 2.50% | 1.000000 | 1.000000 | 0.003731 | 0.230193 | 0.016107 | 0.003708 | 22,246 |
| 0.5–1 | 0.748% | 2.70% | 0.987578 | 0.996269 | 0.003717 | 0.216839 | 0.017090 | 0.003646 | 21,877 |
| 1–2 | 1.255% | 2.90% | 0.974335 | 0.992552 | 0.012380 | 0.302071 | 0.040700 | 0.011890 | 71,337 |
| 2–3 | 1.777% | 3.20% | 0.946485 | 0.980172 | 0.017260 | 0.356988 | 0.048548 | 0.016078 | 96,470 |
| 3–5 | 2.366% | 3.40% | 0.916677 | 0.962912 | 0.044499 | 0.410308 | 0.108914 | 0.039445 | 236,673 |
| **Total** | | | | | **0.081586** | | | **0.074767** | **448,602** |

*The quarterly version, lined up with the premium periods, is in notebook Step 8.*

Take the first piece as an example. With $\lambda + f = 3.2476\%$ over half a year, $1 - e^{-0.016238} = 0.016107$, so the integral is $0.230193 \times 1 \times 1 \times 0.016107 = 0.003708$. Multiplying by $(1-R)N = 6\text{mm}$ gives 22,246.

**Putting them together.** The MTM is $448{,}602 - 672{,}904 = -224{,}301$. Because the 5Y par spread is exactly 100bp, the protection leg also equals $0.01 \times 4.486025 \times 10\text{mm}$: the premium leg the market charges today. That equality is what "par" means.

The check $N\,(s_{par} - s_c)\,\text{RPV01} = 10\text{mm} \times (-50\text{bp}) \times 4.486 = -224{,}301$ matches exactly. The buyer is paying 50bp a year above the market for protection that will last, in risk-adjusted present value terms, about 4.5 years. To **unwind**, the buyer pays the seller 224k. The alternative is to sell 5-year protection at 100bp, which leaves a locked-in 50bp a year paid on a risky annuity. The two are economically identical.

### A maturity nobody quotes

A 4.5-year CDS has no quote. Linearly interpolating the 3Y and 5Y spreads gives **93.75bp**. Pricing it off the hazard curve gives **95.87bp**, more than 2bp higher. The curve answer is the right one. A par spread is a weighted average of the hazard rates up to maturity. Between 3Y and 5Y the forward hazard is a constant 2.37%, well above the 3Y average, so the average rises quickly at first and then levels off. That makes the spread a *concave* function of maturity within the bucket, and a straight line underestimates it. In general, interpolate in the model's primitives (hazards), not in its outputs (spreads).

---

## 7. Risk Measures

Risk is measured the way a trading desk would: bump the **market quotes**, re-bootstrap the curve, and reprice. For the seasoned 10mm 5Y trade at 150bp:

| Measure | Definition | Value |
|---|---|---|
| CS01 (parallel) | all spreads +1bp | **+4,574** |
| … approximation | $N \cdot \text{RPV01} \cdot 1\text{bp}$ | 4,486 |
| … sum of bucketed CS01 | one tenor at a time | 4,575 |
| IR01 | zero rates +1bp | +57 |
| Recovery +1% | this (off-market) trade | +123 |
| Recovery +1% | a par (100bp) trade | 0 |
| Jump-to-default | $(1-R)N - \text{MTM}$ | +6,224,301 |

**CS01 and RPV01.** The rule of thumb $\text{CS01} \approx N\cdot\text{RPV01}\cdot1\text{bp}$ comes from differentiating $\text{MTM} = N(s_{par}-s_c)\,\text{RPV01}$ while holding RPV01 fixed. The exact derivative has an extra term, $N(s_{par}-s_c)\,\partial\text{RPV01}/\partial s$. Wider spreads mean more default risk and a smaller RPV01. Because this trade is 50bp out of the money ($s_{par} < s_c$), the extra term is *positive* and the true CS01 is about 2% larger than the approximation. For a trade near par the approximation is exact to first order. For deeply off-market trades, or for distressed names where RPV01 changes quickly, it breaks down. The bump-and-rebootstrap number is the more reliable one.

**Parallel CS01 vs bucketed CS01 in practice.** The parallel CS01 answers "what if the whole curve moves?". The bucketed CS01 answers "where on the curve is my risk?", and its buckets add up to the parallel number to first order. 

![Bucketed CS01](figures/fig4_bucketed_cs01.png)

*Figure 5. Bucketed CS01: the MTM change when each par spread is bumped by 1bp on its own.*

Almost all the risk sits in the 5Y bucket, as expected. Two details explain the rest. The 7Y and 10Y buckets are **exactly zero**, because the bootstrap is sequential: later quotes only change hazards *after* 5Y, which a 5Y trade never sees. The small positive numbers at 1Y–3Y come from redistributing default probability *within* the first five years. Bumping the 3Y spread with the 5Y spread held fixed moves default probability earlier, which slightly reduces the RPV01 on which the buyer is overpaying. The distinction matters in two ways:

| Bucket | Seasoned trade | 5Y hedge | Hedged net | 5Y/10Y curve trade |
|---|---|---|---|---|
| 1Y–3Y | 53 | 0 | 53 | 0 |
| 5Y | 4,522 | −4,522 | 0 | +4,485 |
| 7Y | 0 | 0 | 0 | 0 |
| 10Y | 0 | 0 | 0 | −4,487 |
| **Sum** | **4,575** | **−4,522** | **53** | **−1** |

- **Hedging.** A par CDS carries all its bucketed CS01 in its own tenor, because bumping any other quote leaves its par spread, and so its zero MTM, unchanged. Each bucket can therefore be hedged with the CDS of that tenor. Selling **10.08mm** of 5Y protection at par cancels the seasoned trade's 5Y bucket: $\text{hedge notional} = 10\text{mm} \times 4{,}522 / 4{,}485$, the ratio of the trade's 5Y CS01 to that of 10mm of the par 5Y CDS. The off-market trade needs slightly more than 10mm because of the extra $(s_{par} - s_c)\,\partial\text{RPV01}/\partial s$ term. That leaves 53 in the 1Y–3Y buckets, which only short-dated CDS could hedge.
- **Hidden curve risk.** Buy 10mm of 5Y protection and sell **5.73mm** of 10Y protection, sized so the parallel CS01s cancel. The parallel CS01 is exactly zero, so the book looks flat. The buckets show a long-5Y, short-10Y position of about ±4,486 per bp, which gains if the curve flattens and loses if it steepens. This is why the risk desk sets limits on both parallel and bucketed CS01.

**IR01** is small and positive. The MTM is negative, so discounting it more heavily makes it less negative. CDS have little rate risk compared with bonds, because no principal is exchanged.

**Recovery.** If spreads are held fixed, assuming a higher recovery forces higher hazard rates ($\lambda \approx s/(1-R)$). For a par trade the two effects cancel exactly, so recovery barely matters when marking near-par positions. For off-market trades it does not cancel: higher hazards shrink the RPV01 on which the spread difference is paid. Because the quotes are unchanged, $s_{par} - s_c$ stays at −50bp and the whole MTM change comes through RPV01. The +123 therefore implies $\Delta\text{RPV01} = 122.57 / (10\text{mm} \times -0.005) = -0.00245$. With more frequent (but cheaper) defaults, the buyer's 50bp overpayment is expected to stop slightly sooner, so the position is slightly less negative. Recovery risk becomes material in distressed names and in positions with large upfronts.

**Jump-to-default** is by far the largest number. If the name defaults tomorrow the buyer receives $(1-R)N = 6\text{mm}$ and loses a position marked at −224k. Spread sensitivities describe the risk of spreads moving; JTD describes the risk of the event the contract exists for.

---

## 8. Market Conventions (ISDA-Style)

Everything so far used year fractions and exact 1-, 2-, … 5-year maturities. Real CDS trade on standardised terms set by the 2009 Big Bang and Small Bang protocols after the financial crisis and implemented in the **ISDA CDS Standard Model**. The notebook (Step 10) adds the main ones.

**Dates.**

- Maturities fall on **IMM dates**, 20 Jun or 20 Dec. Since 2015, on-the-run contracts **roll semi-annually** on 20 Mar and 20 Sep. 
- Premium accrues **ACT/360** in quarterly periods from the previous IMM date, adjusted to the following business day. The final period runs to the unadjusted maturity date and includes it.
- Protection starts on the **step-in date** $T+1$, and cash settles on $T+3$ business days.

**Full first coupon and accrued.** Every contract pays a full first coupon on the next IMM date, however recently it was traded. The seller compensates by **rebating the accrued premium** at settlement: here 67 days from 21 Sep 2026, or 18,611 on 10mm at 100bp.

**Standard coupon plus upfront.** The running coupon $c$ is fixed (100bp for most investment-grade names, 500bp for high yield). Value is exchanged upfront:

$$\text{Upfront}_{\text{clean}} = N\,\big[\text{Prot} - c\cdot\text{RPV01}_{\text{clean}}\big] = N\,(s_{par} - c)\cdot\text{RPV01}_{\text{clean}},$$

where $\text{RPV01}_{\text{clean}}$ is the full-coupon annuity less the accrued fraction. Bootstrapping our quotes as IMM-dated contracts gives:

| Tenor | Maturity | Par spread | Hazard | Upfront (points) | Clean upfront | Accrued rebate | Cash settlement |
|---|---|---|---|---|---|---|---|
| 1Y | 20 Dec 2027 | 45 | 0.760% | −0.582 | −58,207 | 18,611 | −76,818 |
| 3Y | 20 Dec 2029 | 75 | 1.821% | −0.732 | −73,159 | 18,611 | −91,770 |
| 5Y | 20 Dec 2031 | 100 | 2.416% | 0.000 | 0 | 18,611 | −18,611 |
| 10Y | 20 Dec 2036 | 125 | 2.643% | +1.993 | +199,322 | 18,611 | +180,711 |

*Positive amounts are paid by the protection buyer, per 10mm as of 26 Nov 2026.*

When the spread is below the coupon, the buyer overpays through the coupon and is compensated with a negative upfront. When it is above, the buyer pays upfront.

**Quoted spread versus par spread.** Dealers often quote a standard-coupon CDS as a single **quoted spread**. It is converted to an upfront by fitting a *flat* hazard curve to it and pricing the contract at the coupon. This is a quoting convention, distinct from the par spread implied by the full curve.

**How much do conventions matter?** Pricing the standard 5Y and 10Y contracts three ways:

| | 5Y Simplified | 5Y ISDA curve | 5Y Quoted spread | 10Y Simplified | 10Y ISDA curve | 10Y Quoted spread |
|---|---|---|---|---|---|---|
| Par spread (bp) | 100.72 | 100.00 | 100.00 | 125.17 | 125.00 | 125.00 |
| RPV01 | 4.540 | 4.601 | 4.564 | 7.869 | 7.970 | 7.870 |
| Upfront (points) | 0.033 | 0.000 | 0.000 | 1.981 | 1.993 | 1.968 |
| Upfront on 10mm | 3,256 | 0 | 0 | 198,049 | 199,322 | 196,809 |

*"Simplified" uses the §5 curve, which treats the quotes as exact-year tenors.*

- **Maturity dates matter at the basis-point level.** Treating the quotes as exact 5-year tenors misprices the actual 20 Dec 2031 contract by 0.7bp of spread, about 3k on 10mm. That is irrelevant for intuition but not for a P&L report.
- **Day count shows up in the annuity.** ISDA RPV01s are about 1.3% larger, mostly because ACT/360 pays 365/360 of the premium each calendar year. The bootstrap compensates with slightly higher hazards (2.42% against 2.37% in the 5Y bucket), so the quotes still reprice. The credit triangle predicts most of this: with ACT/360 accrual it becomes $s \cdot \frac{365}{360} \approx \lambda(1-R)$, which scales the hazards by 1.0139, taking the 5Y bucket from 2.366% to 2.399%. The remaining gap comes from the bucket edges moving to the IMM maturity dates. One practical consequence is that spreads quoted on different day counts are not directly comparable. 100bp on a CDS is about 101.4bp on an ACT/365 basis, so comparing CDS with bond spreads (the CDS–bond basis) needs a day-count adjustment first.
- **The same price can carry different risk.** At 5Y the quoted-spread convention and the full curve agree on the upfront (zero) but not on RPV01 (4.56 against 4.60). The flat curve puts more default probability into the early years. At 10Y the two upfronts differ by 0.025 points, and the gap grows with the slope of the curve. Hence the market practice of quoting with the flat convention and valuing and hedging with the full curve.

---

## 9. Limitations and Extensions

The framework here is the market standard, but it rests on simplifying assumptions:

- **Recovery is a fixed input.** In reality it is uncertain, varies by seniority and sector, and tends to fall when defaults cluster. The 40% convention is a market agreement, not an estimate.
- **Rates and default are independent.** This is reasonable for most corporates, but less so for sovereigns, banks, or wrong-way-risk situations when rates and default become correlated.
- **No counterparty risk.** The protection seller can also default, a lesson from 2008. Uncleared trades carry CVA and DVA adjustments, so their value is $V_{\text{risk-free}} - \text{CVA} + \text{DVA}$. **CVA** (credit valuation adjustment) is the expected loss if the *counterparty* defaults while the trade is worth something to you: its loss rate $(1-R_C)$ times your expected positive exposure, weighted by its default probabilities (typically bootstrapped from its own CDS curve, as in §5). **DVA** (debit valuation adjustment) is the mirror image for your own default. For a protection buyer, the exposure to the seller jumps to roughly $(1-R)N$ if the reference entity defaults. If the seller's default is correlated with the reference entity's (wrong-way risk), that exposure peaks just when the seller is least able to pay. Most index and many single-name CDS are now centrally cleared, and margining there reduces these adjustments to little more than this jump ("gap") risk, the sudden jump in value at a reference default, before margin can be called.
- **Deterministic intensities.** Pricing *options* on CDS, or computing CVA, requires stochastic intensity models (e.g. CIR-type intensities) because spread volatility then matters.
- **CDS–bond basis.** CDS spreads and bond spreads on the same name differ, because of funding costs, the cheapest-to-deliver option, liquidity and technical demand. The curve here is CDS-implied and says nothing about bonds without further work.
- **Index CDS** (CDX, iTraxx) use the same machinery with a single flat curve for the index, plus adjustments for the basis against their constituents.

---

## 10. Conclusion

- A credit curve **translates** market spreads into survival probabilities. A piecewise-constant hazard curve does this exactly, uniquely and with a built-in arbitrage check.
- Two formulas do all the pricing: the **risky annuity** (RPV01) and the **protection leg**. Their ratio is the par spread, and $N(s_{par} - s_c)\,\text{RPV01}$ is the value of any existing trade.
- **Interpolate in hazards, not spreads.** The curve is the model-consistent way to price maturities and dates the market does not quote.
- **Risk comes from re-bootstrapping.** CS01 is close to, but not equal to, RPV01 × 1bp. Bucketed risk sits at and before the trade's maturity, and jump-to-default dwarfs everything else.
- **Conventions change the numbers, not the method.** IMM dates, ACT/360, the full first coupon and the standard-coupon upfront move prices by basis points (enough to matter for P&L and hedging), but the same bootstrap and leg pricers handle them unchanged.

---

## Appendix A. Closed-Form Leg Integrals under Piecewise-Constant $\lambda$ and $r$

Both legs are integrals over the default time. This appendix derives closed forms for them, step by step, under the article's two curve assumptions: piecewise-constant hazard rates and piecewise-constant forward rates.

### A.1 Splitting the integral into pieces

Collect every knot of the hazard curve (1, 2, 3, 5Y, …) and every knot of the discount curve (0.5, 1, 2, 3, 5Y, …), and sort them. Between two consecutive knots $t_a < t_b$, with $h = t_b - t_a$, **both** the hazard rate $\lambda$ and the forward rate $f$ are constant. For the 5Y trade in §6 the pieces are $[0, 0.5]$, $[0.5, 1]$, $[1, 2]$, $[2, 3]$ and $[3, 5]$.

Any integral over $[0, T]$ is the sum of the integrals over these pieces, so it is enough to solve one piece.

### A.2 Discount factor and survival within a piece

By definition of the forward rate and the hazard rate,

$$\frac{dP}{dt} = -f\,P(t), \qquad \frac{dQ}{dt} = -\lambda\,Q(t).$$

With $f$ and $\lambda$ constant on the piece, each is a simple exponential decay from its value at the start of the piece:

$$P(t) = P(t_a)\,e^{-f(t - t_a)}, \qquad Q(t) = Q(t_a)\,e^{-\lambda(t - t_a)}.$$

Multiplying them and writing $k = \lambda + f$ and $u = t - t_a$ (time since the start of the piece):

$$P(t)\,Q(t) = P(t_a)\,Q(t_a)\,e^{-k u}, \qquad 0 \le u \le h.$$

$P(t_a)$ and $Q(t_a)$ are known numbers: they are where the previous piece ended. In the notebook, $f$ and $\lambda$ are read off the curves as $f = \ln\!\big(P(t_a)/P(t_b)\big)/h$ and $\lambda = \ln\!\big(Q(t_a)/Q(t_b)\big)/h$.

### A.3 Protection leg on one piece

The protection leg pays $(1-R)$ at default, and the default density is $\lambda\,Q(t)$. On one piece:

$$\int_{t_a}^{t_b} P(t)\,\lambda\,Q(t)\,dt
\;=\; \lambda\,P(t_a)\,Q(t_a) \int_0^h e^{-k u}\,du
\;=\; \lambda\,P(t_a)\,Q(t_a) \left[-\frac{e^{-k u}}{k}\right]_0^h
\;=\; \frac{\lambda}{k}\,P(t_a)\,Q(t_a)\left(1 - e^{-k h}\right).$$

The factors have a natural reading:
- $P(t_a)\,Q(t_a)$: discounted probability of reaching the start of the piece.
- $1 - e^{-kh}$: how much of that "discounted survival" is used up during the piece.
- $\lambda / (\lambda + f)$: the share of that decay due to default rather than discounting. Only the default part triggers a payment.

The full protection leg is $(1-R)$ times the sum over all pieces.

**Worked example (first piece of the §6 table).** On $[0, 0.5]$: $\lambda = 0.7476\%$, $f = 2.50\%$, so $k = 3.2476\%$ and $kh = 0.016238$. Then $\lambda/k = 0.230193$, $1 - e^{-0.016238} = 0.016107$, and the integral is $0.230193 \times 1 \times 1 \times 0.016107 = 0.003708$. Multiplying by $(1-R)N = 6\text{mm}$ gives 22,246.

### A.4 The small-$k$ limit

If $k = \lambda + f$ is tiny (very low rates and hazards), $\frac{1 - e^{-kh}}{k}$ is "0/0" numerically. Expanding $e^{-x} = 1 - x + \frac{x^2}{2} - \dots$ with $x = kh$:

$$1 - e^{-kh} = kh - \frac{(kh)^2}{2} + O\big((kh)^3\big)
\quad\Longrightarrow\quad
\frac{1 - e^{-kh}}{k} = h\left(1 - \frac{kh}{2} + O\big((kh)^2\big)\right).$$

As $k \to 0$ the piece contributes $\lambda\,P(t_a)\,Q(t_a)\,h$: default rate × time × discounted survival, as expected. The notebook computes $\lambda h \cdot P(t_a) Q(t_a) \cdot \frac{1 - e^{-kh}}{kh}$ and switches to $1 - \frac{kh}{2}$ when $|kh| < 10^{-10}$.

### A.5 Accrued on default: setting up the integral

Take a premium period from $s$ to $e$ with accrual fraction $\Delta_i$. If default happens at $u \in (s, e]$, the buyer owes the fraction of the coupon accrued so far:

$$\text{accrued at } u = \Delta_i \cdot \frac{u - s}{e - s}.$$

Weighting by the default density and discounting to the default time, the PV per unit spread is

$$\text{AoD}_i = \frac{\Delta_i}{e - s} \int_s^e (u - s)\,P(u)\,\lambda(u)\,Q(u)\,du.$$

The only new ingredient compared with the protection leg is the factor $(u - s)$, the time elapsed in the period. Split this integral at any curve knots inside $(s, e)$, as in A.1.

### A.6 Accrued on default: one piece

On a piece $[t_a, t_b] \subseteq [s, e]$, write the elapsed time as the time before the piece plus the time into it: $u - s = (t_a - s) + v$, with $v = u - t_a$. Using A.2:

$$\int_{t_a}^{t_b} (u - s)\,P\,\lambda\,Q\,du
= \lambda\,P(t_a)\,Q(t_a)\left[(t_a - s)\int_0^h e^{-kv}\,dv \;+\; \int_0^h v\,e^{-kv}\,dv\right].$$

The first integral is the one from A.3, $(1 - e^{-kh})/k$. The second needs integration by parts, with $v$ differentiated and $e^{-kv}$ integrated:

$$\int_0^h v\,e^{-kv}\,dv
= \left[-\frac{v\,e^{-kv}}{k}\right]_0^h + \frac{1}{k}\int_0^h e^{-kv}\,dv
= -\frac{h\,e^{-kh}}{k} + \frac{1 - e^{-kh}}{k^2}
= \frac{1 - e^{-kh}(1 + kh)}{k^2}.$$

Putting the two together:

$$\int_{t_a}^{t_b} (u - s)\,P\,\lambda\,Q\,du
= \lambda\,P(t_a)\,Q(t_a)\left[(t_a - s)\,\frac{1 - e^{-kh}}{k} + \frac{1 - e^{-kh}(1 + kh)}{k^2}\right].$$

When the piece starts at the beginning of the period ($t_a = s$), only the second term remains.

**Small-$k$ limit.** Expanding as in A.4, $1 - e^{-kh}(1 + kh) = \frac{(kh)^2}{2} - \frac{(kh)^3}{3} + \dots$, so the second term tends to $h^2/2$. That is the average elapsed time $h/2$ times the length $h$.

### A.7 From the exact form to the half-period approximation

Suppose a whole premium period is a single piece, so $t_a = s$, $h = e - s$, and $kh$ is small (about 0.008 for a quarter here). Then:
- From A.6, the integral is approximately $\lambda\,P(s)\,Q(s)\,\frac{h^2}{2}$.
- From A.4, the default probability in the period is $Q(s) - Q(e) \approx \lambda\,Q(s)\,h$.

So the integral is approximately $\frac{h}{2}\,P(s)\,\big[Q(s) - Q(e)\big]$, and multiplying by $\Delta_i / h$:

$$\text{AoD}_i \approx \frac{\Delta_i}{2}\,P\,\big[Q(t_{i-1}) - Q(t_i)\big].$$

This is the half-period approximation used in §4 and in the notebook, discounted at the payment date $t_i$ rather than at $s$. It is accurate to first order in $kh$. The ISDA Standard Model uses the exact form from A.6 instead.

## Appendix B. When Does the Bootstrap Have a Solution?

§5 showed that the bootstrap equation $g(\lambda_k) = \text{Prot}_k(\lambda_k) - s_k \cdot \text{RPV01}_k(\lambda_k)$ has a root exactly when $g(0) < 0$. This appendix discusses what this condition implies about what is required in terms of the shape of the spread curve.

Set $\lambda_k = 0$, so nobody defaults in the new bucket $(T_{k-1}, T_k]$. Then compare the $k$-th CDS with the $(k-1)$-th, which the previous step priced at par. The two contracts share their premium dates up to $T_{k-1}$.

*Same protection.* Split the $k$-th protection leg at $T_{k-1}$. Before $T_{k-1}$ the hazards $\lambda_1, \dots, \lambda_{k-1}$ are already fixed, so that part is exactly $\text{Prot}_{k-1}$. After $T_{k-1}$, survival stays flat at $Q(T_{k-1})$, so $-dQ = 0$ and that part is worth nothing. Hence $\text{Prot}_k(0) = \text{Prot}_{k-1}$. Because the $(k-1)$-th CDS prices at par, this equals $s_{k-1}\,\text{RPV01}_{k-1}$.

*More premium.* The $k$-th CDS has every premium period of the $(k-1)$-th, plus the periods in $(T_{k-1}, T_k]$. In those periods survival is certain, so each coupon is paid in full and there is no accrued-on-default term:

$$\text{RPV01}_k(0) = \text{RPV01}_{k-1} + Q(T_{k-1}) \sum_{t_i \in (T_{k-1}, T_k]} \Delta_i\,P(t_i) \;>\; \text{RPV01}_{k-1}.$$

The buyer keeps paying through $(T_{k-1}, T_k]$ with no extra protection.

Substituting both into $g(0) < 0$ gives $s_{k-1}\,\text{RPV01}_{k-1} - s_k\,\text{RPV01}_k(0) < 0$. Dividing by $\text{RPV01}_k(0) > 0$ turns this into a floor on the next spread:

$$s_k \;>\; s_{k-1}\cdot\frac{\text{RPV01}_{k-1}}{\text{RPV01}_k(\lambda_k = 0)}.$$

The ratio is below one, so the floor sits strictly below $s_{k-1}$.

A spread curve can fall, but not by more than this. If the $k$-th quote is below the floor, even zero default risk in the new bucket gives the buyer too much protection for the premium. Only a **negative** hazard rate, meaning survival probability that *increases* with time, could reprice it, and that is an arbitrage. The code raises an error rather than return such a curve. Problems appear only for steeply inverted curves.

## Appendix C. Glossary

| Term | Meaning |
|---|---|
| Reference entity | The company or sovereign whose default the CDS references |
| Credit event | Contractual trigger: bankruptcy, failure to pay, (sometimes) restructuring |
| Recovery rate $R$ | Fraction of par recovered on default; set by auction after a credit event |
| Hazard rate $\lambda(t)$ | Instantaneous conditional default rate (default intensity) |
| Survival probability $Q(t)$ | Probability of no default before $t$ |
| RPV01 / risky annuity | PV of paying 1 unit of spread a year until maturity or default |
| Par spread | Contract spread that gives a new CDS zero value: $\text{Prot}/\text{RPV01}$ |
| Quoted spread | Flat-curve spread used to communicate a standard-coupon upfront |
| Standard coupon | Fixed running premium (100bp / 500bp) of a post-2009 contract |
| Upfront | Cash exchanged at trade to compensate for coupon ≠ fair spread |
| CS01 | MTM change for a +1bp move in par spreads |
| IR01 | MTM change for a +1bp move in interest rates |
| Jump-to-default (JTD) | MTM change if the reference entity defaults immediately |
| IMM date | 20 Mar / Jun / Sep / Dec; CDS payment and maturity dates |
| Step-in date | $T+1$: the date protection starts |

## Appendix D. References

1. D. O'Kane, *Modelling Single-name and Multi-name Credit Derivatives*, Wiley, 2008.
2. D. O'Kane and S. Turnbull, "Valuation of Credit Default Swaps", Lehman Brothers Fixed Income Quantitative Credit Research, 2003.
3. J. Hull and A. White, "Valuing Credit Default Swaps I: No Counterparty Default Risk", *Journal of Derivatives*, 8(1), 2000.
4. ISDA, *CDS Standard Model* documentation and source code (cdsmodel.com).
5. Markit, *The CDS Big Bang: Understanding the Changes to the Global CDS Contract and North American Conventions*, 2009.
6. QuantLib, `CreditDefaultSwap`, `IsdaCdsEngine` and `PiecewiseFlatHazardRate` documentation (quantlib.org).
