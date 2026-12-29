# 📦 OrderToDoor

### Supply Chain Analytics & Delivery Prediction

An end-to-end data analytics and machine learning project focused on understanding supply chain operations, uncovering delivery-risk patterns, and predicting the likelihood of late deliveries.

## 🎯 Problem Statement

Late deliveries impact customer satisfaction, operational efficiency, and business performance. Identifying potential delivery risks early can help businesses improve logistics planning and make better operational decisions.

**OrderToDoor** analyzes historical supply chain data to identify factors associated with late deliveries, generate actionable business insights, and build machine learning models to predict late-delivery risk at the order level.

## 📌 Project Overview

The project covers:

- Data cleaning, preprocessing, and validation.
- Exploratory Data Analysis (EDA) to identify operational patterns.
- Statistical analysis to examine relationships with delivery risk.
- Business analysis and data-driven recommendations.
- Feature engineering at the order level.
- Training and evaluation of multiple classification models.

## ✨ Project Highlights

- Analyzed 180K+ supply chain records.
- Performed EDA and statistical hypothesis testing.
- Conducted order-level feature engineering.
- Implemented leakage-aware ML preprocessing pipelines.
- Compared three classification algorithms.
- Selected Logistic Regression based on F1-score.

## 📊 Dataset

The project uses the **DataCo Supply Chain Dataset**, containing historical supply chain, order, customer, product, sales, and shipping information.

### Dataset Details

| Attribute         | Details                        |
| ----------------- | ------------------------------ |
| Dataset           | DataCo Supply Chain Dataset    |
| Original Records  | 180,519                        |
| Original Features | 53                             |
| Unique Orders     | 65,752                         |
| Data Format       | CSV                            |
| File Name         | `DataCoSupplyChainDataset.csv` |

### Key Data Attributes

- **Order Information:** Order ID, order date, order status.
- **Shipping Information:** Shipping mode, actual shipping days, scheduled shipping days, delivery status.
- **Customer Information:** Customer segment, city, country, state.
- **Product Information:** Product category, department, quantity.
- **Sales Information:** Sales, discounts, profit ratio, order item prices.
- **Geographic Information:** Customer and order locations.

> **Note:** The original dataset is not included in this repository. Place `DataCoSupplyChainDataset.csv` inside `data/raw/` before running the notebook.

## 🛠️ Tech Stack

- **Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Machine Learning:** Scikit-learn
- **Development Environment:** Jupyter Notebook
- **Version Control:** Git & GitHub

## ⚙️ Project Workflow

1. **Data Cleaning:** Inspected dataset structure, handled missing values and duplicates, and prepared data for analysis.
2. **Exploratory Data Analysis:** Analyzed delivery performance, shipping modes, customer segments, product categories, geographic patterns, and sales trends.
3. **Statistical Analysis:** Applied Chi-Square tests and Cramér's V to examine categorical relationships.
4. **Business Insights:** Identified operational patterns and developed data-driven recommendations.
5. **Feature Engineering:** Aggregated records at the order level, engineered predictive features, and prevented data leakage.
6. **Model Development:** Built preprocessing pipelines using imputation, scaling, and one-hot encoding.
7. **Model Training:** Trained Logistic Regression, Decision Tree, and Random Forest classifiers.
8. **Model Evaluation:** Compared model performance using Accuracy, Precision, Recall, and F1-score to select the best-performing model.

## 📈 Key Business Insights & Findings

- **Delivery Performance:** 54.83% of orders were marked as late deliveries.
- **Shipping Mode:** First Class had the highest late-delivery risk rate (95.27%), followed by Second Class (76.72%).
- **Product Category:** Cleats contributed the highest number of late-risk orders (11,228).
- **Geographic Analysis:** Western Europe recorded the highest number of late-risk orders (5,585).
- **Customer Segment:** Consumer customers contributed the largest share of late-risk orders (51.80%).
- **Statistical Analysis:** Shipping Mode showed a significant association with late-delivery risk (Cramér's V = 0.46), while Market showed no significant association.

## 📊 Project Visualizations

### Exploratory Data Analysis

|                 Shipping Duration Analysis                 |               Shipping Mode Analysis               |
| :--------------------------------------------------------: | :------------------------------------------------: |
| ![Shipping Duration](visualizations/shipping_duration.png) | ![Shipping Mode](visualizations/shipping_mode.png) |

|                Customer Segment Analysis                 |                Regional Analysis                 |
| :------------------------------------------------------: | :----------------------------------------------: |
| ![Customer Segment](visualizations/customer_segment.png) | ![Order Region](visualizations/order_region.png) |

|              Order Volume Analysis               |                      Monthly Sales Trend                       |
| :----------------------------------------------: | :------------------------------------------------------------: |
| ![Order Volume](visualizations/order_volume.png) | ![Monthly Sales Trend](visualizations/monthly_sales_trend.png) |

|                      Correlation Heatmap                       |                       Regional Business Prioritization                       |
| :------------------------------------------------------------: | :--------------------------------------------------------------------------: |
| ![Correlation Heatmap](visualizations/correlation_heatmap.png) | ![Regional Business Priority](visualizations/regional_business_priority.png) |

## 🤖 Model Performance & Evaluation

Three classification models were trained and evaluated on the same test dataset of 13,151 records.

### Model Comparison

| Model               | Accuracy | Precision | Recall | F1-Score |
| ------------------- | -------: | --------: | -----: | -------: |
| Logistic Regression |   0.6806 |    0.7544 | 0.6190 |   0.6800 |
| Random Forest       |   0.6791 |    0.7746 | 0.5849 |   0.6665 |
| Decision Tree       |   0.6211 |    0.6580 | 0.6431 |   0.6505 |

### 🏆 Best Performing Model: Logistic Regression

Logistic Regression achieved the highest F1-score among the three models and was selected as the best-performing model.

**Evaluation Highlights:**

- Accuracy: 68.06%
- Precision: 75.44%
- Recall: 61.90%
- F1-Score: 68.00%

**Model Selection:** F1-score was used as the primary selection metric because it balances Precision and Recall, considering both false positives and false negatives.

## 📁 Project Structure

```
OrderToDoor/
│
├── data/
│   ├── raw/
│   │   ├── DataCoSupplyChainDataset.csv
│   │   └── DescriptionDataCoSupplyChain.csv
│   └── processed/
│       └── cleaned_supply_chain.csv
│
├── notebooks/
│   └── 01_supply_chain_analysis.ipynb
│
├── reports/
│   └── Business_Insights.md
│
├── visualizations/
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Execution

```bash
git clone https://github.com/<your-username>/supply-chain-analytics-and-delivery-prediction.git
cd supply-chain-analytics-and-delivery-prediction
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

## 🚀 Future Improvements

- Hyperparameter tuning and cross-validation.
- Experiment with advanced classification algorithms.
- Improve late-delivery prediction performance.
- Develop an interactive analytics dashboard.

## 👨‍💻 Author

**Manasvi Patidar**
