### Create data array

N tickers * M data points * C channels

ticker->index map

### Simulate
For each **day**
1. Roll raw data
1. Get day data
1. Fill data array
1. Compute NN input
1. Make predictions
1. Make trading decisions
1. Calc portfolio
1. Calc NLV, free cash
1. Plot results