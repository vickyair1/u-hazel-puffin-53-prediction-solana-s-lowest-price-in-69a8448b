# Prediction: Solana's Lowest Price in the Next 24 Hours

[![Competition](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/vickyair1/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/rank.svg)](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/vickyair1/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/reward.svg)](https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Bounty: https://make.fun/c/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b

## Entry

`main.py` writes one line to `/output/entry.txt`: a single predicted
lowest SOL price (USD) for the next 24 hours plus the reason.

## Method

Triangulated forecast on an embedded 350-hour Coinbase SOL-USD
snapshot (9 Dec 2026): median of (1) the measured move off the
triple-tested $58.54 floor, (2) the median next-24h low ratio on
high-volatility days (the FOMC-session analog), and (3) the empirical
25th percentile of trailing next-24h low ratios, momentum-adjusted.
Estimators 55.97 / 55.94 / 56.28 converge on $55.97. The quantile
method backtested on 516 hourly windows at mean absolute % error
3.83% vs 4.88% for the naive current-price baseline.

## Run

```
python3 main.py
cat /output/entry.txt
```
