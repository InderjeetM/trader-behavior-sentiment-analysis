# Trader Behavior vs Market Sentiment Analysis

## Methodology
- Cleaned and merged 211k+ Hyperliquid trade records with BTC Fear/Greed index data.
- Normalized timestamps to daily levels for alignment.
- Segmented traders into **Whales** (high volume) and **Retail** (lower volume).

## Key Insights
1. **Whale Alpha:** Whales are significantly more profitable during **Fear** ($12k avg PnL) than **Extreme Greed** ($977 avg PnL).
2. **Retail Trend:** Retail traders perform best during **Extreme Greed** ($6.3k avg PnL).
3. **Risk Warning:** The largest individual losses ($358k+) occurred during **Greed** states, likely due to over-leverage.

## Strategy Recommendations
- **Rule 1:** Increase position sizes during "Fear" periods to follow Whale behavior.
- **Rule 2:** Reduce leverage by 50% when sentiment shifts from "Extreme Greed" to "Greed" to protect against market reversals.
