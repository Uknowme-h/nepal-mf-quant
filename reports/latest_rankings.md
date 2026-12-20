# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-20 15:43*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-18 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 21 |
| Median Discount | -8.55% |
| CONSIDER | 9 |
| IGNORE | 30 |

> ⚠️ **NAV Staleness Warning**: 10 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 14 | 35.9% |
| -10% to -6% | 18 | 46.2% |
| -6% to -4% | 6 | 15.4% |
| -4% to 0% | 0 | 0.0% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | LUK | Laxmi Unnati Kosh | 11.66 | 9.70 | -16.81% | 3.7y | high | 2d | -1.17% | 71.4 | → stable | — |
| 2 | SLCF | Sanima Large Cap Fund | 10.19 | 9.40 | -7.75% | 1.2y | medium | 5d | 0.89% | 70.8 | ↑ narrowing | — |
| 3 | PSF | Prabhu Select Fund | 12.56 | 11.87 | -5.49% | 1.5y | high | 8d | 1.29% | 63.1 | ↑ narrowing | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.13 | -6.38% | 0.9y | high | 4d | 0.37% | 61.9 | ↑ narrowing | — |
| 5 | SIGS2 | Siddhartha Investment Gro | 10.70 | 9.90 | -7.48% | 2.7y | medium | 1d | 0.47% | 61.0 | → stable | — |
| 6 | NICFC | NIC Asia Flexi Cap Fund | 9.94 | 9.20 | -7.44% | 2.5y | medium | 5d | -1.29% | 56.9 | ↑ narrowing | — |
| 7 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.15 | -10.47% | 1.6y | medium | 3d | 0.10% | 55.2 | → stable | high_vol |
| 8 | NICSF | NIC Asia Select-30 | 9.43 | 8.80 | -6.68% | 1.6y | medium | 5d | -0.74% | 52.8 | ↑ narrowing | high_vol |
| 9 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 8.82 | -10.64% | 3.9y | medium | 4d | -2.18% | 41.7 | ↓ widening | high_vol |

## IGNORE Summary

*30 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 7 |
| valuation | 1 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -20.38% | maturity:5.2y |
| SBCF | -20.19% | maturity:4.3y |
| LVF2 | -19.46% | maturity:6.7y |
| SFMF | -14.16% | liquidity:low |
| KSY | -11.71% | liquidity:low; maturity:7.2y |
| MNMF1 | -11.24% | maturity:8.0y |
| GSY | -11.14% | maturity:8.1y |
| RMF2 | -11.08% | maturity:6.4y |
| GBIMESY2 | -11.01% | liquidity:low; maturity:8.6y |
| NIBSF2 | -10.24% | maturity:4.5y |
| SAGF | -10.12% | maturity:7.0y |
| RBBF40 | -9.98% | maturity:10.9y |
| NIBLGF | -9.68% | maturity:6.1y |
| NMBHF2 | -9.68% | maturity:8.2y |
| NIBLSTF | -9.00% | liquidity:low; maturity:9.2y |
| NICBF | -8.99% | liquidity:low |
| KEF | -8.55% | maturity:4.2y |
| MBLEF | -8.08% | maturity:10.3y |
| KDBY | -7.95% | maturity:5.6y |
| C30MF | -7.65% | maturity:6.4y |
| NBF3 | -7.64% | maturity:4.8y |
| PRSF | -6.80% | maturity:5.2y |
| NBF2 | -6.47% | liquidity:low |
| RSY | -6.09% | maturity:8.4y |
| NSIF2 | -5.38% | maturity:5.7y |
| GIBF1 | -4.94% | maturity:5.6y |
| MMF1 | -4.62% | maturity:4.7y |
| SIGS3 | -4.33% | liquidity:low; maturity:6.4y |
| HLICF | -4.29% | maturity:8.8y |
| H8020 | 3.23% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 35
- NAV data age: median 35 days, max 570 days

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
