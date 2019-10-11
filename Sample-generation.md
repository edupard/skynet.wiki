# * Generate sample records

1. Pick a date randomly: p(t) = tickers(t) / sum_over_history(tickers(h))
2. Pick a batch randomly: p(b) = capacity(b) / sum_over_buckets(capacity(b))
3. Put sample record into DB: guid, bucket, date


* Enrich sample with a random stock

1. For each month in history
1. For all samples in a month
1. Pick a stock randomly using X centile filter

* Put updated sample record into DB: guid, bucket, date, stock


* Put samples to memory cache by guid

1. For each stock
1. Load stock data
1. Get all samples for a given stock
1. Create sample & push to Redis

* Create batches

1. For each bucket
1. Get all samples
1. Get data from Redis
1. Store batch