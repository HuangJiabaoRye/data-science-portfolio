# HUANG JIABAO (UC316512)

Hi, I'm Jiabao, a senior undergraduate at the University of Macau studying
data science and information visualization. I turn raw datasets into honest,
readable visual stories — from the cleaning decisions to the final chart.

## Technical skills

- **Languages & tools:** Python (pandas, NumPy, matplotlib, seaborn),
  Streamlit, Jupyter, Git, conda environments
- **Data:** cleaning & wrangling, missing-value strategy, feature
  engineering, exploratory analysis, aggregation (groupby / pivot tables)
- **Visualization:** colourblind-safe design systems, Alberto Cairo's
  guidelines (truthful / functional / beautiful / insightful), interactive
  dashboards
- **Communication:** reproducible notebooks, technical reports (APA),
  presentations

---

# Project showcase — Hit or Miss: Visualizing What Makes a Film a Success

**Research question:** What does a century of film metadata reveal about
what makes a film a hit — and how can that story be told honestly in
charts?

**Dataset:** the TMDB 5000 Movie Dataset (Kaggle) — 4,803 films from
1916–2017; 4,794 kept after cleaning (99.8% retention). Public research
data, used for coursework.

**Workflow:** a six-stage data-science pipeline — planning, collection,
cleaning, exploratory analysis, production, documentation (model building
descoped in the final revision). Every claim below is reproducible from the
notebook in the [project repository](#repository).

---

## The analysis, stage by stage — all 11 figures

### S4 · The shape of the data

<img src="images/fig1_rating_distribution.png" width="680" alt="Fig 1: rating distribution">

**Fig 1 — Hits are rare by construction.** Audience ratings concentrate
around 6; only **20.6%** of films ever reach the 7.0 "hit" line.

<img src="images/fig2_budget_revenue_distribution.png" width="680" alt="Fig 2: budget and revenue distributions">

**Fig 2 — The money data is heavily right-skewed.** Budgets and revenues
span orders of magnitude, which is why every money chart uses a declared
log scale.

### S4 · What separates hits

<img src="images/fig3_top_genres.png" width="680" alt="Fig 3: top genres">

**Fig 3 — Drama and Comedy dominate the catalogue; History and War rate
highest.** The market makes what audiences watch most, not what they rate
best.

<img src="images/fig4_roi_by_genre.png" width="680" alt="Fig 4: ROI by genre">

**Fig 4 — Animation turns small budgets into the best returns.** Median
return on investment of **+1.3** — the typical animated film returns 2.3
times its budget.

### S4 · Time, timing, runtime

<img src="images/fig5_rating_by_decade.png" width="680" alt="Fig 5: rating by decade">

**Fig 5 — Mean rating drifts slowly down by decade** — 6.9 in the 1960s to
5.9 in the 2010s — always near 6.

<img src="images/fig6_rating_by_season.png" width="680" alt="Fig 6: rating by season">

**Fig 6 — Release season barely moves ratings** (spread 0.19 points).

<img src="images/fig7_runtime_vs_rating.png" width="680" alt="Fig 7: runtime vs rating">

**Fig 7 — Runtime has only a gentle U-shape.** Very short and very long
films rate slightly lower.

### S4 · Does money buy success?

<img src="images/fig8_budget_vs_revenue.png" width="680" alt="Fig 8: budget vs revenue — the flagship visual">

**Fig 8 — Money does not buy success.** Every point is a film; the dashed
line is break-even. Blue films turned a profit, red films lost money — and
red dots sit below the line at *every* budget level. 64.8% of films with a
reported budget are profitable — a coin-flip plus, not a guarantee.

### S4 · What correlates with rating?

<img src="images/fig9_correlation_heatmap.png" width="680" alt="Fig 9: correlation heatmap">

**Fig 9 — Audience pull beats money.** Popularity (**r = 0.27**) and vote
count (**r = 0.31**) correlate with rating far more strongly than budget
(**r = 0.09**). Honest caveat: those signals accrue partly after release,
so this is a trajectory pattern, not a pre-release forecast.

### S4 · The leaders and the hit landscape

<img src="images/fig10_top_grossing.png" width="680" alt="Fig 10: top-grossing films">

**Fig 10 — The top ten films grossed 20–70× their budgets.** Spectacular
outliers, not the norm.

<img src="images/fig11_hit_share_heatmap.png" width="680" alt="Fig 11: hit share by decade and season">

**Fig 11 — Hits are getting rarer.** The share of films rated 7.0+ drifted
down from ~0.4 in the 1980s to ~0.15 in the 2010s, in every season.

---

## The five findings this story tells

1. Ratings concentrate near 6 — only **20.6%** of films become hits.
2. **Money does not buy success** — losses occur at every budget level.
3. **Audience pull beats money** — popularity 0.27 and vote count 0.31 vs
   budget 0.09.
4. **Animation** delivers the best median ROI (+1.3).
5. **Hits are getting rarer** — the 7.0+ share fell from ~0.4 to ~0.15.

## Visual design

All figures are drawn by one code-level design system: a validated
colourblind-safe palette, one measure per axis, declared log scales,
labelled reference lines, and titles that state the finding. The two
story-telling figures (Fig 8 and Fig 4) are audited against Alberto
Cairo's five questions — truthful, functional, beautiful, insightful — in
the notebook and in the final report.

## The dashboard

The findings are presented interactively in a Streamlit app
(`dashboard/app.py`): the **Explore** tab re-draws the headline charts
under live decade/genre filters, and the **Story** tab walks through the
five findings above, one figure and one takeaway each.

## Limitations (stated honestly)

- **Dataset cutoff:** the data ends in 2017, before the streaming era — the
  patterns are best read as the economics of the theatrical century, not a
  forecast of the streaming market.
- **Post-release signals:** popularity and vote count accrue partly *after*
  release, so those correlations are trajectory patterns, not reliable
  pre-release predictors.
- **Sample coverage:** the dataset reflects what TMDB catalogues — 93.4%
  of films are English-language and 82.4% are US productions, so
  non-Hollywood, independent and regional films are underrepresented.

## Repository

- **Code, data, notebook and dashboard:**
  [github.com/HuangJiabaoRye/data-science-project](https://github.com/HuangJiabaoRye/data-science-project)
- **Status:** completed (CISC3015 individual project, December 2026)

---

*Built with GitHub Pages · HUANG JIABAO · University of Macau*
