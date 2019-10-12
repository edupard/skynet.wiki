# Raw data mining

**ticker.csv**

1. date {YYYYMMDD}
1. o
1. h
1. l
1. c
1. v
1. a_o
1. a_h
1. a_l
1. a_c
1. a_v
1. div
1. split
1. gv
1. gv_ma_20

# Data preprocessing

**ticker_preprocessed.csv**

### INPUT

1. lr_a_o
1. lr_a_h
1. lr_a_l
1. lr_a_c
1. lr_gv
1. spy_lr_a_o
1. spy_lr_a_h
1. spy_lr_a_l
1. spy_lr_a_c
1. spy_lr_gv

**Zero volume hint**: Replace zero volume with 1, use the same closing price

### Output

1. lr_rema_70
1. lr_stddev_70
1. lr_rema_82
1. lr_stddev_82
1. lr_rema_91
1. lr_stddev_91

[stddev ma youtube video](https://www.youtube.com/watch?v=ffDLG7Vt6JE)

# Transpose data

### Create chunks of data

For each **200 stocks**
1. Load raw data
1. Prepare "partial" chunks by date & store in a bucket
1. Stock chunk info in database: guid, y, m, d

### Collect chunks

For each **month**
1. Get all chunks for a given month
1. Merge chunks for each day in a month
1. Calc # of tickers, sort tickers by GV & store sorted tickers
1. Write complete chunk to bucket



# Backtest

### Create data array

N tickers * M data points * C channels

ticker->index map

### Portfolio simulation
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

# Samples generation

### Generate sample records

1. Pick a date randomly: p(t) = tickers(t) / sum_over_history(tickers(h))
1. Pick a batch randomly: p(b) = capacity(b) / sum_over_batches(capacity(b))
1. Put sample record into DB: guid, bucket, date


### Enrich sample with a random stock

For each **month in history: samples in a month**
1. Pick a stock randomly using GV X centile filter
1. Put updated sample record into DB: guid, bucket, date, stock


### Put samples to memory cache by guid

For each **stock**
1. Load stock data
1. Get all samples for a given stock
1. Create sample & push to Redis

### Create batches

For each **bucket**
1. Get all samples
1. Get data from Redis
1. Create & store batch

## Data requirements
1. list of tickers
1. active tickers on a given date
1. stocks sorted by gv_rank on a given date
1. Raw stock data by ticker: calc NN input on the fly

# NN spec

**Epoch:** E[6] batches

**Input size:** BS[1000] * H[100] * C

Epoch data size ~= 60MB