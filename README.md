# Customer Segmentation Analysis

##  Project Overview
Analysis of 500,000+ e-commerce transactions to segment customers using RFM analysis and K-means clustering, enabling targeted marketing strategies.

##  Business Problem
E-commerce companies struggle to personalize marketing at scale. This project identifies distinct customer groups to optimize marketing spend and improve customer retention.

##  Key Results
- **Analyzed**: 541,909 transactions from 4,372 unique customers
- **Identified**: 4 distinct customer segments
- **Actionable Output**: Specific marketing strategies for each segment

##  Technologies Used
- **Python**: pandas, NumPy, scikit-learn
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: K-means clustering, Elbow method
- **Statistics**: RFM analysis, normalization

## Project Structure
```
customer-segmentation/
├── Customer_Segmentation_Analysis.ipynb    # Main analysis notebook
├── online_retail.xlsx                      # Raw data
├── customer_segmentation_results.csv       # Analysis output
├── requirements.txt                        # Python dependencies
└── README.md                               # This file
```

## How to Run
1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Open Jupyter Notebook: `jupyter notebook`
4. Run `Customer_Segmentation_Analysis.ipynb`

## Methodology

### 1. Data Cleaning
- Removed cancelled transactions (InvoiceNo starting with 'C')
- Filtered out rows with missing CustomerID
- Eliminated negative quantities and zero prices
- Cleaned dataset: ~400,000 quality transactions

### 2. RFM Analysis
- **Recency**: Days since last purchase
- **Frequency**: Total number of purchases
- **Monetary**: Total amount spent

### 3. K-Means Clustering
- Normalized RFM values using StandardScaler
- Applied Elbow method to determine optimal clusters (k=4)
- Segmented customers using K-means algorithm

### 4. Business Insights
Translated segments into actionable categories:
- **Champions**: High value, frequent, recent buyers
- **Loyal Customers**: Regular purchasers with good value
- **Potential**: New or developing customers
- **At-Risk**: Inactive customers needing re-engagement

### Business Recommendations

##  Contact
**Julian Trevino**  
- Email: julian_trevino@icloud.com
- LinkedIn: [https://www.linkedin.com/in/juliantrev/]
- Portfolio: [https://github.com/Juliantrevino]

## License
This project is available for educational and portfolio purposes.

---
*Created as part of data analytics portfolio*
