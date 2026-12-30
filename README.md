# Markry Retail: Profit and Loss Analysis

An Excel analysis of two years of sales, costs and profit at a retailer trading in 10 countries. It shows where the company loses profit, why, and what it should fix.

![Profit and loss dashboard](images/dashboard-dark.png)

**Contents:** [Background](#background) | [The data](#the-data) | [Executive summary](#executive-summary) | [Detailed insights](#detailed-insights) | [Recommendations](#recommendations) | [More views](#more-views) | [Limits](#limits-of-the-analysis) | [Files](#files)

---

## Background

### The company

Markry Retail is a general retailer with its head office in London. It sells through 120 locations in 10 countries, in three ways:

| Business type | What it is | Locations | Share of sales |
|---|---|---|---|
| **Branches** | Shops for walk-in customers | 100 | 57.0% |
| **Headquarter** | Country offices that take large orders from other companies | 10 | 24.9% |
| **Web Store** | Online shops, one per country | 10 | 18.1% |

Every location sells in the same six departments: Electronics, Fashion, Beauty, Home, Groceries and Sports.

*Markry Retail is a fictional company and the data is simulated. I created this case to show how I work through a business problem.*

### The problem

Markry sold **$848.6M** of goods in 2024 and 2025. After costs and tax, it kept **$118.4M**, or 14 cents from every dollar.

Sales are growing, so from the top the company looks healthy. But management could see only the totals. They could not tell which countries, departments or business types were pulling profit down, or whether the cause was the price of goods or the cost of running the business.

They needed answers to five questions:

1. Is profit growing, and which months matter most?
2. Which business type keeps the most from each dollar it sells?
3. Which countries have weak profit margins, and why?
4. Which departments sell a lot but keep little?
5. Where is the money that customers have not paid?

---

## The data

| Detail | |
|---|---|
| **Period** | January 2024 to December 2025 |
| **Size** | 526,320 daily rows, 22 columns |
| **One row is** | One department, in one location, on one day |
| **Currency** | US dollars |

**The main measures**

| Measure | Meaning |
|---|---|
| Income | Total sales, before any cost |
| Cost of goods | What the company paid for the goods it sold |
| Operating expenses | Staff, advertising, utilities, equipment and office supply |
| Profit before tax | Income minus cost of goods and operating expenses |
| Profit margin | Profit before tax as a share of income |
| Net profit | Profit after tax |
| Unpaid | Sales that customers have not paid for yet |

**Checks before the analysis**

- I found no blanks, duplicates or missing days.
- I recalculated every profit, tax and cost total from its parts. All of them matched.
- I grouped the daily rows into 17,280 monthly rows with Power Query, because the questions need monthly detail. Total profit was $149,126,292 before and after.

---

## Executive summary

**Markry is growing, but it earns far less than it should in three places: its German shops, its Groceries department, and its Web Store.** It is also waiting for $67.8M from customers.

| Area | What the data shows |
|---|---|
| **Growth** | Profit before tax rose 17.2% in 2025, faster than sales at 10.3% |
| **Germany** | It keeps 10.7% of sales as profit, the lowest of 10 countries. German shops lose money on Sports and Groceries |
| **Groceries** | It brings in 15.8% of sales but only 6.8% of profit |
| **Web Store** | It is the fastest growing business type and the least profitable |
| **Unpaid money** | Headquarter holds 75.7% of it |

The company totals hide the German losses. No country, location or business type lost money over the two years. The losses appear only when you split a country by department.

---

## Detailed insights

### 1. Profit is growing faster than sales

- Profit before tax rose from $68.7M in 2024 to $80.5M in 2025. Every month in 2025 beat the same month in 2024.
- Sales grew 10.3%, but operating expenses grew only 3.1%. That is why the margin improved from 17.0% to 18.1%. The cost of goods stayed at 66.1% of sales.
- November and December bring in more than a quarter of the year's profit. December alone made $13.0M in 2025.

**In simple terms:**

- For every $100 of sales, Markry kept $17.00 before tax in 2024 and $18.10 in 2025.
- It sold more without spending much more on staff, power and advertising.
- The end of the year matters most. A bad December would hurt the whole year.

### 2. Headquarter keeps the most, Web Store keeps the least

| Business type | Sales | Profit margin | Operating expenses, share of sales | Sales growth in 2025 |
|---|---|---|---|---|
| Headquarter | $211.3M | **20.9%** | 11.3% | 6.1% |
| Branches | $483.7M | 17.1% | 18.0% | 7.2% |
| Web Store | $153.6M | **14.5%** | 18.0% | **27.0%** |

- Headquarter pays more for its goods, but it costs little to run.
- Web Store spends 10.4% of its sales on advertising. Branches spend 1.6%.
- Web Store profit before tax still rose 53.6% in 2025.

**In simple terms:**

- From every $100 of sales, Headquarter keeps $20.90 and Web Store keeps $14.50.
- Web Store spends $10.40 of every $100 on advertising. The shops spend $1.60.
- Web Store is also growing the fastest. The advertising may be the reason, so the company should test it before cutting it.

### 3. Germany is the weakest country, and its shops are the cause

Germany keeps 10.7% of its sales as profit. South Africa, the next lowest, keeps 15.4%. The gap is widest in the shops:

| Shops only | South Africa | Germany | Difference |
|---|---|---|---|
| Sales | $38.7M | $38.2M | $0.5M less |
| Staff costs | $5.3M | $7.3M | $2.1M more |
| Utilities | $0.9M | $1.7M | $0.8M more |
| Profit before tax | $5.8M | $2.8M | $3.0M less |
| **Profit margin** | **14.9%** | **7.3%** | |

*Differences are calculated from the full figures, so some do not match the rounded numbers.*

- **Goods are not the cause.** They cost 64.9% of sales in both countries.
- **Running costs are the cause.** Staff and utilities explain 94% of the $3.0M gap.
- **Two departments lose money.** Over two years, German shops lost $252,238 on Sports and $192,614 on Groceries.

![German shops by department](images/germany-pivot.png)

**In simple terms:**

- German and South African shops sell almost the same amount and pay the same share for goods.
- German shops spend much more on staff and power, so less money is left.
- From every $100 of sales, South African shops keep $14.90. German shops keep $7.30.
- Sports is the worst case. For every $100 it sells in German shops, $60.00 pays for the goods and $46.70 pays for running the department. That is $106.70 spent to earn $100.

### 4. Groceries sells a lot but keeps little

| Department | Sales | Cost of goods | Operating expenses | Profit margin |
|---|---|---|---|---|
| Fashion | $155.8M | 55.2% | 14.8% | **29.9%** |
| Beauty | $106.2M | 57.3% | 21.7% | 21.0% |
| Home | $127.2M | 63.2% | 18.2% | 18.6% |
| Electronics | $240.1M | 75.2% | 9.6% | 15.2% |
| Sports | $85.0M | 61.2% | 27.2% | 11.6% |
| Groceries | $134.4M | 75.2% | 17.2% | **7.6%** |

- Groceries and Electronics pay the same share for goods, 75.2%.
- Each department costs about $23.1M to run. Electronics spreads that over $240.1M of sales, while Groceries has only $134.4M.

**In simple terms:**

- For every $100 of groceries sold, $75.20 pays for the goods and $17.20 pays for running the department. Only $7.60 is left.
- Fashion keeps $29.90 from the same $100.
- Electronics also pays a lot for its goods, but it sells much more, so its running costs are easier to cover.

### 5. Most of the unpaid money sits in one place

- Customers still owe $67.8M. Headquarter holds $51.3M of it, or 75.7%.
- Headquarter makes only 24.9% of sales, yet 24.3% of what it sells is unpaid. In Branches the figure is 2.9%, and in Web Store 1.6%.

**In simple terms:**

- For every $100 that Headquarter sells, customers still owe $24.30.
- The sale is already counted as income, but the cash has not arrived.
- If those customers never pay, the money becomes a loss.

---

## Recommendations

Each one says what to do, what it could be worth, and how to tell if it is working. The amounts cover two years. They are estimates, not promises.

### 1. Spend less on running the German shops

**What to do**

- Compare the German shops with the South African shops. They sell about the same amount, so ask why Germany needs more money for staff.
- Check the electricity and heating bills in all 10 German shops, and look for cheaper contracts.
- Look closely at Sports and Groceries, the two departments that lose money. Give each one a date to stop losing money. If it misses the date, make it smaller.

**What it could be worth:** about **$2.9M** more profit, if German shops keep as much from each sale as South African shops do.

**How to know it is working:** German shops now spend $23.60 of every $100 of sales on staff and utilities. South African shops spend $16.10. The German number should come down each month.

### 2. Pay less for groceries

**What to do**

- Ask the biggest suppliers for better prices, and compare them with other suppliers.
- Check if some items are priced too low.
- Find out which grocery items make the most profit and give them more space. This needs product data, which this dataset does not have.

**What it could be worth:** Groceries pays about 75 cents for every $1 of goods it sells. If it paid 74 cents, it would keep about **$1.3M** more.

**How to know it is working:** the 75 cents should go down.

### 3. Collect the money customers owe Headquarter

**What to do**

- Make a list of who owes money, how much, and for how long.
- Contact the customers with the biggest and oldest debts, and agree a date for payment.
- Set a limit on how much a customer can buy before paying.

**What it could be worth:** Headquarter is waiting for $51.3M. Collecting just 10% would bring in about **$5.1M** in cash.

**How to know it is working:** customers now owe $24.30 for every $100 Headquarter sells. That number should fall.

### 4. Find out which Web Store adverts work

**What to do**

- Check how many sales each advert brings.
- Stop the weakest adverts in one or two countries, and see if sales change.
- Move that money to the adverts that bring customers.

**What it could be worth:** Web Store spent $15.9M on advertising. Spending 10% less would save about **$1.6M**, as long as sales do not drop.

**How to know it is working:** Web Store now spends $10.40 on advertising for every $100 it sells. That number should fall while sales keep growing.

### 5. Prepare early for November and December

**What to do**

- Order stock and plan staff before November.
- Avoid big changes in the shops or systems during those two months.

**Why it matters:** these two months bring in more than a quarter of the year's profit.

**How to know it is working:** profit in November and December should be higher than in the same months last year.

![Insights page in the workbook](images/insights.png)

---

## More views

**Click a month.** The chart highlights that month and shows its profit. Here, October 2025 made $7.1M before tax.

![Dashboard with October selected](images/month-filter.png)

**Light mode.** The same numbers on a white background.

![Dashboard in light mode](images/dashboard-light.png)

**About the data.** Where the numbers come from, and what each word means.

![About the data page in the workbook](images/about.png)

---

## Limits of the analysis

- **It shows where costs are high, not why.** German shops may pay higher wages or have too many staff. Management would need to check.
- **Unpaid money may be overstated.** The data does not record payments made later.
- **There are no product, customer or order details.** I cannot say which products or customers cause a problem.
- **Tax is an assumption in the dataset:** 20% of profit on each row, and nothing on a loss.

---

## Files

| File | What it contains |
|---|---|
| `Markry_Profit_and_Loss_Dashboard.xlsx` | The dashboard, the insights page, the PivotTables and the monthly data |
| `images` | The pictures used on this page |

Download the workbook and open it in Excel on a computer. Click **Enable Editing**, then click a business type or a month to filter the dashboard. The original daily file is about 60 MB, so I left it out.

**Tools:** Microsoft Excel, Power Query, PivotTables, slicers

---

## Contact

**Dwight Akinyanju**, Data Analyst

Do you have feedback or a question? Email me at **akinyanjudwight@gmail.com** and use **Markry Dashboard** as the subject.

[GitHub](https://github.com/Dwightakins)

© 2026 Dwight Akinyanju
