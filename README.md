# Market Basket Analysis

Finds grocery items bought together, using Apriori and FP-Growth.

## Dataset
38,765 rows with `Member_number`, `Date` and `itemDescription`. The CSV is not included; place `Groceries_dataset.csv` in `data/`.

## Method
1. Group items into baskets by customer and date (14,963 baskets, 167 items)
2. Explore top items and basket size
3. Run Apriori and FP-Growth (minimum support 0.001) and compare them
4. Build rules (confidence ≥ 0.05) and keep those with lift > 1

## Results
- 750 frequent itemsets from both algorithms
- 450 rules, 94 with lift > 1
- Strongest: {yogurt, whole milk} → sausage (lift 2.18, 22 baskets)

![Top items](images/top_items.png)

## Limitations
Support is very low and associations are weak, so rules should be tested before business use.

## Run
```
pip install -r requirements.txt
jupyter notebook market_basket_analysis.ipynb
```
