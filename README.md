# Olist-Brazilian-E-Commerce-Analytics-Project
A reproducible, Python-led end-to-end analysis of Brazilian e-commerce data, combining data engineering, data-quality auditing, February 2018 business analytics, statistical testing, delivery-performance machine learning, Portuguese review NLP, SQL, R, and Power BI.

Project Overview

This project investigates customer purchasing behaviour, sales performance, payment methods, product categories, delivery operations, customer satisfaction, and review sentiment using the Brazilian E-Commerce Public Dataset by Olist.

The primary analysis focuses on February 2018, while the complete historical dataset is retained for annual comparisons and time-based model development.

The project uses Python as its primary analytical language, supported by SQLite SQL, R, and Power BI.

Dataset Source and Attribution

Dataset: Brazilian E-Commerce Public Dataset by Olist

Kaggle link:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Published by: Olist (olistbr) on Kaggle, with three additional collaborators displayed on the dataset page.

Original data provider: Olist.

License: CC BY-NC-SA 4.0 (Attribution-NonCommercial-ShareAlike 4.0 International).

The dataset contains approximately 100,000 anonymized orders from Brazilian marketplaces between 2016 and 2018. It includes information about orders, customers, products, sellers, payments, shipping, geographical locations, and customer reviews.

The original dataset is not redistributed in this repository. Download it directly from the original Kaggle source and review its current license and usage conditions before reuse.

Main Objectives

Examine overall e-commerce activity and February 2018 purchasing trends.

Audit data quality, missing values, duplicates, relationships, and inconsistencies.

Analyse sales, freight, payment methods, product categories, and order status.

Evaluate delivery duration and late-delivery performance.

Investigate geographical differences in customer and delivery activity.

Examine customer satisfaction and review-score distributions.

Apply machine learning to delivery-performance prediction.

Apply NLP to Portuguese customer review comments.

Produce reproducible SQL and R analytical workflows.

Prepare Power BI dashboards and business recommendations.

Study Period

The source purchase-date range is September 2016 to October 2018.

February 2018 is the primary monthly analysis period because it contains substantially more orders than February 2017.

Selected February 2018 findings:

Metric

Result

Total orders

6,728

Item sales

R$844,178.71

Freight value

R$142,730.25

Payment value

R$992,463.34

Completed deliveries

6,555

Late deliveries

1,048

Late-delivery rate

15.99%

Average review score

3.83 / 5

Financial values are displayed using the Brazilian real convention (R$). The source tables do not contain a separate currency-code field, so this presentation convention should be considered when interpreting the amounts.

Technologies and Methodology

Python — Primary Language

Python is used for the complete analytical workflow:

Data import using pandas.

Numerical processing using NumPy.

Data cleaning and transformation.

Date and time processing.

Data-quality auditing.

Exploratory data analysis (EDA).

Descriptive and inferential statistics.

Data visualization.

Machine learning and model evaluation.

Portuguese review-text NLP.

Feature importance and analytical exports.

SQLite database creation.

Power BI dataset preparation.

Machine Learning

Delivery-performance classification uses historical records to predict whether a completed order will arrive later than its estimated delivery date.

The models include:

Majority-class baseline.

Logistic Regression.

Random Forest.

The models are evaluated using accuracy, balanced accuracy, precision, recall, F1-score, ROC-AUC, and average precision.

February 2018 time-based test results:

Model

ROC-AUC

Average Precision

Majority baseline

0.500

0.160

Logistic Regression

0.706

0.323

Random Forest

0.714

0.348

The models are trained on earlier historical records and evaluated using February 2018 completed deliveries.

NLP — Portuguese Customer Reviews

Natural Language Processing is applied to customer review comments.

The workflow includes:

Review-text preparation.

Text vectorization using TF-IDF.

Logistic Regression classification.

Low-rating versus high-rating sentiment classification.

Confusion matrix and classification metrics.

Identification of influential positive and negative terms.

Ratings of 1–2 are grouped as low, ratings of 4–5 as high, and neutral three-star reviews are excluded from binary classification.

The review model uses an order-grouped holdout to reduce the possibility of related reviews appearing in both training and testing data.

NLP model results:

Metric

Result

Accuracy

92.74%

Precision

83.50%

Recall

93.81%

F1-score

88.36%

ROC-AUC

97.21%

Explainable AI

Permutation feature importance is used to examine the delivery model's reliance on its input features.

The results provide a diagnostic view of model behaviour rather than causal explanations.

SQL

SQLite supports additional analytical queries, including:

Monthly order summaries.

February sales analysis.

Product-category performance.

Payment-method analysis.

Delivery performance.

Customer activity.

Review-score analysis.

