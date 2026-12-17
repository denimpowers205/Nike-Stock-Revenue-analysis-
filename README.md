# Nike-Stock-Revenue-analysis-
Nike stock price has fallen from its peak of 179 dollars per share in November 2021, to a now low of $34.19 per share, this project will use ML tools to see if it can predict a increase in nikes stock price. Also discovering underlying reasons of to "Why?" nikes stock is failing.
This project investigates the underlying factors associated with Nike's (NKE) stock performance and explores whether various machine learning techniques can accurately predict the stock's future directional movements (Up vs. Down/Unchanged).

Here is a comprehensive breakdown of the project divided into its key phases:

1. Project Objectives & Context
The Core Question: What key indicators are most closely tied to Nike's stock movement, and can machine learning predict if the price will rise or fall?
The Market Context: Nike's stock experienced a dramatic drop from its historic high of roughly $179 per share in November 2021 to multi-year lows. This project seeks to understand "Why?" using financial analysis while testing ML tools' capability to forecast daily and monthly price directions.
2. Data Sourcing & Exploratory Analysis
Datasets Used: Annual Balance Sheets, Annual Cash Flow, Annual Financials, and Historical Daily Price data (covering 2019 to late 2026) for Nike (NKE), Adidas (ADDYY), Lululemon (LULU), and the S&P 500 Index (VOO).
Comparative Stock Analysis: By benchmarking Nike against primary athletic wear competitors (Adidas and Lululemon) and the broader market (S&P 500), the project establishes relative volatility, average daily returns, and correlations.
Key Statistical Findings:
Volatility: Lululemon and Adidas showed the highest daily fluctuations (volatilities of 2.73% and 2.39%), while the diversified VOO was the lowest (1.27%). Nike stood at a moderate 2.27%.
Correlations: Nike shows a relatively strong correlation with VOO (0.57), indicating that its broad direction is heavily influenced by systemic macroeconomic movements.
Historical Event Analysis: The project dives deep into Nike's top 5 worst single-day drops (2019–2026), isolating specific external catalysts:
June 28, 2024 (-19.98%): Weak earnings, downgraded revenue forecasts, and rising pressure from challengers (Hoka, On, Adidas).
April 1, 2026 (-15.51%): Sudden market updates surrounding product lines.
April 3, 2025 (-14.44%): Impact of import tariffs on Asian manufacturing hubs.
September 30, 2022 (-12.81%): Excessive inventory glut leading to heavy promotional discounting and margin drops.
December 22, 2023 (-11.83%): Announcement of a massive $2 billion cost-cutting restructuring plan.
3. Machine Learning & Predictive Modeling
The project designs, trains, and evaluates three distinct architectures using technical, competitor, and market features:

Logistic Regression (Linear Classification)
Random Forest Classifier (Ensemble Non-linear Decison Trees)
LSTM - Long Short-Term Memory (Sequential Deep Learning Network)
Monthly Predictions vs. Daily Predictions
The Monthly Approach: Models were initially trained on historical monthly rows. On this smaller dataset, Logistic Regression outperformed other methods with an accuracy of 63.6% (over doubling a baseline accuracy of 27.3%), while Random Forest scored 54.5%.
The Daily Approach: To support deep learning, the dataset was expanded to a much larger daily frequency (~1,933 trading days).
LSTM (Daily): Achieved 53.23% accuracy.
Logistic Regression (Daily): Achieved 56.3% accuracy.
Random Forest (Daily): Achieved 44.2% accuracy.
Feature Importance Insights: Using Random Forest's internal metrics, the most influential variables determining model choices were ADIDAS_Return, NKE_Volume, and ADIDAS_Price, showing that competitor momentum and retail trading activity heavily dictate Nike's immediate stock trends.
4. Key Takeaways & Limitations
Market Complexity: The project highlights the "random walk" nature of stock prices. While technical and historical pricing indicators can predict some variance, they struggle to factor in external systemic shocks (e.g., political tariffs, changes in global trade policies, or spontaneous consumer shifts).
Data Sizing: Sophisticated models like LSTMs function best when trained on huge volumes of daily or high-frequency data, whereas classic models like Logistic Regression can often prove more robust on smaller, noisier datasets.
5. Interactive Dashboard
To wrap the project up, an interactive Dash app was built to bundle visual diagnostics into a unified interface, including:

Normalized Stock Price Chart: Re-baselines NKE, VOO, LULU, and ADDYY to $100 starting values to track and contrast pure percentage growth over several years.
Model Accuracy Performance Chart: A visual comparison of model outcomes.
Feature Importance Plot: A clean horizontal bar chart displaying exactly what variables the Random Forest model prioritizes.
