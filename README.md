# Strategic Customer Segmentation Analysis (RFM)

This is a formal business report presenting a strategic customer segmentation analysis for a company (GM)The objective is to analyze a database of over 900,000 customers to support the business goal of boosting year-end sales.

The project uses **RFM (Recency, Frequency, Monetary) analysis** in **SQL** to segment customers into four distinct behavioral groups and **Power BI** to visualize the findings.

---

## Project Objective

As the end of the year approaches, the business wants to maximize sales. This report was requested by the Marketing and Customer Service departments to move beyond a "one-size-fits-all" strategy.

The analysis segments over 900,000 customers to answer three key questions:
1.  Who are our most valuable customers?
2.  Which customers are at risk of leaving?
3.  Where should the customer service and marketing teams focus their efforts?

## Tools Used

* **Microsoft SQL Server:** Used to query the raw transaction data and perform all complex RFM (Recency, Frequency, Monetary) calculations.
* **Power BI:** Used to create all data visualizations (bar charts, pie charts) to communicate the findings.
* **Microsoft Word:** Used to compile the final analysis and business report.

## Methodology: RFM Analysis

This analysis uses the RFM (Recency, Frequency, Monetary) model to segment customers based on their purchasing behavior.

* **Recency (R):** How recently a customer made a purchase.
* **Frequency (F):** How often a customer makes a purchase.
* **Monetary (M):** How much money a customer has spent.

Customers were scored on a 1-4 scale for each factor and then segmented into four strategic groups based on their combined scores: **VIP**, **Engaged**, **New**, and **At-Risk**.

The complete SQL (T-SQL) query used for this calculation is available in the appendix of the attached report .

---

## Key Findings & Analysis

The analysis revealed that a "one-size-fits-all" marketing strategy is inefficient and highlighted two critical findings:

1.  **The VIPs are the Revenue Core:** The **VIP** segment, while not the largest, is the most valuable. It generates a disproportionate **48.11%** of all total revenue.
2.  **The "At-Risk" Group is the Biggest Opportunity:** The **At-Risk** segment is the largest group of customers by count (339,317). This group consists of former high-value customers who are now inactive (highest average recency of ~83 days).Critically, they still account for **25.54%** of revenue from their past purchases, representing the most urgent group for re-engagement.

---

## Recommendations

To boost year-end sales, the company must deploy customized strategies for each segment:

* **For VIPs (High Value):**
    * **Goal:** Retain and Reward.
    * **Action:** Offer "VIP Only" discounts and proactive, personalized customer service to encourage even higher spending.

* **For At-Risk (High-Value, Inactive):**
    * **Goal:** Reactivate. This is the top priority for revenue recovery.
    * **Action:** Launch a "Welcome Back" email campaign with special offers. Use personal check-ins to gather feedback on their past experiences.

* **For Engaged (Loyal, Consistent):**
    * **Goal:** Upsell and Increase Order Value.
    * **Action:** Focus on cross-selling and product bundles. Create personalized recommendations based on their purchase history.

* **For New (Recent, Low Value):**
    * **Goal:** Nurture and Encourage a Second Purchase.
    * **Action:** Send a "Thank You" email with a discount for their next purchase to convert them into Engaged or VIP customers.
