# Kunal Singla

Quantitative research and systematic trading. Associate Director, Research, covering commodities, index and stock
options, and multi-asset research. MSc Mathematics (IIT Delhi) · CQF with Distinction · CFA Level I.

## Projects

| Project | What it answers |
| --- | --- |
| [prop-firm-simulator](https://github.com/kunal0412/prop-firm-simulator) | What is the real chance of passing a prop-firm challenge? Vectorised Monte Carlo of path-dependent trailing drawdowns and staged targets, validated against an exact dynamic-programming solution; 149 tests |
| [backtest-engine](https://github.com/kunal0412/backtest-engine) | A small event-driven backtester built to stop backtests flattering a strategy: next-bar fills, gap-aware stops, exchange sessions, Indian F&O and CME cost models, pyramiding, trade analytics |
| [intraday-breakout-research](https://github.com/kunal0412/intraday-breakout-research) | Do my Nifty 50 and COMEX gold breakout systems survive realistic execution? Bias corrections step by step, out-of-sample tests and a random-entry benchmark |
| [trend-following-research](https://github.com/kunal0412/trend-following-research) | Trend following with pyramiding on the S&P 500 and seven other markets, against buy and hold; plus an intraday SPY trend system with an Alpaca paper-trading loop |

## How I test ideas

- Costs and slippage in every backtest, at the rates in force on each trade date
- Orders fill at the next bar; stops gapped through fill at the open
- In-sample and out-of-sample, confidence intervals, and a random-entry baseline before believing an edge
- Report what fails, and why

**Tools:** Python (NumPy, pandas, Matplotlib, pytest), Git, GitHub Actions

[LinkedIn](https://www.linkedin.com/in/kunal-singla-cqf-275866190)
