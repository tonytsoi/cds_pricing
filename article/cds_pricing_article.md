# Pricing a Credit Default Swap from a Credit Curve
### From Par Spreads to Hazard Rates and Back

*Companion notebook: [`notebooks/cds_pricing_walkthrough.ipynb`](../notebooks/cds_pricing_walkthrough.ipynb). Every number, table and figure in this article comes from it, and each notebook step names the section it illustrates.*

---

## 0. TL;DR

The CDS market quotes prices as **spreads** at a handful of standard maturities. A spread is not a default probability, and it does not directly tell you what an existing contract is worth. To get from quotes to values, we build a **credit curve**: a term structure of default intensities (hazard rates) that, combined with discount factors, reprices every quoted CDS exactly.

Once that curve exists, everything else follows from two formulas, one for each leg of the swap. They let us value a seasoned trade, price a maturity nobody quotes, measure spread, rate and recovery risk, and convert between the "par spread" and "standard coupon plus upfront" ways of quoting. This article builds the whole chain step by step on an illustrative curve. A 10mm, 5-year protection position bought at 150bp is worth **−224k** when the market is at 100bp, carries **4.6k of CS01**, and agrees with QuantLib's ISDA engine to within **0.0003 points** of upfront.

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

Since the 2009 "Big Bang" and "Small Bang" protocols, contracts are heavily standardised. Maturities fall on fixed quarterly dates, and the running premium is a **fixed coupon**, typically 100bp or 500bp. The difference between that coupon and the fair spread is paid as an **upfront**. We first build the pricing machinery in a stripped-down setting, then add these conventions in §8.

---

## 3. From Spreads to a Credit Curve: the Hazard Rate Model

### Default as the first jump of a Poisson process

We model default time $\tau$ through its **hazard rate**, or default intensity, $\lambda(t)$: the probability of defaulting in the next instant, given survival so far,

$$\Pr\left(\tau \in [t, t+dt) \mid \tau > t\right) = \lambda(t)\,dt.$$

To turn this into a **survival probability** $Q(t) = \Pr(\tau > t)$, with $Q(0) = 1$, write the conditional probability as a ratio of survival probabilities, divide by $dt$, and solve the resulting ordinary differential equation:

$$\lambda(t)\,dt = \frac{Q(t) - Q(t+dt)}{Q(t)} \;\Longrightarrow\; \frac{dQ}{dt} = -\lambda(t)\,Q(t) \;\Longrightarrow\; Q(t) = \exp\!\left(-\int_0^t \lambda(u)\,du\right).$$

The middle step also gives the default density, $-dQ/dt = \lambda(t)\,Q(t)$: survive to $t$, then default at rate $\lambda(t)$. The derivation only uses the definition of $\lambda$, so it holds for any default time with a density. Describing default as the first jump of a Poisson process with intensity $\lambda(t)$ gives the same result, since $\Pr(\text{no jump by } t) = e^{-\int_0^t \lambda}$. The real modelling assumption is that $\lambda(t)$ is *deterministic*. If the intensity were random, $Q(t)$ would be $\mathbb{E}\big[e^{-\int_0^t \lambda}\big]$ instead.

This is the **reduced-form** approach. It does not explain *why* firms default, as structural (Merton-type) models try to, but it fits market prices exactly and is the industry standard for CDS.

If you know interest-rate curves, this should look familiar. $\lambda(t)$ plays the role of an instantaneous forward rate, and $Q(t)$ is a "credit discount factor". A defaultable payment of 1 at $t$, with zero recovery, is worth $P(t)\,Q(t)$, provided that interest rates and default are **independent**. We assume that independence throughout.

### The credit triangle

Suppose $\lambda$ is constant and the premium is paid continuously. Over the next instant the buyer pays $s\,dt$ and expects to receive $(1-R)\,\lambda\,dt$. Setting the two equal gives the **credit triangle**:

$$s = \lambda\,(1-R) \qquad\Longleftrightarrow\qquad \lambda = \frac{s}{1-R}.$$

A 5-year spread of 100bp with 40% recovery implies a default intensity of 1.67% a year, or about an **8% probability of default within five years**. The notebook checks this against the full pricer (Step 6). A flat 1.667% hazard prices a 5Y CDS at **100.39bp**. The 0.4bp gap comes from paying the premium quarterly in arrears instead of continuously. For back-of-the-envelope work the triangle is excellent.

### Piecewise-constant hazards

The market quotes several maturities, so one flat $\lambda$ cannot fit them all. The standard choice is a **piecewise-constant** hazard curve, with one value $\lambda_k$ per interval $(T_{k-1}, T_k]$ between quoted maturities:

