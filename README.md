# Overnight-Index Basis Swap Valuation and Risk

A fixed-income analytics extension for constructing, pricing, and risk-managing a SOFR-versus-Federal-Funds overnight-index basis swap.

## Project Overview

The project connects product construction, market conventions, yield-curve models, valuation engines, cash-flow reporting, par-spread calculation, and first-order risk. It represents the basis swap as two compounded overnight legs and aggregates their results through the library's portfolio architecture.

## My Contributions

- Added overnight-index basis-swap product APIs and factory construction.
- Modeled two independently configured overnight legs with payment, accrual, fixing, and holiday conventions.
- Implemented valuation-engine registration and portfolio aggregation for PV and cash.
- Added par-spread and PV01 analytics for the basis swap.
- Implemented portfolio cash-flow report aggregation with schema alignment, weights, and unique leg identifiers.
- Validated analytic first-order sensitivities against bump-and-revalue calculations in the assignment notebook.

## Repository Structure

- [`fixedincomelib/apis/product.py`](fixedincomelib/apis/product.py): public product-construction API
- [`fixedincomelib/product`](fixedincomelib/product): basis-swap and cash-flow product definitions
- [`fixedincomelib/yield_curve`](fixedincomelib/yield_curve): curve models and valuation engines
- [`tests/Assignment6.ipynb`](tests/Assignment6.ipynb): pricing and risk validation

## Technology

Python, NumPy, pandas, SciPy, QuantLib, Jupyter, curve interpolation, valuation-engine registries, and analytic sensitivity propagation.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
jupyter lab tests/Assignment6.ipynb
```

## Attribution

This repository contains coursework developed from the NYU FRE-GY 9743 Quantitative Finance course framework. The Assignment 6 product, valuation, reporting, and risk extensions summarized under **My Contributions** represent my implementation work.
