---
layout: single
title: "Resume"
permalink: /resume/
---
{% assign resume_pdf = site.static_files | where: "path", "/Emily_Bui_Resume (1).pdf" | first %}
{% if resume_pdf %}
<script>window.location.replace({{ resume_pdf.path | relative_url | replace: ' ', '%20' | replace: '(', '%28' | replace: ')', '%29' | jsonify }});</script>
<div class="actions" markdown="0"><a class="btn" href="{{ resume_pdf.path | relative_url | replace: ' ', '%20' | replace: '(', '%28' | replace: ')', '%29' }}">Open Resume PDF</a></div>
{% else %}
<p class="eyebrow">Emily Bui · Quantitative Finance &amp; Market Risk</p>

<div class="actions" markdown="0"><a class="btn" href="https://www.linkedin.com/in/emilybuii/">LinkedIn ↗</a><a class="btn" href="/experience/">Experience →</a></div>

## Education

**Brandeis University** · M.S. Business Analytics · Expected December 2027

**University of South Florida** · B.S. Economics & Quantitative Econometrics and Business · Finance minor · May 2026

## Professional experience

- **Keystone Equities, LLC** — Real Estate Fellowship · Jan–Mar 2026
- **Arena Investors, LP** — Quantitative Market Risk & Treasury Summer Analyst · May–Aug 2025
- **Berkman Woods** — Private Equity Summer Analyst · May–Aug 2023

## Research

- [FX Market Microstructure — SEK/EUR](/projects/fx-microstructure-sek-eur/)
- [H-1B Visas, Unemployment and Economic Growth](/projects/h1b-unemployment-growth/)

## Technical skills

Python · R · SQL · Excel · Tableau · Aladdin · Econometrics · Risk analytics · Financial modeling


{% endif %}
