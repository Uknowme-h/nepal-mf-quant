# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-29 17:58*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-29 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 23 |
| Median Discount | -8.89% |
| CONSIDER | 8 |
| IGNORE | 31 |

> ⚠️ **NAV Staleness Warning**: 10 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 14 | 35.9% |
| -10% to -6% | 17 | 43.6% |
| -6% to -4% | 5 | 12.8% |
| -4% to 0% | 2 | 5.1% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | LUK | Laxmi Unnati Kosh | 11.66 | 9.70 | -16.81% | 3.6y | high | 1d | -1.17% | 72.8 | ↑ narrowing | — |
| 2 | SLCF | Sanima Large Cap Fund | 10.19 | 9.20 | -9.72% | 1.1y | medium | 8d | 0.89% | 57.7 | ↓ widening | — |
| 3 | SIGS2 | Siddhartha Investment Gro | 10.70 | 10.01 | -6.45% | 2.7y | high | 1d | 0.47% | 57.3 | ↓ widening | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.00 | -7.58% | 0.9y | high | 1d | 0.37% | 56.9 | ↓ widening | — |
| 5 | NICGF2 | NIC Asia Growth Fund 2 | 9.87 | 9.10 | -7.80% | 3.9y | medium | 1d | -2.18% | 51.9 | ↑ narrowing | high_vol |
| 6 | NICSF | NIC Asia Select-30 | 9.43 | 8.73 | -7.42% | 1.5y | medium | 8d | -0.74% | 51.1 | ↑ narrowing | high_vol |
| 7 | PSF | Prabhu Select Fund | 12.48 | 11.80 | -5.45% | 1.5y | medium | 11d | -0.64% | 46.0 | ↑ narrowing | — |
| 8 | NBF2 | Nabil Balanced Fund - 2 | 9.73 | 9.15 | -5.96% | 2.4y | medium | 3d | -0.51% | 42.6 | ↓ widening | — |

## IGNORE Summary

*31 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 3 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -20.82% | maturity:5.1y |
| LVF2 | -20.60% | maturity:6.7y |
| SBCF | -20.19% | liquidity:low; maturity:4.2y |
| SFMF | -12.83% | liquidity:low |
| GBIMESY2 | -12.18% | liquidity:low; maturity:8.6y |
| RMF2 | -11.94% | liquidity:low; maturity:6.4y |
| MNMF1 | -11.83% | maturity:8.0y |
| C30MF | -11.42% | liquidity:low; maturity:6.4y |
| GSY | -10.95% | maturity:8.0y |
| RSY | -10.75% | maturity:8.3y |
| RMF1 | -10.47% | liquidity:low |
| NICFC | -10.36% | liquidity:low |
| NIBLGF | -10.18% | maturity:6.1y |
| NIBSF2 | -9.84% | maturity:4.4y |
| KSY | -9.72% | liquidity:low; maturity:7.2y |
| SAGF | -9.72% | liquidity:low; maturity:6.9y |
| NBF3 | -9.55% | maturity:4.7y |
| NIBLSTF | -8.89% | maturity:9.1y |
| KDBY | -8.85% | maturity:5.6y |
| NICBF | -8.19% | liquidity:low |
| MBLEF | -8.08% | maturity:10.2y |
| KEF | -7.59% | maturity:4.2y |
| GIBF1 | -7.08% | maturity:5.6y |
| RBBF40 | -7.05% | maturity:10.9y |
| NMBHF2 | -6.62% | maturity:8.2y |
| MMF1 | -5.54% | maturity:4.7y |
| NSIF2 | -5.38% | maturity:5.7y |
| PRSF | -4.73% | maturity:5.2y |
| HLICF | -3.82% | valuation:small_discount; maturity:8.7y |
| SIGS3 | -2.53% | valuation:small_discount; maturity:6.3y |
| H8020 | 5.92% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 33
- NAV data age: median 44 days, max 579 days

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
