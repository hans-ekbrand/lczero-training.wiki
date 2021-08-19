Welcome to the lczero-training wiki!

This pages serves to documents my experiments with value_focus.

First things first, here is the net [69722_vf2](http://hansekbrand.se/temp/69722_value_focus_2.gz), which was produced using a much lower value of `value_focus_min` than what is used in the main leela training. Testing of this net showed that it was much better at finding tactics than its stem net 69722. But improved sense for tactics never was my hope for value focused training, I hoped for generally improved value head, or more technically precise: better scaling with more nodes and the experiments with `value_focus_max` below is an attempt at achieving that.

## [value_focus_max](https://github.com/LeelaChessZero/lczero-training/pull/164)

value_focus_max is a parameter that sets ceiling on the probability of inclusion into training for positions from training data. The idea is to counter the bias towards tactical positions that unrestricted value focus otherwise might lead to.


| experiment nr | value_focus_max | net | yaml | 
| -------------:|----------------:|-----|------|
| 0  | 1.0 | [[http://hansekbrand.se/temp/69722_value_focus_v0.gz]] | [[http://hansekbrand.se/temp/t60_0.yaml]] | 
| 3  | 0.3 | [[http://hansekbrand.se/temp/69722_value_focus_v3.gz]] | [[http://hansekbrand.se/temp/t60_3.yaml]] | 
| 4  | 0.8 | [[http://hansekbrand.se/temp/69722_value_focus_v4.gz]] | [[http://hansekbrand.se/temp/t60_4.yaml]] | 
| 5  | 0.6 | [[http://hansekbrand.se/temp/69722_value_focus_v5.gz]] | [[http://hansekbrand.se/temp/t60_5.yaml]] | 
| 6  | 0.5 | [[http://hansekbrand.se/temp/69722_value_focus_v6.gz]] | [[http://hansekbrand.se/temp/t60_6.yaml]] | 
| 7  | 0.4 | [[http://hansekbrand.se/temp/69722_value_focus_v7.gz]] | [[http://hansekbrand.se/temp/t60_7.yaml]] | 
| 8  | 0.7 | [[http://hansekbrand.se/temp/69722_value_focus_v8.gz]] | [[http://hansekbrand.se/temp/t60_8.yaml]] | 


Notes: vf2 and #0 both has the same value_focus configuration, but they differ in number of steps, vf2 had 7.200 steps while #0, and all the other experimental nets have only 1000 steps.

### performance
At low nodes some of these nets outperform all other tested nets, e.g. vfmax=0.8 has the current record @1500 NPM vs Stockfish (marginally better than vf2, even though it was trained fewer steps). OTOH vfmax=0.3 performed rather bad @1500 NPM vs Stockfish, which means 1.000 steps is enough to show some differences between nets trained with different values on vfmax.

A round-robin @1000 NPM with a balanced book indicated that vfmax=0.46 should be optimal, but later testing at @10.000 on a unbalanced book could not distinguish the performance of vfmax=0.4 from vfmax=1.0. It seems that either the performance of these nets differ in balanced vs unbalanced positions, or they do not scale well (with the default leela settings).

I am currently running a long training pass (7200 steps) with vfmax=0.46, and after that I'll do another one with vfmax=0.7.

| experiment nr | value_focus_max | net | yaml | 
| -------------:|----------------:|-----|------|
| 17  | 0.46 | [[http://hansekbrand.se/temp/69722_value_focus_v17.gz]] | [[http://hansekbrand.se/temp/t60_17.yaml]] | 
| 18  | 0.7 | [[http://hansekbrand.se/temp/69722_value_focus_v18.gz]] | [[http://hansekbrand.se/temp/t60_18.yaml]] |


## value_focus_slope

Another way to get a composition of training data that relax bias towards tactical positions (which tend to have extreme Q-deltas) is to increase the slope. This is slightly counterintuitive, you might think, as I did, that it would have the opposite effect, but the raw distribution of Q-deltas is _very_ skewed, so by multiplying the lower Q-deltas by some factor, increasing the probability of them to be included will "push out" the positions with extreme Q-deltas (such positions are relatively rare). For #9 - #12, value_focus_min = 0.11 (same as above), while for #13 - #16, value_focus_min will be 0.0.

| experiment nr | value_focus_slope | net | yaml | 
| -------------:|----------------:|-----|------|
| 9   | 1.5 | [[http://hansekbrand.se/temp/69722_value_focus_v9.gz]] | [[http://hansekbrand.se/temp/t60_9.yaml]] | 
| 10  | 2.0 | [[http://hansekbrand.se/temp/69722_value_focus_v10.gz]] | [[http://hansekbrand.se/temp/t60_10.yaml]] | 
| 11  | 3.0 | [[http://hansekbrand.se/temp/69722_value_focus_v11.gz]] | [[http://hansekbrand.se/temp/t60_11.yaml]] | 
| 12  | 4.0 | [[http://hansekbrand.se/temp/69722_value_focus_v12.gz]] | [[http://hansekbrand.se/temp/t60_12.yaml]] |
| 13  | 1.5 | [[http://hansekbrand.se/temp/69722_value_focus_v13.gz]] | [[http://hansekbrand.se/temp/t60_13.yaml]] |
| 14  | 2.0 | [[http://hansekbrand.se/temp/69722_value_focus_v14.gz]] | [[http://hansekbrand.se/temp/t60_14.yaml]] |
| 15  | 3.0 | [[http://hansekbrand.se/temp/69722_value_focus_v15.gz]] | [[http://hansekbrand.se/temp/t60_15.yaml]] |
| 16  | 4.0 | [[http://hansekbrand.se/temp/69722_value_focus_v16.gz]] | [[http://hansekbrand.se/temp/t60_16.yaml]] |
| 19  | 0.5 | [[http://hansekbrand.se/temp/69722_value_focus_v19.gz]] | [[http://hansekbrand.se/temp/t60_19.yaml]] |
| 20  | 0.5 | [[http://hansekbrand.se/temp/69722_value_focus_v20.gz]] | [[http://hansekbrand.se/temp/t60_20.yaml]] |