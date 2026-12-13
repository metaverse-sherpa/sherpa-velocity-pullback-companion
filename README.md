# Sherpa Velocity Pullback — Open-Source US Equities Companion

An open-source Python & Jupyter notebook companion illustrating the systematic US equities pullback concept behind **[Metaverse Sherpa](https://metaversesherpa.io/)**:

- **Secular Trend Filter:** `Daily Close > EMA(200)`
- **Regime Filter:** `SuperTrend(10, 3) == UP`
- **Pullback Trigger:** `4-period RSI < 26`
- **Risk Management:** Fixed-percentage position sizing (`2%` account equity risk per trade) + Alpaca Securities bracket orders.

## Official Resources & Live Forward-Tested Track Record
- **Strategy Guide:** [Systematic Pullback Trading Strategy](https://bot.metaversesherpa.io/guides/pullback-trading-strategy)
- **Live Forward-Tested Performance & Closed Signals:** [Sherpa Velocity Strategy Page](https://bot.metaversesherpa.io/strategies/sherpa-velocity)
- **Alpaca API Setup Guide:** [How to Connect an Automated Trading Bot to Alpaca](https://bot.metaversesherpa.io/guides/alpaca-trading-bot-setup)
- **Free Risk Tool:** [Stock Position Size & Risk Calculator (2% Rule)](https://bot.metaversesherpa.io/tools/position-size-calculator)

## Quick Start
```bash
pip install yfinance pandas numpy jupyter
jupyter notebook sherpa_velocity_pullback_companion.ipynb
```

> **Risk Disclosure:** Educational and research purposes only. Not financial advice. Past or simulated performance is not indicative of future results.
