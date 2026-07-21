# E-commerce Growth & Pageview Funnel Diagnostic

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-2C2D72?style=for-the-badge&logo=pandas&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge) ![Seaborn](https://img.shields.io/badge/Seaborn-7db0a0?style=for-the-badge)

**Dataset:** Maven Fuzzy Factory - ~472,871 sessions, 32,313 orders, Mar 2012–Mar 2015
**Notebook:** [View the full analysis here](https://github.com/krishnamallik12/ecommerce-funnel-diagnostic-python/blob/main/notebook.ipynb) *(update filename if your notebook isn't named `notebook.ipynb`)*

---

## Executive Summary
The business grew revenue 8.5x between 2012 and 2014, but growth alone hides where money is being left on the table. This analysis traces revenue, traffic quality, and pageview funnel leakage across three years of session-level data to answer one question: **where is the business losing money, and why?**

Two findings anchor the diagnosis. First, drop-off after the cart pageview holds at a near-identical 65–67% across all four products - a spread under two points. That uniformity rules out product-specific explanations (pricing, appeal, fit) and points squarely at the checkout experience itself. Second, `gsearch` - the channel receiving the most investment and driving two-thirds of all traffic - converts at 6.75%, worse than every unpaid source in the dataset. Organic and direct traffic, which cost nothing, both convert better.

Beyond these two, the data also shows a profitability gap hiding under the revenue numbers: the highest-revenue product carries the lowest margin, while the two newest, lower-revenue products retain 68%+ of every dollar. A third, sharper gap shows up by device: desktop converts at nearly 3x mobile's rate. Softer numbers in early 2015 reflect seasonality and a partial year of data, not a reversal in business health.

---

## Key Findings

### 1. The checkout page, not the products, is where money is lost
Drop-off after the cart pageview is nearly identical across all four products (65.18%–66.84%, a spread of under two points), while drop-off before reaching the cart varies widely by product (34.87%–56.96%). That consistency at the checkout stage - despite very different products - rules out pricing or product-fit explanations and points to friction in the checkout flow itself (load speed, surfaced shipping costs, missing trust signals).

![Cart drop-off uniform across products](06_cart_drop_off_uniform.png)<img width="933" height="708" alt="download" src="https://github.com/user-attachments/assets/25321629-8fce-416e-85f4-2091e189d6b7" />


### 2. The biggest traffic investment is the weakest converter
`gsearch` drives 316,035 sessions - 67% of all traffic - but converts at only 6.75%, worse than every other traffic source except `socialbook`. Organic (7.51%) and direct (7.15%) traffic, both free, outconvert it. If `gsearch` converted at organic's rate, that's an estimated 2,402 additional orders and ~$144K in incremental revenue - from the traffic already being paid for, not from increased spend. *(Note: this is a hypothetical estimate; organic visitors may carry inherently higher purchase intent than paid-search clicks, which the raw conversion gap alone can't separate out.)*

![Traffic volume and conversion](02_monthly_trend.png)<img width="897" height="714" alt="download" src="https://github.com/user-attachments/assets/42149823-02db-404e-947b-d0bb62138b93" />


### 3. Revenue leader ≠ margin leader
The Original Mr. Fuzzy dominates revenue ($1.2M, ~3.5x the next product) mostly because it's been on sale the longest - but it carries the lowest gross margin (61%). The Birthday Sugar Panda and Hudson River Mini Bear, despite far lower revenue, retain 68%+ of every dollar as profit.

![Revenue vs. margin by product](03_traffic_volume_conversion.png)<img width="965" height="826" alt="download" src="https://github.com/user-attachments/assets/c55402a2-cebc-493d-8df6-01e401122109" />


### 4. Mobile converts at roughly a third of desktop's rate
Desktop converts at 8.50% vs. mobile's 3.09% - the widest gap found anywhere in this analysis, wider than any traffic-source or product-level difference. Mobile also drops off harder at the same funnel step (57.88% detail-to-cart drop-off vs. desktop's 53.95%), suggesting the mobile experience itself - not just lower-intent mobile visitors - is compounding the loss. Mobile still accounts for 145,844 sessions (31% of all traffic), so this isn't a niche segment.

![Conversion and drop-off by device](07_device_conversion_dropoff.png)<img width="1178" height="775" alt="download" src="https://github.com/user-attachments/assets/9860ab33-dd60-44b8-a40b-900979e0aca7" />


### 5. Repeat customers buy more often - not bigger baskets
Repeat visitors convert at 7.83% vs. 6.64% for new visitors, but average order value is nearly identical ($60.54 vs. $59.86). The loyalty effect shows up in whether customers purchase, not how much they spend per order - meaning retention efforts are better spent on repeat-purchase frequency (email, loyalty incentives) than on upselling bigger baskets.

![Repeat vs. new customer behavior](09_repeat_vs_new.png)<img width="1476" height="790" alt="download" src="https://github.com/user-attachments/assets/83e3c953-a86d-4d19-be2b-f712eb6da52b" />


### 6. Refunds erode margin most where margin looks strongest
The Birthday Sugar Panda has both the highest gross margin (68.49%) and the highest refund rate (6.04%) of the four products - worth investigating before scaling its marketing spend further, in case the refund rate signals a quality or fit issue that undercuts the margin advantage.

![Refund rate and true profit by product](08_refund_rate_profit.png)<img width="1022" height="1532" alt="download" src="https://github.com/user-attachments/assets/873de4c2-f139-48b6-a08f-b2031471ead1" />


---

## Recommendations

| Recommendation | Why |
| :--- | :--- |
| **1. Investigate the cart/checkout page directly.** Audit load speed, surface shipping costs earlier, and check for missing trust signals (reviews, security badges, clear return policy). | Drop-off holds at 65–67% regardless of product once something's in the cart - the fix belongs on the checkout page itself, not with any individual product. |
| **2. Shift some `gsearch` budget toward organic/SEO investment.** | `gsearch` is the largest traffic source and the weakest converter among paid/unpaid channels (6.75%). Organic (7.51%) and direct (7.15%) both outperform it at zero incremental ad spend. |
| **3. Rebalance product marketing toward margin, not just revenue.** | Birthday Sugar Panda and Hudson River Mini Bear both return 68%+ margin vs. Mr. Fuzzy's 61% - shifting incremental spend toward the higher-margin products would grow profitability faster than growing Mr. Fuzzy further. |
| **4. Lean into repeat-purchase frequency, not upsell.** | Repeat customers don't spend meaningfully more per order - retention efforts should focus on getting people to come back and buy again, not on increasing basket size. |
| **5. Investigate Birthday Sugar Panda's refund rate before scaling it further.** | It has both the highest margin and the highest refund rate of the four products - worth confirming it's not a quality/fit issue before recommendation #3 pushes more spend behind it. |
| **6. Prioritize a mobile checkout audit.** | Mobile converts at roughly a third of desktop's rate and makes up 31% of all traffic - the largest single conversion gap found in this analysis, on a segment too large to treat as a rounding error. |

---

## Methodology Notes & Tech Stack

**Tech Stack:** Python (pandas, matplotlib, seaborn).
**Dataset:** 5 tables (`website_sessions`, `website_pageviews`, `products`, `orders`, `order_items`, `order_item_refunds`), ~472K sessions and ~32K orders.

*   **/cart as a proxy for "add to cart":** The dataset logs `/cart` as a pageview, not a distinct add-to-cart event. This is a reliable proxy here - verification confirmed 100% of cart-reaching sessions pass through a product-detail page first, with no skipping or backtracking, and `/cart` is only reachable via the "Add to Cart" action. Pageview and add-to-cart action coincide for this dataset.
*   **Partial Years:** 2012 and 2015 are partial years (data starts Mar 19, 2012 and ends Mar 19, 2015) - year-over-year comparisons account for this.
*   **Revenue Estimates:** The $144K incremental-revenue estimate is a hypothetical, not a guaranteed outcome: it assumes `gsearch` traffic could convert at organic's rate, which may not hold if organic visitors have inherently higher purchase intent than paid-search clicks.
