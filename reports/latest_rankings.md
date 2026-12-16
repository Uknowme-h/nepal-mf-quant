# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-16 04:46*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-15 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 25 |
| Median Discount | -8.73% |
| CONSIDER | 9 |
| IGNORE | 30 |

> ⚠️ **NAV Staleness Warning**: 12 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 13 | 33.3% |
| -10% to -6% | 19 | 48.7% |
| -6% to -4% | 5 | 12.8% |
| -4% to 0% | 1 | 2.6% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | SLCF | Sanima Large Cap Fund | 10.19 | 9.41 | -7.65% | 1.2y | high | 3d | 0.89% | 69.7 | ↑ narrowing | — |
| 2 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.15 | -10.47% | 1.6y | medium | 1d | 0.10% | 64.2 | → stable | high_vol |
| 3 | SIGS2 | Siddhartha Investment Gro | 10.70 | 10.09 | -5.70% | 2.7y | high | 1d | 0.47% | 61.9 | ↑ narrowing | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.10 | -6.65% | 0.9y | high | 2d | 0.37% | 58.3 | → stable | — |
| 5 | PSF | Prabhu Select Fund | 12.56 | 11.68 | -7.01% | 1.5y | high | 6d | 1.29% | 58.2 | → stable | — |
| 6 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.00 | -9.46% | 2.5y | medium | 3d | -1.29% | 53.0 | → stable | — |
| 7 | NICBF | NIC ASIA Balanced Fund | 10.01 | 9.14 | -8.69% | 2.7y | high | 1d | -0.99% | 51.3 | ↓ widening | — |
| 8 | NICSF | NIC Asia Select-30 | 9.43 | 8.63 | -8.48% | 1.6y | high | 3d | -0.74% | 47.0 | ↓ widening | high_vol |
| 9 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.75 | -11.35% | 3.9y | medium | 2d | -2.18% | 46.4 | ↓ widening | high_vol |

## IGNORE Summary

*30 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 9 |
| valuation | 2 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -20.65% | maturity:5.2y |
| SBCF | -20.19% | maturity:4.3y |
| LVF2 | -19.89% | liquidity:low; maturity:6.7y |
| LUK | -17.67% | liquidity:low |
| SFMF | -15.84% | liquidity:low |
| RBBF40 | -12.92% | maturity:10.9y |
| GSY | -11.93% | maturity:8.1y |
| RMF2 | -10.89% | liquidity:low; maturity:6.4y |
| MNMF1 | -10.45% | maturity:8.0y |
| NIBSF2 | -10.24% | maturity:4.5y |
| NIBLSTF | -10.04% | maturity:9.2y |
| NIBLGF | -9.68% | liquidity:low; maturity:6.1y |
| NMBHF2 | -9.51% | maturity:8.2y |
| GBIMESY2 | -9.36% | maturity:8.6y |
| C30MF | -8.74% | maturity:6.4y |
| KEF | -8.74% | maturity:4.3y |
| KSY | -8.73% | liquidity:low; maturity:7.3y |
| NBF3 | -8.64% | maturity:4.8y |
| SAGF | -8.55% | maturity:7.0y |
| KDBY | -8.04% | maturity:5.6y |
| RSY | -7.42% | maturity:8.4y |
| PRSF | -6.66% | liquidity:low; maturity:5.2y |
| MMF1 | -6.47% | maturity:4.7y |
| MBLEF | -6.16% | maturity:10.3y |
| HLICF | -5.91% | maturity:8.8y |
| NBF2 | -5.45% | liquidity:low |
| SIGS3 | -5.14% | maturity:6.4y |
| NSIF2 | -5.12% | maturity:5.7y |
| GIBF1 | -3.26% | valuation:small_discount; liquidity:low; maturity:5.6y |
| H8020 | 2.24% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 36
- NAV data age: median 31 days, max 566 days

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
