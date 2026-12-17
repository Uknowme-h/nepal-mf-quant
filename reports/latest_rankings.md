# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-17 16:32*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-17 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 25 |
| Median Discount | -8.82% |
| CONSIDER | 10 |
| IGNORE | 29 |

> ⚠️ **NAV Staleness Warning**: 12 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 12 | 30.8% |
| -10% to -6% | 20 | 51.3% |
| -6% to -4% | 5 | 12.8% |
| -4% to 0% | 1 | 2.6% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | SLCF | Sanima Large Cap Fund | 10.19 | 9.13 | -10.40% | 1.2y | medium | 4d | 0.89% | 67.0 | → stable | — |
| 2 | LUK | Laxmi Unnati Kosh | 11.66 | 9.70 | -16.81% | 3.7y | medium | 1d | -1.17% | 63.2 | ↓ widening | — |
| 3 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.05 | -8.95% | 2.5y | medium | 4d | -1.29% | 59.2 | ↑ narrowing | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.16 | -6.10% | 0.9y | high | 3d | 0.37% | 58.5 | → stable | — |
| 5 | SFMF | Sunrise First Mutual Fund | 11.30 | 9.70 | -14.16% | 2.9y | medium | 1d | -2.04% | 58.1 | ↓ widening | — |
| 6 | PSF | Prabhu Select Fund | 12.56 | 11.67 | -7.09% | 1.5y | high | 7d | 1.29% | 56.5 | ↓ widening | — |
| 7 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.15 | -10.47% | 1.6y | medium | 2d | 0.10% | 55.9 | ↓ widening | high_vol |
| 8 | NBF2 | Nabil Balanced Fund - 2 | 9.73 | 9.10 | -6.47% | 2.5y | medium | 1d | -0.51% | 54.4 | → stable | — |
| 9 | NICSF | NIC Asia Select-30 | 9.43 | 8.61 | -8.70% | 1.6y | high | 4d | -0.74% | 46.7 | ↓ widening | high_vol |
| 10 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.93 | -9.52% | 3.9y | medium | 3d | -2.18% | 46.0 | ↓ widening | high_vol |

## IGNORE Summary

*29 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 9 |
| valuation | 2 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -20.56% | liquidity:low; maturity:5.2y |
| SBCF | -19.93% | liquidity:low; maturity:4.3y |
| LVF2 | -19.72% | maturity:6.7y |
| KSY | -11.41% | liquidity:low; maturity:7.3y |
| GSY | -11.24% | maturity:8.1y |
| RBBF40 | -10.96% | maturity:10.9y |
| MNMF1 | -10.65% | maturity:8.0y |
| SAGF | -10.12% | maturity:7.0y |
| NIBLGF | -9.68% | maturity:6.1y |
| RMF2 | -9.65% | liquidity:low; maturity:6.4y |
| C30MF | -9.63% | maturity:6.4y |
| NIBLSTF | -9.00% | maturity:9.2y |
| NIBSF2 | -8.82% | liquidity:low; maturity:4.5y |
| NMBHF2 | -8.82% | maturity:8.2y |
| NBF3 | -8.54% | maturity:4.8y |
| GBIMESY2 | -8.38% | liquidity:low; maturity:8.6y |
| NICBF | -8.09% | liquidity:low |
| SIGS2 | -8.04% | liquidity:low |
| KDBY | -7.51% | maturity:5.6y |
| MBLEF | -7.12% | maturity:10.3y |
| KEF | -6.82% | maturity:4.2y |
| RSY | -6.18% | maturity:8.4y |
| PRSF | -5.92% | liquidity:low; maturity:5.2y |
| NSIF2 | -4.93% | maturity:5.7y |
| SIGS3 | -4.60% | maturity:6.4y |
| MMF1 | -4.52% | maturity:4.7y |
| HLICF | -4.29% | maturity:8.8y |
| GIBF1 | -3.36% | valuation:small_discount; maturity:5.6y |
| H8020 | 1.62% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 35
- NAV data age: median 32 days, max 567 days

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
