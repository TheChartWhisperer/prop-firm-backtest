# Prop firm rules test

This is the script I used to run 3,273 backtested swing trades through FTMO's 2-Step and HyroTrader's One-Step rules, starting a challenge on every trade date.

At 1% risk per trade the median time to a funded account was 263 days on FTMO and 106 days on HyroTrader. None of the 2,946 finished FTMO runs broke a loss limit at 1%. The ugly part: when I swapped half the calls for full stop-outs, about 1 in 9 FTMO runs failed at 1% risk and 45% failed at 2%.

It's a backtest, not account statements. Every winning trade is treated as if it hit its stop first, and swaps, spreads, trailing drawdown and holding limits aren't modelled.

## Running it

Python 3, standard library only. Put the four trade ledgers in one folder and pass that folder to the script. Add --wrong 0.5 to turn half the calls into full stop-outs.

The trade ledgers are free on Zenodo at https://doi.org/10.5281/zenodo.23993355 and on Kaggle. Tables, method notes and what the test can't model are here: https://chartwhisperer.ca/prop-firm-statistics
