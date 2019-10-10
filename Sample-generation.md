* Pick a date randomly: p(t) = tickers(t) / sum_over_history(tickers(h))
* Pick a bucket randomly: p(b) = capacity(b) / sum_over_buckets(capacity(b))
* Put sample record into DB: guid, bucket, date
* Pick a stock randomly

`
For each month in history

  For all samples in a month

    Pick a stock randomly using X centile filter

`

