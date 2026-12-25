# Coffee shop sales analysis

**Excel · 10,000 transactions · 2024**  
Shubansh Gaurav | Edufyi Tech Solutions capstone

Which product brought in the most revenue, and how much confidence should we have in that ranking?

**Muffins earned 19,095 across 1,272 transactions**, or 21.43% of all known sales. Cappuccinos appeared in 1,291 transactions but earned 7,808. A transaction count alone would have pointed to a different leader.

![Sales for the eight identified products, with muffins first and donuts second](product-sales.svg)

## Explore the project

- [Excel workbook](Coffee_Shop_Sales.xlsx) — download the file and open **Dashboard** for the charts. Use **Item Analysis** and **Payment Analysis** to check the totals.
- [Capstone report](Capstone_Report.docx) — methods, results, limitations and recommendations.
- **Data Quality Audit** in the workbook compares raw and unresolved entries. **Cleaned Data** records the changes for each row.

## What changed during cleaning?

| Field | Initially missing or invalid | Still unresolved |
| --- | ---: | ---: |
| Product | 969 | 480 |
| Quantity | 479 | 23 |
| Unit price | 533 | 6 |
| Transaction amount | 502 | 23 |

I standardised product spellings, used quantity and price to check transaction amounts, and filled product labels only when a price identified one product uniquely. I retained all rows and kept ambiguous products in an unidentified group.

Total known sales were **89,096** in the dataset’s original units. The source did not specify a currency. Unidentified products account for 5,141 of that total. Even if all 5,141 belonged to donuts, the runner-up would reach 18,857, still below muffins. This comparison excludes the 23 unknown transaction amounts.

## What I would test next

Test a muffin and cappuccino bundle against the usual menu and compare margin per order. The sales file has no product costs, so a revenue ranking alone cannot establish profitability. I would also make payment mode a required field before recommending a payment promotion, since 3,178 transactions lack that detail.

## Data note

The project uses the Edufyi training dataset. The public workbook uses new row IDs across the raw and cleaned sheets. Sales figures are unchanged.