$$Q(t) = \exp\!\Big(-\sum_{j<k} \lambda_j\,(T_j - T_{j-1}) - \lambda_k\,(t - T_{k-1})\Big), \qquad t \in (T_{k-1}, T_k].$$

It has exactly one parameter per quote, so the fit is exact and unique. Survival is available in closed form, and positivity is easy to check. It is the credit counterpart of "flat forwards" in rates, where the instantaneous forward rate is held constant between curve points (equivalently, discount factors are interpolated log-linearly), and it is what the ISDA Standard Model uses.

---

## 4. Valuing the Two Legs

Let $P(t)$ be the risk-free discount factor. Our illustrative zero curve runs from 2.5% to 3.5%, interpolated log-linearly in discount factors. We value each leg per unit notional.

### Premium leg: the risky annuity

The PV of paying 1 unit of spread a year, the **risky PV01** or **RPV01**, is

$$\text{RPV01} = \underbrace{\sum_{i=1}^{n} \Delta_i\, P(t_i)\, Q(t_i)}_{\text{premiums paid if alive at } t_i} \;+\; \underbrace{\sum_{i=1}^{n} \frac{\Delta_i}{2}\, P(t_i)\,\big[Q(t_{i-1}) - Q(t_i)\big]}_{\text{accrued premium on default}}.$$

The first term is a sum of survival-weighted, discounted coupons. The second approximates the premium accrued at default. It sums over mutually exclusive scenarios (default in period 1, 2, …, $n$), of which at most one can actually happen. If default falls in period $i$, which happens with probability $Q(t_{i-1}) - Q(t_i)$, then on average half the period's premium has accrued. The premium leg is worth $s \cdot \text{RPV01}$.

### Protection leg

The seller pays $(1-R)$ at the moment of default, so

$$\text{Prot} = (1-R)\int_0^T P(t)\,\lambda(t)\,Q(t)\,dt = (1-R)\int_0^T P(t)\,\big(-dQ(t)\big).$$

The intuitive way to compute it is to cut $[0,T]$ into small steps, find the default probability in each step and discount it. With piecewise-constant hazards and piecewise-constant forward rates, there is something better. On each interval where both the hazard $\lambda$ and the forward rate $f$ are constant, the integral has a **closed form** (Appendix A):

$$\int_{t_a}^{t_b} P\,\lambda\,Q\,dt = \frac{\lambda}{\lambda+f}\,P(t_a)\,Q(t_a)\left(1 - e^{-(\lambda+f)(t_b-t_a)}\right).$$

The notebook implements both versions. A daily grid matches the exact formula to about $10^{-8}$bp of spread, and even a quarterly grid is within $10^{-3}$bp.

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

Each step is a one-dimensional root search; the notebook uses Brent's method. The objective increases with $\lambda_k$, so a root exists exactly when the objective is negative at $\lambda_k = 0$. If not, the quotes would need a **negative** hazard rate, meaning survival probability that *increases* with time, which is an arbitrage. The code raises an error rather than return such a curve.

| Tenor | Par spread (bp) | $s/(1-R)$ | Forward hazard $\lambda_k$ | Survival $Q(T_k)$ | Cumulative PD | Repricing error (bp) |
|---|---|---|---|---|---|---|
| 1Y | 45 | 0.750% | 0.748% | 0.9926 | 0.74% | $-4\times10^{-13}$ |
| 2Y | 60 | 1.000% | 1.255% | 0.9802 | 1.98% | $5\times10^{-14}$ |
| 3Y | 75 | 1.250% | 1.777% | 0.9629 | 3.71% | $3\times10^{-13}$ |
| 5Y | 100 | 1.667% | 2.366% | 0.9184 | 8.16% | $7\times10^{-14}$ |
| 7Y | 115 | 1.917% | 2.668% | 0.8707 | 12.93% | $3\times10^{-14}$ |
| 10Y | 125 | 2.083% | 2.600% | 0.8054 | 19.46% | $-2\times10^{-13}$ |

*Table 1. The bootstrapped credit curve.*

![Survival, default probability and hazard curve](figures/fig2_fig3_curves.png)

*Figure 2 (left): survival and cumulative default probability. Figure 3 (right): bootstrapped forward hazards against the credit-triangle values $s_k/(1-R)$.*

Three observations:

