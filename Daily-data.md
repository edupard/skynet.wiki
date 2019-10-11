# Daily

**ticker.csv**

* date-YYYYMMDD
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

**Network input**

* ln(a_o(t)/a_c(t-1))
* ln(a_h(t)/a_c(t-1))
* ln(a_l(t)/a_c(t-1))
* ln(a_c(t)/a_c(t-1))
* ln(gv(t)/gv(t-1))
* SNP X5
* Gv Rank / Num stocks

Replace zero volume with 1, use the same closing price

**Dataset filter**

gv_ma_20(t) rank is in X percentile

# Minutes

**YYYYMMDD_ticker.csv**

* o
* h
* l
* c
* v
* gv

**Network input**

* ln(a_o(t)/a_c(t-1))
* ln(a_h(t)/a_c(t-1))
* ln(a_l(t)/a_c(t-1))
* ln(a_c(t)/a_c(t-1))
* ln(gv(t)/gv(t-1))
* SNP X5

**Dataset filters**

gv_ma_20(t-1) rank is in X percentile