# 🛒 Superstore Sales Analysis

Python analysis of a US retail store's sales data, exploring product performance, regional margins, the impact of discounts, customer segments and loss-making items.

**Tools:** Python, Pandas, NumPy  
**Dataset:** [Superstore Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) – 9,994 rows, 21 columns  
**Notebook:** [superstore_sales_analysis.ipynb](superstore_sales_analysis.ipynb)

---

## 📋 Business Questions

1. **Products:** Which are the top 5 sub-categories by sales, and which ones have a negative total profit?
2. **Regions:** What are the total sales, total profit and profit margin of each region? Which region has the lowest margin?
3. **Discounts:** Are high discounts linked to losses?
4. **Customers:** Which customer segment brings the most value per customer?
5. **Losses:** Which products cause the biggest losses, and how much do loss-making items cost the store?

---

## 🔍 Key Findings

- **High discounts drive most of the losses.** Items with discounts above 20% have an average profit of **−\$97.2** and account for **1,348 of the 1,871** loss-making items (72%), losing around **\$138,515**. Items with no discount had no losses at all.
- **Selling more does not mean earning more.** **Tables** ranks 4th in sales (**\$206,966**) but has a negative total profit of **−\$17,725**. Likewise, **Central** sells more than South but has the lowest profit margin (**7.9%** vs. 14.9% in the West).
- **Losses have a big impact on profit.** Loss-making items cost the store **−\$156,131**, equal to **54.5%** of its total profit (\$286,397). **Machines** and **Tables** dominate the top 10 products with the highest losses.
- **Customer segments are balanced.** **Corporate** brings the most value per customer (**\$2,992**), but the difference to Consumer is small (~\$153). **Consumer** remains the main segment, with **409 customers** and about **50.6%** of total sales.

---

## 💡 Recommendations

- Review the policy of **discounts above 20%**, the main source of losses.
- Investigate whether **Tables**, **Machines** and the **Central** region receive more high discounts.
- Explore opportunities to attract more **Corporate** and **Home Office** customers, who spend slightly more on average.

---

## 🛠️ Skills Demonstrated

Data exploration (`info`, `describe`) · Filtering (`query`, boolean masks) · Conditional columns (`np.select`) · Aggregation (`groupby`, `agg`, `lambda`) · Ranking (`nlargest`, `nsmallest`, `sort_values`) · Business insights and recommendations
