<# E-Commerce Funnel Drop Analysis

## Project Overview
This project analyzes e-commerce customer journey data to understand customer behavior, identify funnel drop-off points, and evaluate purchase conversion rates.

The objective is to discover where customers leave the shopping journey and identify opportunities to improve the e-commerce conversion rate.

## Project Objectives
- Analyze the complete customer purchase journey.
- Identify drop-off rates at each funnel stage.
- Compare conversion rates across countries and devices.
- Analyze purchase behavior by day and time.
- Understand the relationship between cart items and purchases.
- Generate actionable business insights.

## Dataset Information
- Dataset: E-Commerce Customer Journey
- Original records: 12,719
- Original columns: 10
- Unique sessions: 5,000

### Dataset Columns
- SessionID
- UserID
- Timestamp
- PageType
- DeviceType
- Country
- ReferralSource
- TimeOnPage_seconds
- ItemsInCart
- Purchased

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning and Preparation
- Loaded the customer journey dataset.
- Checked missing values.
- Checked duplicate records.
- Converted Timestamp into datetime format.
- Extracted HourOfDay, DayOfWeek, Date, Month, and Month_Name.
- Prepared session-level data for purchase analysis.

## Analysis Performed

### 1. Overall Funnel Analysis
Analyzed five stages:
- Home
- Product Page
- Cart
- Checkout
- Confirmation

Identified Product Page to Cart as the stage with the highest estimated drop-off rate (59.89%).

### 2. Monthly Funnel Analysis
Compared funnel activity and conversion rates across months.

### 3. Country-wise Analysis
Compared customer conversion performance across different countries.

### 4. Device-wise Analysis
Compared conversion rates for Desktop, Mobile, and Tablet users.

### 5. Referral Source Analysis
Analyzed customer traffic sources such as Google, Email, Social Media, and Direct.

### 6. Cart Items vs Purchase Analysis
Examined purchase rates based on the number of items in the cart.

### 7. Day-wise Purchase Analysis
Analyzed purchase patterns across all seven days of the week.

### 8. Hour-wise Purchase Analysis
Identified hourly purchase trends.

### 9. Time Period Analysis
Compared purchase rates across Morning, Afternoon, Evening, and Night.

## Key Business Insights
- Overall session-level purchase rate: 20.20%.
- France recorded the highest country conversion rate (22.61%).
- Desktop recorded the highest device conversion rate (20.35%).
- Sunday recorded the highest day-wise purchase rate (21.72%).
- Afternoon recorded the highest time-period purchase rate (21.16%).
- 5 PM recorded the highest hourly purchase rate (23.39%).
- Sessions with 3 cart items recorded the highest purchase rate (38.17%).

## Business Recommendations
- Improve product page design and product information.
- Make the Add to Cart process easier.
- Review the checkout experience.
- Investigate differences in country-wise conversion.
- Optimize the shopping experience across devices.
- Test marketing campaigns during higher-conversion periods.

## Project Structure

```text
Funnel-Drop-Analysis/
│
├── images/
├── funnel_drop_analysis.ipynb
├── funnel-drop-data.csv
├── README.md
├── requirements.txt
└── runtime.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Install Python.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open Jupyter Notebook:

```bash
python -m notebook
```

5. Open `funnel_drop_analysis.ipynb`.
6. Run all cells from top to bottom.

## Dataset Source
[Kaggle – E-Commerce Customer Journey: Click to Conversion](https://www.kaggle.com/datasets/sufya6/e-commerce-customer-journey-click-to-conversion)

## Conclusion
This project demonstrates how Python-based data analysis can help understand e-commerce customer behavior, identify potential funnel bottlenecks, and generate data-driven business recommendations.

**Project Category:** Data Analysis | E-Commerce | Customer Behavior Analysis
