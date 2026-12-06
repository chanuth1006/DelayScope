# DelayScope

**E-Commerce Delivery Reliability & Logistics Performance Analysis**

DelayScope is an exploratory data analytics project that uses historical Brazilian e-commerce data to evaluate delivery reliability, investigate factors associated with delays, and identify opportunities for logistics performance improvement.

## Project overview

DelayScope is my first data analytics project as part of my learning journey towards Data Science. As a Transport Management and Logistics Engineering undergraduate at the University of Moratuwa, I developed this project to apply the knowledge gained through LinkedIn Learning and Kaggle courses to a real-world problem within my academic domain. The project aims to connect data analytics with transportation, logistics and supply chain management while developing practical analytical skills.
The project analyses **95,082 cleaned delivered orders** from the Olist Brazilian E-Commerce Public Dataset. It combines delivery timestamps, customer locations, order item information, freight charges and customer reviews into a single order-level analytical dataset.

## Research questions

1. What percentage of delivered orders arrive later than their estimated delivery dates?
2. How does delivery performance vary across customer regions?
3. Are higher freight charges associated with faster or more reliable delivery?
4. How does delivery performance change over time?
5. Are delivery delays associated with lower customer review scores?

An additional logistics analysis compares approval, dispatch and transit durations to identify potential areas for improvement.

## Dataset

This project uses the Olist Brazilian E-Commerce
Public Dataset, available on Kaggle.

[Download the original dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The raw CSV files are not included in this repository
to keep the repository lightweight.

Create a folder named `data` in the project directory
and place the following files inside:

- `olist_orders_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_reviews_dataset.csv`

All credit for the original dataset belongs to Olist.

## Tools and techniques

- Python, Pandas and NumPy
- Matplotlib and Pandas plotting methods
- Jupyter Notebook
- Exploratory data analysis, data quality validation and cleaning
- Datetime processing and feature engineering
- Order-level aggregation and left joins
- Descriptive statistics, KPI calculations and data visualisation

## Methodology

1. Explore the source datasets and assess missing values, duplicates and chronological inconsistencies.
2. Clean order records and select successfully delivered orders for the main analysis.
3. Engineer delivery duration, delay and logistics stage duration features.
4. Aggregate order items and reviews to order level, then integrate the datasets using left joins.
5. Analyse delivery reliability, regional performance, freight charges, monthly trends and customer satisfaction.
6. Compare logistics stage durations and develop recommendations based on the results.

## Key findings

| Indicator | Result |
|---|---:|
| Delivered orders analysed | 95,082 |
| Delivery promise fulfilment rate | 93.15% |
| Late delivery rate | 6.85% |
| Late deliveries | 6,509 |
| Customer review coverage | 99.33% |

- **Delivery reliability:** 6,509 delivered orders arrived after their estimated delivery dates.
- **Regional performance:** Alagoas recorded the highest observed state-level late delivery rate (21.12%).
- **Freight charges:** The late delivery rate increased from 4.46% in the lowest freight category to 8.04% in the highest. Higher charges were also associated with longer average delivery durations.
- **Monthly trends:** March 2018 recorded the highest late delivery rate (18.97%) among months included in the trend analysis.
- **Customer satisfaction:** Early deliveries received an average order-level review score of 4.29/5, compared with 2.27/5 for late deliveries.
- **Logistics performance:** Transit accounted for 74.21% of average fulfilment time and represented the largest stage-duration difference between early and late deliveries.

## Selected visualisations

### Overall delivery performance

![Overall delivery performance](images/delivery_performance.png)

91.80% early, 1.35% on the estimated date, 6.85% late.

### Late delivery rate by customer state

![Late delivery rate by customer state](images/regional_late_delivery_rate.png)

Alagoas recorded the highest observed late delivery rate (21.12%).

### Late delivery rate by freight category

![Late delivery rate by freight category](images/freight_late_delivery_rate.png)

Late delivery rates rose from 4.46% to 8.04% across the freight groups.

### Monthly late delivery rate

![Monthly late delivery rate](images/monthly_late_delivery_rate.png)

March 2018 recorded the highest late delivery rate among included months (18.97%). The original chart uses observed purchase-month labels; missing calendar months are not plotted.

### Average review score by delivery performance

![Average review score by delivery performance](images/review_score_by_delivery.png)

Early orders averaged 4.29/5; late orders averaged 2.27/5.

### Dissatisfaction by delay severity

![Dissatisfaction by delay severity](images/dissatisfaction_by_delay_severity.png)

Dissatisfaction is defined as an average order-level review score of 2 or below.

### Fulfilment duration by delivery performance

![Fulfilment duration by delivery performance](images/fulfilment_duration.png)

Transit accounts for the largest measured difference between early and late orders.

## Recommendations

- Investigate transportation routes and carrier performance to identify opportunities to reduce transit time.
- Improve seller preparation and carrier handover processes.
- Prioritise regional improvements based on both late delivery rates and order volumes.
- Refine delivery estimates using historical performance and order characteristics.
- Support capacity planning during high-demand periods and provide proactive delivery updates.

## Limitations

This is a descriptive and exploratory analysis of historical Brazilian e-commerce data. The main analysis includes only successfully delivered orders after data quality filtering. Orders without matching reviews are excluded from customer satisfaction analysis; months with fewer than 100 delivered orders are excluded from monthly comparisons. Review averaging can hide differences between individual ratings. Factors such as carrier identities, transportation distance and product characteristics are not controlled for, so the identified relationships do not establish causation.

## Repository structure

```text
DelayScope/
├── DelayScope_Analysis.ipynb
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── images/
└── data/    # Create locally; not included on GitHub
```

## How to run

1. Clone or download the repository.
2. Download the Olist dataset using the Kaggle link above.
3. Place the following files in a `data/` directory next to the notebook:
   - `olist_orders_dataset.csv`
   - `olist_customers_dataset.csv`
   - `olist_order_items_dataset.csv`
   - `olist_order_reviews_dataset.csv`
4. Install the dependencies from the project directory:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Launch Jupyter Notebook from the repository root:

   ```bash
   jupyter notebook
   ```

6. Open `DelayScope_Analysis.ipynb` and run all cells in order.

The notebook was saved with Python 3.13.9. Dependency versions are not pinned here; use the same package versions as the original environment if exact reproducibility is required.

## Project purpose

This project was developed to apply Python and Pandas to a real-world logistics problem and develop practical skills in data analytics, supply chain analytics and data-driven decision-making.

## Licence

The original code in this project is licensed under the MIT License.

The Olist dataset is subject to its own licensing terms, available on the original Kaggle dataset page.
