### Generate sample records

1. Pick a date randomly: p(t) = tickers(t) / sum_over_history(tickers(h))
1. Pick a batch randomly: p(b) = capacity(b) / sum_over_batches(capacity(b))
1. Put sample record into DB: guid, bucket, date


### Enrich sample with a random stock

For each **month in history : samples in a month**
1. Pick a stock randomly using X centile filter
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