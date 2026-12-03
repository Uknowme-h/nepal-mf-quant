# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-03 12:34*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-03 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 37 |
| At Premium (price ≥ NAV) | 2 |
| Deep Discount (≤ -8%) | 23 |
| Median Discount | -8.11% |
| CONSIDER | 9 |
| IGNORE | 30 |

> ⚠️ **NAV Staleness Warning**: 18 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 8 | 20.5% |
| -10% to -6% | 23 | 59.0% |
| -6% to -4% | 2 | 5.1% |
| -4% to 0% | 4 | 10.3% |
| ≥ 0% (premium) | 2 | 5.1% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | LUK | Laxmi Unnati Kosh | 11.66 | 9.80 | -15.95% | 3.7y | medium | 2d | -1.17% | 69.0 | ↑ narrowing | — |
| 2 | SLCF | Sanima Large Cap Fund | 10.19 | 9.14 | -10.30% | 1.2y | medium | 6d | 0.89% | 63.5 | ↓ widening | — |
| 3 | PSF | Prabhu Select Fund | 12.40 | 11.80 | -4.84% | 1.6y | high | 2d | 3.33% | 62.8 | ↑ narrowing | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.15 | -6.19% | 0.9y | high | 20d | 0.37% | 58.1 | ↑ narrowing | — |
| 5 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.30 | -9.00% | 1.6y | medium | 3d | 0.10% | 58.0 | ↑ narrowing | high_vol |
| 6 | NICBF | NIC ASIA Balanced Fund | 10.01 | 9.08 | -9.29% | 2.7y | medium | 1d | -0.99% | 51.9 | ↓ widening | — |
| 7 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 9.00 | -8.81% | 4.0y | medium | 3d | -2.18% | 50.8 | ↑ narrowing | high_vol |
| 8 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.00 | -9.46% | 2.5y | medium | 7d | -1.29% | 49.3 | ↓ widening | — |
| 9 | NBF2 | Nabil Balanced Fund - 2 | 9.78 | 9.07 | -7.26% | 2.5y | high | 1d | -3.26% | 47.7 | ↓ widening | — |

## IGNORE Summary

*30 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 6 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -21.70% | liquidity:low; maturity:5.2y |
| LVF2 | -20.51% | maturity:6.8y |
| SBCF | -20.02% | maturity:4.3y |
| SFMF | -12.83% | liquidity:low |
| KSY | -10.31% | maturity:7.3y |
| NMBHF2 | -10.11% | liquidity:low; maturity:8.2y |
| NIBSF2 | -9.23% | maturity:4.5y |
| GBIMESY2 | -9.16% | liquidity:low; maturity:8.6y |
| C30MF | -9.14% | maturity:6.5y |
| SIGS2 | -9.07% | liquidity:low |
| NIBLGF | -8.68% | maturity:6.1y |
| RBBF40 | -8.61% | maturity:10.9y |
| MNMF1 | -8.28% | maturity:8.1y |
| GSY | -8.11% | maturity:8.1y |
| NBF3 | -8.09% | maturity:4.8y |
| MMF1 | -8.01% | maturity:4.8y |
| SAGF | -8.00% | liquidity:low; maturity:7.0y |
| NIBLSTF | -7.95% | liquidity:low; maturity:9.2y |
| RMF2 | -7.93% | liquidity:low; maturity:6.5y |
| KDBY | -7.86% | maturity:5.7y |
| KEF | -6.53% | maturity:4.3y |
| MBLEF | -6.35% | liquidity:low; maturity:10.3y |
| RSY | -6.28% | maturity:8.4y |
| NICSF | -5.83% | liquidity:low |
| NSIF2 | -3.81% | valuation:small_discount; maturity:5.8y |
| PRSF | -3.57% | valuation:small_discount; maturity:5.3y |
| GIBF1 | -3.08% | valuation:small_discount; maturity:5.7y |
| HLICF | -1.51% | valuation:small_discount; maturity:8.8y |
| SIGS3 | 0.36% | valuation:premium; maturity:6.4y |
| H8020 | 2.33% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 34
- NAV data age: median 18 days, max 553 days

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
