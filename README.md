# ds_AyushKumar-
# Trader_Performance_Analysis


## Overview

This project analyzes the relationship between market sentiment (Fear & Greed Index) and trader performance. It examines how traders’ profitability, trade size, and win rate are affected by market conditions, providing actionable insights for risk management and trading strategy optimization.

## Dataset

Trader Historical Data (historical_data.csv)

Columns include: Timestamp IST, Closed PnL, Size USD, Execution Price, etc.

Contains individual trade records with timestamps and PnL.

Market Sentiment Data (fear_greed_index.csv)

Columns include: timestamp, value, classification (optional).

Tracks daily Fear & Greed Index values for the market.

Both datasets are merged on the date to analyze performance vs sentiment.

## Features and Processing

Date Preprocessing: Converts timestamps to normalized date format for aggregation.

Sentiment Classification:

Categorical: Fear / Greed

Fine-grained: Extreme Fear, Fear, Neutral, Greed, Extreme Greed

Daily Aggregation:

Total PnL per day

Average Fear & Greed Index per day

## Analysis & Visualizations

Average Trader Profit by Market Sentiment – Bar chart showing average PnL for each sentiment level.

PnL Distribution per Sentiment – Boxplot showing variation in daily PnL across sentiment levels.

Win Rate by Market Sentiment – Bar chart showing proportion of winning trades per sentiment level.

Trader Performance vs Fear & Greed Index – Line chart comparing daily PnL and market sentiment over time.

Trade Size (USD) by Market Sentiment – Boxplot showing how traders adjust trade sizes according to sentiment.

Correlation Matrix of Trading Metrics – Heatmap showing relationships between PnL, trade size, execution price, and sentiment.

## Key Insights

Traders perform better in moderate greed conditions; extreme fear reduces profitability.

Trade size tends to be higher during greed periods, but extreme greed does not guarantee higher profits.

Win rate analysis shows traders are more successful during neutral-to-moderate greed periods.

PnL correlates positively with trade size and moderately with sentiment.

Recommendation: Traders may adjust position sizes and risk strategies based on market sentiment to improve returns.


## How to Run on Google Colab
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload your CSV files (`historical_data.csv` and `fear_greed_index.csv`) to Colab.
3. Install dependencies (if needed):
   ```python
   !pip install pandas numpy matplotlib seaborn
   

## Future Enhancements

Add risk-adjusted metrics like Sharpe ratio and max drawdown.

Include rolling averages and trend analysis for PnL vs sentiment.

Predictive modeling to forecast PnL or winning trades based on sentiment and trade metrics.

Interactive visualizations using Plotly or Altair.

## Author

 Your Name – Ayush Kumar Singh
