# Retail Sales & Customer Retention Dashboard (Tableau Public)

An interactive executive dashboard built in **Tableau Public** using the SQL-cleaned UK online retail dataset (`391,149` transactions from Dec 2010 to Dec 2011) produced in [**Project 1: Retail Data Cleaning & SQL Analysis**](https://github.com/Arunthathi-UV/retail-data-cleaning-sql).

* **Live Interactive Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/arunthathi.u.v/viz/RetailSalesandCustomerRetentionDashboard/Dashboard1?publish=yes)
* **One-Page Executive Memo:** [`memo.md`](memo.md)

![Retail Sales and Customer Retention Dashboard]([images/dashboard.png](https://github.com/Arunthathi-UV/retail-sales-retention-tableau/blob/main/dashboard.png))

---

## Business Questions Answered
1. **Monthly Revenue Trend:** How does revenue trend month over month, and when do demand peaks occur?
2. **Product & Country Drivers:** Which products and countries drive revenue (including international markets hidden by UK scale)?
3. **Customer Retention:** How much revenue comes from repeat buyers vs. one-time customers, and where is the retention opportunity?

---

## Dashboard Highlights & Design Choices
* **KPI Summary Strip:** Total Revenue (`£8,568,758`), Total Orders (`18,401`), Total Customers (`4,334`), Average Order Value (`£465.67`), and Repeat Customer Rate (`65.3%`).
* **Handled Cancelled Bulk Outlier (`23843`):** Identified and excluded Invoice `581483` (`PAPER CRAFT , LITTLE BIRDIE`, `£168,469.60`), which was cancelled in full 12 minutes later (`C581484`), preventing artificial inflation of December 2011 and Top 10 Product rankings.
* **Dual Country Views:** Paired `Countries (All)` (showing UK at `82.6%` share) with `Countries (Excl UK)` so high-value export markets (`Netherlands`, `EIRE`, `Germany`, `France`, `Australia`) are clearly visible.
* **Partial-Month Context:** Annotated `December 2011` (`Dec 1–9 only`) so viewers do not misread the final drop as a seasonal collapse.
* **Interactive Controls:** `Invoice Month` and `Country` dropdown filters update KPIs, trends, product rankings, and retention splits dynamically.
