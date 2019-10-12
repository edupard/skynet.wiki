**Epoch:** E[6] batches

**Input size:** BS[1000] * H[100] * C

Epoch data size ~= 60MB

### Network input

1. ln(a_o(t)/a_c(t-1))
1. ln(a_h(t)/a_c(t-1))
1. ln(a_l(t)/a_c(t-1))
1. ln(a_c(t)/a_c(t-1))
1. ln(gv(t)/gv(t-1))
1. SNP X5
1. Gv Rank / Num stocks

**Zero volume hint**: Replace zero volume with 1, use the same closing price

### Predictions

1. lr_rema_70
1. lr_stddev_70
1. lr_rema_82
1. lr_stddev_82
1. lr_rema_91
1. lr_stddev_91
