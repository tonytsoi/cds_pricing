# CDS Pricing from a Credit Curve

An article and a companion Jupyter notebook that show how to price a single-name credit default swap (CDS) from a market credit curve:

par spreads → bootstrapped piecewise-constant hazard rates → survival probabilities → premium and protection legs → MTM and risk (CS01, IR01, recovery, jump-to-default) → ISDA-style conventions (IMM dates, ACT/360, standard coupon + upfront).

Everything is built from scratch with NumPy/SciPy so each formula is visible. QuantLib is used only as an optional cross-check.

## Contents

| Path | Description |
| --- | --- |
| [article/cds_pricing_article.md](article/cds_pricing_article.md) | The article |
| [notebooks/cds_pricing_walkthrough.ipynb](notebooks/cds_pricing_walkthrough.ipynb) | Step-by-step worked example (executed, with outputs) |
| [notebooks/cds_exercise_solutions.ipynb](notebooks/cds_exercise_solutions.ipynb) | Worked solutions to the walkthrough's five exercises (executed, with outputs) |

Each notebook step names the article section it illustrates, and the notebook saves the article's figures to `article/figures/`.

The solutions notebook loads the walkthrough's code up to its Exercises section, so the answers use the same functions and market data. Loading it this way doesn't save any figures.

## Running

```bash
pip install -r requirements.txt
jupyter notebook notebooks/cds_pricing_walkthrough.ipynb
jupyter notebook notebooks/cds_exercise_solutions.ipynb   # optional: exercise answers
```

The solutions notebook reads `cds_pricing_walkthrough.ipynb` by a relative path, so keep the two notebooks in the same folder.

All market data is illustrative and synthetic.

## Disclaimer

This repository is for education only. It is not investment, trading or risk-management advice, and the code is not intended for production pricing. Real CDS valuation also needs holiday calendars, market-standard curve construction and the full ISDA CDS Standard Model.

## License

The code and notebooks are released under the [MIT License](LICENSE). The article text and figures in [article/](article/) are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
