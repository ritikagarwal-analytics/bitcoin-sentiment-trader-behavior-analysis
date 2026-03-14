# Bitcoin Sentiment & Trader Behavior Analysis

## Overview

This project analyzes how **Bitcoin market sentiment influences trader behavior, trading activity, and profitability** using historical trading data and the **Bitcoin Fear & Greed Index**.

The goal is to identify behavioral patterns in trading decisions under different market sentiment conditions and generate **actionable insights for trading strategies**.

This analysis was conducted as part of a **Data Science Internship assessment**.

---

## Problem Statement

Market sentiment plays a critical role in financial markets, particularly in cryptocurrency trading where emotions often drive market behavior.

This project aims to answer the following questions:

- Does trader profitability differ during **Fear vs Greed market conditions**?
- Do traders adjust their **trade size, frequency, or direction** based on sentiment?
- Are certain **types of traders consistently more profitable**?

Understanding these relationships can help traders make **better risk-adjusted trading decisions**.

---

## Datasets

Two datasets were used in this analysis.

### 1. Historical Trading Data

Contains detailed trading activity including:

- Trader account identifier  
- Execution price  
- Trade size (tokens and USD)  
- Trade direction (BUY / SELL)  
- Timestamp  
- Realized profit or loss (Closed PnL)

This dataset captures **real trader behavior and performance**.

---

### 2. Bitcoin Fear & Greed Index

Daily sentiment indicator representing the emotional state of the Bitcoin market:

- Sentiment score (0–100)
- Sentiment classification (Fear, Greed, Extreme Fear, etc.)
- Date

This dataset reflects the **psychological state of the market**.

---

## Methodology

### Data Preparation

- Loaded both datasets
- Checked for missing values and duplicates
- Converted timestamps to daily date format
- Merged trading data with sentiment data

---

### Key Metrics Created

Several trading metrics were computed:

- Win rate
- Average trade size
- Daily trading activity
- Long vs short trade ratio
- Daily profit (PnL)

---

### Behavioral Analysis

Trader behavior was analyzed under different market sentiment conditions using visualizations such as:

- Profit distribution by sentiment
- Trading activity by sentiment
- Average trade size by sentiment
- Long vs short trading behavior
- Trade size distribution
- Daily profit trends

---

### Trader Segmentation

Traders were segmented into behavioral groups:

- **Large vs Small Traders** (based on trade size)
- **Frequent vs Infrequent Traders** (based on trading activity)
- **Winning vs Losing Traders** (based on average profitability)

This segmentation helps identify **performance differences across trader types**.

---

## Key Insights

**Market Fear Drives Trading Activity**

Trading activity increases significantly during **Fear periods**, suggesting traders become more active during volatile market conditions.

**Larger Trades Tend to Generate Higher Profits**

Large traders demonstrate substantially higher average profitability compared to smaller traders.

**Selective Trading Outperforms Frequent Trading**

Infrequent traders tend to achieve higher profitability, indicating that **disciplined and selective trading may outperform aggressive trading**.

**Profitability is Uneven Over Time**

Daily profit analysis reveals that **a small number of high-impact trades contribute significantly to overall profitability**.

---

## Strategy Recommendations

### Volatility-Based Trading During Fear

Fear periods show higher volatility and trading activity. Traders may benefit from **short-term momentum or volatility strategies**, while maintaining strict risk management.

### Sentiment-Aware Position Sizing

Position sizes may be adjusted based on market sentiment:

- Increase exposure during **strong sentiment phases**
- Reduce exposure during **neutral market conditions**

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Repository Structure

```
bitcoin-sentiment-trader-behavior-analysis
│
├── bitcoin_sentiment_trader_behavior_analysis.ipynb
└── README.md
```

---

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/your-username/bitcoin-sentiment-trader-behavior-analysis.git
```

2. Install required libraries

```
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook

```
jupyter notebook
```

4. Run all cells to reproduce the analysis.

---

## Conclusion

This project demonstrates how **market sentiment influences trader behavior, trading activity, and risk-taking patterns** in cryptocurrency markets.

By integrating sentiment indicators with trading data, traders can gain insights into market psychology and improve their decision-making processes.

---

## Author

Data Science Internship Project  
Bitcoin Sentiment & Trader Behavior Analysis
