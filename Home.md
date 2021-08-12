Welcome to the lczero-training wiki!

This pages serves to documents my experiments with value_focus, and in particular the new parameter [value_focus_max](https://github.com/LeelaChessZero/lczero-training/pull/164).

First things first, here is the net [69722_vf2](http://hansekbrand.se/temp/69722_value_focus_2.gz), which was produced using a much lower value of `value_focus_min` than what is used in the main leela training. Testing of this net showed that it was much better at finding tactics than its stem net 69722. But improved sense for tactics never was my hope for value focused training, I hoped for generally improved value head, or more technically precise: better scaling with more nodes and the experiments with `value_focus_max` below is an attempt at achieving that.

Due to an error (too small shufflebuffer, thanks to Tinker for spotting the error) I'll redo the training of these nets. This is also an opportunity to get a truly comparable v3. While I'm at it, I also increase the number of steps per net, since testing showed that 500 steps is not enough to saturate even the net with value_focus_max=1 (ie, the most agressive value focus setting). I expect new nets to be available within a week.


| experiment nr | value_focus_max | net | yaml |
| -------------:|----------------:|-----|------|
| 0  | 1.0 | [[http://hansekbrand.se/temp/69722_value_focus_v0.gz]] | [[http://hansekbrand.se/temp/t60_0.yaml]] |
| 3  | 0.3 | [[http://hansekbrand.se/temp/69722_value_focus_v3.gz]] | [[http://hansekbrand.se/temp/t60_3.yaml]] |
| 4  | 0.8 | [[http://hansekbrand.se/temp/69722_value_focus_v4.gz]] | [[http://hansekbrand.se/temp/t60_4.yaml]] |
| 5  | 0.6 | [[http://hansekbrand.se/temp/69722_value_focus_v5.gz]] | [[http://hansekbrand.se/temp/t60_5.yaml]] |
| 6  | 0.5 | [[http://hansekbrand.se/temp/69722_value_focus_v6.gz]] | [[http://hansekbrand.se/temp/t60_6.yaml]] |
| 7  | 0.4 | [[http://hansekbrand.se/temp/69722_value_focus_v7.gz]] | [[http://hansekbrand.se/temp/t60_7.yaml]] |
| 8  | 0.7 | [[http://hansekbrand.se/temp/69722_value_focus_v8.gz]] | [[http://hansekbrand.se/temp/t60_8.yaml]] |


Notes: #3 was created before value_focus_max was a yaml-parameter, and it used SKIP=10. The other ones all have the default SKIP=32. If #3 turns out to be good, I'll redo #3 with SKIP=32. (Not that I expect SKIP=10 to be a problem, or an advantage, since value_focus_min is as low as 0.11, but for consistency).

vf2 and #0 both has the same value_focus configuration, but they differ in number of steps, vf2 had 7.200 steps while #0, and all the other experimental nets have only 500 steps. vf2 is superior to #0. Once the best configuration of value_focus_max is found, a longer run with that configuration will be done.