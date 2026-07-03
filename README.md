# Bitcoin Market Sentiment and Trader Performance Analysis

## Project Overview

This project analyzes the relationship between Bitcoin market sentiment and trader behavior and performance.

The analysis combines historical trader data with the Bitcoin Fear and Greed Index to study profitability, win rates, trading activity, trade size, BUY/SELL behavior, and individual trader performance across different market sentiment conditions.

## Datasets

1. Bitcoin Fear and Greed Index
   - Date
   - Sentiment classification
   - Sentiment value

2. Historical Trader Data
   - Account
   - Coin
   - Execution Price
   - Trade Size
   - Side
   - Closed PnL
   - Timestamp
   - Other transaction details

## Analysis Performed

- Data loading and inspection
- Missing value analysis
- Date preprocessing
- Dataset merging
- PnL analysis by market sentiment
- Win rate analysis
- Trading activity analysis
- Average trade size analysis
- BUY vs SELL behavior analysis
- Trader-level performance analysis
- Identification of top and worst performing traders
- Strategy recommendations

## Key Findings

- Extreme Greed showed the highest average Closed PnL and profitable-record rate.
- Fear periods showed the highest trading activity, average trade size, and total trading volume.
- BUY and SELL behavior varied across different sentiment conditions.
- SELL-side performance was particularly strong during Extreme Greed.
- BUY-side average performance was strongest during Fear.
- Trader-level results showed that the same market sentiment can affect individual traders differently.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Conclusion

Market sentiment provides useful context for understanding trader behavior and performance. However, sentiment should be combined with trader-specific historical performance, trade direction, position sizing, and risk management when developing trading strategies.