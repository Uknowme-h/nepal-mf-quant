# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-27 17:01*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-23 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 26 |
| Median Discount | -9.20% |
| CONSIDER | 6 |
| IGNORE | 33 |

> ⚠️ **NAV Staleness Warning**: 10 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 12 | 30.8% |
| -10% to -6% | 17 | 43.6% |
| -6% to -4% | 7 | 17.9% |
| -4% to 0% | 2 | 5.1% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | SFMF | Sunrise First Mutual Fund | 11.30 | 9.85 | -12.83% | 2.9y | medium | 1d | -2.04% | 76.8 | ↑ narrowing | — |
| 2 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.25 | -9.49% | 1.6y | medium | 5d | 0.10% | 61.8 | ↑ narrowing | high_vol |
| 3 | SLCF | Sanima Large Cap Fund | 10.19 | 9.22 | -9.52% | 1.2y | medium | 7d | 0.89% | 61.4 | ↓ widening | — |
| 4 | NBF2 | Nabil Balanced Fund - 2 | 9.73 | 9.25 | -4.93% | 2.4y | high | 2d | -0.51% | 58.0 | ↑ narrowing | — |
| 5 | NICSF | NIC Asia Select-30 | 9.43 | 8.65 | -8.27% | 1.5y | medium | 7d | -0.74% | 49.7 | ↑ narrowing | high_vol |
| 6 | PSF | Prabhu Select Fund | 12.48 | 11.75 | -5.85% | 1.5y | medium | 10d | -0.64% | 46.5 | ↑ narrowing | — |

## IGNORE Summary

*33 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 3 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -20.56% | liquidity:low; maturity:5.1y |
| LVF2 | -18.93% | maturity:6.7y |
| SBCF | -18.87% | maturity:4.3y |
| LUK | -17.67% | liquidity:low |
| NIBSF2 | -12.27% | maturity:4.4y |
| NIBLSTF | -11.51% | maturity:9.1y |
| RMF2 | -11.08% | maturity:6.4y |
| GSY | -11.05% | maturity:8.0y |
| KSY | -10.71% | liquidity:low; maturity:7.2y |
| GBIMESY2 | -10.33% | maturity:8.6y |
| MNMF1 | -10.26% | maturity:8.0y |
| NICFC | -9.76% | liquidity:low |
| NIBLGF | -9.68% | maturity:6.1y |
| C30MF | -9.63% | maturity:6.4y |
| NICGF2 | -9.52% | liquidity:low |
| MBLEF | -9.24% | liquidity:low; maturity:10.3y |
| RBBF40 | -9.20% | maturity:10.9y |
| NMBHF2 | -9.09% | maturity:8.2y |
| SEF | -8.69% | liquidity:low |
| SAGF | -8.45% | maturity:6.9y |
| NBF3 | -8.34% | maturity:4.8y |
| KDBY | -8.04% | maturity:5.6y |
| GIBF1 | -6.99% | maturity:5.6y |
| NICBF | -6.69% | liquidity:low |
| SIGS2 | -6.54% | liquidity:low |
| RSY | -5.99% | maturity:8.4y |
| PRSF | -5.83% | maturity:5.2y |
| NSIF2 | -4.92% | maturity:5.7y |
| KEF | -4.61% | maturity:4.2y |
| HLICF | -4.52% | maturity:8.7y |
| SIGS3 | -3.79% | valuation:small_discount; liquidity:low; maturity:6.4y |
| MMF1 | -2.46% | valuation:small_discount; maturity:4.7y |
| H8020 | 2.78% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 26
- NAV data age: median 42 days, max 577 days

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
