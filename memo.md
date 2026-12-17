# Executive Memo: UK Online Retail Sales & Customer Retention (Dec 2010 – Dec 2011)

**Prepared by:** Arunthathi U V  
**Data Scope:** 391,149 cleaned customer-attributed transactions (`£8,568,758` revenue | `18,401` orders | `4,334` customers)  
**Dashboard:** [Tableau Public Link] (https://public.tableau.com/app/profile/arunthathi.u.v/viz/RetailSalesandCustomerRetentionDashboard/Dashboard1?publish=yes) | **SQL Pipeline:** [Project 1 GitHub Repo] (https://github.com/Arunthathi-UV/retail-data-cleaning-sql)

---

## Key Findings

1. **Pre-Holiday Seasonality Drives Over a Third of Annual Revenue (35.9% in Sep–Nov)**
   Monthly revenue remained steady between `£442K` and `£659K` from December 2010 through August 2011 before surging **+47.7% MoM in September** (`£939K`) and peaking in **November 2011 at `£1.14M`**. September–November alone generated **`£3.08M` (35.9% of total revenue)**, confirming strong Q4 wholesale and gift restocking demand.

2. **Revenue Is Concentrated in the UK (82.6%), While Top Export Markets Are High-Spend Wholesale Accounts**
   The **United Kingdom** generated **`£7.07M` (82.6%)** of revenue across 3,916 customers. Removing the UK reveals that **`Netherlands` (`£283,889`)** and **`EIRE` (`£257,013`)** rank #2 and #3 globally despite having only **9** and **3** customers respectively—indicating concentrated B2B wholesale accounts. At the SKU level, everyday homeware staples led by **`REGENCY CAKESTAND 3 TIER` (`£142,265`)** and **`WHITE HANGING HEART T-LIGHT HOLDER` (`£100,392`)** drove consistent multi-order revenue.

3. **Repeat Buyers (65.3% of Customers) Generate 92.7% of All Revenue**
   Of the `4,334` active customers, **`65.25%` (`2,829` repeat customers)** placed 2+ orders and contributed **`92.69%` of total revenue (`~£7.94M`)**. Meanwhile, **`34.75%` (`1,505` one-time buyers)** generated only **`7.31%` of revenue**, highlighting a major opportunity in converting first-time buyers into second-order accounts.

---

## Recommendations

1. **Launch a 30-Day Second-Order Conversion Campaign for One-Time Buyers:**  
   Because repeat customers drive `92.7%` of revenue at ~7x the lifetime spend of one-time buyers, target the `34.75%` one-time segment with an automated post-purchase follow-up or bundle offer featuring top-converting staples (`REGENCY CAKESTAND 3 TIER`, `WHITE HANGING HEART T-LIGHT HOLDER`, `JUMBO BAG RED RETROSPOT`) within 30 days of their first order.

2. **Protect Top International Wholesale Accounts & Stage Inventory Before September:**  
   Assign dedicated account management to the high-value **Netherlands (9 accounts)** and **EIRE (3 accounts)** buyers—losing even 1–2 accounts significantly impacts export revenue—and lock in safety stock for top 10 SKUs by mid-August ahead of the September (+47.7% MoM) demand ramp.

---

## Limitation
* **Customer-Attributed Gross Fulfilled Sales Only:** This dashboard analyzes `retail_cleaned`, which excludes `135,080` guest/anonymous rows missing a `Customer ID`, `9,288` cancelled invoice lines (`C%`), non-product fee codes (`POST`, `DOT`, `M`, `D`, etc.), and Invoice `581483` (which was cancelled in full 12 minutes later). In addition, **December 2011 is a partial month (Dec 1–9 only)** and should not be compared directly to full prior months.
