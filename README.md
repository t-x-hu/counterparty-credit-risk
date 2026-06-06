# Counterparty Credit Risk — Exposure, CVA, and SA-CCR

A Monte-Carlo counterparty-exposure engine for a USD interest-rate-swap netting set under a calibrated Hull-White one-factor model. It produces the exposure profile (EE / EPE / PFE), unilateral and bilateral CVA, a wrong-way-risk adjustment, and the Basel SA-CCR exposure-at-default, and compares the standardized capital number against the internal model.

Market inputs — the SOFR curve, swaption volatilities, and CDS spreads — are representative mid-2026 levels, **illustrative rather than a dated snapshot**. The engine is agnostic to the inputs; it takes any curve, volatility surface, and credit input.

## Pipeline

| Step | What | Check |
|---|---|---|
| 1 | Market inputs + 5-swap netting set | discount curve monotone |
| 2 | Single-curve (SOFR) valuation | par-swap reprice = 0 |
| 3 | Hull-White bond machinery, P(t,T) = A·exp(-B·r) | curve reprice = 0 |
| 4 | Swaption calibration (Jamshidian decomposition) | fit within 6 bp normal vol |
| 5 | 10,000-path Monte-Carlo short-rate simulation | curve reprice 2.8 bp (MC) |
| 6 | Exposure profiles EE / EPE / PFE | t=0 path mark = analytic to 1e-15 |
| 7 | CVA, bilateral CVA, DVA | — |
| 8 | Wrong-way risk | b = 0 reproduces unilateral CVA |
| 9 | SA-CCR EAD vs internal model | — |

## Key results

| Metric | Value |
|---|---|
| Net mark-to-market, t = 0 | +$3.47mm |
| Expected positive exposure (EPE) | $1.72mm |
| Peak potential future exposure (95%) | $13.13mm (~5y) |
| Unilateral CVA | $0.21mm |
| Bilateral CVA (BCVA) | $0.11mm |
| SA-CCR EAD (unmargined) | $10.21mm |
| Internal-model EAD (alpha x EEPE) | $4.86mm |

## Notes

- **Calibration.** Hull-White (a, sigma) are fit to a representative ATM swaption strip by Jamshidian decomposition. A single factor matches the volatility level but flattens the surface across expiry and tenor; two factors or an LMM would be the route to surface shape.
- **Discounting.** Exposure is discounted with each path's money-market account, which gives the correct expected discounted exposure rather than assuming exposure and discounting are independent.
- **Wrong-way risk.** The netting set is receiver-dominated by DV01, so exposure peaks when rates fall — the wrong-way direction is rates-down. A strong wrong-way tilt roughly doubles CVA; the zero-correlation case reproduces the unilateral CVA exactly.
- **SA-CCR vs model.** SA-CCR runs about twice the internal-model EAD here — the conservatism the standardized approach is built to carry on a directional book.
- **Scope.** Uncollateralized. A margined netting set would use the SA-CCR margined maturity factor and a collateralized replacement cost.

## Reproduce

`ccr.ipynb` runs top to bottom; each cell prints its own consistency check. Python 3 with `numpy`, `scipy`, and `pandas`.

## Files

- `ccr.ipynb` — the engine, run top to bottom with outputs
- `CCR_Memo.pdf` — two-page methodology memo
