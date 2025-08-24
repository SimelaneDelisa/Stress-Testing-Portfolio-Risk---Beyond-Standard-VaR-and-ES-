This project demonstrates a portfolio risk framework that goes beyond standard risk measures like VaR (Value at Risk) and ES (Expected Shortfall), incorporating stress testing to capture extreme market conditions.

Overview

Portfolio risk is first estimated using:

📊 Parametric VaR and ES

📊 Historical VaR and ES

📊 Monte Carlo VaR and ES

After backtesting, Monte Carlo VaR proved to be the most reliable method.

Stress testing answers the question:

What happens if volatility and correlations spike during a market crisis?

Methodology

Compute rolling 20-day volatility and correlations

Identify stressed periods (e.g., March 2020 – COVID crash)

Build stressed volatilities (σ*) and correlations (ρ*)

Generate realistic correlated shocks using Cholesky decomposition

Results
Condition	95% VaR	95% ES
Baseline (normal)	R137	R174
Stressed (COVID March 2020)	R605–617	R750–764

Portfolio losses can multiply 4–5x during crises, showing why stress testing is essential for robust risk management.

Key Takeaways

VaR and ES capture normal market conditions

Stress testing captures extreme, crisis scenarios

Combining both provides a complete view of portfolio risk
