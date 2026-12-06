# The Cravings Clock: when do people buy what, and what do they buy together?

> **In one paragraph:** I analysed **3.4 million Instacart grocery orders** (206,209 customers, 33.8 million basket
> lines) to find each product's "clock". **Ice cream** is the latest-ordered aisle and peaks 5–9pm (1.42× the average
> share at 7pm, only 0.73× at 8am). The 300 most popular products fall into **4 rhythm clusters**: *Weekend stock-up*
> (vegetables and herbs, +18% at the weekend), *Weekday mornings* (milk, sparkling water, yogurt; −17% at the weekend),
> *Early & late* (fruit) and *Evening* (water and paper goods). The strongest cross-department pairs are **recipes**:
> marshmallows + chocolate bars share baskets 408× more often than chance, and hot dogs + buns 128×. A gradient-boosting
> model predicts what a customer will reorder with **AUC 0.84 on unseen customers** (vs 0.77 for the best simple rule).
> Adding *when* the order happens doesn't help that prediction at all.

**▶ Interactive page:** [`reports/site/index.html`](reports/site/index.html) is one self-contained file (open it in any
browser). Search any product, aisle or department to see its day × hour heatmap, compare two products' daily rhythms,
explore "what goes with this?" pairs, browse the rhythm clusters. Tooltips on every chart; works on phones and in dark
mode. Every number on it is generated from the results files by `src/build_site.py`.

![Earliest and latest products](reports/figures/04_earliest_latest.png)

## The question
A grocery app has to decide, every hour, **what to show whom**. Two questions drive that:
1. **When** do people buy what? (hour of day, day of week, for each department, aisle and product)
2. **What** do they buy together, and what will they buy again?

