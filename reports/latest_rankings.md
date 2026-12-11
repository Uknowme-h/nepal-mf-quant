# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-11 03:23*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-10 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 21 |
| Median Discount | -8.22% |
| CONSIDER | 9 |
| IGNORE | 30 |

> ⚠️ **NAV Staleness Warning**: 18 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 9 | 23.1% |
| -10% to -6% | 22 | 56.4% |
| -6% to -4% | 5 | 12.8% |
| -4% to 0% | 2 | 5.1% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | LUK | Laxmi Unnati Kosh | 11.66 | 9.70 | -16.81% | 3.7y | medium | 4d | -1.17% | 73.3 | ↑ narrowing | — |
| 2 | SLCF | Sanima Large Cap Fund | 10.19 | 9.25 | -9.22% | 1.2y | high | 1d | 0.89% | 72.8 | ↑ narrowing | — |
| 3 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.16 | -10.37% | 1.6y | high | 5d | 0.10% | 69.9 | ↑ narrowing | high_vol |
| 4 | SIGS2 | Siddhartha Investment Gro | 10.70 | 10.10 | -5.61% | 2.7y | high | 1d | 0.47% | 62.8 | ↑ narrowing | — |
| 5 | NICSF | NIC Asia Select-30 | 9.43 | 8.70 | -7.74% | 1.6y | high | 1d | -0.74% | 56.3 | ↑ narrowing | high_vol |
| 6 | PSF | Prabhu Select Fund | 12.40 | 11.71 | -5.56% | 1.5y | high | 4d | 3.33% | 55.1 | → stable | — |
| 7 | SFMF | Sunrise First Mutual Fund | 11.30 | 9.51 | -15.84% | 2.9y | medium | 2d | -2.04% | 53.1 | ↓ widening | — |
| 8 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.10 | -8.45% | 2.5y | medium | 1d | -1.29% | 45.5 | ↓ widening | — |
| 9 | NBF2 | Nabil Balanced Fund - 2 | 9.78 | 9.06 | -7.36% | 2.5y | medium | 3d | -3.26% | 41.5 | ↓ widening | — |

## IGNORE Summary

*30 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 3 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SBCF | -20.46% | liquidity:low; maturity:4.3y |
| LVF2 | -20.42% | liquidity:low; maturity:6.7y |
| SFEF | -20.21% | liquidity:low; maturity:5.2y |
| RBBF40 | -10.96% | maturity:10.9y |
| GSY | -10.95% | maturity:8.1y |
| KSY | -10.31% | liquidity:low; maturity:7.3y |
| MNMF1 | -9.96% | maturity:8.0y |
| NICGF2 | -9.52% | liquidity:low |
| NBF3 | -9.49% | maturity:4.8y |
| RMF2 | -9.26% | maturity:6.5y |
| NIBSF2 | -9.23% | maturity:4.5y |
| NIBLGF | -9.08% | liquidity:low; maturity:6.1y |
| NMBHF2 | -8.92% | maturity:8.2y |
| NICBF | -8.79% | liquidity:low |
| KDBY | -8.22% | maturity:5.6y |
| NIBLSTF | -8.05% | maturity:9.2y |
| MBLEF | -7.99% | maturity:10.3y |
| SAGF | -7.50% | maturity:7.0y |
| KEF | -7.49% | maturity:4.3y |
| GBIMESY2 | -7.41% | maturity:8.6y |
| RSY | -7.23% | maturity:8.4y |
| SEF | -7.02% | liquidity:low |
| C30MF | -6.65% | maturity:6.4y |
| MMF1 | -6.57% | maturity:4.8y |
| SIGS3 | -5.60% | liquidity:low; maturity:6.4y |
| NSIF2 | -5.12% | maturity:5.7y |
| PRSF | -4.10% | maturity:5.3y |
| HLICF | -2.09% | valuation:small_discount; maturity:8.8y |
| GIBF1 | -1.21% | valuation:small_discount; maturity:5.6y |
| H8020 | 2.78% | valuation:premium; liquidity:low; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 33
- NAV data age: median 26 days, max 561 days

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
