# Steam Video Game Pricing, Discounting & Demand Velocity Analysis

An end-to-end empirical analysis of pricing, discounting, review quality, and publishing dynamics across **2,976 paid USD Steam games** (cleaned from 8,711 raw Steam API records). 

Using annualized review velocity as a proxy for demand, this project moves from raw nested JSON ingestion and univariate hypothesis testing to heteroskedasticity-robust OLS (`HC3`) and within-tier market segmentation—resolving the apparent "upward-sloping demand curve" seen in raw marketplace data.

---

## Key Findings

* **Steam is four distinct economic regimes, not one market:** Across the full catalog, base price appears positively correlated with demand (`+0.639`, $p < 0.001$) because higher price tags proxy for larger development budgets and marketing reach. Isolating games *within* their own price tiers resolves this omitted variable bias.
* **True negative price elasticity emerges in Premium ($30+):** When comparing apples to apples inside the $30+ tier ($n = 60$), demand is price-elastic (`-1.498`, $p = 0.005$)—a 10% higher base price is associated with roughly a 15% drop in annual review velocity.
* **Discounting is primarily a Micro-tier (Under $5) engine:** Active discounting is statistically significant *only* in the Under $5 bracket (`+0.0104`, $p < 0.001$), where a 50% off sale corresponds to a **~68% lift** in demand velocity. Small differences in base price inside this tier have no significant effect ($p = 0.378$).
* **Third-party publishing drives a +69% velocity lift:** Controlling for price, genre, quality, age, and discounts, self-published games (74% of the catalog) see ~41% lower annual review velocity (`-0.527`, $p < 0.001$) than third-party published titles.
* **Quality and genre matter:** Review sentiment (`positive_ratio = +1.319`, $p < 0.001$) is a major driver of velocity, and RPGs generate more than **2×** the annual review velocity of Action games (`+0.764`, $p = 0.008$) at the same price and quality level.

![Demand Velocity by Price Tier](plots/price_tier_boxplot.png)

---

## Summary of Modeling Results

### 1. Univariate Discount Testing (Full Paid Catalog, $n = 2,976$)
* **Welch's t-test:** $t = 7.8844$, $p = 2.33 \times 10^{-14}$
* **Mann-Whitney U test:** $U = 612,389.5$, $p = 9.61 \times 10^{-20}$

### 2. Full-Catalog OLS with HC3 Robust Standard Errors ($n = 2,680$, Adj. $R^2 = 0.244$)
*Target variable: `log_reviews_per_year` ($\ln(1 + \text{reviews/year})$)*

| Predictor | Coefficient | HC3 Std. Err. | p-value | Interpretation |
| :--- | :---: | :---: | :---: | :--- |
| `log_initial_price` | `+0.6392` | `0.040` | `< 0.001` | Proxies for production scale across tiers |
| `discount_percent` | `+0.0058` | `0.002` | `< 0.001` | ~+34% lift for a 50% off sale |
| `positive_ratio` | `+1.3194` | `0.110` | `< 0.001` | Strong positive quality signal |
| `log_age_days` | `-0.4551` | `0.032` | `< 0.001` | Launch-window decay over time |
| `is_self_published` | `-0.5274` | `0.082` | `< 0.001` | -41% velocity vs. third-party published |
| `C(top_genres)[RPG]` | `+0.7638` | `0.289` | `0.008` | ~2.15× velocity vs. Action baseline |
| `C(top_genres)[Casual]` | `-0.1692` | `0.086` | `0.049` | ~15.6% lower velocity vs. Action |

### 3. Within-Tier Segmentation (HC3 Robust OLS)

| Price Tier | $n$ | Price Elasticity (`log_initial_price`) | Discount Semi-Elasticity (`discount_percent`) |
| :--- | :---: | :---: | :---: |
| **Under $5 (Micro)** | 1,274 | `+0.053` ($p = 0.378$) | **`+0.0104` ($p < 0.001$)** |
| **$5–$15 (Indie)** | 1,036 | **`+1.227` ($p < 0.001$)** | `+0.0024` ($p = 0.282$) |
| **$15–$30 (Mid/AA)** | 310 | `+0.773` ($p = 0.291$) | `-0.0004` ($p = 0.946$) |
| **$30+ (Premium)** | 60 | **`-1.498` ($p = 0.005$)** | `-0.0078` ($p = 0.616$) |

---

## Project Structure

```text
├── data/
│   ├── raw/                  # Compressed Steam games & reviews JSON files
│   └── processed/            # Cleaned & feature-engineered Parquet files
├── plots/
│   └── price_tier_boxplot.png
├── 01_ingestion_and_cleaning.ipynb   # Schema audit, JSON flattening, USD filtering & 1:1 merge
├── 02_eda_and_feature_eng.ipynb      # Log transformation, price tiers & hypothesis testing
├── 03_elasticity_modeling.ipynb      # HC3 OLS regression, residual diagnostics & within-tier models
└── README.md
```

---

## Methodology & Data Pipeline

1. **Ingestion & Cleaning (`01_ingestion_and_cleaning.ipynb`):** Audited 8,711 raw Steam API records (7,967 valid scrapes), filtered out DLCs, demos, free-to-play titles, and unreleased games, standardized pricing to USD, and performed a validated 1:1 left merge with review summaries (`2,976` paid games).
2. **Feature Engineering & EDA (`02_eda_and_feature_eng.ipynb`):** Created annualized demand velocity (`reviews_per_year`, clipping age at 30 days to avoid launch-day division spikes), applied `log1p` transformation to compress extreme power-law outliers, segmented titles into four price tiers, and tested discount effects using Welch's t-test and Mann-Whitney U.
3. **Econometric Modeling (`03_elasticity_modeling.ipynb`):** Engineered `is_self_published` and grouped sparse genres into `top_genres` ($n > 30$). Diagnostic residual-vs-fitted plots confirmed heteroskedasticity, justifying `HC3` robust standard errors. Finally, ran within-tier regressions to isolate true price elasticity from production-scale confounding.

---

## Tech Stack

* **Language:** Python 3
* **Data Processing:** Pandas, NumPy, PyArrow (Parquet)
* **Statistical Modeling:** Statsmodels (`HC3` OLS), SciPy (`ttest_ind`, `mannwhitneyu`)
* **Visualization:** Matplotlib, Seaborn

---

## Limitations & Future Work

* **Cross-sectional snapshot:** Active discounts reflect a single scrape date, while `reviews_per_year` accumulates over a game's lifetime—introducing measurement noise for mid-to-premium titles that run periodic sales.
* **Small Premium sample ($n = 60$):** While the `-1.498` elasticity in the $30+ tier is statistically significant ($p = 0.005$), a larger sample of AAA/Premium titles would narrow the confidence interval.
* **Unobserved variables:** Roughly 75% of variance in Steam demand velocity is driven by factors outside storefront metadata (marketing spend, streamer coverage, franchise IP).