Geographical summaries.

R

A supplementary base R script independently checks selected dataset statistics, counts, and analytical results.

Power BI

Power BI assets include:

Executive Overview dashboard preview.

Delivery and Customer Experience dashboard preview.

Import-ready CSV files.

DAX measures.

Custom JSON theme.

Data-model and visualization guide.

The dashboard designs use KPI cards, donut charts, geographical maps, trend charts, status visualizations, and other complementary visual formats.

Data Science and AI Method Decisions

Machine learning and NLP are included because the dataset supports delivery labels and Portuguese customer review text.

Deep learning is not included because the selected tabular and text-classification tasks can be addressed with interpretable classical models without requiring additional neural-network complexity.

OpenCV and computer vision are not included because the supplied dataset does not provide image files or pixel data for image analysis.

Project Structure

Olist-Brazilian-Ecommerce-Analytics/
│
├── python/
│   ├── run_analysis.py
│   ├── create_supporting_figures.py
│   └── create_powerbi_previews.py
│
├── sql/
│   └── olist_analysis.sql
│
├── r/
│   └── independent_checks.R
│
├── powerbi/
│   ├── Measures.dax
│   ├── Theme.json
│   └── Model_Guide.md
│
├── data/
│   └── raw/
│       └── README.txt
│
├── outputs/
│   ├── figures/
│   ├── tables/
│   ├── powerbi/
│   ├── olist_analytics.sqlite
│   ├── metrics.json
│   └── execution_summary.txt
│
├── report/
│   ├── Olist_Ecommerce_Research_Report.pdf
│   └── Programming_Companion.pdf
│
├── requirements.txt
└── README.md

Installation and Reproducibility

1. Clone the Repository

git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git

cd YOUR-REPOSITORY

2. Download the Dataset

Download the Brazilian E-Commerce Public Dataset directly from Kaggle:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Extract the nine CSV files into:

data/raw/

The expected source files are:

olist_customers_dataset.csv
olist_geolocation_dataset.csv
olist_order_items_dataset.csv
olist_order_payments_dataset.csv
olist_order_reviews_dataset.csv
olist_orders_dataset.csv
olist_products_dataset.csv
olist_sellers_dataset.csv
product_category_name_translation.csv

3. Install Dependencies

python -m pip install -r requirements.txt

4. Execute the Main Python Analysis

python python/run_analysis.py \
    --data-dir data/raw \
    --output-dir outputs

5. Generate Supporting Figures and Dashboard Previews

python python/create_supporting_figures.py

python python/create_powerbi_previews.py

6. Execute SQL

Use SQLite to query the generated database:

outputs/olist_analytics.sqlite

The SQL source is available in:

sql/olist_analysis.sql

7. Execute R Checks

Run the supplementary R script using:

Rscript r/independent_checks.R

The R script is provided for independent verification. It was not executed in the original analysis environment because Rscript was unavailable there.

Power BI Dashboard Previews

Two static dashboard previews are included:

Executive Overview — purchasing activity, sales, payments, customer and category summaries.

Delivery & Customer Experience — delivery performance, geographical activity, customer satisfaction, and related measures.

The Power BI folder contains the theme, DAX measures, and model guide. The PNG dashboard previews are static images, not native editable PBIX files.

Main Deliverables

Deliverable

Description

Research Report

Dataset background, methodology, analysis, results, figures, and recommendations

Programming Companion PDF

Commented code, inputs, outputs, explanations, and recommendations

Python scripts

Reproducible analytical workflow

SQL scripts

Database queries and aggregations

R script

Independent analytical checks

SQLite database

Generated analytical database

Power BI assets

CSV imports, DAX, theme, and dashboard previews

Figures and tables

Exported analytical results

Limitations

The dataset represents historical anonymized marketplace activity and does not establish causal relationships.

February 2018 is a historical study period, not a current-market representation.

The delivery models require further prospective and external validation before operational use.

Orders without both actual and estimated delivery timestamps are excluded from the completed-delivery late/on-time classification.

Neutral three-star reviews are excluded from binary sentiment modelling.

NLP performance is specific to the selected review-text labels and evaluation split.

The geographical map uses state-level location summaries rather than official state-boundary polygons.

Financial currency formatting should be interpreted with the source schema limitations in mind.

Dataset Credit

All dataset credit belongs to Olist, the original provider and Kaggle publisher of the Brazilian E-Commerce Public Dataset.

Please refer to the original dataset page for its documentation, collaborators, version history, and license:

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

Author

Maha Abdalla Aly

This project was developed as an end-to-end portfolio study demonstrating Python-based data analytics, machine learning, NLP, SQL, R, statistical analysis, and business intelligence.
