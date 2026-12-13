# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-13 02:01*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-11 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 25 |
| Median Discount | -8.79% |
| CONSIDER | 6 |
| IGNORE | 33 |

> ⚠️ **NAV Staleness Warning**: 12 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 11 | 28.2% |
| -10% to -6% | 19 | 48.7% |
| -6% to -4% | 7 | 17.9% |
| -4% to 0% | 1 | 2.6% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | SLCF | Sanima Large Cap Fund | 10.19 | 9.30 | -8.73% | 1.2y | medium | 2d | 0.89% | 64.4 | → stable | — |
| 2 | SEF | Siddhartha Equity Fund | 10.82 | 10.22 | -5.55% | 0.9y | high | 1d | 0.37% | 63.3 | ↑ narrowing | — |
| 3 | PSF | Prabhu Select Fund | 12.56 | 11.75 | -6.45% | 1.5y | high | 5d | 1.29% | 55.4 | ↓ widening | — |
| 4 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.90 | -9.83% | 4.0y | medium | 1d | -2.18% | 47.5 | ↓ widening | high_vol |
| 5 | NICSF | NIC Asia Select-30 | 9.43 | 8.51 | -9.76% | 1.6y | medium | 2d | -0.74% | 46.4 | ↓ widening | high_vol |
| 6 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.07 | -8.75% | 2.5y | medium | 2d | -1.29% | 43.1 | ↓ widening | — |

## IGNORE Summary

*33 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 9 |
| valuation | 2 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| LVF2 | -19.37% | maturity:6.7y |
| SFEF | -18.64% | maturity:5.2y |
| SBCF | -17.11% | maturity:4.3y |
| LUK | -16.81% | liquidity:low |
| SFMF | -15.84% | liquidity:low |
| RMF2 | -11.94% | liquidity:low; maturity:6.5y |
| RBBF40 | -11.45% | maturity:10.9y |
| GSY | -11.05% | maturity:8.1y |
| KSY | -10.71% | maturity:7.3y |
| RMF1 | -10.37% | liquidity:low |
| NIBSF2 | -10.14% | maturity:4.5y |
| MNMF1 | -9.96% | maturity:8.0y |
| NIBLGF | -9.68% | maturity:6.1y |
| GBIMESY2 | -9.26% | maturity:8.6y |
| SAGF | -9.14% | liquidity:low; maturity:7.0y |
| MBLEF | -8.85% | maturity:10.3y |
| NBF3 | -8.84% | maturity:4.8y |
| NICBF | -8.79% | liquidity:low |
| C30MF | -8.64% | maturity:6.4y |
| NMBHF2 | -8.33% | maturity:8.2y |
| NIBLSTF | -8.05% | maturity:9.2y |
| RSY | -7.90% | maturity:8.4y |
| KEF | -7.40% | maturity:4.3y |
| NBF2 | -6.89% | liquidity:low |
| KDBY | -6.61% | maturity:5.6y |
| SIGS2 | -5.61% | liquidity:low |
| MMF1 | -5.54% | maturity:4.8y |
| SIGS3 | -5.32% | maturity:6.4y |
| NSIF2 | -5.12% | liquidity:low; maturity:5.7y |
| HLICF | -4.98% | maturity:8.8y |
| PRSF | -4.73% | maturity:5.3y |
| GIBF1 | -0.28% | valuation:small_discount; maturity:5.6y |
| H8020 | 3.23% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 31
- NAV data age: median 28 days, max 563 days

## Methodology

### Decision Gates
A fund receives **CONSIDER** only if ALL three gates pass:
1. **Valuation**: Discount to NAV ≤ -4% (deep or moderate discount)
2. **Liquidity**: Volume not in the bottom 25th percentile
3. **Maturity**: ≤ 4 years to maturity (discount convergence horizon)

### Composite Score
Within CONSIDER funds, a weighted composite score ranks relative attractiveness:
- Discount depth: 30% — deeper discount = higher score
- Liquidity: 15% — higher volume = higher score
- Maturity proximity: 15% — closer maturity = higher score
- NAV growth: 10% — positive month-over-month NAV return = higher score (fund manager quality)
- Price momentum: 10% — positive return = higher score
- Volatility (inverse): 10% — lower Parkinson vol = higher score
- Discount trend: 10% — narrowing discount = higher score

### Risk Metrics
- **Parkinson Volatility**: Estimated from OHLC (high/low) range — more efficient than close-to-close for small samples
- **Intraday Range**: `(high - low) / LTP` — measures trading friction
- **Volume CV**: Coefficient of variation of daily volume — flags erratic liquidity

---
*This report is auto-generated for research purposes only. Not investment advice.*
