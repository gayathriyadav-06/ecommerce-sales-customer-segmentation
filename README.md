# E-Commerce Sales & Customer Segmentation

Revenue trends, product and country performance, and KMeans customer clustering on the UCI Online Retail II dataset (Dec 2009 to Dec 2011), with a Power BI dashboard.

## Summary
- **Data:** 1,067,371 transaction lines, reduced to 805,549 after cleaning. Source: [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii).
- **Scope after cleaning:** £17.74M revenue, 36,969 orders, 5,878 customers, 41 countries, 1 Dec 2009 to 9 Dec 2011.

## Key findings
| Area | Result |
|---|---|
| Country | UK is 83.0% of revenue (£14.72M); EIRE is next at 3.5% |
| Seasonality | Revenue peaks in November (£1.17M in 2010, £1.16M in 2011) against a £710K monthly average; Sep to Nov was 34.9% of 2010 revenue |
| Customers | 72.4% ordered more than once; top 20% of customers produce 77.3% of revenue |
| Products | Top 20 products are about 11% of revenue; Regency Cakestand 3 Tier is the top product (£286K) |
| Segmentation | KMeans (k=4) on spend and orders mostly isolates 28 very large accounts; a first pass, not a final segmentation |

## Methods
1. Combine both yearly sheets; remove cancelled invoices, rows without Customer ID, and non-positive quantity or price.
2. Create revenue and date columns; aggregate to customer level (spend, orders, items).
3. Scale features, choose k with the elbow method, fit KMeans (k=4, random_state=42).
4. Power Query applies the same cleaning and feeds a one-page Power BI dashboard.

## Tools
Python (Pandas, Matplotlib, Seaborn, Scikit-learn), Power Query, Power BI.

## Repository contents
- `ecommerce_segmentation___1_.ipynb`: cleaning, EDA and KMeans clustering
- `Online_retail_performance_analysis.pbix`: Power BI dashboard
- `Ecommerce_Project_Report.pdf`, `Ecommerce_Presentation.pptx`: report and slides

## Limitations
- Revenue is gross: cancellations were removed, not netted (net is about £16.65M).
- 26,124 duplicate rows (2.1% of revenue) remain; rows without Customer ID were excluded.
- December 2011 is a partial month; only two Novembers are observed.
- Segmentation uses spend and orders only, with no recency and no log transform.

## Next steps
RFM segmentation with log-transformed features, silhouette-based choice of k, net revenue reporting, and a fixed date axis in the dashboard.

## Author
Gayathri Durairaj Yadav, B.Sc. Information Technology. [GitHub](https://github.com/gayathriyadav-06) | [LinkedIn](https://linkedin.com/in/gayathriyadav06)