- **Exact fit.** Every input reprices to machine precision. The curve is a lossless re-encoding of the quotes.
- **Forward vs average.** The credit-triangle values $s_k/(1-R)$ behave like *average* hazard rates out to $T_k$. The bootstrapped $\lambda_k$ are *forward* hazards for each bucket. With an upward-sloping spread curve the forwards sit above the averages, just as forward rates sit above zero rates on a rising yield curve.
- **Curve shape carries information.** The 10Y bucket hazard (2.60%) is slightly *below* the 7Y bucket (2.67%), even though the 10Y spread is higher. The spread curve flattens, rising only 10bp from 7Y to 10Y, so the marginal default intensity beyond seven years is a little lower. This is invisible in thThat is a *risk-neutral* probability, which includes compensation for bearing default and liquidity risk, so it is typically well above historical default rates for the same rating.e spreads but obvious in the hazards. A steeply *inverted* curve, typical of distressed names, can push a forward hazard towards zero, and that is where the arbitrage check matters.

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

The check $N\,(s_{par} - s_c)\,\text{RPV01} = 10\text{mm} \times (-50\text{bp}) \times 4.486 = -224{,}301$ matches exactly. The buyer is paying 50bp a year above the market for protection that will last, in risk-adjusted present value terms, about 4.5 years. To **unwind**, the buyer pays the seller 224k. The alternative is to sell 5-year protection at 100bp, which leaves a locked-in 50bp a year paid on a risky annuity. The two are economically identical.

### Where the RPV01 of 4.486 comes from

The trade has 20 quarterly periods ($\Delta_i = 0.25$). Each contributes a coupon term $\Delta_i P(t_i) Q(t_i)$ and an accrued-on-default term $\frac{\Delta_i}{2} P(t_i)\,[Q(t_{i-1}) - Q(t_i)]$. A selection of rows:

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

Summing gives $\text{RPV01} = 4.476716 + 0.009309 = 4.486$. Three checks:

- **Against the risk-free annuity.** $\sum \Delta_i P(t_i) = 4.634$, so default risk reduces the annuity by about 3.2%.
- **Accrued on default.** It adds only 0.2%.
- **Default probabilities.** The per-period probabilities step up as each new hazard bucket starts, and they sum to $1 - Q(5) = 8.16\%$, matching Table 1.

### Breaking down the two legs

**Premium leg (672,904).** This is the RPV01 scaled by notional and contract spread, $N \cdot s_c \cdot \text{RPV01} = 10\text{mm} \times 0.015 \times 4.486025$. Each row of the table above contributes its RPV01 term times 150,000. The 20 coupon terms give 671,507 and accrued on default adds 1,396. Even the first quarter's coupon is worth 37,197 rather than its face amount of 37,500, because it is both discounted and paid only if the name survives.

**Protection leg (448,602).** The integral $N(1-R)\int_0^5 P\lambda Q\,dt$ is split wherever either curve has a knot: 0.5, 1, 2, 3 and 5Y. On each piece $\lambda$ and the forward rate $f$ are constant, so the closed form from §4 applies:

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

A sanity check: undiscounted, the expected payout would be $6\text{mm} \times 8.1586\% = 489{,}518$. Discounting reduces it to 448,602, an average discount factor of 0.916. That corresponds to a typical default time of around three years, consistent with default risk being concentrated in the later, higher-hazard years.

**Putting them together.** The MTM is $448{,}602 - 672{,}904 = -224{,}301$. Because the 5Y par spread is exactly 100bp, the protection leg also equals $0.01 \times 4.486025 \times 10\text{mm}$: the premium leg the market charges today. That equality is what "par" means.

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

![Bucketed CS01](figures/fig4_bucketed_cs01.png)

*Figure 4. Bucketed CS01: the MTM change when each par spread is bumped by 1bp on its own.*

**CS01 and RPV01.** The rule of thumb $\text{CS01} \approx N\cdot\text{RPV01}\cdot1\text{bp}$ comes from differentiating $\text{MTM} = N(s_{par}-s_c)\,\text{RPV01}$ while holding RPV01 fixed. The exact derivative has an extra term, $N(s_{par}-s_c)\,\partial\text{RPV01}/\partial s$. Wider spreads mean more default risk and a smaller RPV01. Because this trade is 50bp out of the money ($s_{par} < s_c$), the extra term is *positive* and the true CS01 is about 2% larger than the approximation. For a trade near par the approximation is exact to first order. For deeply off-market trades, or for distressed names where RPV01 changes quickly, it breaks down. The bump-and-rebootstrap number is the reliable one.

**Bucketed CS01.** Almost all the risk sits in the 5Y bucket, as expected. Two details explain the rest. The 7Y and 10Y buckets are **exactly zero**, because the bootstrap is sequential: later quotes only change hazards *after* 5Y, which a 5Y trade never sees. The small positive numbers at 1Y–3Y come from redistributing default probability *within* the first five years. Bumping the 3Y spread with the 5Y spread held fixed moves default probability earlier, which slightly reduces the RPV01 on which the buyer is overpaying.

