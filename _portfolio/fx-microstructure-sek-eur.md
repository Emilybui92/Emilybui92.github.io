---
title: "Who Pays Wider FX Execution Spreads?"
excerpt: "Observational study of SEK/EUR customer transaction prices versus an Olsen reference midpoint. Corporate and Individual customers show markedly wider execution-spread proxies than Financial and Treasury customers."
collection: portfolio
permalink: /projects/fx-microstructure-sek-eur/
date: 2026-11-22
---

**Brandeis University | FX Microstructure Research**  
First draft · November 2026  
Collaborative empirical project (with research deck and Python analysis)

## Overview

This observational study examines whether different types of customers face systematically different execution costs in the SEK/EUR foreign-exchange market. Using more than 100,000 eligible customer transactions from reporting banks (2001–2004), we measure how far each trade price sits from a contemporaneous reference midpoint.

**Primary finding:** Corporate customers exhibit substantially wider execution-spread proxies than Financial customers. The gap remains large and statistically significant even after controlling for bank-day conditions, trade size, trade direction, and quoted market spreads. The gap also narrows as trade size increases.

## Key Results (from the research pipeline)

| Metric | Value |
|--------|-------|
| Eligible external customer trades | 109,049 |
| Median spread proxy – Corporate | 30.86 bps |
| Median spread proxy – Financial | 4.34 bps |
| Unadjusted median gap | +26.52 bps |
| Controlled fixed-effects Corporate coefficient | ≈ +26 bps |
| Corporate × log(size) interaction | ≈ −9.8 (gap narrows with size) |
| Within-group median gap (comparable bank-day-size cells) | +34.66 bps |

Corporate and Individual customers form a high-proxy cluster; Financial and Treasury customers form a low-proxy cluster.

## Outcome Definition

Execution-spread proxy (basis points):

$$\text{SpreadProxy}_i = 2 \times 10{,}000 \times \frac{|\text{Price}_i - \text{Mid}_i|}{\text{Mid}_i}$$

The factor of 2 converts a one-sided absolute deviation into a full-spread equivalent. The midpoint is an Olsen minute average (benchmark proxy, not an executable quote). Timestamp alignment has not been independently verified.

## Empirical Strategy (15-step workflow)

1. Sample construction and descriptive statistics  
2. Welch two-sample test (Corporate vs Financial)  
3. Four-group ANOVA / distributional comparison  
4. Raw OLS with Financial as reference  
5. Bank × trading-day fixed effects  
6. Controlled fixed-effects regression (size, side, Reuters spread)  
7. Customer type × log trade-size interaction  
8. Common-support analysis (bank-day-size overlap)  
9. Within-group median differences  
10. Robustness to outliers, missingness, and trimming  
11–14. Benchmark validity and alternative midpoint checks  
15. Synthesis and limitations

## Interpretation and Caveats

- The proxy is **not** a directly observed quoted spread.  
- Results show persistent associations, **not** proof of discriminatory pricing, causality, or dealer profit.  
- Intra-minute benchmark inconsistencies and unverified timestamp alignment are important measurement limitations.  
- Customer category is an explanatory correlate rather than a causal treatment.

## Materials

- Integrated empirical research report (32-page synthesis)  
- Research presentation deck  
- Supporting Python analysis figures and model outputs  

*This page summarizes the first-draft research. Full code, data, and refined results will be linked as they become public.*
