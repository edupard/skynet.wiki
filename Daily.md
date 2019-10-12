# Raw data

**ticker.csv**

* date {YYYYMMDD}
* o
* h
* l
* c
* v
* a_o
* a_h
* a_l
* a_c
* a_v
* div
* split
* gv
* gv_ma_20

# Preprocessed data

**ticker_preprocessed.csv**

### INPUT

1. ln(a_o(t)/a_c(t-1))
1. ln(a_h(t)/a_c(t-1))
1. ln(a_l(t)/a_c(t-1))
1. ln(a_c(t)/a_c(t-1))
1. ln(gv(t)/gv(t-1))
1. SPY X5

**Zero volume hint**: Replace zero volume with 1, use the same closing price

### Output

1. lr_rema_70
1. lr_stddev_70
1. lr_rema_82
1. lr_stddev_82
1. lr_rema_91
1. lr_stddev_91

# NN spec

**Epoch:** E[6] batches

**Input size:** BS[1000] * H[100] * C

Epoch data size ~= 60MB


