# CDS Pricing from a Credit Curve

An article and a companion Jupyter notebook that show how to price a single-name credit default swap (CDS) from a market credit curve:

par spreads → bootstrapped piecewise-constant hazard rates → survival probabilities → premium and protection legs → MTM and risk (CS01, IR01, recovery, jump-to-default) → ISDA-style conventions (IMM dates, ACT/360, standard coupon + upfront).

Everything is built from scratch with NumPy/SciPy so each formula is visible. QuantLib is used only as an optional cross-check.

## Contents

| Path | Description |
|---|---|
| [article/cds_pricing_article.md](article/cds_pricing_article.md) | The article |
| [notebooks/cds_pricing_walkthrough.ipynb](notebooks/cds_pricing_walkthrough.ipynb) | Step-by-step worked example (executed, with outputs) |

Each notebook step names the article section it illustrates, and the notebook saves the article's figures to `article/figures/`.

## Running

```bash
pip install -r requirements.txt
jupyter notebook notebooks/cds_pricing_walkthrough.ipynb
```

All market data is illustrative and synthetic.
