#  Customer Segmentation with RFM Analysis (Power BI & Python)

##  Project Overview
This project implements **RFM (Recency, Frequency, Monetary) Analysis** to segment customers based on purchasing behavior using the **Online Retail dataset**. The objective is to support **data-driven marketing decisions**, customer retention strategies, and revenue optimization.

The project combines **Python-based analytics** with an **interactive Power BI dashboard** for executive-level insights.


##  Dataset
**Online Retail Dataset**
- 541,909 transactions
- 4,300+ customers
- Period: Dec 2010 – Dec 2011

**Key Fields**
- CustomerID
- InvoiceDate
- InvoiceNo
- Quantity
- UnitPrice
- Country



##  Data Preparation
- Removed missing `CustomerID`
- Filtered out returned transactions
- Converted date fields to datetime
- Created `TotalPrice = Quantity × UnitPrice`



##  RFM Metrics
| Metric | Description |
|------|------------|
| Recency | Days since last purchase |
| Frequency | Number of unique invoices |
| Monetary | Total customer spend |

A snapshot date was defined as one day after the final transaction.


##  RFM Scoring
- Each RFM metric scored on a **1–5 scale using quintiles**
- Ranking applied to avoid duplicate bin issues
- Higher scores indicate higher customer value


##  Customer Segmentation
Customers were grouped into the following segments:
- Champions
- Loyal Customers
- Big Spenders
- Potential Loyalists
- At Risk
- Hibernating

Each segment reflects a distinct behavioral and revenue profile.


##  Geographic Attribution
Each customer was assigned a primary country based on transaction frequency, enabling regional segmentation analysis.


##  Power BI Dashboard
The dashboard includes:
- KPI cards (Customers, Revenue, Avg RFM)
- Customer count & revenue by segment
- RFM behavior analysis
- Country-level segmentation
- Interactive slicers



## Tools Used
- Python (Pandas, NumPy, Matplotlib)
- Power BI
- Jupyter Notebook



##  Business Value
- Identifies high-value and at-risk customers
- Enables targeted marketing campaigns
- Supports customer retention strategies
- Improves revenue visibility by segment and region



##  Author
**James Kingsley Philip**  
Data Scientist | Analytics & BI  

# Open to feedback and collaboration


