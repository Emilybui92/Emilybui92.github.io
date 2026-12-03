---
layout: single
title: "Who Pays Wider FX Execution Spreads?"
excerpt: "Work in progress · Empirical evidence from 109,049 SEK/EUR customer transactions."
collection: portfolio
permalink: /projects/fx-microstructure-sek-eur/
date: 2026-11-22
---

**WORK IN PROGRESS · UNPUBLISHED RESEARCH · NOVEMBER 2026**

### Research question

Do Corporate customers face systematically wider execution-spread proxies than Financial customers in the SEK/EUR foreign exchange market? How much of the difference persists after accounting for transaction size, dealer-day conditions, trade direction and market liquidity?

This collaborative empirical project at Brandeis University explores customer heterogeneity in OTC foreign exchange markets, drawing on the customer-order-flow literature, including Osler, Mende and Menkhoff (2011).

### Research Materials — Full Report &amp; Presentation

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,230px),1fr));gap:20px;margin:20px 0;" markdown="0">
<a href="/SEK_EUR_FX_Microstructure_Updated_Exact_Results.pdf" target="_blank" rel="noopener" style="display:block;border:1px solid #d9e2eb;border-radius:9px;overflow:hidden;text-decoration:none;">
<div style="height:245px;background:#f2f5f8;padding:12px;display:flex;align-items:center;justify-content:center;">
{% assign cover = site.static_files | where: "path", "/FX_Report_Cover.png" | first %}
{% if cover %}<img src="/FX_Report_Cover.png" alt="First page of FX research report" style="width:100%;height:100%;object-fit:contain;">{% else %}<span style="color:#28598b;font-weight:600;">Who Pays Wider FX Execution Spreads? · PDF</span>{% endif %}
</div><div style="padding:15px;"><strong>Full Research Report</strong><p style="margin:5px 0;">15-step empirical analysis · PDF</p><span>Open report ↗</span></div></a>
<a href="/FX_Spread_Deck_11.21.26.pptx" download style="display:block;border:1px solid #d9e2eb;border-radius:9px;overflow:hidden;text-decoration:none;">
<div style="height:245px;background:#f2f5f8;padding:12px;display:flex;align-items:center;justify-content:center;">
{% assign cover = site.static_files | where: "path", "/FX_Slide_Cover.png" | first %}
{% if cover %}<img src="/FX_Slide_Cover.png" alt="First slide of FX research presentation" style="width:100%;height:100%;object-fit:contain;">{% else %}<span style="color:#28598b;font-weight:600;">Who Pays Wider FX Execution Spreads? · PPTX</span>{% endif %}
</div><div style="padding:15px;"><strong>Research Presentation</strong><p style="margin:5px 0;">Methods, findings and figures · PPTX</p><span>Download presentation ↓</span></div></a>
</div>

Preliminary research · November 2026.

### Key findings

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:12px;margin:24px 0" markdown="0">
<div style="border:1px solid #ddd;padding:16px;border-radius:8px"><strong style="font-size:26px;color:#793e51">109,049</strong><br>Eligible trades</div>
<div style="border:1px solid #ddd;padding:16px;border-radius:8px"><strong style="font-size:26px;color:#793e51">25.98 bps</strong><br>Adjusted gap</div>
<div style="border:1px solid #ddd;padding:16px;border-radius:8px"><strong style="font-size:26px;color:#793e51">83,131</strong><br>Regression trades</div>
</div>

<figure style="margin:24px 0;max-width:580px" markdown="0">
<svg viewBox="0 0 340 152" width="100%" role="img" aria-label="Corporate median proxy 30.86 basis points; Financial 4.34 basis points">
<text x="4" y="18" fill="currentColor" font-size="13">Corporate · 30.86 bps</text><rect x="4" y="27" width="283" height="27" rx="4" fill="#793e51"/>
<text x="4" y="82" fill="currentColor" font-size="13">Financial · 4.34 bps</text><rect x="4" y="91" width="40" height="27" rx="4" fill="#8795a5"/>
<text x="4" y="146" fill="currentColor" font-size="11">Median full-spread-equivalent proxy (basis points)</text>
</svg><figcaption>Descriptive medians from the eligible sample; not adjusted regression estimates.</figcaption></figure>

- Corporate and Individual customers exhibit wider proxies than Financial and Treasury customers.
- The earlier matched-group analysis reports a median within-group gap of 34.66 bps across 274 bank-day-size groups. A later common-support analysis identifies 368 supported cells; these counts require reconciliation.
- The updated deck reports a controlled fixed-effects Corporate coefficient of +25.9832 bps (95% CI: 24.698–27.269) on a common regression sample of 83,131 trades. The Corporate × log(size) interaction is −9.8174. These are conditional mean estimates, not median differences.
- Alternative midpoint specifications produce similar coefficients.

| Customer type | Eligible trades | Median proxy (bps) | Median size |
|---|---:|---:|---:|
| Corporate | 70,161 | 30.86 | €275,000 |
| Financial | 24,863 | 4.34 | €526,000 |
| Treasury | 12,564 | 4.30 | €5,000,000 |
| Individuals | 1,461 | 33.25 | €209,000 |

### Data and methodology

The observational sample comprises external customer transactions in SEK/EUR from 2001–2004. The outcome is a full-spread-equivalent proxy, calculated as twice the absolute transaction-price deviation from an Olsen reference midpoint, expressed in basis points:

**Spread proxy = 20,000 × |trade price − reference midpoint| / reference midpoint.**

The 15-step Python research workflow includes descriptive distributions, Welch comparisons, ANOVA, OLS, bank-day fixed effects, controls for size, direction and Reuters quoted spread, customer-type-by-size interactions, common-support comparisons, outlier sensitivity and alternative benchmark checks.

### Interpretation and limitations

The results identify associations rather than causal effects. The proxy is not a directly observed executable quoted spread, a measure of dealer profit, or evidence of discriminatory pricing. Intra-minute benchmark inconsistencies and unverified timestamp alignment limit interpretation. Dealer inventory and customer information are not directly identified.

### Next steps

Validate benchmark timing, examine additional transaction characteristics and refine the economic interpretation of customer heterogeneity.

**Research status:** Preliminary report; not peer reviewed or published. This page is a portfolio summary of ongoing research, not a journal article. Transaction-level data and code are not hosted here.
