1. Grab all tickers and push write them to skynet-1984/tickers/tickers.csv

ticker,type,exchange

2. Read skynet-1984/tickers/tickers.csv in memory

3. Read all tickers and push them to "download" queue

4. Read all tickers from "download" queue (prefetch size = 10) make a request for all data points, store to ticker.type.exchange.csv

5. Create monthly chunks
Grab X tickers(prefetch size = 100)
For each m,y:
 Create and populate monthly_chunks
 Generate guid
 Store chunk in skynet-1984-monthly_chunks/guid
 Store datastore entry: m,y,guid

6. Aggregate monthly chunks
For each m,y:
  Grab all monthly chunks
  Merge them
  For each d:
    Get DailyData
    Store skynet-1984-daily/yyyymmdd
