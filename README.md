# Copilot Credit Entitlement Investment — Scenario Dashboard

An interactive, URL-driven dashboard for modeling the return on buying additional
AI credit entitlements for credit-constrained Copilot users. Compares **LTV : CAC**
across three investment scenarios.

**Live dashboard:** https://joeingraham.github.io/copilot-credit-investment-dashboard/

## What it does

- Tune global assumptions (WAU, ARPU, gross margin, monthly retention, discount rate)
  and per-scenario levers (budget, credit grant, conversion to long-term users).
- Every input is reflected in the URL, so any scenario is a shareable link.
- Live charts compare LTV vs CAC, the LTV:CAC ratio, net value (NPV), and CAC payback.

## Model

| Quantity | Formula |
|---|---|
| LTV / user | `ARPU × GM × 1/(1 − monthly retention)` (discounted if discount rate > 0) |
| Targeted users | `min(budget ÷ credit grant, WAU)` |
| Incremental long-term users | `conversion% × targeted users` |
| CAC / acquired user | `credit grant ÷ conversion%` = `budget deployed ÷ incremental users` |
| CAC payback | `CAC ÷ (ARPU × GM)` |
| Net value (NPV) | `LTV × incremental users − budget deployed` |
| Breakeven conversion | `credit grant ÷ LTV` |

Because each targeted user costs one credit grant, **CAC is driven by the grant size
and conversion rate, not total spend** — spend drives *scale* (users reached, capped at
the WAU base) and total net value. Budget that would fund more than WAU users is flagged
as unallocated, and economics are computed on the credits actually deployed.

## Default scenarios

| | Budget | Grant | Reach | Conversion |
|---|---|---|---|---|
| Scenario 1 | $1M | $200 | 5,000 (50% WAU) | 20% |
| Scenario 2 | $2M | $200 | 10,000 (100% WAU) | 15% |
| Scenario 3 | $5M | $500 | 10,000 (100% WAU) | 15% |

All assumptions are illustrative modeling inputs, not actuals.

## Running locally

It is a single static `index.html` with no dependencies:

```bash
python -m http.server 8000
# open http://localhost:8000/
```
