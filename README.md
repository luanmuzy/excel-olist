# Olist E-Commerce Analysis (Excel)

Executive analysis of 99,441 real orders from Olist, the Brazilian marketplace platform that connects small sellers to large marketplaces. Built in Excel with Power Query, the Data Model (8 tables, 7 relationships), DAX measures, PivotTables/PivotCharts and a one-page executive dashboard.

![Dashboard](screenshots/dashboard.png)

## Scenario

Operations leadership does not know where the operation loses money: delivery delay, freight, weak categories, bad sellers, or low reviews that stop customers from coming back. This project answers that with numbers, one decision question at a time.

## Hypothesis

Before opening the data, my hypothesis as a buyer was: the operation loses most on **late deliveries and wrong/defective products** — nothing is more frustrating than waiting far beyond the promised date and still receiving the wrong item. The delay half is directly testable in this dataset (promised vs. delivered dates). The wrong-product half has no returns/exchange column in the data, so it is declared as a limitation below, not claimed as a finding.

## Key numbers

| KPI | Value |
|---|---|
| Total Revenue | R$ 13,591,643.70 |
| Total Orders | 99,441 |
| Average Ticket | R$ 136.68 |
| Average Review | 4.09 |
| Orders per Customer | 1.035 |

## Data model

![Data model](screenshots/data-model.png)

Eight tables loaded through Power Query into the Data Model: orders, order_items, customers, products, sellers, reviews, payments and category_translation, joined by 7 relationships on their keys.

## Findings

### 1. Real growth or inflation? Volume, not ticket
Revenue grew from R$ 120,312.87 (800 orders, Jan/2017) to a high plateau around R$ 850k–1M/month in 2018 (e.g. R$ 996,517.68 and 6,873 orders in May/2018), peaking at R$ 1,010,271.37 and 7,544 orders in Nov/2017. Average ticket stayed flat (R$ 150.39 → R$ 144.99). Growth came from more buyers, not higher prices.

![Monthly revenue](screenshots/monthly-revenue.png)

### 2. Categories: revenue leaders vs. bad reviews
health_beauty leads revenue (R$ 1,258,681.34, 8,836 orders) and is well rated (4.14). Among the top 10 by revenue, bed_bath_table has the worst score (3.90) with the most orders (9,417) — many customers leaving unhappy. The worst score with real volume is office_furniture: 3.49 across 1,273 orders.

![Top categories](screenshots/top-categories.png)

### 3. Delivery delay destroys the review score
On-time orders average **4.29**; late orders average **2.27** (6,410 reviews); orders with no delivery recorded average **1.76** (2,865 reviews). More than 2 points lost to delay alone. This confirms the delay half of the hypothesis.

![Delay vs review](screenshots/delay-vs-review.png)

### 4. Freight weighs most in the North/Northeast
Freight is 22.2% of what the customer pays in RR, 20.9% in MA, 19.8% in RO, 19.7% in AM and 19.6% in PI, against 12.1% in SP (41,375 orders, the lightest). Average: 14.2%. The operation is cheap in the Southeast and expensive far from it, where a local competitor wins on freight alone.

### 5. Sellers: revenue is spread out, complaints are not
The top 10 sellers concentrate only 13.1% of revenue (R$ 1,787,241.74 of R$ 13,591,643.70), so losing one does not break the operation. But one top-10 seller scores 3.35 across 982 orders: high volume plus low satisfaction is where complaints concentrate.

### 6. Payments: credit card dominates, installments unlock big tickets
Credit card is 74% of payments (76,795) with the highest average value (R$ 163.32); boleto is second (19,784, R$ 145.03); voucher averages R$ 65.70 (partial payment). One-shot card payments average R$ 95.87, while 10-installment payments average R$ 415.09: expensive purchases only happen in installments.

### 7. Customers almost never come back
99,441 orders from 96,096 unique customers = **1.035 orders per customer**. A small minority buys again; the rule is one purchase and gone. Revenue depends on constantly acquiring new customers.

### 8. Where to invest first
**Delivery reliability and deadline communication.** Delay cuts the score from 4.29 to 2.27, negative reviews pile up, and the customer does not return (1.03 orders per customer). Seller and category problems are real but localized; logistics is the systemic leak.

## I found / This means / So we will

- **I found:** late delivery drops the average review from 4.29 to 2.27, freight reaches 22.2% of the customer total in the North vs. 12.1% in SP, and customers buy 1.035 times on average.
- **This means:** the operation grows by volume but leaks loyalty at the delivery step; every late order manufactures a negative review and a customer who never returns.
- **So we will:** invest first in delivery reliability and proactive deadline communication, then fix the worst high-volume category (bed_bath_table) and seller, and treat freight in the North/Northeast as a competitiveness problem, not just a cost line.

## Limitations

- Wrong/defective product (half of the original hypothesis) cannot be tested: the dataset has no returns/exchange column.
- Some products have no category: a (blank) category holds R$ 185,049.76 across 1,473 orders.
- Reviews contain duplicate rows per order (104,719 rows loaded as 99,224 in the model); scores were consolidated per order before averaging.
- Sep/Oct 2018 are cut-off months at the end of the dataset and 2016 is only the operation's beginning; neither is read as a real drop or base.
- Seller and customer IDs are anonymized hashes in the public dataset.

## Tools

Excel (Power Query, Data Model / Power Pivot, DAX measures, PivotTable, PivotChart). Workbook: `olist-ecommerce-analysis.xlsx`, one sheet per question (`q1-monthly` … `q7-repeat`) plus `dashboard`.
