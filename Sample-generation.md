* Pick a date randomly: p(t) = tickers(t) / sum_over_history(tickers(h))
* Pick a bucket randomly: p(b) = capacity(b) / sum_over_buckets(capacity(b))
* Put sample record into DB: guid, bucket, date


* Enrich sample with a random stock

1. For each month in history
1. For all samples in a month
1. Pick a stock randomly using X centile filter

* Put updated sample record into DB: guid, bucket, date, stock


* Put samples to memory cache by guid

`
For each stock

  Load stock data

  Get all samples for a given stock

  Create sample & push to Redis

`


1. 
