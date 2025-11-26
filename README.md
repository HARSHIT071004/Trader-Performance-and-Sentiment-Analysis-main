Trader Performance vs Market Sentiment Analysis
Junior Data Scientist – Trader Behavior Insights Assignment

This project explores how market sentiment (Fear/Greed Index) affects trader performance using Hyperliquid historical trader data. The objective is to uncover hidden patterns that can help develop smarter, sentiment-aware trading strategies.

🚀 Project Overview

This analysis aims to answer three key questions:

Does market sentiment (Fear vs Greed) influence trader PnL?

How do trader behaviors (leverage, position size, side, entries/exits) differ under different sentiment conditions?

Can sentiment trends help predict profitable trading windows?

The project combines two datasets:

1. Bitcoin Market Sentiment Dataset

Date

Classification (Fear / Greed)

2. Hyperliquid Trader History

account

symbol

execution price

size

side (long/short)

time

start position

event

closedPnL

leverage

several other metadata fields

🧹 Data Preprocessing Steps
✔ Converted timestamps

Unified both datasets into standard datetime format

Extracted hour, day, week, month for time-based patterns

✔ Cleaned numeric fields

Converted leverage, size, execution price, and closedPnL to numeric

Handled missing/invalid values

✔ Sentiment Merge

Merged market sentiment dataset with trader dataset on date

Every trader entry inherits the sentiment state of that day

🔍 Analysis & Insights
1. PnL vs Market Sentiment

Compared average and median closedPnL under Fear vs Greed

Distribution plots revealed how sentiment extremes impact trader profitability

2. Leverage Behaviour by Sentiment

Identified whether traders use higher leverage during Greed phases

Found patterns in risk-taking behavior

3. Win-Rate Analysis

Computed win-rate under both sentiments

Analyzed consistency of winning traders

4. Long vs Short Preference

Checked if sentiment affects trader’s bias

Example:

Fear → more short setups

Greed → more long setups

5. Time-based Trading Patterns

PnL by hour of day

PnL by weekday

PnL by sentiment × hour

📈 Visualizations Included

All visualizations are included inside the /plots folder.

PnL Distribution (Fear vs Greed)

Average PnL by Sentiment

Leverage vs Sentiment Boxplot

Win-Rate by Sentiment

Long/Short Ratio Heatmap

Time-of-Day Profitability Graph

Correlation Map of Trading Metrics

🧠 Key Findings (Summary)

Trader PnL shows noticeable shifts between Fear and Greed cycles.

Traders typically take higher leverage during Greed phases.

Win-rate often drops during Fear, despite traders reducing position sizes.

Short trades dominate in Fear, long trades dominate in Greed.

Certain hours (e.g., UTC-based clusters) consistently show better profitability.

These insights can be used to build:

Sentiment-aware entry filters

Risk-adjusted leverage strategies

Better timing models for trade execution

🏗️ Repository Structure
.
├── Preprocessing.ipynb           ← Data cleaning + merging notebook
├── fear_greed_index.csv          ← Market sentiment dataset
├── historical_data.csv           ← Hyperliquid trader dataset
└── merged_data.csv               ← Final merged dataset (ready for EDA)


🛠️ Tech Stack

Python

Pandas

NumPy

Matplotlib / Plotly

Seaborn

Jupyter Notebook

👤 Author

Harshit Sharma
