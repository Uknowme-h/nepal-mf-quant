# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-22 17:37*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-22 |
| Funds Tracked | 37 |
| At Discount (price < NAV) | 36 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 22 |
| Median Discount | -9.25% |
| CONSIDER | 10 |
| IGNORE | 27 |

> ⚠️ **NAV Staleness Warning**: 10 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 12 | 32.4% |
| -10% to -6% | 19 | 51.4% |
| -6% to -4% | 3 | 8.1% |
| -4% to 0% | 2 | 5.4% |
| ≥ 0% (premium) | 1 | 2.7% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | SEF | Siddhartha Equity Fund | 10.82 | 10.10 | -6.65% | 0.9y | high | 5d | 0.37% | 62.0 | → stable | — |
| 2 | LUK | Laxmi Unnati Kosh | 11.66 | 9.60 | -17.67% | 3.6y | medium | 3d | -1.17% | 61.4 | ↓ widening | — |
| 3 | SLCF | Sanima Large Cap Fund | 10.19 | 9.26 | -9.13% | 1.2y | medium | 6d | 0.89% | 61.1 | → stable | — |
| 4 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.13 | -10.67% | 1.6y | medium | 4d | 0.10% | 58.9 | → stable | high_vol |
| 5 | SIGS2 | Siddhartha Investment Gro | 10.70 | 10.00 | -6.54% | 2.7y | high | 2d | 0.47% | 53.4 | ↓ widening | — |
| 6 | PSF | Prabhu Select Fund | 12.56 | 11.67 | -7.09% | 1.5y | medium | 9d | 1.29% | 52.7 | → stable | — |
| 7 | NBF2 | Nabil Balanced Fund - 2 | 9.73 | 9.01 | -7.40% | 2.4y | medium | 1d | -0.51% | 52.3 | ↓ widening | — |
| 8 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.80 | -10.84% | 3.9y | medium | 5d | -2.18% | 47.3 | ↓ widening | high_vol |
| 9 | NICSF | NIC Asia Select-30 | 9.43 | 8.68 | -7.95% | 1.5y | medium | 6d | -0.74% | 47.2 | → stable | high_vol |
| 10 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.00 | -9.46% | 2.5y | medium | 6d | -1.29% | 46.1 | ↓ widening | — |

## IGNORE Summary

*27 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 26 |
| liquidity | 9 |
| valuation | 3 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| LVF2 | -20.60% | liquidity:low; maturity:6.7y |
| SFEF | -20.38% | liquidity:low; maturity:5.2y |
| SBCF | -19.66% | maturity:4.3y |
| SFMF | -14.51% | liquidity:low |
| RMF2 | -11.84% | liquidity:low; maturity:6.4y |
| KSY | -11.71% | liquidity:low; maturity:7.2y |
| GBIMESY2 | -11.31% | maturity:8.6y |
| GSY | -10.95% | maturity:8.0y |
| MNMF1 | -10.75% | maturity:8.0y |
| NMBHF2 | -9.88% | maturity:8.2y |
| NIBSF2 | -9.74% | maturity:4.4y |
| C30MF | -9.63% | maturity:6.4y |
| NIBLSTF | -9.52% | maturity:9.1y |
| SAGF | -9.43% | liquidity:low; maturity:6.9y |
| NBF3 | -9.25% | maturity:4.8y |
| MBLEF | -8.85% | maturity:10.3y |
| KDBY | -8.04% | maturity:5.6y |
| RBBF40 | -7.44% | maturity:10.9y |
| KEF | -7.30% | maturity:4.2y |
| GIBF1 | -6.99% | liquidity:low; maturity:5.6y |
| PRSF | -6.14% | maturity:5.2y |
| RSY | -5.90% | maturity:8.4y |
| HLICF | -5.56% | maturity:8.7y |
| NSIF2 | -4.82% | maturity:5.7y |
| SIGS3 | -3.79% | valuation:small_discount; liquidity:low; maturity:6.4y |
| MMF1 | -3.49% | valuation:small_discount; maturity:4.7y |
| H8020 | 3.23% | valuation:premium; liquidity:low; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 30
- NAV data age: median 37 days, max 572 days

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
