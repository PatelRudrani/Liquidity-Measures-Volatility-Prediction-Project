# Liquidity-Measures-Volatility-Prediction-Project
Empirical asset pricing study testing whether low-frequency liquidity estimators, computed using only daily OHLC price data, can predict short-term equity market volatility and systemic stress. Covers a panel of 30 large-cap US equities and ETFs from 2010 to 2024, using the Roll (1984) and Corwin-Schultz (2012) bid-ask spread estimators. Conducted as an Industry Research Practicum under the guidance of Professor Atreya Chakraborty, University of Massachusetts Boston.

## Methodology
Daily OHLC data for 30 large-cap US equities and ETFs, alongside VIX index data, is used to compute two low-frequency liquidity proxies: the Roll (1984) implicit spread estimator and the Corwin-Schultz (2012) high-low spread estimator. The study applies correlation tests, predictive regressions, calm versus stress regime splits, a pre and post COVID-19 structural break analysis, and a targeted event study of the 2020 liquidity crisis.

## Key Findings
- Widening liquidity spreads consistently predict higher next-day realized volatility, confirming the central hypothesis.
- The Corwin-Schultz estimator outperforms the Roll estimator across specifications, due to its use of intraday high-low price information.
- Predictive power strengthens markedly during stress periods (VIX above 25) and in the post-COVID regime, indicating a structural shift in market microstructure since 2020.
- Market-wide liquidity spreads also predict next-day VIX movements, demonstrating that liquidity deterioration transmits into systemic, market-wide risk.
- Volatility responds asymmetrically to liquidity shocks: worsening liquidity has a larger effect than improving liquidity.
- A February to April 2020 event study confirms that liquidity spreads spiked before volatility exploded, providing real-world validation of the predictive relationship.

## Implications
The findings support microstructure theories of liquidity spirals, in line with Brunnermeier and Pedersen (2009), where liquidity withdrawal and rising volatility reinforce each other during stress. Because Roll and Corwin-Schultz spreads require only daily public data, they offer a practical, low-cost early-warning tool for risk managers, traders, and regulators monitoring systemic liquidity stress in real time.

[View Full Paper](https://github.com/PatelRudrani/Liquidity-Measures-Volatility-Prediction-Project/blob/c6f049b6c4e0113b79d285a2dd3e0bf9a75b3ab7/rudrani%20patel_research%20paper.pdf)