**IR01** is small and positive. The MTM is negative, so discounting it more heavily makes it less negative. CDS have little rate risk compared with bonds, because no principal is exchanged.

**Recovery.** If spreads are held fixed, assuming a higher recovery forces higher hazard rates ($\lambda \approx s/(1-R)$). For a par trade the two effects cancel exactly, so recovery barely matters when marking near-par positions. For off-market trades it does not cancel: higher hazards shrink the RPV01 on which the spread difference is paid. Recovery risk becomes material in distressed names and in positions with large upfronts.

**Jump-to-default** is by far the largest number. If the name defaults tomorrow the buyer receives $(1-R)N = 6\text{mm}$ and loses a position marked at −224k. Spread sensitivities describe the risk of spreads moving; JTD describes the risk of the event the contract exists for.

---

## 8. Market Conventions (ISDA-Style)

Everything so far used year fractions and exact 1-, 2-, … 5-year maturities. Real CDS trade on standardised terms set by the 2009 Big Bang and Small Bang protocols and implemented in the **ISDA CDS Standard Model**. The notebook (Step 10) adds the main ones.

**Dates.**

- Maturities fall on **IMM dates**, 20 Jun or 20 Dec. Since 2015, on-the-run contracts **roll semi-annually** on 20 Mar and 20 Sep. Our valuation date, 26 Nov 2026, is after the September roll, so the "5Y" contract matures on **20 Dec 2031** (about 5.07 years).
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

*Positive amounts are paid by the protection buyer, per 10mm.*

When the spread is below the coupon, the buyer overpays through the coupon and is compensated with a negative upfront. When it is above, the buyer pays upfront.

**Quoted spread versus par spread.** Dealers often quote a standard-coupon CDS as a single **quoted spread**. It is converted to an upfront by fitting a *flat* hazard curve to it and pricing the contract at the coupon. This is a quoting convention, distinct from the par spread implied by the full curve.

**How much do conventions matter?** Pricing the standard 5Y and 10Y contracts three ways:

| | 5Y Simplified | 5Y ISDA curve | 5Y Quoted spread | 10Y Simplified | 10Y ISDA curve | 10Y Quoted spread |
|---|---|---|---|---|---|---|
| Par spread (bp) | 100.72 | 100.00 | 100.00 | 125.17 | 125.00 | 125.00 |
| RPV01 | 4.540 | 4.601 | 4.564 | 7.869 | 7.970 | 7.870 |
| Upfront (points) | 0.033 | 0.000 | 0.000 | 1.981 | 1.993 | 1.968 |
| Upfront on 10mm | 3,256 | 0 | 0 | 198,049 | 199,322 | 196,809 |

*Table 2. "Simplified" uses the §5 curve, which treats the quotes as exact-year tenors.*

- **Maturity dates matter at the basis-point level.** Treating the quotes as exact 5-year tenors misprices the actual 20 Dec 2031 contract by 0.7bp of spread, about 3k on 10mm. That is irrelevant for intuition but not for a P&L report.
- **Day count shows up in the annuity.** ISDA RPV01s are about 1.3% larger, mostly because ACT/360 pays 365/360 of the premium each calendar year. The bootstrap compensates with slightly higher hazards (2.42% against 2.37% in the 5Y bucket), so the quotes still reprice.
- **The same price can carry different risk.** At 5Y the quoted-spread convention and the full curve agree on the upfront (zero) but not on RPV01 (4.56 against 4.60). The flat curve puts more default probability into the early years. At 10Y the two upfronts differ by 0.025 points, and the gap grows with the slope of the curve. Hence the market practice of quoting with the flat convention and valuing and hedging with the full curve.

**Validation.** As an independent check, the notebook rebuilds the curve with QuantLib's `PiecewiseFlatHazardRate` and prices with its `IsdaCdsEngine`. The bootstrapped hazards agree to within **0.2bp**, and the 10Y upfront is 1.9932 points against QuantLib's 1.9935. The most likely sources of the residual are two simplifications we made: a half-period approximation to accrued-on-default, which the ISDA model integrates exactly (Appendix A), and an undiscounted accrued rebate.

---

## 9. Limitations and Extensions

The framework here is the market standard, but it rests on simplifying assumptions:

