# Markry Retail: Profit and Loss Analysis

An Excel analysis of two years of sales, costs and profit at a retailer trading in 10 countries. It shows where the company loses profit, why, and what it should fix.

**[Open the interactive dashboard](https://dwightakins.github.io/markry-profit-and-loss-dashboard/)** | [Download the Excel file](Markry_Profit_and_Loss_Dashboard.xlsx)

[![Profit and loss dashboard](images/dashboard-dark.png)](https://dwightakins.github.io/markry-profit-and-loss-dashboard/)

**Contents:** [The problem](#the-problem) | [Executive summary](#executive-summary) | [Insights](#insights) | [Recommendations](#recommendations) | [The data](#the-data) | [How I built it](#how-i-built-it) | [Limits](#limits) | [Files](#files)

---

## The problem

Markry Retail sells through 100 shops (Branches), 10 country offices that serve other companies (Headquarter) and 10 online shops (Web Store).

It sold **$848.6M** of goods in 2024 and 2025. After costs and tax, it kept **$118.4M**, or 14 cents from every dollar. Sales are growing, so from the top it looks healthy. But management could see only the totals, not what was pulling profit down.

They needed answers to five questions:

1. Is profit growing, and which months matter most?
2. Which business type keeps the most from each dollar it sells?
3. Which countries have weak profit margins, and why?
4. Which departments sell a lot but keep little?
5. Where is the money that customers have not paid?

*Markry Retail is a fictional company. I created this case to show how I work through a business problem.*

---

## Executive summary

**Markry is growing, but it earns less than it should in three places: its German shops, its Groceries department and its Web Store.** It is also waiting for $67.8M from customers.

| Area | What the data shows | What fixing it could be worth |
|---|---|---|
| **German shops** | They keep 7.3% of sales as profit. South African shops keep 14.9% | About $2.9M |
| **Groceries** | 15.8% of sales, but only 6.8% of profit | About $1.3M |
| **Unpaid money** | Headquarter holds 75.7% of it | About $5.1M in cash |
| **Web Store** | Fastest growing, but least profitable | About $1.6M |

The amounts cover two years. They are estimates, not promises.

---

## Insights

Profit margin means profit before tax as a share of sales.

### 1. Profit is growing faster than sales

- Profit before tax rose 17.2% in 2025, from $68.7M to $80.5M. Sales grew 10.3%.
- Operating expenses grew only 3.1%, so the margin improved from 17.0% to 18.1%.
- November and December bring in more than a quarter of the year's profit.

### 2. Headquarter keeps the most, Web Store keeps the least

| Business type | Sales | Profit margin | Sales growth in 2025 |
|---|---|---|---|
| Headquarter | $211.3M | **20.9%** | 6.1% |
| Branches | $483.7M | 17.1% | 7.2% |
| Web Store | $153.6M | **14.5%** | **27.0%** |

Web Store spends $10.40 of every $100 it sells on advertising. Branches spend $1.60. The adverts may be the reason it grows so fast, so the company should test them before cutting them.

### 3. Germany is the weakest country, and its shops are the cause

Germany keeps 10.7% of its sales as profit, the lowest of 10 countries. South Africa is next at 15.4%. The gap is widest in the shops:

| Shops only | South Africa | Germany | Difference |
|---|---|---|---|
| Sales | $38.7M | $38.2M | $0.5M less |
| Staff costs | $5.3M | $7.3M | $2.1M more |
| Utilities | $0.9M | $1.7M | $0.8M more |
| Profit before tax | $5.8M | $2.8M | $3.0M less |

*Differences come from the full figures, so some do not match the rounded numbers.*

- **Goods are not the cause.** They cost 64.9% of sales in both countries.
- **Running costs are the cause.** Staff and utilities explain 94% of the $3.0M gap.
- **Two departments lose money.** German shops lost $252,238 on Sports and $192,614 on Groceries. The company totals hide this.

![German shops by department](images/germany-pivot.png)

### 4. Groceries sells a lot but keeps little

- Groceries sold $134.4M but keeps only 7.6%, the lowest of six departments. Fashion keeps 29.9%.
- For every $100 of groceries sold, $75.20 pays for the goods and $17.20 pays for running the department. Only $7.60 is left.
- Electronics pays the same share for its goods, but it sells much more, so its running costs are easier to cover.

### 5. Most of the unpaid money sits in one place

- Customers still owe $67.8M. Headquarter holds $51.3M of it, but makes only 24.9% of sales.
- For every $100 that Headquarter sells, customers still owe $24.30. If they never pay, that money becomes a loss.

---

## Recommendations

| Fix | What to do | How to know it is working |
|---|---|---|
| **1. German shops** | Find out why staff and power cost more than in South Africa. Give Sports and Groceries a date to stop losing money, or make them smaller | Staff and utilities fall from $23.60 of every $100 sold, towards South Africa's $16.10 |
| **2. Groceries** | Ask the biggest suppliers for better prices, and check if some items are priced too low | The cost of goods falls below $75.20 of every $100 sold |
| **3. Unpaid money** | List who owes money and for how long. Agree payment dates with the biggest customers, and set a credit limit | The $24.30 owed on every $100 sold falls |
| **4. Web Store adverts** | Stop the weakest adverts in one or two countries, and see if sales change | Advertising falls below $10.40 of every $100 sold while sales keep growing |
| **5. November and December** | Order stock and plan staff early | Profit beats the same months last year |

**How I estimated the amounts:** German shops reach South Africa's 14.9% margin. Groceries pays 1 cent less for every $1 it sells. Headquarter collects 10% of what it is owed. Web Store spends 10% less on adverts and sales do not drop.

![Insights page](images/insights.png)

---

## The data

- **Size:** 526,320 daily rows and 22 columns, from January 2024 to December 2025, in US dollars.
- **One row is:** one department, in one location, on one day.
- **Checks:** I found no blanks, duplicates or missing days. I recalculated every profit, tax and cost total, and all of them matched.
- **Preparation:** I grouped the daily rows into months. Total profit was $149,126,292 before and after.

![About the data page](images/about.png)

---

## How I built it

```
Daily data (526,320 rows)
  > Power Query: group into months (17,280 rows)
  > PivotTables: one for each question
  > Working sheet: formulas that read the PivotTables
  > Dashboard: charts, cards and slicers
```

**1. Power Query.** I set the data types, then grouped the daily rows by year, month, business, country, location and department. This one step adds up all 13 money columns:

```
Table.Group(#"Changed Type",
  {"Year", "Month", "Business", "Business Icon", "Country", "Location", "Department"},
  List.Transform(
    {"Income", "Expenses", "CAPEX", "OPEX", "Employee Costs", "Office Supply", "Utilities",
     "Advertising", "Equipment", "Profits", "Debts", "Tax", "Net Revenue"},
    (c) => {c, each List.Sum(Table.Column(_, c)), type number}))
```

**2. Profit margin.** I used a calculated field in the PivotTables, so Excel divides the totals. Averaging the daily percentages would give the wrong answer.

```
Profit Margin = Profits / Income
```

**3. Cards that follow the filters.** `GETPIVOTDATA` reads the PivotTable, so growth updates when someone clicks a business type:

```
=GETPIVOTDATA("Sum of Income",YoY!$A$3,"Year",2025)/GETPIVOTDATA("Sum of Income",YoY!$A$3,"Year",2024)-1
```

**4. The red bar.** One formula keeps only the lowest country and hides the rest with `NA()`. The red bar moves by itself if another country becomes the lowest.

```
=IF(Countries!B18=MIN(Countries!$B$18:$B$27),Countries!B18,NA())
```

---

## Limits

- **The data shows where costs are high, not why.** German shops may pay higher wages or have too many staff.
- **Unpaid money may be overstated.** The data does not record payments made later.
- **There are no product, customer or order details.**
- **Tax is an assumption in the dataset:** 20% of profit on each row, and nothing on a loss.

---

## Files

| File | What it contains |
|---|---|
| `Markry_Profit_and_Loss_Dashboard.xlsx` | The dashboard in dark and light mode, the insights page, the PivotTables and the monthly data |
| `docs` | The web version of the dashboard |
| `images` | The pictures used on this page |

To use the Excel file, open it on a computer and click **Enable Editing**. The original daily file is about 60 MB, so I left it out.

**Tools:** Microsoft Excel, Power Query, PivotTables.

![Dashboard in light mode](images/dashboard-light.png)

---

## Contact

**Dwight Akinyanju**, Data Analyst

Do you have feedback or a question? Email me at **akinyanjudwight@gmail.com** and use **Markry Dashboard** as the subject.

© 2026 Dwight Akinyanju
