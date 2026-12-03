---
layout: single
title: "S&P 500 — Value-at-Risk & Stress Testing"
excerpt: "Independent Python market risk research comparing three VaR models, COVID-19 stress losses and forward-looking AI, Fed and macroeconomic scenarios."
collection: portfolio
permalink: /projects/sp500-value-at-risk/
date: 2026-12-03
---

<p class="eyebrow">Independent quantitative research · 2019–2026 research scope</p>

## Project overview

A Python-based equity market risk engine comparing Historical Simulation, Parametric VaR and Monte Carlo VaR at 95% and 99% confidence levels, with a Kupiec coverage diagnostic.

## Research scope

- Original Python code: S&P 500 daily prices, January 2019–July 2026 (requested data window).
- Executed case study in the presentation: February–June 2020, using historical S&P 500 data from FRED.
- Market commentary: annual price performance through December 2, 2026, and conditional near-term AI, monetary policy and macroeconomic scenarios.

## Key findings

The crisis-window results illustrate the sensitivity of tail-risk estimates to distributional assumptions. Historical 99% VaR exceeded Gaussian parametric VaR in this sample; realized losses could exceed both estimates. The original full-sample coverage test is not independent out-of-sample validation.

VaR estimates downside loss quantiles rather than the direction of future market returns. The outlook scenarios are hypothetical sensitivities, not validated forecasts or investment recommendations.

## Presentation & source code

<div class="actions" markdown="0">
<a class="btn" href="/S%26P%20500%20Value%20at%20Risk%20Testing%20%281%29.pdf" target="_blank" rel="noopener">View Research PDF ↗</a>
<a class="btn" href="https://github.com/Emilybui92/Value_at_Risk" target="_blank" rel="noopener">View Python Source Code ↗</a>
</div>

## Technical focus

Python · NumPy · pandas · SciPy · yfinance · Historical VaR · Monte Carlo simulation · Kupiec test · Stress testing · Model risk
