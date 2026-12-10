# Nepal MF Quant — Full Analysis Report

*Generated: 2026-12-10 00:53*

## Market Overview

| Metric | Value |
|--------|-------|
| Analysis Date | 2026-12-09 |
| Funds Tracked | 39 |
| At Discount (price < NAV) | 38 |
| At Premium (price ≥ NAV) | 1 |
| Deep Discount (≤ -8%) | 23 |
| Median Discount | -8.38% |
| CONSIDER | 6 |
| IGNORE | 33 |

> ⚠️ **NAV Staleness Warning**: 18 fund(s) have NAV data older than 45 days. Discount calculations may be less reliable.

## Discount Distribution

| Discount Range | Count | % of Universe |
|---------------|-------|---------------|
| < -10% | 7 | 17.9% |
| -10% to -6% | 24 | 61.5% |
| -6% to -4% | 4 | 10.3% |
| -4% to 0% | 3 | 7.7% |
| ≥ 0% (premium) | 1 | 2.6% |

## CONSIDER Candidates

| # | Symbol | Name | NAV | LTP | Discount | Maturity | Liquidity | Streak | NAV Δ | Score | Trend | Risk |
|---|--------|------|-----|-----|----------|----------|-----------|--------|-------|-------|-------|------|
| 1 | LUK | Laxmi Unnati Kosh | 11.66 | 9.70 | -16.81% | 3.7y | medium | 3d | -1.17% | 71.9 | ↑ narrowing | — |
| 2 | RMF1 | RBB Mutual Fund 1 | 10.22 | 9.20 | -9.98% | 1.6y | high | 4d | 0.10% | 70.9 | ↑ narrowing | high_vol |
| 3 | SFMF | Sunrise First Mutual Fund | 11.30 | 9.70 | -14.16% | 2.9y | medium | 1d | -2.04% | 59.2 | ↓ widening | — |
| 4 | SEF | Siddhartha Equity Fund | 10.82 | 10.06 | -7.02% | 0.9y | medium | 21d | 0.37% | 55.4 | → stable | — |
| 5 | PSF | Prabhu Select Fund | 12.40 | 11.70 | -5.65% | 1.5y | high | 3d | 3.33% | 55.3 | ↓ widening | — |
| 6 | NBF2 | Nabil Balanced Fund - 2 | 9.78 | 9.10 | -6.95% | 2.5y | high | 2d | -3.26% | 53.0 | → stable | — |

## IGNORE Summary

*33 funds are flagged IGNORE. Top reasons:*

| Gate Failed | Count |
|-------------|-------|
| maturity | 27 |
| liquidity | 10 |
| valuation | 4 |

<details>
<summary>Full IGNORE list (click to expand)</summary>

| Symbol | Discount | Reason |
|--------|----------|--------|
| SFEF | -20.21% | liquidity:low; maturity:5.2y |
| LVF2 | -20.16% | liquidity:low; maturity:6.7y |
| SBCF | -20.02% | maturity:4.3y |
| GSY | -11.24% | maturity:8.1y |
| KSY | -11.20% | liquidity:low; maturity:7.3y |
| RMF2 | -9.84% | maturity:6.5y |
| RBBF40 | -9.69% | maturity:10.9y |
| SLCF | -9.52% | liquidity:low |
| MNMF1 | -9.47% | maturity:8.0y |
| NIBSF2 | -9.33% | maturity:4.5y |
| NICFC | -9.26% | liquidity:low |
| NIBLSTF | -9.10% | maturity:9.2y |
| NIBLGF | -9.08% | maturity:6.1y |
| C30MF | -9.04% | maturity:6.4y |
| NICGF2 | -8.61% | liquidity:low |
| NICBF | -8.49% | liquidity:low |
| GBIMESY2 | -8.38% | maturity:8.6y |
| KDBY | -8.31% | maturity:5.6y |
| NICSF | -8.17% | liquidity:low |
| NBF3 | -8.09% | maturity:4.8y |
| SIGS2 | -7.85% | liquidity:low |
| SAGF | -7.80% | liquidity:low; maturity:7.0y |
| MBLEF | -7.60% | maturity:10.3y |
| MMF1 | -6.98% | maturity:4.8y |
| RSY | -6.85% | maturity:8.4y |
| NMBHF2 | -6.54% | maturity:8.2y |
| KEF | -5.38% | maturity:4.3y |
| SIGS3 | -5.23% | maturity:6.4y |
| PRSF | -4.10% | maturity:5.3y |
| HLICF | -3.36% | valuation:small_discount; maturity:8.8y |
| NSIF2 | -2.33% | valuation:small_discount; maturity:5.7y |
| GIBF1 | -2.14% | valuation:small_discount; maturity:5.6y |
| H8020 | 4.13% | valuation:premium; maturity:6.8y |

</details>

## Data Quality

- Symbols checked: 49
- Symbols with issues: 31
- NAV data age: median 25 days, max 560 days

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
