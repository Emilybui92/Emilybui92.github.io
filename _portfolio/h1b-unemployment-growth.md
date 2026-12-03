---
layout: single
title: "H-1B Visas, Unemployment and Economic Growth"
excerpt: "An empirical macroeconomic study of U.S. visa issuance intensity, unemployment and real GDP growth, FY1993–2024."
collection: portfolio
permalink: /projects/h1b-unemployment-growth/
---
**ACADEMIC TEAM PROJECT · BRANDEIS UNIVERSITY · 2026 · UNPUBLISHED**

### Research question

How is H-1B visa issuance intensity associated with U.S. unemployment and real GDP growth? This project examines whether the historical aggregate data support a relationship between skilled immigration and macroeconomic outcomes.

### Research Presentation

<div style="max-width:620px;margin:20px 0;border:1px solid #d9e2eb;border-radius:9px;overflow:hidden;" markdown="0">
<a href="/Stats%20Project%20Slide%20Deck%20%284%29.pdf" target="_blank" rel="noopener" style="display:block;text-decoration:none;">
<img src="/H1B_Cover.png" alt="H-1B visas, unemployment and economic growth — presentation cover" style="display:block;width:100%;height:auto;" onerror="this.style.display='none'">
<div style="padding:16px;"><strong>H-1B Visas, Unemployment and Economic Growth</strong><p style="margin:5px 0;">Full research presentation · PDF</p><span class="btn">Open Full Presentation (PDF) ↗</span></div>
</a></div>

### Data and research design

The dataset contains 32 annual observations covering FY1993–2024. Visa issuance figures come from the U.S. Department of State; labor force and unemployment from BLS; real GDP from BEA; and the federal funds rate from the Federal Reserve via FRED. Monthly and quarterly observations are aligned to the federal fiscal year (October–September).

H-1B intensity is defined as visas issued per 1,000 labor-force participants, lagged by one fiscal year. Two OLS models estimated in R relate this measure to unemployment and real GDP growth, controlling for the federal funds rate and a COVID indicator for FY2020–21.

### Results

<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(135px,1fr));gap:12px;margin:24px 0" markdown="0">
<div style="border:1px solid #ddd;padding:16px;border-radius:8px"><strong style="font-size:25px;color:#793e51">32</strong><br>Annual observations</div>
<div style="border:1px solid #ddd;padding:16px;border-radius:8px"><strong style="font-size:25px;color:#793e51">−1.927</strong><br>Baseline unemployment coefficient</div>
<div style="border:1px solid #ddd;padding:16px;border-radius:8px"><strong style="font-size:25px;color:#793e51">0.845</strong><br>Unemployment p-value with trend</div>
</div>

| Outcome | Baseline coefficient | 95% confidence interval | p-value | Adjusted R² |
|---|---:|---|---:|---:|
| Unemployment | −1.927 | [−3.52, −0.33] | 0.019 | 0.380 |
| Real GDP growth | −1.446 | [−3.28, 0.39] | 0.118 | 0.153 |

<figure style="margin:24px 0;max-width:700px" markdown="0">
<svg viewBox="0 0 420 155" width="100%" role="img" aria-label="Baseline OLS confidence intervals: unemployment negative interval; GDP growth interval crosses zero">
<line x1="348" y1="12" x2="348" y2="120" stroke="#888" stroke-dasharray="4 4"/>
<text x="4" y="35" fill="currentColor" font-size="12">Unemployment</text><line x1="151" y1="31" x2="330" y2="31" stroke="#793e51" stroke-width="3"/><circle cx="240" cy="31" r="5" fill="#793e51"/>
<text x="4" y="82" fill="currentColor" font-size="12">GDP growth</text><line x1="164" y1="78" x2="370" y2="78" stroke="#65798d" stroke-width="3"/><circle cx="267" cy="78" r="5" fill="#65798d"/>
<line x1="124" y1="120" x2="404" y2="120" stroke="#888"/>
<g fill="currentColor" font-size="10" text-anchor="middle"><text x="124" y="136">−4</text><text x="180" y="136">−3</text><text x="236" y="136">−2</text><text x="292" y="136">−1</text><text x="348" y="136">0</text><text x="404" y="136">1</text></g>
</svg><figcaption>Baseline OLS coefficients on prior-year H-1B intensity and conventional 95% confidence intervals. Source: project presentation, slides 8–10.</figcaption></figure>

A 0.1-unit increase in prior-year visa intensity is associated with approximately 0.19 percentage points lower unemployment in the baseline model. This association is not robust to a time trend. The baseline GDP growth coefficient is statistically inconclusive.

### Robustness and diagnostics

| Specification | Unemployment coefficient (p) | GDP growth coefficient (p) |
|---|---:|---:|
| Baseline | −1.93 (0.019) | −1.45 (0.118) |
| Add time trend | −0.20 (0.845) | −2.50 (0.057) |
| Exclude FY2020–21 | −2.10 (0.012) | −1.06 (0.205) |
| Exclude FY2009 | −1.89 (0.020) | −1.56 (0.025) |

Adding a time trend improves unemployment model fit (nested F-test p = 0.0233). Residual patterns suggest possible serial dependence, so conventional OLS inference warrants caution. GDP results are sensitive to the Great Recession observation.

### Conclusion and future research

The study does not establish a robust association between higher visa intensity and higher national unemployment, nor a robust association with GDP growth. It cannot establish causality or rule out adverse effects for particular groups. National unemployment includes citizens and noncitizens, visa issuance is not the stock of employed H-1B workers, and the sample is small.

Future work could examine citizen-specific outcomes using CPS data, strengthen inference for serial correlation, explore policy-based identification, and investigate AI adoption and OPT-to-H-1B hiring using more recent data. AI is not a regressor in the current historical model.

**Tools:** R (lm), Excel, OLS, hypothesis testing, nested F-tests, residual diagnostics, time-series data preparation.

**Research material:** *H-1B Visas, Unemployment and Economic Growth*, team presentation (2026). Unpublished academic project.