## Data
[Instacart Market Basket Analysis](https://www.kaggle.com/c/instacart-market-basket-analysis) (public, 2017):
`orders.csv` (3,421,083 orders with day of week, hour, days since the previous order), `order_products__prior.csv` and
`order_products__train.csv` (33,819,106 product lines), `products.csv` (49,688 products), `aisles.csv`, `departments.csv`.

## Approach
| Step | What | Where |
|---|---|---|
| 1. Clean & load | DuckDB (SQL over CSV → parquet). 13 logged checks with row counts before/after; nothing needed removing; two quirks flagged (days-since capped at 30; 1,258 products in a `missing` aisle). Test-set orders (75,000, no products) kept for timing only. | `src/build_dataset.py`, `notebooks/01_clean_and_overview` |
| 2. When | Day × hour counts for 20 departments, 133 aisles, top 600 products. Mean order hour per product with a **customer-level bootstrap** CI. Busy days vs other days, plus a **within-customer** comparison. | `notebooks/02_when` |
| 3. Rhythm correlation | 25-number profile per product (hour and day shares ÷ the average product's, logged), Pearson correlation, hierarchical clustering (average linkage on 1 − r), k chosen by silhouette, checked against k-means. Names come from a fixed rule. | `notebooks/03_rhythm_clusters` |
| 4. Together | Support, confidence, lift for 244,833 product pairs (products in ≥ 1,500 orders, pairs in ≥ 100) and all aisle pairs. **Split-half stability check.** Pairs split into *variety* (same aisle / product line) vs *complements* (different departments). | `notebooks/04_together` |
| 5. Loyalty | Reorder rates (orders after the first), days between orders, days until the same customer buys the same product again. | `notebooks/05_loyalty` |
| 6. Prediction | Will a previously bought product be in the next order? 8.47M customer-product pairs, 21 features built **only from past orders**, split **by customer** (60/20/20). Gradient boosting vs rules and logistic regression; bootstrap CI on the gain; permutation importance. | `notebooks/06_predict_reorder` |
| 7. Recommendations | Seven ideas, each tied to one computed number; names picked by stated rules. | `notebooks/07_recommendations` |
| 8. Story | One-page interactive site generated from the results (no number typed by hand). | `src/build_site.py` → `reports/site/` |

## Results

### 1. When: snacks and fruit come early, ice cream comes late
Two thirds of orders (64.9%) are placed 9am–5pm; days 0 and 1 carry 34.7% of all orders. Among 1,150 products bought at
least 5,000 times, **Trail Mix** has the earliest mean order hour (12.1h) and **Americone Dream ice cream** the latest
(14.4h). All 12 of the latest products are ice creams. The intervals come from resampling *customers* (the same person
shops at the same time every week), and none of the early/late intervals overlap the overall mean (13.4h).

The earliest products are **not breakfast foods**: trail mix, apples, cola, granola bars, jerky. That looks like
grab-and-go snacks for the working day. The true "night owl" aisle is **baby food formula** (11.2% of its orders after
8pm vs 8.7% on average, and 21.6% before 10am), which fits parents' schedules.

![Department rhythm](reports/figures/03_department_rhythm.png)

**Busy days and bigger baskets: mostly *who*, not *when*.** Baskets on days 0–1 average 10.7 products vs 9.8 on
other days (+9%). But comparing each of 187,523 customers **with themselves**, the gap is only **+0.24 products
(+2.4%, ±0.02)**. Most of the difference comes from big-basket households choosing those days.

### 2. Four rhythm clusters
Relative to the average product, the 300 most popular products' rhythms have a median correlation of just 0.11, so
there's real variety. Clustering gives **k = 4** (silhouette 0.35, best of 3–7; k-means agrees with ARI 0.64):

| Cluster | Products | What it is | Signature |
|---|---|---|---|
| Weekend stock-up | 126 | fresh vegetables 48%, herbs | +18% on days 6 & 0, flat across the day |
| Early & late | 95 | fresh fruit, berries, milk | up at 6–8am and 9–11pm |
| Weekday mornings | 66 | sparkling water, yogurt, milk | +15% at 9am, −17% at weekends |
| Evening | 13 | water, paper goods | peaks around 6pm |

The clusters also answer a data puzzle. Instacart never said which day number is Sunday, but products that rise on day 0
also rise on day 6, while day 1 behaves like a weekday. That's the data's own hint that **0 = Sunday, 6 = Saturday**.

![Rhythm clusters](reports/figures/07_rhythm_clusters.png)

### 3. Together: lift finds recipes, not bestsellers
The most *frequent* pairs are just popular products (organic bananas + avocado, lift 2.5). The highest *lift* pairs are
99% **variety** pairs: flavours of the same yogurt or cat food. Restricting to **complements** (different departments,
not the same product line) reveals recipes: **s'mores** (marshmallows + chocolate bars 408×, + graham crackers 163×),
chips + French onion dip (165×), hot dogs + buns (128×; 27% of hot-dog baskets have buns), ricotta + lasagna sheets.
Lifts are stable: across two random halves of the orders they correlate at **0.99**, and 94 of the top 100 pairs match.

![Top lift pairs](reports/figures/09_top_lift_pairs.png)

**Correlation is not causation.** Lift says two products share baskets, not that one *causes* the other. People who
buy marshmallows had already planned s'mores. A discount on one may not move the other; only an A/B test can say.

### 4. Loyalty
63% of basket lines (after the first order) are repeat purchases: dairy & eggs 71%, beverages 70%, produce 69%, down to
pantry 37% and personal care 35%. Half of repeat orders come within 7 days, and 15% land exactly 7, 14, 21 or 28 days
later (a weekly habit). The same product comes back after a median of **8 days for organic whole milk** but **52 days for
ketchup**. Habits are also faster: reorder rate and repurchase interval have a rank correlation of −0.76 across 990 products.

![Reorder by department](reports/figures/11_reorder_by_department.png)

### 5. Prediction: what will be reordered?
Only 9.8% of candidate pairs are reorders, so "always no" is 90% accurate and useless. Scores on 26,000+ **unseen**
test customers:

| Approach | ROC-AUC | Avg precision | F1 | Precision | Recall |
|---|---|---|---|---|---|
| Always "no" | 0.500 | 0.098 | 0.000 | – | 0% |
| Rule: in their last order | 0.666 | 0.183 | 0.349 | 28% | 46% |
| Rule: share of their orders with it | 0.774 | 0.323 | 0.376 | 39% | 37% |
| Logistic regression | 0.825 | 0.398 | 0.427 | 38% | 49% |
| **Gradient boosting** | **0.836** | **0.430** | **0.447** | 40% | 50% |

The gain over the best rule is **+0.062 AUC (95% CI 0.061–0.064)**, resampling customers. A "Buy it again" top-5 list
from the model hits 39% of the time vs 35% for "their 5 most-bought". The model leans most on *days since they last
bought it*, *orders since they last bought it* and the *product's reorder rate*. **Honest negative result:** the timing
features (hour/weekday fit) add nothing (−0.0000 AUC, CI −0.0002 to +0.0001). Timing tells a store *when* to promote,
not *what* will be reordered.

![Model vs baselines](reports/figures/14_model_vs_baselines.png)

## Recommendations (each tied to a number)
1. **Ice cream at 5–9pm, not mornings.** 1.42× the average share at 7pm, 0.73× at 8am.
2. **Weekday-morning nudges** for milk, sparkling water, yogurt: +15% at 9am, −17% at weekends.
3. **Weekend = cooking.** Lead weekend screens with recipes and vegetable bundles (+18% weekend effect; produce takes a +8% larger basket share on busy days).
4. **Suggest the other half of the recipe**, e.g. buns when hot dogs go in the cart (27% already add them; lift 128×). Don't push the most frequent pairs: they're popular, not linked.
5. **Reminders on the product's own clock:** ~8 days for milk, ~15 for dairy, 30+ for pantry; the weekly rhythm is the default (15% of repeat orders land on exact weeks).
6. **Rank "Buy it again" with the model:** top-5 precision 39% vs 35%.
7. **Target the shopper, not the day:** busy-day baskets look 9% bigger, but the same customer buys only 2.4% more. Judge day-of-week promotions with experiments.

These are hypotheses to test with A/B experiments, not proven effects.

## Limitations
- No dates, prices or locations: no seasons, holidays, revenue or regional patterns.
- Day numbers are unlabelled; "0 = Sunday" is inferred from the data.
- The hour is when the order was **placed in the app**, not when it was delivered or eaten.
- Instacart sampled customers with 4–100 orders, so very light users are missing.
- `days_since_prior_order` is capped at 30, so long repurchase intervals are underestimated (medians are hurt less).
- Lift shows association, not causation. The "same product line" rule uses shared name words and misses a few (e.g. "GoGo" vs "Go Go").
- The reorder model only scores products a customer bought before; it can't predict first-time purchases.
- Clusters describe the 300 most popular products; less popular ones are too sparse for reliable hourly profiles.

## Reproduce
```bash
pip install -r requirements.txt
# 1. put the 6 Instacart CSVs in data/raw/
python src/build_dataset.py                      # clean + load (~15 s)
for i in 01 02 03 04 05 06 07; do python src/make_notebook_$i.py; done
jupyter nbconvert --to notebook --execute --inplace notebooks/0*.ipynb   # ~15 min, notebook 06 is the slow one
python src/build_site.py                         # -> reports/site/index.html
```
On Windows, set `PYTHONIOENCODING=utf-8` first. Notebooks are generated by `src/make_notebook_XX.py` so they stay
diff-friendly; shared paths, the DuckDB connection and chart style live in `src/common.py`.

## Project layout
```
data/raw/            the 6 Instacart CSVs (not committed)
data/processed/      cleaned parquet + cleaning_log.csv (not committed)
src/                 build_dataset.py, make_notebook_01..07.py, build_site.py, site_template.html, common.py
notebooks/           01_clean_and_overview … 07_recommendations (executed)
reports/figures/     15 charts
reports/results/     small JSON/CSV results the site and README are built from
reports/site/        index.html, the interactive page
docs/                INTERVIEW_WALKTHROUGH.md
```
