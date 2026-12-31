# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-31 17:54*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-31 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 25 |
| Median Discount | -9.49% |
| CONSIDER | 8 |
| IGNORE | 31 |

> ⚠️ **NAV Staleness Warning**: 40 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 17 | 43.6% |
| -10% to -6% | 18 | 46.2% |
| -6% to -4% | 2 | 5.1% |
| -4% to 0% | 1 | 2.6% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.07 | -11.25% | 1.6y | medium | 1d | 0.10% | 61.5 | ↓ widening | high_vol |
| 2 | NICSF | NIC Asia Select-30 | 9.43 | 8.85 | -6.15% | 1.5y | high | 9d | -0.74% | 55.9 | ↑ narrowing | high_vol |
| 3 | SIGS2 | Siddhartha Investment Gro | 10.70 | 10.05 | -6.07% | 2.6y | medium | 2d | 0.47% | 55.7 | ↑ narrowing | — |
| 4 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.10 | -8.45% | 2.5y | medium | 1d | -1.29% | 55.5 | → stable | — |
| 5 | SEF | Siddhartha Equity Fund | 10.82 | 10.00 | -7.58% | 0.8y | high | 2d | 0.37% | 51.7 | ↓ widening | — |
| 6 | PSF | Prabhu Select Fund | 12.48 | 11.67 | -6.49% | 1.5y | medium | 12d | -0.64% | 50.0 | → stable | — |
| 7 | NBF2 | Nabil Balanced Fund - 2 | 9.73 | 9.03 | -7.19% | 2.4y | medium | 4d | -0.51% | 49.6 | ↓ widening | — |
| 8 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.83 | -10.54% | 3.9y | medium | 2d | -2.18% | 46.4 | ↓ widening | high_vol |

## IGNORE Summary

*31 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 2 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| LVF2 | -20.68% | liquidity:low; maturity:6.7y |
| SFEF | -20.38% | maturity:5.1y |
| SBCF | -20.19% | maturity:4.2y |
| LUK | -16.81% | liquidity:low |
| SFMF | -15.31% | liquidity:low |
| GBIMESY2 | -13.16% | liquidity:low; maturity:8.6y |
| MNMF1 | -12.03% | maturity:8.0y |
| RMF2 | -12.03% | maturity:6.4y |
| RBBF40 | -11.94% | maturity:10.9y |
| C30MF | -11.52% | maturity:6.4y |
| GSY | -10.95% | maturity:8.0y |
| NIBSF2 | -10.75% | maturity:4.4y |
| KDBY | -10.37% | maturity:5.6y |
| NIBLGF | -10.08% | maturity:6.0y |
| NIBLSTF | -10.04% | maturity:9.1y |
| KSY | -9.72% | liquidity:low; maturity:7.2y |
| SAGF | -9.63% | liquidity:low; maturity:6.9y |
| NMBHF2 | -9.49% | maturity:8.2y |
| RSY | -9.42% | maturity:8.3y |
| SLCF | -9.22% | liquidity:low |
| NBF3 | -8.94% | maturity:4.7y |
| NICBF | -8.19% | liquidity:low |
| MBLEF | -7.89% | liquidity:low; maturity:10.2y |
| KEF | -7.78% | maturity:4.2y |
| MMF1 | -7.60% | maturity:4.7y |
| GIBF1 | -6.90% | maturity:5.6y |
| PRSF | -6.57% | liquidity:low; maturity:5.2y |
| HLICF | -5.68% | maturity:8.7y |
| NSIF2 | -5.38% | maturity:5.7y |
| SIGS3 | -3.79% | valuation:small_discount; maturity:6.3y |
| H8020 | 3.68% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 45
- NAV data age: median 46 days, max 581 days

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
