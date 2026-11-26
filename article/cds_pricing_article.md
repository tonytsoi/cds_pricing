# Pricing a Credit Default Swap from a Credit Curve
### From Par Spreads to Hazard Rates and Back

*Draft skeleton. Each section lists what it must cover, the key equations, and the figures/tables that come from the companion notebook [`notebooks/cds_pricing_walkthrough.ipynb`](../notebooks/cds_pricing_walkthrough.ipynb). Section numbers match the notebook.*

> **Audience:** practitioners comfortable with bonds, discounting and interest rate swaps, who want both the intuition and the maths behind CDS valuation.

---

## 0. TL;DR

- The market quotes CDS as **spreads** at a handful of standard maturities.
- We turn those spreads into a **term structure of default intensities (hazard rates)** and hence **survival probabilities**.
- With survival probabilities and discount factors in hand, any CDS can be valued, including seasoned trades and non-standard maturities, and its risk (CS01, IR01, jump-to-default) can be computed.
- *[Write 3–4 sentences, finishing with what the reader will be able to do afterwards.]*

---

## 1. Introduction

- **What a CDS is:** insurance-like contract on the default of a reference entity. The protection buyer pays a periodic premium and the protection seller compensates the loss on default.
- **Why price "from a curve":**
  - Marking seasoned trades to market (the contract spread differs from today's par spread).
  - Unwinds and novations.
  - Pricing off-the-run / non-standard maturities.
  - Relative value: comparing CDS-implied default probabilities with bonds, ratings, equity-implied measures.
- **Roadmap** of the article, and pointer to the notebook.

---

## 2. CDS Mechanics

- **Contract terms:** reference entity, notional $N$, maturity $T$, credit events (bankruptcy, failure to pay, restructuring), recovery rate $R$.
- **Premium (fee) leg:** the buyer pays spread $s$ × notional × accrual fraction, usually quarterly, until maturity or default. On default, the **accrued premium** since the last payment date is also paid.
- **Protection (contingent) leg:** on default at time $\tau \le T$, the seller pays $(1-R)\,N$.
- **Post-2009 "Big Bang" standardisation (brief, detail in §8):** fixed coupons (100bp / 500bp), with the difference from the fair spread settled as an **upfront** payment.

> **[FIG 1]** Cash-flow diagram: premium payments at $t_1,\dots,t_n$ (contingent on survival) vs a single protection payment at $\tau$.

---

## 3. From Spreads to a Credit Curve: the Hazard Rate Model

- **Hazard rate (default intensity)** $\lambda(t)$: the instantaneous conditional default rate,
  $$\Pr(\tau \in [t, t+dt) \mid \tau > t) = \lambda(t)\,dt.$$
- **Survival probability:**
  $$Q(t) = \Pr(\tau > t) = \exp\!\left(-\int_0^t \lambda(u)\,du\right).$$
- **Default density:** $-\dfrac{dQ}{dt} = \lambda(t)\,Q(t)$.
- **The credit triangle:** with a flat hazard rate and continuous premium,
  $$s \approx \lambda\,(1-R).$$
  *Intuition:* the spread is the expected loss rate. *Limits:* discrete payments, accrual conventions and curve shape.
- **Piecewise-constant hazard rates:** one $\lambda_k$ per maturity bucket $(T_{k-1}, T_k]$. This is the market standard because it is simple, matches the number of quotes, and has a closed-form survival function.
- **Key assumption:** interest rates and default times are independent, so we can multiply discount factors and survival probabilities.

---

## 4. Valuing the Two Legs

- **Discount factors** $P(t)$ from the risk-free (OIS) curve.
- **Risky annuity / RPV01:** the PV of 1 unit of spread paid on the premium schedule:
  $$\text{RPV01} = \sum_{i=1}^{n} \Delta_i\, P(t_i)\, Q(t_i) \;+\; \underbrace{\sum_{i=1}^{n} \frac{\Delta_i}{2}\, P(t_i)\,\big[Q(t_{i-1}) - Q(t_i)\big]}_{\text{accrued on default (approx.)}}$$
- **Protection leg:**
  $$\text{Prot} = (1-R)\int_0^T P(t)\,\big(-dQ(t)\big) \approx (1-R)\sum_{j} P(t_j)\,\big[Q(t_{j-1}) - Q(t_j)\big]$$
  computed on a fine grid, or exactly under piecewise-constant $\lambda$ and $r$ (Appendix A).
- **Mark-to-market (protection buyer):**
  $$\text{MTM} = N\,\big[\text{Prot} - s_{\text{contract}} \cdot \text{RPV01}\big].$$
- **Par spread:** the spread that makes MTM zero,
  $$s_{\text{par}} = \frac{\text{Prot}}{\text{RPV01}}.$$
- Useful identity: $\text{MTM} = N\,(s_{\text{par}} - s_{\text{contract}})\cdot\text{RPV01}$.

> **[FIG 2]** Survival probability $Q(t)$ and cumulative default probability $1-Q(t)$ out to 10Y.

---

## 5. Bootstrapping the Hazard Curve from Par Spreads

- **Inputs:** par spreads for 1Y, 2Y, 3Y, 5Y, 7Y, 10Y; recovery $R = 40\%$; discount curve.
- **Algorithm (sequential root-finding):**
  1. For the 1Y quote, solve for $\lambda_1$ such that the 1Y CDS has zero MTM at its par spread.
  2. Holding $\lambda_1$ fixed, solve for $\lambda_2$ on $(1\text{Y}, 2\text{Y}]$ so the 2Y CDS prices at par.
  3. Repeat to the last tenor.
  - One-dimensional root-finder (Brent) per bucket.
- **Sanity checks:**
  - Hazard rates must be non-negative, otherwise the curve implies arbitrage (survival probabilities increase).
  - Repricing every input instrument should give errors close to machine precision.
  - Steeply inverted curves (distressed names) can push forward hazards towards zero or negative.
- **Interpretation:** forward hazards vs average hazards; the relationship to the slope of the spread curve.

> **[TABLE 1]** Tenor | Par spread | $\lambda_k$ | $Q(T_k)$ | Cumulative PD | Repricing error
> **[FIG 3]** Step-function hazard curve overlaid on the input par spreads (scaled by $1/(1-R)$).

---

## 6. Pricing a CDS off the Curve

- **Seasoned trade:** 5Y protection bought at a contract spread of 150bp. Today's 5Y par spread is 100bp.
  - Compute RPV01, protection PV, MTM and the unwind value.
  - Sign conventions: who is in the money, and why.
- **Non-standard maturity:** a 4.5Y CDS.
  - Price it off the bootstrapped hazard curve. Do **not** linearly interpolate spreads, and explain why the two answers differ.
- *[Discussion: the curve is the model-consistent interpolator across maturities.]*

---

## 7. Risk Measures

- **CS01 (credit spread sensitivity):** bump the input par spreads by 1bp, re-bootstrap, reprice.
  - Parallel CS01.
  - Bucketed CS01 (one tenor at a time), which shows where the risk sits on the curve.
  - Why $\text{CS01} \approx N\cdot\text{RPV01}\cdot 1\text{bp}$, and when this breaks down (large MTM, steep curves).
- **IR01:** bump the discount curve by 1bp.
- **Recovery sensitivity:** with spreads held fixed, a change in $R$ changes the implied hazards. The effect largely cancels for a par trade but not for an off-market one.
- **Jump-to-default (JTD):** the P&L if the name defaults immediately, $(1-R)N - \text{MTM}$ for the protection buyer.

> **[FIG 4]** Bucketed CS01 bar chart for the seasoned 5Y trade.

---

## 8. Market Conventions (ISDA-Style)

- **Dates and schedules:**
  - IMM roll dates (20 Mar / 20 Jun / 20 Sep / 20 Dec); standard maturities roll semi-annually (Mar/Sep).
  - ACT/360 accrual; business day adjustment (following); last period includes the maturity date.
  - Step-in date $T+1$; cash settlement $T+3$ business days.
  - Full first coupon is paid by the buyer, with accrued premium rebated at trade.
- **Standard coupon + upfront:**
  $$\text{Upfront} = N\,(s_{\text{par}} - c)\cdot\text{RPV01} \quad (\text{approximately, before accrued}).$$
- **Quoted spread vs par spread:**
  - Quoted spread: a single flat-hazard-curve spread used to communicate the upfront.
  - Par spread: what the full bootstrapped curve implies.
  - Converting a quoted spread to an upfront via a flat hazard curve (the ISDA Standard Model "converter").
- **How much do conventions matter?** Compare the simplified model with the ISDA-style one.

> **[TABLE 2]** Metric | Simplified model | ISDA-style | Difference (bp / currency)

---

## 9. Limitations and Extensions

- Recovery is uncertain, and correlated with default rates in practice.
- Rate–default independence assumption.
- Counterparty risk (CVA/DVA) and clearing.
- CDS–bond basis.
- Index CDS (CDX / iTraxx) and index–constituent basis.
- Stochastic intensity models (e.g. CIR intensity) for options and CVA.

---

## 10. Conclusion

- *[Key takeaways in 3–5 bullets: the curve as a translator between quotes and probabilities; bootstrapping; legs; risk; conventions.]*
- *[Pointer to the notebook and suggested exercises.]*

---

## Appendix A. Closed-Form Leg Integrals under Piecewise-Constant $\lambda$ and $r$

- On a sub-interval $[t_a, t_b]$ with constant hazard $\lambda$ and constant forward rate $f$:
  $$\int_{t_a}^{t_b} P(t)\,\lambda\,Q(t)\,dt = \frac{\lambda}{\lambda + f}\,P(t_a)Q(t_a)\left(1 - e^{-(\lambda+f)(t_b - t_a)}\right).$$
- Accrual-on-default integral (ISDA Standard Model form). *[Derive.]*
- Handling the limit $\lambda + f \to 0$. *[Taylor expansion.]*

## Appendix B. Glossary

*[CDS, reference entity, credit event, recovery rate, hazard rate, survival probability, RPV01 / risky annuity, par spread, quoted spread, standard coupon, upfront, CS01, IR01, JTD, IMM date, step-in date.]*

## Appendix C. References

1. D. O'Kane, *Modelling Single-name and Multi-name Credit Derivatives*, Wiley, 2008.
2. D. O'Kane and S. Turnbull, "Valuation of Credit Default Swaps", Lehman Brothers Fixed Income Quantitative Credit Research, 2003.
3. J. Hull and A. White, "Valuing Credit Default Swaps I: No Counterparty Default Risk", *Journal of Derivatives*, 2000.
4. ISDA, *CDS Standard Model* documentation and source code (cdsmodel.com).
5. Markit, *The CDS Big Bang: Understanding the Changes to the Global CDS Contract and North American Conventions*, 2009.
