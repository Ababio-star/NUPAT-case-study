NUPAT AI Fellowship – Stage Two Case Study

This project involves an end-to-end data analysis of cryptocurrency trading and user activity. The goal is to extract actionable market insights, develop a rule-based fraud detection model, and provide strategic business recommendations for specific user segments.

📌 Project Overview

The analysis is divided into three core sections:

Exploratory Data Analysis (EDA): Identifying market trends, top-performing trading pairs, and user deposit habits.

Fraud Detection: Feature engineering and machine learning to identify suspicious user behavior.

Strategic Recommendations: Defining and targeting low-volume traders in specific regions (Kenya).


🛠️ Requirements

To run this notebook, you need Python 3.9+ and the following libraries installed:

pandas - For data manipulation

numpy - For numerical operations

matplotlib - For data visualization

scikit-learn - For machine learning and model evaluation


You can install the dependencies via pip:

Bash

pip install pandas numpy matplotlib scikit-learn
📂 Data Sources

The notebook expects two CSV files located in the project directory:

trades.csv: Contains transaction details including timestamps, pairs, volumes, and amounts.

user_activitycsv.csv: Contains user-specific logs for deposits, withdrawals, and other platform interactions.

🚀 Analysis Breakdown

Part 1: Market Insights

Currency Standardization: Converts local currency volumes to USD using a fixed FX rate of 1500.

Market Dynamics: Identifies the Top 3 traded pairs by volume.

Volatility: Analyzes a 7-day rolling volatility window for the BTCNGN pair.

User Behavior: Visualizes the peak hours and days for user deposits to optimize platform maintenance and marketing.

Part 2: Fraud Detection Model

The project implements a Random Forest Classifier to detect suspicious activity based on engineered features:

Features: Deposit/Withdrawal counts, total USD trade volume, and the Withdraw-to-Deposit ratio.

Labeling: A rule-based logic flags users as "suspicious" if they have high withdrawal ratios but very low trading volume (potential money laundering or "pass-through" behavior).

Performance: Evaluated using a Confusion Matrix and Classification Report (Precision, Recall, F1-Score).

Part 3: Strategic Recommendation

The analysis identifies a "Low-Volume Trader" segment in Kenya, defined by trading activity below the 25th percentile. The recommendation focuses on:

Incentivizing active trading through fee rebates.

Launching educational campaigns to convert "holders" into "traders."

⚙️ How to Use

Ensure trades.csv and user_activitycsv.csv are in the correct path (currently configured for C:\Users\Admin\OneDrive\Desktop\JN\).

Open your terminal and launch Jupyter:

Bash

jupyter notebook

Run the cells sequentially to reproduce the visualizations and model results.
