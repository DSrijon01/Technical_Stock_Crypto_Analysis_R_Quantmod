# Technical_Stock_Crypto_Analysis_R_Quantmod
Using R and Quantmod Stock and Crypto analysis

#########################################################

Performance Analysis for Crypto

Few things to conisder. 

Btc opening and closing prices are basically the daily returns calculation standard. 

Crypto market is 24 hour on market. 

Performance analysis library usages timesires so the data columns must be properly named. 

###########################################################



#######################################################################

Few Things condiered for Buy Sell Signal for Stocks and Crypto

Trade Automation - Using Boillinger Band

•	fund_balance — total capital for trading.
	•	fund_allocation — fraction of fund used for trading (e.g., 0.8).
	•	max_exposure — max % of fund in open positions at once.
	•	risk_per_trade — % of capital you are willing to lose on one trade (e.g., 0.01 = 1%).
	•	commission & slippage assumptions.

Output - You made $46,323 net (final equity 146,323) from 41 trades — avg net per trade ~$1,130 and a high win rate ~73%.
Those are promising headline numbers, but you must verify risk, drawdowns, realism of fills, and costs before believing performance.

Quick checks to add (recommend doing these next)

Compute equity-curve returns, CAGR, annualized vol, Sharpe, max drawdown.
Inspect trade-level metrics: distribution of net P&L, total commissions, average holding time.
Verify execution assumptions: next-bar open fills, slippage_per_share and commission model, and use of adjusted prices.
Check exposure limits and whether multiple overlapping trades ever violated max_exposure.
Run sensitivity tests (risk_per_trade, slippage, commission, ATR multiplier).

Trade Automation Using: 
RSI: buy when RSI crosses above 30; sell when RSI crosses below 70 (or use 20/80).
EMA crossover: buy when short EMA crosses above long EMA (golden cross); sell on the opposite cross.
MACD: buy when MACD line crosses above the signal line; sell when it crosses below.


#######################################################################