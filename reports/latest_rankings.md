# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-02 07:56*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-02 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 37 |
| At Premium (price ≥ NAV) | 2 |
| Deep Discount (≤ -8%) | 24 |
| Median Discount | -9.10% |
| CONSIDER | 9 |
| IGNORE | 30 |

> ⚠️ **NAV Staleness Warning**: 18 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 12 | 30.8% |
| -10% to -6% | 20 | 51.3% |
| -6% to -4% | 3 | 7.7% |
| -4% to 0% | 2 | 5.1% |
| ≥ 0% (premium) | 2 | 5.1% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | LUK | Laxmi Unnati Kosh | 11.66 | 9.68 | -16.98% | 3.7y | medium | 1d | -1.17% | 73.8 | ↑ narrowing | — |
| 2 | SIGS2 | Siddhartha Investment Gro | 10.70 | 9.90 | -7.48% | 2.7y | high | 1d | 0.47% | 69.4 | ↑ narrowing | — |
| 3 | SEF | Siddhartha Equity Fund | 10.82 | 10.10 | -6.65% | 0.9y | high | 19d | 0.37% | 63.3 | ↑ narrowing | — |
| 4 | PSF | Prabhu Select Fund | 12.40 | 11.71 | -5.56% | 1.6y | high | 1d | 3.33% | 61.8 | ↑ narrowing | — |
| 5 | SLCF | Sanima Large Cap Fund | 10.19 | 9.21 | -9.62% | 1.2y | medium | 5d | 0.89% | 60.9 | ↓ widening | — |
| 6 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.15 | -10.47% | 1.6y | medium | 2d | 0.10% | 60.1 | → stable | high_vol |
| 7 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.90 | -9.83% | 4.0y | medium | 2d | -2.18% | 53.9 | → stable | high_vol |
| 8 | NICSF | NIC Asia Select-30 | 9.43 | 8.86 | -6.04% | 1.6y | medium | 28d | -0.74% | 52.3 | ↑ narrowing | high_vol |
| 9 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.00 | -9.46% | 2.5y | high | 6d | -1.29% | 49.7 | ↓ widening | — |

## IGNORE Summary

*30 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 4 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -22.48% | liquidity:low; maturity:5.2y |
| LVF2 | -20.51% | liquidity:low; maturity:6.8y |
| SBCF | -20.11% | liquidity:low; maturity:4.3y |
| SFMF | -12.83% | liquidity:low |
| RMF2 | -10.98% | maturity:6.5y |
| GSY | -10.95% | maturity:8.1y |
| GBIMESY2 | -10.82% | liquidity:low; maturity:8.6y |
| KSY | -10.70% | maturity:7.3y |
| RBBF40 | -10.47% | maturity:10.9y |
| MNMF1 | -10.45% | liquidity:low; maturity:8.1y |
| NIBLGF | -9.88% | maturity:6.1y |
| NIBSF2 | -9.74% | maturity:4.5y |
| MMF1 | -9.45% | maturity:4.8y |
| RSY | -9.42% | liquidity:low; maturity:8.4y |
| NIBLSTF | -9.10% | maturity:9.2y |
| MBLEF | -8.95% | maturity:10.3y |
| NMBHF2 | -8.82% | maturity:8.2y |
| NBF3 | -8.59% | maturity:4.8y |
| KDBY | -8.13% | maturity:5.7y |
| NICBF | -7.99% | liquidity:low |
| NBF2 | -7.87% | liquidity:low |
| C30MF | -7.85% | maturity:6.5y |
| NSIF2 | -6.05% | maturity:5.8y |
| SAGF | -6.00% | maturity:7.0y |
| GIBF1 | -5.87% | maturity:5.7y |
| KEF | -5.86% | maturity:4.3y |
| PRSF | -3.20% | valuation:small_discount; maturity:5.3y |
| SIGS3 | -2.71% | valuation:small_discount; liquidity:low; maturity:6.4y |
| HLICF | 0.12% | valuation:premium; maturity:8.8y |
| H8020 | 2.42% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 38
- NAV data age: median 17 days, max 552 days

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
