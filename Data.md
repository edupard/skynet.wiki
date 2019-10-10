# Daily

ticker.csv
date,o,h,l,c,v,a_o,a_h,a_l,a_c,a_v,div,split,gv,gv_ma_20

NN input

1. ln(a_o(t)/a_c(t-1))
1. ln(a_h(t)/a_c(t-1))
1. ln(a_l(t)/a_c(t-1))
1. ln(a_c(t)/a_c(t-1))
1. ln(gv(t)/gv(t-1))

Replace zero volume with 1, use the same closing price

B X 5
Same for SNP

C X 1
Gv Rank / Num stocks 

Filters for dataset & predictions

gv_ma_20(t) rank is in X percentile

# Minutes

YYYYMMDD_ticker.csv
o,h,l,c,v,gv

NN input

A X 5
ln(a_o(t)/a_c(t-1))
ln(a_h(t)/a_c(t-1))
ln(a_l(t)/a_c(t-1))
ln(a_c(t)/a_c(t-1))
ln(gv(t)/gv(t-1))

Replace zero volume with 1, use the same closing price

B X 5
Same for SNP

Filters for dataset & predictions

gv_ma_20(t-1) rank is in X percentile