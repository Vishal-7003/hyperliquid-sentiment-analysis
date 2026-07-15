# Hyperliquid Trader Performance vs Market Sentiment

Analysis of 211k+ Hyperliquid trade fills against the Bitcoin Fear & Greed Index to explore how trader behavior and performance shift across market sentiment regimes (Extreme Fear → Extreme Greed).

**Author:** Vishal Sahu

## Datasets
- `fear_greed_index.csv` — 2,644 daily Fear/Greed classifications (Feb 2018 – May 2025)
- `historical_data.csv` — 211,224 Hyperliquid trade fills, 32 accounts, 246 coins (May 2023 – May 2025). Not included in this repo due to size (~45MB) — [original source](https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing)

## What's in the notebook
`trader_sentiment_analysis.ipynb` is fully executed — open it directly on GitHub to see all charts and outputs, no need to run anything.

1. Data cleaning & merge (trades joined to daily sentiment)
2. Sentiment regime overview
3. Win rate & PnL by regime
4. PnL distribution + statistical significance test (Kruskal-Wallis)
5. Long/short positioning by regime
6. Position sizing (risk appetite) by regime
7. Daily PnL vs sentiment value over time
8. Account-level performance heatmap
9. Coin mix by regime
10. Key insights & suggested next steps

## Key findings
- **Win rate isn't monotonic with sentiment** — highest in Extreme Greed (89%) and Fear (87%), lowest in Extreme Fear and Greed (~76%).
- **Fear is where the action is** — the largest share of both trade count (61.8k fills) and volume ($483M) happens during Fear, not Greed.
- **Statistically significant** — PnL differences across regimes are real, not noise (Kruskal-Wallis p ≈ 9.9e-165).
- **Position sizing shrinks in Extreme Greed** (avg $3.1k/trade) and peaks in Fear (avg $7.8k/trade) — the opposite of the "greed = bigger bets" assumption.
- **PnL is concentrated** — 29/32 accounts are net profitable, but the top 2 accounts hold roughly $3.7M of total profit between them.
- **Raw sentiment score is a weak direct predictor** — correlation between daily PnL and the Fear/Greed value is only -0.08; the regime-bucket effects above are stronger than the raw score.

## To run it yourself
```bash
pip install pandas numpy matplotlib seaborn scipy jupyter
```
Download `historical_data.csv` from the link above into this folder, then open the notebook.
