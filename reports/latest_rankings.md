# Nepal MF Quant — Full Analysis Report

*Generated: 2027-01-01 18:11*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2027-01-01 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 19 |
| Median Discount | -7.85% |
| CONSIDER | 9 |
| IGNORE | 30 |

> ⚠️ **NAV Staleness Warning**: 16 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 8 | 20.5% |
| -10% to -6% | 25 | 64.1% |
| -6% to -4% | 4 | 10.3% |
| -4% to 0% | 1 | 2.6% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | NICBF | NIC ASIA Balanced Fund | 10.01 | 9.10 | -9.09% | 2.6y | high | 1d | -0.99% | 64.6 | ↓ widening | — |
| 2 | RMF1 | RBB Mutual Fund 1 | 10.03 | 9.15 | -8.77% | 1.6y | high | 2d | -1.86% | 64.4 | → stable | high_vol |
| 3 | NBF2 | Nabil Balanced Fund - 2 | 9.73 | 9.00 | -7.50% | 2.4y | high | 5d | -0.51% | 60.3 | ↓ widening | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.00 | -7.58% | 0.8y | high | 3d | 0.00% | 59.5 | ↓ widening | — |
| 5 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.82 | -10.64% | 3.9y | medium | 3d | -2.18% | 58.5 | → stable | high_vol |
| 6 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.37 | -5.73% | 2.5y | medium | 2d | -1.29% | 57.6 | ↑ narrowing | — |
| 7 | PSF | Prabhu Select Fund | 12.48 | 11.69 | -6.33% | 1.5y | high | 13d | -0.64% | 53.7 | ↓ widening | — |
| 8 | SLCF | Sanima Large Cap Fund | 9.94 | 9.16 | -7.85% | 1.1y | medium | 1d | -2.45% | 50.8 | ↓ widening | — |
| 9 | NICSF | NIC Asia Select-30 | 9.23 | 8.61 | -6.72% | 1.5y | medium | 10d | -2.12% | 42.0 | ↓ widening | high_vol |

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
| SFEF | -21.26% | liquidity:low; maturity:5.1y |
| SBCF | -20.46% | maturity:4.2y |
| LVF2 | -18.93% | maturity:6.7y |
| LUK | -17.67% | liquidity:low |
| SFMF | -15.31% | liquidity:low |
| KSY | -12.40% | liquidity:low; maturity:7.2y |
| NBF3 | -10.05% | maturity:4.7y |
| RSY | -9.75% | maturity:8.3y |
| NIBSF2 | -9.74% | liquidity:low; maturity:4.4y |
| RBBF40 | -9.73% | maturity:10.9y |
| GSY | -9.64% | maturity:8.0y |
| SAGF | -9.63% | maturity:6.9y |
| MNMF1 | -9.18% | maturity:8.0y |
| RMF2 | -8.99% | liquidity:low; maturity:6.4y |
| GBIMESY2 | -8.48% | maturity:8.6y |
| MMF1 | -8.30% | maturity:4.7y |
| NIBLGF | -7.71% | maturity:6.0y |
| C30MF | -7.69% | maturity:6.4y |
| NMBHF2 | -7.41% | maturity:8.2y |
| NIBLSTF | -7.20% | maturity:9.1y |
| KEF | -6.94% | maturity:4.2y |
| KDBY | -6.51% | maturity:5.6y |
| GIBF1 | -6.46% | liquidity:low; maturity:5.6y |
| PRSF | -6.20% | maturity:5.2y |
| MBLEF | -6.16% | maturity:10.2y |
| SIGS2 | -5.81% | liquidity:low |
| NSIF2 | -5.38% | maturity:5.7y |
| HLICF | -4.30% | liquidity:low; maturity:8.7y |
| SIGS3 | -2.81% | valuation:small_discount; maturity:6.3y |
| H8020 | 5.63% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 34
- NAV data age: median 17 days, max 582 days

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
