# Prediction: Solana's Lowest Price in the Next 24 Hours

[![Competition](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/vickyair1/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/rank.svg)](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/vickyair1/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/reward.svg)](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Bounty: https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b

## Entry

`main.py` writes one line to `/output/entry.txt`: a single predicted
lowest SOL price (USD) for the next 24 hours plus the reason.

## Method

Empirical-quantile forecast: the 35th percentile of the trailing
14-day distribution of (next-24h low / current close) over hourly
windows, momentum-adjusted by half the trailing 24h return, computed
from an embedded 400-hour Coinbase SOL-USD snapshot. Backtested on
516 hourly windows: mean absolute % error 3.83% vs 4.88% for the
naive current-price baseline (p75: 4.47% vs 5.37%).

## Run

```
python3 main.py
cat /output/entry.txt
```
