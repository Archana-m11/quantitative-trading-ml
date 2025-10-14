Project Overview

This project aims to develop a quantitative trading system that predicts Volkswagen stock price movements using multiple machine learning algorithms. The goal is to enable data-driven trading decisions rather than manual or emotion-based ones.
The system processes historical stock data, merges relevant macroeconomic indicators, and applies various regression models to forecast future price trends.
________________________________________
⚙️ Installation and Setup
To run this project on your local system:
1.	Clone the repository
2.	git clone https://github.com/Archana-m11/quantitative-trading-ml.git
3.	cd quantitative-trading-ml
4.	Create and activate a virtual environment (optional but recommended)
5.	python -m venv venv
6.	venv\Scripts\activate       # For Windows
7.	source venv/bin/activate    # For Mac/Linux
8.	Install dependencies
9.	pip install -r requirements.txt
10.	Run the notebook
11.	jupyter notebook quantitative_trading.ipynb
________________________________________
🤖 Models Used 

Model	Description

ElasticNet Regression	Combines L1 (Lasso) and L2 (Ridge) regularization to reduce overfitting and handle correlated features.
Decision Tree Regressor	Splits data into smaller subsets to learn patterns in a non-linear fashion.
XGBoost Regressor	Boosted tree algorithm optimized for speed and accuracy, effective for tabular financial data.
LightGBM Regressor	Gradient boosting framework using tree-based learning, faster and memory-efficient.
________________________________________
📈 Results & Insights

•	Models were trained and tested on Volkswagen AG and its supplier data.
•	XGBoost and LightGBM achieved the best performance in predicting daily stock trends.
•	The system shows potential for short-term trend forecasting with further tuning and feature engineering.