- **Recovery is a fixed input.** In reality it is uncertain, varies by seniority and sector, and tends to fall when defaults cluster. The 40% convention is a market agreement, not an estimate.
- **Rates and default are independent.** This is reasonable for most corporates, but less so for sovereigns, banks, or wrong-way-risk situations.
- **No counterparty risk.** The protection seller can also default, a lesson from 2008. Uncleared trades carry CVA and DVA adjustments, and most index and many single-name CDS are now centrally cleared.
- **Deterministic intensities.** Pricing *options* on CDS, or computing CVA, requires stochastic intensity models (e.g. CIR-type intensities) because spread volatility then matters.
- **CDS–bond basis.** CDS spreads and bond spreads on the same name differ, because of funding costs, the cheapest-to-deliver option, liquidity and technical demand. The curve here is CDS-implied and says nothing about bonds without further work.
- **Index CDS** (CDX, iTraxx) use the same machinery with a single flat curve for the index, plus adjustments for the basis against their constituents.

---

## 10. Conclusion

- A credit curve **translates** market spreads into survival probabilities. A piecewise-constant hazard curve does this exactly, uniquely and with a built-in arbitrage check.
- Two formulas do all the pricing: the **risky annuity** (RPV01) and the **protection leg**. Their ratio is the par spread, and $N(s_{par} - s_c)\,\text{RPV01}$ is the value of any existing trade.
- **Interpolate in hazards, not spreads.** The curve is the model-consistent way to price maturities and dates the market does not quote.
- **Risk comes from re-bootstrapping.** CS01 is close to, but not equal to, RPV01 × 1bp. Bucketed risk sits at and before the trade's maturity, and jump-to-default dwarfs everything else.
- **Conventions are worth basis points, not concepts.** IMM dates, ACT/360, the full first coupon and the standard-coupon upfront change numbers at the level of a P&L report, but nothing about the method.

The companion notebook builds every piece from scratch in NumPy/SciPy (about 400 lines including the plots) and ends with exercises: an inverted curve, a high-yield name with a 500bp coupon, and the effect of recovery assumptions. Changing the inputs and re-running is the quickest way to build intuition.

---

## Appendix A. Closed-Form Leg Integrals under Piecewise-Constant $\lambda$ and $r$

Split $[0, T]$ at every knot of the hazard curve and of the discount curve. On each sub-interval $[t_a, t_b]$ of length $h = t_b - t_a$, the hazard $\lambda$ and the forward rate $f$ are constant, so

$$P(t)\,Q(t) = P(t_a)\,Q(t_a)\,e^{-(\lambda+f)(t-t_a)}.$$

**Protection leg.** With $k = \lambda + f$,

$$\int_{t_a}^{t_b} P(t)\,\lambda\,Q(t)\,dt = \lambda\,P(t_a)\,Q(t_a)\int_0^h e^{-ku}\,du = \frac{\lambda}{k}\,P(t_a)\,Q(t_a)\left(1 - e^{-kh}\right).$$

When $k \to 0$ (e.g. very low rates and hazards), use $\frac{1-e^{-kh}}{k} = h\left(1 - \frac{kh}{2} + O(k^2h^2)\right)$ to avoid dividing by zero. The notebook switches to this expansion when $|kh| < 10^{-10}$.

**Accrued on default (exact).** If default happens at time $u$ after the start of a premium period, the accrued premium is proportional to $u$. On a sub-interval starting $t_a$, the contribution is proportional to

$$\int_0^h u\,\lambda\,P(t_a)Q(t_a)\,e^{-ku}\,du = \lambda\,P(t_a)\,Q(t_a)\,\frac{1 - e^{-kh}(1 + kh)}{k^2},$$

with limit $\lambda P(t_a) Q(t_a)\, h^2/2$ as $k \to 0$. The ISDA Standard Model uses this exact form, while the article's half-period approximation replaces it with $\frac{\Delta_i}{2}[Q(t_{i-1}) - Q(t_i)]$, discounted at the payment date. This is one of the simplifications behind the ~0.2bp hazard differences against QuantLib in §8, and implementing the exact form is a natural extension of the notebook.

## Appendix B. Glossary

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

## Appendix C. References

1. D. O'Kane, *Modelling Single-name and Multi-name Credit Derivatives*, Wiley, 2008.
2. D. O'Kane and S. Turnbull, "Valuation of Credit Default Swaps", Lehman Brothers Fixed Income Quantitative Credit Research, 2003.
3. J. Hull and A. White, "Valuing Credit Default Swaps I: No Counterparty Default Risk", *Journal of Derivatives*, 8(1), 2000.
4. ISDA, *CDS Standard Model* documentation and source code (cdsmodel.com).
5. Markit, *The CDS Big Bang: Understanding the Changes to the Global CDS Contract and North American Conventions*, 2009.
6. QuantLib, `CreditDefaultSwap`, `IsdaCdsEngine` and `PiecewiseFlatHazardRate` documentation (quantlib.org).
